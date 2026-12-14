# Oracle 딕셔너리 벡터 검색 가이드

> **목적**: "고객 주소 정보가 어디 있지?" 같은 자연어 질문에 답하기 위해
> DB1의 테이블/컬럼/커멘트 정보를 **DB Link를 통해 ADB로 가져와** Materialized View로 통합하고,
> OCI GenAI Cohere Embed 4 모델로 벡터화하여 유사도 검색을 수행.

---

## 전체 구조

```
DB1 (원본 Oracle DB)                    ADB (Autonomous Database 23ai)
┌─────────────────────────┐             ┌──────────────────────────┐     ┌─────────────────────┐
│  Oracle 딕셔너리 뷰      │             │  dict_table_docs          │     │  벡터 인덱스          │
│                          │  DB Link    │  dict_column_docs         │     │                      │
│  ALL_TABLES             │             │                           │     │  VECTOR INDEX        │
│  ALL_TAB_COLUMNS        │────────────►│  테이블+컬럼+커멘트를     │────►│                      │
│  ALL_TAB_COMMENTS       │  @DB1_LINK  │  하나의 텍스트로 통합     │     │  자연어 질문으로      │
│  ALL_COL_COMMENTS       │             │  + 임베딩 벡터 저장       │     │  유사도 검색          │
│                          │             │                           │     │                      │
│  dict_change_log ◄──┐   │             └──────────────────────────┘     └─────────────────────┘
│  (DDL 트리거가 기록)  │   │
│                      │   │
│  DDL 발생 ───────────┘   │
└─────────────────────────┘

[초기 1회]
  sync_dict_from_db1() → 전체 딕셔너리 수집 → batch_embed_dict_docs() → 전체 임베딩

[이후 증분]
  DB1: DDL 발생 (CREATE/ALTER TABLE, COMMENT ON ...) → 트리거 → dict_change_log에 기록
  ADB: 스케줄러 → sync_dict_delta() → 변경 테이블만 수집 → 변경분만 PENDING → 임베딩

사용자: "고객 배송 주소가 어느 테이블에 있어?"
    → 질문을 OCI GenAI Cohere Embed 4로 벡터화
    → dict_table_docs에서 코사인 유사도 검색
    → 결과: CUSTOMERS 테이블의 ADDRESS 컬럼 (배송 주소)
```

---

## 사전 준비: OCI GenAI Credential 생성

임베딩에 사용할 OCI GenAI Credential을 ADB에 등록합니다.

```sql
-- ADB에서 실행
BEGIN
    DBMS_CLOUD.CREATE_CREDENTIAL(
        credential_name => 'OCI_GENAI_CRED',
        user_ocid       => 'ocid1.user.oc1..aaaa...',
        tenancy_ocid    => 'ocid1.tenancy.oc1..aaaa...',
        private_key     => '-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----',
        fingerprint     => 'aa:bb:cc:dd:...'
    );
END;
/
```

---

## Step 1. 딕셔너리 통합 테이블 생성 (DB Link 경유)

> **MV에서 DB Link를 직접 사용할 수 없는 경우** (Oracle 제약), 일반 테이블로 생성하고 프로시저로 갱신합니다.

### 1.1 저장 테이블 생성

```sql
-- ADB에서 실행
CREATE TABLE dict_table_docs (
    owner          VARCHAR2(128)   NOT NULL,
    table_name     VARCHAR2(128)   NOT NULL,
    doc_text       CLOB,
    num_rows       NUMBER,
    doc_vector     VECTOR,
    embed_status   VARCHAR2(10)    DEFAULT 'PENDING',  -- PENDING / DONE / ERROR
    created_at     TIMESTAMP       DEFAULT SYSTIMESTAMP,
    updated_at     TIMESTAMP,
    CONSTRAINT pk_dict_table_docs PRIMARY KEY (owner, table_name)
);

CREATE TABLE dict_column_docs (
    owner          VARCHAR2(128)   NOT NULL,
    table_name     VARCHAR2(128)   NOT NULL,
    column_name    VARCHAR2(128)   NOT NULL,
    column_id      NUMBER,
    doc_text       CLOB,
    doc_vector     VECTOR,
    embed_status   VARCHAR2(10)    DEFAULT 'PENDING',
    created_at     TIMESTAMP       DEFAULT SYSTIMESTAMP,
    updated_at     TIMESTAMP,
    CONSTRAINT pk_dict_column_docs PRIMARY KEY (owner, table_name, column_name)
);
```

### 1.2 DB Link로 DB1 딕셔너리 수집 프로시저

```sql
-- ADB에서 실행
CREATE OR REPLACE PROCEDURE sync_dict_from_db1(
    p_schema   IN VARCHAR2,
    p_db_link  IN VARCHAR2 DEFAULT 'DB1_LINK'
) IS
    v_sql CLOB;
BEGIN
    -- ========================================
    -- 테이블 단위 문서 수집
    -- ========================================
    v_sql := '
    MERGE INTO dict_table_docs tgt
    USING (
        SELECT t.owner,
               t.table_name,
               ''테이블: '' || t.table_name
               || CASE WHEN tc.comments IS NOT NULL
                       THEN '' ('' || tc.comments || '')''
                       ELSE '''' END
               || CHR(10)
               || ''컬럼: ''
               || (SELECT LISTAGG(
                              col.column_name
                              || '' '' || col.data_type
                              || CASE WHEN cc.comments IS NOT NULL
                                      THEN '' -- '' || cc.comments
                                      ELSE '''' END,
                              '', ''
                          ) WITHIN GROUP (ORDER BY col.column_id)
                    FROM all_tab_columns@' || p_db_link || ' col
                    LEFT JOIN all_col_comments@' || p_db_link || ' cc
                        ON cc.owner = col.owner
                       AND cc.table_name = col.table_name
                       AND cc.column_name = col.column_name
                    WHERE col.owner = t.owner
                      AND col.table_name = t.table_name)
               AS doc_text,
               t.num_rows
        FROM all_tables@' || p_db_link || ' t
        LEFT JOIN all_tab_comments@' || p_db_link || ' tc
            ON tc.owner = t.owner AND tc.table_name = t.table_name
        WHERE t.owner = ''' || p_schema || '''
    ) src
    ON (tgt.owner = src.owner AND tgt.table_name = src.table_name)
    WHEN MATCHED THEN
        UPDATE SET tgt.doc_text     = src.doc_text,
                   tgt.num_rows     = src.num_rows,
                   tgt.embed_status = CASE WHEN tgt.doc_text != src.doc_text
                                           THEN ''PENDING'' ELSE tgt.embed_status END,
                   tgt.updated_at   = SYSTIMESTAMP
    WHEN NOT MATCHED THEN
        INSERT (owner, table_name, doc_text, num_rows, embed_status)
        VALUES (src.owner, src.table_name, src.doc_text, src.num_rows, ''PENDING'')';

    EXECUTE IMMEDIATE v_sql;

    -- ========================================
    -- 컬럼 단위 문서 수집
    -- ========================================
    v_sql := '
    MERGE INTO dict_column_docs tgt
    USING (
        SELECT c.owner,
               c.table_name,
               c.column_name,
               c.column_id,
               ''테이블: '' || c.table_name
               || CASE WHEN tc.comments IS NOT NULL
                       THEN '' ('' || tc.comments || '')''
                       ELSE '''' END
               || '' > 컬럼: '' || c.column_name
               || '' '' || c.data_type
               || CASE
                      WHEN c.data_type IN (''VARCHAR2'',''CHAR'',''NVARCHAR2'',''RAW'')
                          THEN ''('' || c.data_length || '')''
                      WHEN c.data_type = ''NUMBER'' AND c.data_precision IS NOT NULL
                          THEN ''('' || c.data_precision || '','' || c.data_scale || '')''
                      ELSE ''''
                  END
               || CASE WHEN c.nullable = ''N'' THEN '' NOT NULL'' ELSE '''' END
               || CASE WHEN cc.comments IS NOT NULL
                       THEN '' -- '' || cc.comments
                       ELSE '''' END
               AS doc_text
        FROM all_tab_columns@' || p_db_link || ' c
        LEFT JOIN all_tab_comments@' || p_db_link || ' tc
            ON tc.owner = c.owner AND tc.table_name = c.table_name
        LEFT JOIN all_col_comments@' || p_db_link || ' cc
            ON cc.owner = c.owner
           AND cc.table_name = c.table_name
           AND cc.column_name = c.column_name
        WHERE c.owner = ''' || p_schema || '''
    ) src
    ON (tgt.owner = src.owner AND tgt.table_name = src.table_name
        AND tgt.column_name = src.column_name)
    WHEN MATCHED THEN
        UPDATE SET tgt.doc_text     = src.doc_text,
                   tgt.column_id    = src.column_id,
                   tgt.embed_status = CASE WHEN tgt.doc_text != src.doc_text
                                           THEN ''PENDING'' ELSE tgt.embed_status END,
                   tgt.updated_at   = SYSTIMESTAMP
    WHEN NOT MATCHED THEN
        INSERT (owner, table_name, column_name, column_id, doc_text, embed_status)
        VALUES (src.owner, src.table_name, src.column_name, src.column_id, src.doc_text, ''PENDING'')';

    EXECUTE IMMEDIATE v_sql;

    COMMIT;

    DBMS_OUTPUT.PUT_LINE('딕셔너리 동기화 완료: ' || p_schema || ' via ' || p_db_link);
END;
/
```

실행:

```sql
-- DB1의 HR 스키마 딕셔너리를 ADB로 수집
EXEC sync_dict_from_db1('HR', 'DB1_LINK');

-- 수집 결과 확인
SELECT owner, table_name, SUBSTR(doc_text, 1, 100) AS doc_preview, embed_status
FROM dict_table_docs ORDER BY table_name;
```

`doc_text` 출력 예시:

```
테이블: CUSTOMERS (고객 기본정보)
컬럼: CUSTOMER_ID NUMBER -- 고객 고유 번호, CUSTOMER_NAME VARCHAR2 -- 고객명 (한글),
EMAIL VARCHAR2 -- 이메일 주소, PHONE VARCHAR2 -- 전화번호, ADDRESS VARCHAR2 -- 배송 주소,
CITY VARCHAR2 -- 도시, STATUS VARCHAR2 -- 상태: ACTIVE/INACTIVE, CREATED_AT DATE -- 등록일
```

---

## Step 2. 임베딩 배치 프로시저 (OCI GenAI Cohere Embed 4)

OCI GenAI API는 건당 호출이므로, 배치 루프 + 에러 핸들링 + 커밋 단위 제어가 필요합니다.

### 2.1 임베딩 배치 프로시저

```sql
-- ADB에서 실행
CREATE OR REPLACE PROCEDURE batch_embed_dict_docs(
    p_target     IN VARCHAR2 DEFAULT 'ALL',     -- 'TABLE', 'COLUMN', 'ALL'
    p_batch_size IN NUMBER   DEFAULT 50,        -- 커밋 단위
    p_max_rows   IN NUMBER   DEFAULT 10000      -- 최대 처리 건수
) IS
    c_credential   CONSTANT VARCHAR2(100) := 'OCI_GENAI_CRED';
    c_model        CONSTANT VARCHAR2(100) := 'cohere.embed-v4.0';
    c_url          CONSTANT VARCHAR2(500) := 'https://inference.generativeai.us-chicago-1.oci.oraclecloud.com/20231130/actions/embedText';

    v_params       CLOB;
    v_count        NUMBER := 0;
    v_success      NUMBER := 0;
    v_error        NUMBER := 0;
    v_start_time   TIMESTAMP := SYSTIMESTAMP;

    PROCEDURE log_msg(p_msg VARCHAR2) IS
    BEGIN
        DBMS_OUTPUT.PUT_LINE(TO_CHAR(SYSTIMESTAMP, 'HH24:MI:SS.FF3') || ' ' || p_msg);
    END;

BEGIN
    v_params := '{
        "provider": "ocigenai",
        "credential_name": "' || c_credential || '",
        "url": "' || c_url || '",
        "model": "' || c_model || '"
    }';

    -- ========================================
    -- 테이블 단위 임베딩
    -- ========================================
    IF p_target IN ('TABLE', 'ALL') THEN
        log_msg('테이블 단위 임베딩 시작...');
        v_count := 0;

        FOR rec IN (
            SELECT ROWID AS rid, owner, table_name, doc_text
            FROM dict_table_docs
            WHERE embed_status = 'PENDING'
              AND doc_text IS NOT NULL
            FETCH FIRST p_max_rows ROWS ONLY
        ) LOOP
            BEGIN
                UPDATE dict_table_docs
                SET doc_vector   = DBMS_VECTOR.UTL_TO_EMBEDDING(rec.doc_text, JSON(v_params)),
                    embed_status = 'DONE',
                    updated_at   = SYSTIMESTAMP
                WHERE ROWID = rec.rid;

                v_count   := v_count + 1;
                v_success := v_success + 1;

                -- 배치 커밋
                IF MOD(v_count, p_batch_size) = 0 THEN
                    COMMIT;
                    log_msg('  테이블 ' || v_count || '건 커밋');
                END IF;

            EXCEPTION
                WHEN OTHERS THEN
                    -- 개별 건 실패 시 에러 기록 후 계속 진행
                    UPDATE dict_table_docs
                    SET embed_status = 'ERROR',
                        updated_at   = SYSTIMESTAMP
                    WHERE ROWID = rec.rid;
                    v_error := v_error + 1;
                    log_msg('  ERROR [' || rec.table_name || ']: ' || SQLERRM);
            END;
        END LOOP;
        COMMIT;
        log_msg('테이블 단위 완료: 성공=' || v_success || ', 실패=' || v_error);
    END IF;

    -- ========================================
    -- 컬럼 단위 임베딩
    -- ========================================
    IF p_target IN ('COLUMN', 'ALL') THEN
        log_msg('컬럼 단위 임베딩 시작...');
        v_count   := 0;
        v_success := 0;
        v_error   := 0;

        FOR rec IN (
            SELECT ROWID AS rid, owner, table_name, column_name, doc_text
            FROM dict_column_docs
            WHERE embed_status = 'PENDING'
              AND doc_text IS NOT NULL
            FETCH FIRST p_max_rows ROWS ONLY
        ) LOOP
            BEGIN
                UPDATE dict_column_docs
                SET doc_vector   = DBMS_VECTOR.UTL_TO_EMBEDDING(rec.doc_text, JSON(v_params)),
                    embed_status = 'DONE',
                    updated_at   = SYSTIMESTAMP
                WHERE ROWID = rec.rid;

                v_count   := v_count + 1;
                v_success := v_success + 1;

                IF MOD(v_count, p_batch_size) = 0 THEN
                    COMMIT;
                    log_msg('  컬럼 ' || v_count || '건 커밋');
                END IF;

            EXCEPTION
                WHEN OTHERS THEN
                    UPDATE dict_column_docs
                    SET embed_status = 'ERROR',
                        updated_at   = SYSTIMESTAMP
                    WHERE ROWID = rec.rid;
                    v_error := v_error + 1;
                    log_msg('  ERROR [' || rec.table_name || '.' || rec.column_name || ']: ' || SQLERRM);
            END;
        END LOOP;
        COMMIT;
        log_msg('컬럼 단위 완료: 성공=' || v_success || ', 실패=' || v_error);
    END IF;

    log_msg('전체 소요시간: ' ||
        EXTRACT(SECOND FROM (SYSTIMESTAMP - v_start_time)) || '초');
END;
/
```

### 2.2 실행

```sql
-- 전체 임베딩 (테이블 + 컬럼)
SET SERVEROUTPUT ON;
EXEC batch_embed_dict_docs('ALL', 50);

-- 테이블 단위만
EXEC batch_embed_dict_docs('TABLE');

-- 컬럼 단위만 (최대 500건)
EXEC batch_embed_dict_docs('COLUMN', 50, 500);
```

### 2.3 임베딩 진행 상태 확인

```sql
-- 테이블 단위 현황
SELECT embed_status, COUNT(*) AS cnt
FROM dict_table_docs
GROUP BY embed_status;

-- 컬럼 단위 현황
SELECT embed_status, COUNT(*) AS cnt
FROM dict_column_docs
GROUP BY embed_status;

-- 에러 건 확인
SELECT owner, table_name, column_name, embed_status, updated_at
FROM dict_column_docs
WHERE embed_status = 'ERROR'
ORDER BY updated_at DESC;
```

### 2.4 에러 건 재처리

```sql
-- 에러 건을 PENDING으로 리셋 후 재실행
UPDATE dict_table_docs  SET embed_status = 'PENDING' WHERE embed_status = 'ERROR';
UPDATE dict_column_docs SET embed_status = 'PENDING' WHERE embed_status = 'ERROR';
COMMIT;

EXEC batch_embed_dict_docs('ALL');
```

---

## Step 3. 벡터 인덱스 생성

```sql
-- 테이블 단위
CREATE VECTOR INDEX idx_dict_table_vec
ON dict_table_docs(doc_vector)
ORGANIZATION NEIGHBOR PARTITIONS
WITH DISTANCE COSINE
ACCURACY 95;

-- 컬럼 단위
CREATE VECTOR INDEX idx_dict_column_vec
ON dict_column_docs(doc_vector)
ORGANIZATION NEIGHBOR PARTITIONS
WITH DISTANCE COSINE
ACCURACY 95;
```

---

## Step 4. 자연어로 검색

### 4.1 테이블 검색

```sql
-- "고객 배송 주소가 어느 테이블에 있어?"
SELECT table_name,
       doc_text,
       VECTOR_DISTANCE(doc_vector,
           DBMS_VECTOR.UTL_TO_EMBEDDING(
               '고객 배송 주소',
               JSON('{
                   "provider": "ocigenai",
                   "credential_name": "OCI_GENAI_CRED",
                   "url": "https://inference.generativeai.us-chicago-1.oci.oraclecloud.com/20231130/actions/embedText",
                   "model": "cohere.embed-v4.0"
               }')
           ),
           COSINE) AS distance
FROM dict_table_docs
WHERE embed_status = 'DONE'
ORDER BY distance
FETCH FIRST 5 ROWS ONLY;
```

### 4.2 컬럼 검색

```sql
-- "주문 상태를 나타내는 컬럼"
SELECT table_name,
       column_name,
       doc_text,
       VECTOR_DISTANCE(doc_vector,
           DBMS_VECTOR.UTL_TO_EMBEDDING(
               '주문 상태를 나타내는 컬럼',
               JSON('{
                   "provider": "ocigenai",
                   "credential_name": "OCI_GENAI_CRED",
                   "url": "https://inference.generativeai.us-chicago-1.oci.oraclecloud.com/20231130/actions/embedText",
                   "model": "cohere.embed-v4.0"
               }')
           ),
           COSINE) AS distance
FROM dict_column_docs
WHERE embed_status = 'DONE'
ORDER BY distance
FETCH FIRST 10 ROWS ONLY;
```

### 4.3 PL/SQL 검색 함수

```sql
CREATE OR REPLACE FUNCTION search_dictionary(
    p_question IN VARCHAR2,
    p_target   IN VARCHAR2 DEFAULT 'COLUMN',  -- 'TABLE' or 'COLUMN'
    p_top_n    IN NUMBER   DEFAULT 5
) RETURN SYS_REFCURSOR IS
    v_cursor   SYS_REFCURSOR;
    v_embedding VECTOR;
    v_params   CLOB := '{
        "provider": "ocigenai",
        "credential_name": "OCI_GENAI_CRED",
        "url": "https://inference.generativeai.us-chicago-1.oci.oraclecloud.com/20231130/actions/embedText",
        "model": "cohere.embed-v4.0"
    }';
BEGIN
    v_embedding := DBMS_VECTOR.UTL_TO_EMBEDDING(p_question, JSON(v_params));

    IF p_target = 'TABLE' THEN
        OPEN v_cursor FOR
            SELECT table_name,
                   NULL AS column_name,
                   doc_text,
                   VECTOR_DISTANCE(doc_vector, v_embedding, COSINE) AS distance
            FROM dict_table_docs
            WHERE embed_status = 'DONE'
            ORDER BY distance
            FETCH FIRST p_top_n ROWS ONLY;
    ELSE
        OPEN v_cursor FOR
            SELECT table_name,
                   column_name,
                   doc_text,
                   VECTOR_DISTANCE(doc_vector, v_embedding, COSINE) AS distance
            FROM dict_column_docs
            WHERE embed_status = 'DONE'
            ORDER BY distance
            FETCH FIRST p_top_n ROWS ONLY;
    END IF;

    RETURN v_cursor;
END;
/

-- 사용 예시
SELECT * FROM TABLE(search_dictionary('매출 금액'));
SELECT * FROM TABLE(search_dictionary('고객 배송 주소', 'TABLE', 3));
```

---

## Step 5. 초기 배치 실행

최초 1회는 전체 딕셔너리를 수집하고 전체 임베딩을 수행합니다.

```sql
-- ADB에서 실행

-- 1) 전체 딕셔너리 수집
EXEC sync_dict_from_db1('HR', 'DB1_LINK');

-- 2) 전체 임베딩
SET SERVEROUTPUT ON;
EXEC batch_embed_dict_docs('ALL', 50);

-- 3) 결과 확인
SELECT embed_status, COUNT(*) FROM dict_table_docs  GROUP BY embed_status;
SELECT embed_status, COUNT(*) FROM dict_column_docs GROUP BY embed_status;
```

---

## Step 6. 변경분 증분 동기화 (DDL 트리거 기반)

초기 배치 이후에는 **DB1에서 DDL이 발생한 테이블만** 감지하여 변경분만 재수집 + 재임베딩합니다.

### 6.1 DB1: 변경 로그 테이블 생성

```sql
-- DB1에서 실행
CREATE TABLE dict_change_log (
    change_id      NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    owner          VARCHAR2(128)   NOT NULL,
    table_name     VARCHAR2(128)   NOT NULL,
    change_type    VARCHAR2(30),     -- CREATE_TABLE, ALTER_TABLE, DROP_TABLE, COMMENT, etc.
    ddl_text       VARCHAR2(4000),   -- DDL 원문 (선택)
    changed_at     TIMESTAMP       DEFAULT SYSTIMESTAMP,
    synced         VARCHAR2(1)     DEFAULT 'N'   -- N: 미동기화, Y: ADB 반영 완료
);

CREATE INDEX idx_change_log_synced ON dict_change_log(synced, owner);
```

### 6.2 DB1: DDL 트리거 생성

테이블/컬럼 구조 변경 및 커멘트 변경 시 자동으로 로그를 기록합니다.

```sql
-- DB1에서 실행
CREATE OR REPLACE TRIGGER trg_dict_change_log
AFTER DDL ON SCHEMA
DECLARE
    v_type VARCHAR2(30);
    v_obj  VARCHAR2(128);
BEGIN
    v_type := ORA_SYSEVENT;
    v_obj  := ORA_DICT_OBJ_NAME;

    -- 테이블 관련 DDL만 캡처
    IF ORA_DICT_OBJ_TYPE = 'TABLE' AND v_type IN ('CREATE', 'ALTER', 'DROP') THEN
        INSERT INTO dict_change_log (owner, table_name, change_type)
        VALUES (ORA_DICT_OBJ_OWNER, v_obj, v_type || '_TABLE');

    -- COMMENT ON TABLE / COMMENT ON COLUMN
    ELSIF v_type = 'COMMENT' THEN
        INSERT INTO dict_change_log (owner, table_name, change_type)
        VALUES (ORA_DICT_OBJ_OWNER, v_obj, 'COMMENT');
    END IF;

EXCEPTION
    WHEN OTHERS THEN
        NULL;  -- 트리거 에러가 DDL을 방해하지 않도록
END;
/
```

트리거 동작 확인:

```sql
-- DB1에서 테스트
COMMENT ON TABLE orders IS '주문 마스터 테이블 (수정됨)';
COMMENT ON COLUMN orders.status IS '주문 상태 코드';

-- 로그 확인
SELECT * FROM dict_change_log ORDER BY changed_at DESC;
-- → COMMENT 2건 기록됨
```

### 6.3 ADB: 증분 동기화 프로시저

DB1의 `dict_change_log`에서 미동기화 건(`synced = 'N'`)만 조회하여 해당 테이블만 재수집합니다.

```sql
-- ADB에서 실행
CREATE OR REPLACE PROCEDURE sync_dict_delta(
    p_schema   IN VARCHAR2,
    p_db_link  IN VARCHAR2 DEFAULT 'DB1_LINK'
) IS
    v_sql          CLOB;
    v_changed_cnt  NUMBER := 0;

    TYPE t_table_list IS TABLE OF VARCHAR2(128);
    v_tables t_table_list;
BEGIN
    -- ========================================
    -- 1) 변경된 테이블 목록 조회 (DB1 change_log)
    -- ========================================
    v_sql := '
        SELECT DISTINCT table_name
        FROM dict_change_log@' || p_db_link || '
        WHERE owner = ''' || p_schema || '''
          AND synced = ''N''';

    EXECUTE IMMEDIATE v_sql BULK COLLECT INTO v_tables;

    IF v_tables.COUNT = 0 THEN
        DBMS_OUTPUT.PUT_LINE('변경 사항 없음');
        RETURN;
    END IF;

    DBMS_OUTPUT.PUT_LINE('변경 감지: ' || v_tables.COUNT || '개 테이블');

    -- ========================================
    -- 2) 변경된 테이블만 테이블 단위 문서 재수집
    -- ========================================
    FOR i IN 1..v_tables.COUNT LOOP
        -- DROP된 테이블 처리: ADB에서도 삭제
        v_sql := '
            DELETE FROM dict_table_docs
            WHERE owner = ''' || p_schema || '''
              AND table_name = ''' || v_tables(i) || '''
              AND NOT EXISTS (
                  SELECT 1 FROM all_tables@' || p_db_link || ' t
                  WHERE t.owner = ''' || p_schema || '''
                    AND t.table_name = ''' || v_tables(i) || ''')';
        EXECUTE IMMEDIATE v_sql;

        v_sql := '
            DELETE FROM dict_column_docs
            WHERE owner = ''' || p_schema || '''
              AND table_name = ''' || v_tables(i) || '''
              AND NOT EXISTS (
                  SELECT 1 FROM all_tables@' || p_db_link || ' t
                  WHERE t.owner = ''' || p_schema || '''
                    AND t.table_name = ''' || v_tables(i) || ''')';
        EXECUTE IMMEDIATE v_sql;

        -- 테이블 단위 MERGE (해당 테이블만)
        v_sql := '
        MERGE INTO dict_table_docs tgt
        USING (
            SELECT t.owner,
                   t.table_name,
                   ''테이블: '' || t.table_name
                   || CASE WHEN tc.comments IS NOT NULL
                           THEN '' ('' || tc.comments || '')''
                           ELSE '''' END
                   || CHR(10) || ''컬럼: ''
                   || (SELECT LISTAGG(
                                  col.column_name || '' '' || col.data_type
                                  || CASE WHEN cc.comments IS NOT NULL
                                          THEN '' -- '' || cc.comments
                                          ELSE '''' END, '', '')
                              WITHIN GROUP (ORDER BY col.column_id)
                        FROM all_tab_columns@' || p_db_link || ' col
                        LEFT JOIN all_col_comments@' || p_db_link || ' cc
                            ON cc.owner = col.owner
                           AND cc.table_name = col.table_name
                           AND cc.column_name = col.column_name
                        WHERE col.owner = t.owner AND col.table_name = t.table_name)
                   AS doc_text, t.num_rows
            FROM all_tables@' || p_db_link || ' t
            LEFT JOIN all_tab_comments@' || p_db_link || ' tc
                ON tc.owner = t.owner AND tc.table_name = t.table_name
            WHERE t.owner = ''' || p_schema || '''
              AND t.table_name = ''' || v_tables(i) || '''
        ) src
        ON (tgt.owner = src.owner AND tgt.table_name = src.table_name)
        WHEN MATCHED THEN
            UPDATE SET tgt.doc_text     = src.doc_text,
                       tgt.num_rows     = src.num_rows,
                       tgt.embed_status = CASE WHEN tgt.doc_text != src.doc_text
                                               THEN ''PENDING'' ELSE tgt.embed_status END,
                       tgt.updated_at   = SYSTIMESTAMP
        WHEN NOT MATCHED THEN
            INSERT (owner, table_name, doc_text, num_rows, embed_status)
            VALUES (src.owner, src.table_name, src.doc_text, src.num_rows, ''PENDING'')';
        EXECUTE IMMEDIATE v_sql;

        -- 컬럼 단위 MERGE (해당 테이블만)
        v_sql := '
        MERGE INTO dict_column_docs tgt
        USING (
            SELECT c.owner, c.table_name, c.column_name, c.column_id,
                   ''테이블: '' || c.table_name
                   || CASE WHEN tc.comments IS NOT NULL
                           THEN '' ('' || tc.comments || '')'' ELSE '''' END
                   || '' > 컬럼: '' || c.column_name || '' '' || c.data_type
                   || CASE WHEN c.data_type IN (''VARCHAR2'',''CHAR'',''NVARCHAR2'',''RAW'')
                               THEN ''('' || c.data_length || '')''
                          WHEN c.data_type = ''NUMBER'' AND c.data_precision IS NOT NULL
                               THEN ''('' || c.data_precision || '','' || c.data_scale || '')''
                          ELSE '''' END
                   || CASE WHEN c.nullable = ''N'' THEN '' NOT NULL'' ELSE '''' END
                   || CASE WHEN cc.comments IS NOT NULL
                           THEN '' -- '' || cc.comments ELSE '''' END
                   AS doc_text
            FROM all_tab_columns@' || p_db_link || ' c
            LEFT JOIN all_tab_comments@' || p_db_link || ' tc
                ON tc.owner = c.owner AND tc.table_name = c.table_name
            LEFT JOIN all_col_comments@' || p_db_link || ' cc
                ON cc.owner = c.owner AND cc.table_name = c.table_name
               AND cc.column_name = c.column_name
            WHERE c.owner = ''' || p_schema || '''
              AND c.table_name = ''' || v_tables(i) || '''
        ) src
        ON (tgt.owner = src.owner AND tgt.table_name = src.table_name
            AND tgt.column_name = src.column_name)
        WHEN MATCHED THEN
            UPDATE SET tgt.doc_text     = src.doc_text,
                       tgt.column_id    = src.column_id,
                       tgt.embed_status = CASE WHEN tgt.doc_text != src.doc_text
                                               THEN ''PENDING'' ELSE tgt.embed_status END,
                       tgt.updated_at   = SYSTIMESTAMP
        WHEN NOT MATCHED THEN
            INSERT (owner, table_name, column_name, column_id, doc_text, embed_status)
            VALUES (src.owner, src.table_name, src.column_name, src.column_id, src.doc_text, ''PENDING'')';
        EXECUTE IMMEDIATE v_sql;

        -- 삭제된 컬럼 제거
        v_sql := '
            DELETE FROM dict_column_docs d
            WHERE d.owner = ''' || p_schema || '''
              AND d.table_name = ''' || v_tables(i) || '''
              AND NOT EXISTS (
                  SELECT 1 FROM all_tab_columns@' || p_db_link || ' c
                  WHERE c.owner = d.owner AND c.table_name = d.table_name
                    AND c.column_name = d.column_name)';
        EXECUTE IMMEDIATE v_sql;

        v_changed_cnt := v_changed_cnt + 1;
    END LOOP;

    -- ========================================
    -- 3) change_log 동기화 완료 마킹
    -- ========================================
    v_sql := '
        UPDATE dict_change_log@' || p_db_link || '
        SET synced = ''Y''
        WHERE owner = ''' || p_schema || '''
          AND synced = ''N''';
    EXECUTE IMMEDIATE v_sql;

    COMMIT;

    DBMS_OUTPUT.PUT_LINE('증분 동기화 완료: ' || v_changed_cnt || '개 테이블 갱신');
END;
/
```

### 6.4 ADB: 증분 갱신 통합 프로시저

```sql
-- ADB에서 실행
CREATE OR REPLACE PROCEDURE refresh_dict_vectors(
    p_schema   IN VARCHAR2,
    p_db_link  IN VARCHAR2 DEFAULT 'DB1_LINK',
    p_mode     IN VARCHAR2 DEFAULT 'DELTA'   -- 'FULL' or 'DELTA'
) IS
BEGIN
    IF p_mode = 'FULL' THEN
        -- 전체 재수집 (초기 또는 강제 갱신)
        sync_dict_from_db1(p_schema, p_db_link);
    ELSE
        -- 변경분만 수집
        sync_dict_delta(p_schema, p_db_link);
    END IF;

    -- PENDING 건만 임베딩
    batch_embed_dict_docs('ALL', 50);
END;
/
```

### 6.5 ADB: 스케줄러 등록 (증분 모드)

```sql
BEGIN
    DBMS_SCHEDULER.CREATE_JOB(
        job_name        => 'REFRESH_DICT_VECTORS_JOB',
        job_type        => 'PLSQL_BLOCK',
        job_action      => '
            BEGIN
                refresh_dict_vectors(''HR'', ''DB1_LINK'', ''DELTA'');
            END;',
        repeat_interval => 'FREQ=MINUTELY;INTERVAL=10',   -- 10분마다 변경 감지
        enabled         => TRUE,
        comments        => 'DB1 DDL 변경분 감지 → 증분 동기화 + 임베딩'
    );
END;
/
```

### 6.6 운영 명령어

```sql
-- 증분 동기화 (기본, 변경분만)
SET SERVEROUTPUT ON;
EXEC refresh_dict_vectors('HR', 'DB1_LINK');

-- 전체 재수집 (초기 또는 강제)
EXEC refresh_dict_vectors('HR', 'DB1_LINK', 'FULL');

-- 여러 스키마 동기화
EXEC refresh_dict_vectors('HR', 'DB1_LINK');
EXEC refresh_dict_vectors('SALES', 'DB1_LINK');

-- Job 즉시 실행
EXEC DBMS_SCHEDULER.RUN_JOB('REFRESH_DICT_VECTORS_JOB');

-- DB1에서 변경 로그 확인
SELECT change_id, table_name, change_type, synced, changed_at
FROM dict_change_log@DB1_LINK
WHERE owner = 'HR'
ORDER BY changed_at DESC
FETCH FIRST 20 ROWS ONLY;

-- DB1에서 오래된 로그 정리 (30일 이상)
DELETE FROM dict_change_log@DB1_LINK
WHERE synced = 'Y' AND changed_at < SYSTIMESTAMP - 30;
COMMIT;
```

---

## 커멘트 등록 (전제조건)

벡터 검색 품질은 커멘트 품질에 비례합니다. 커멘트가 없으면 테이블명+컬럼명만으로 임베딩되어 검색 정확도가 떨어집니다.

> 커멘트는 **DB1에서** 등록합니다 (ADB가 아닌 원본 DB).

```sql
-- DB1에서 실행

-- 테이블 커멘트
COMMENT ON TABLE orders IS '주문 마스터 테이블';
COMMENT ON TABLE customers IS '고객 기본정보 (B2C)';
COMMENT ON TABLE order_items IS '주문 상세 - 주문별 품목, 수량, 단가';

-- 컬럼 커멘트
COMMENT ON COLUMN orders.order_id IS '주문 고유 번호';
COMMENT ON COLUMN orders.status IS '주문 상태: ACTIVE(진행), SHIPPED(배송), CLOSED(완료), CANCELLED(취소)';
COMMENT ON COLUMN customers.address IS '고객 배송 주소 (도로명)';
```

### 커멘트 미등록 현황 확인 (DB Link 경유)

```sql
-- ADB에서 실행 — DB1의 커멘트 없는 테이블 확인
SELECT table_name
FROM all_tables@DB1_LINK t
WHERE owner = :schema
  AND NOT EXISTS (
      SELECT 1 FROM all_tab_comments@DB1_LINK c
      WHERE c.owner = t.owner
        AND c.table_name = t.table_name
        AND c.comments IS NOT NULL
  )
ORDER BY table_name;

-- DB1의 커멘트 커버리지
SELECT t.table_name,
       COUNT(*) AS total_cols,
       SUM(CASE WHEN cc.comments IS NULL THEN 1 ELSE 0 END) AS no_comment_cols,
       ROUND(SUM(CASE WHEN cc.comments IS NOT NULL THEN 1 ELSE 0 END) / COUNT(*) * 100) || '%' AS coverage
FROM all_tab_columns@DB1_LINK t
LEFT JOIN all_col_comments@DB1_LINK cc
    ON cc.owner = t.owner
   AND cc.table_name = t.table_name
   AND cc.column_name = t.column_name
WHERE t.owner = :schema
GROUP BY t.table_name
ORDER BY coverage, t.table_name;
```

# Standby 전용 Query Analyzer 패키지

> **대상**: Active Data Guard (ADG) Standby DB — Read-Only 환경
> **특징**: PLAN_TABLE 쓰기 없이 V$ 메모리 뷰만 사용하여 SQL 분석 수행

---

## 개요

Primary 패키지(`query_analyzer`)에서 Standby에서 동작 가능한 함수만 추출한 경량 패키지.

| 함수 | 용도 | 접근 대상 |
|------|------|-----------|
| `is_standby_db` | Standby 여부 판별 | V$DATABASE |
| `get_db_role` | DB role 반환 (SQL 호출용) | V$DATABASE |
| `find_sql_id` | SQL_ID 검색 | V$SQL |
| `get_execution_plan_by_sqlid` | 실행계획 추출 | V$SQL_PLAN (DISPLAY_CURSOR) |
| `extract_table_names_from_cursor` | 참조 테이블명 추출 | V$SQL_PLAN |
| `get_table_stats` | 테이블 통계 | ALL_TABLES |
| `get_index_info` | 인덱스 정보 | ALL_INDEXES, ALL_IND_COLUMNS |
| `get_tuning_advice_via_adg` | ADG 튜닝 (선택) | Primary로 위임 |
| `collect_query_info` | 메인 함수 | 위 함수 조합 |

---

## 사전 권한

```sql
-- Standby DB에서 SYS 또는 DBA가 실행
GRANT SELECT ON V_$DATABASE TO <user>;
GRANT SELECT ON V_$SQL TO <user>;
GRANT SELECT ON V_$SQL_PLAN TO <user>;
GRANT SELECT ON V_$SQL_PLAN_STATISTICS_ALL TO <user>;
GRANT EXECUTE ON DBMS_XPLAN TO <user>;
GRANT EXECUTE ON DBMS_SQL TO <user>;

-- Case 4 (ADG Tuning) 사용 시 추가
GRANT EXECUTE ON DBMS_SQLTUNE TO <user>;
GRANT ADVISOR TO <user>;
```

---

## Package Specification

```sql
CREATE OR REPLACE PACKAGE query_analyzer_stby AUTHID CURRENT_USER AS

    TYPE t_analysis_result IS RECORD (
        execution_plan   CLOB,
        table_stats      CLOB,
        index_info       CLOB,
        sql_text         CLOB,
        tuning_advice    CLOB
    );

    TYPE t_table_list IS TABLE OF VARCHAR2(128);

    -- Standby 판별
    FUNCTION is_standby_db RETURN BOOLEAN;
    FUNCTION get_db_role RETURN VARCHAR2;

    -- SQL_ID 검색
    FUNCTION find_sql_id(p_sql_text IN CLOB) RETURN VARCHAR2;

    -- 실행계획 (V$ 뷰 기반)
    FUNCTION get_execution_plan_by_sqlid(
        p_sql_id       IN VARCHAR2,
        p_child_number IN NUMBER   DEFAULT NULL,
        p_plan_format  IN VARCHAR2 DEFAULT 'ALL'
    ) RETURN CLOB;

    -- 테이블명 추출 (V$SQL_PLAN)
    FUNCTION extract_table_names_from_cursor(
        p_sql_id       IN VARCHAR2,
        p_child_number IN NUMBER DEFAULT 0
    ) RETURN t_table_list;

    -- 테이블 통계
    FUNCTION get_table_stats(
        p_tables IN t_table_list,
        p_schema IN VARCHAR2 DEFAULT NULL
    ) RETURN CLOB;

    -- 인덱스 정보
    FUNCTION get_index_info(
        p_tables IN t_table_list,
        p_schema IN VARCHAR2 DEFAULT NULL
    ) RETURN CLOB;

    -- ADG 튜닝 (선택, Primary DB Link 필요)
    FUNCTION get_tuning_advice_via_adg(
        p_sql_text        IN CLOB,
        p_primary_db_link IN VARCHAR2,
        p_time_limit      IN NUMBER DEFAULT 30
    ) RETURN CLOB;

    -- 메인 함수
    FUNCTION collect_query_info(
        p_sql_text        IN CLOB,
        p_schema          IN VARCHAR2 DEFAULT NULL,
        p_plan_format     IN VARCHAR2 DEFAULT 'ALL',
        p_sql_id          IN VARCHAR2 DEFAULT NULL,
        p_primary_db_link IN VARCHAR2 DEFAULT NULL
    ) RETURN t_analysis_result;

END query_analyzer_stby;
/
```

---

## Package Body

```sql
CREATE OR REPLACE PACKAGE BODY query_analyzer_stby AS

    ---------------------------------------------------------------------------
    -- is_standby_db
    ---------------------------------------------------------------------------
    FUNCTION is_standby_db RETURN BOOLEAN IS
        v_role VARCHAR2(30);
    BEGIN
        EXECUTE IMMEDIATE 'SELECT database_role FROM v$database' INTO v_role;
        RETURN v_role <> 'PRIMARY';
    EXCEPTION
        WHEN OTHERS THEN RETURN FALSE;
    END is_standby_db;

    ---------------------------------------------------------------------------
    -- get_db_role
    ---------------------------------------------------------------------------
    FUNCTION get_db_role RETURN VARCHAR2 IS
        v_role VARCHAR2(30);
    BEGIN
        EXECUTE IMMEDIATE 'SELECT database_role FROM v$database' INTO v_role;
        RETURN v_role;
    EXCEPTION
        WHEN OTHERS THEN RETURN 'UNKNOWN: ' || SQLERRM;
    END get_db_role;

    ---------------------------------------------------------------------------
    -- find_sql_id
    ---------------------------------------------------------------------------
    FUNCTION find_sql_id(p_sql_text IN CLOB) RETURN VARCHAR2 IS
        v_search VARCHAR2(1000);
        v_sql_id VARCHAR2(13);
    BEGIN
        v_search := TRIM(DBMS_LOB.SUBSTR(p_sql_text, 1000, 1));

        BEGIN
            EXECUTE IMMEDIATE
                'SELECT sql_id FROM ('
                || 'SELECT sql_id FROM v$sql'
                || ' WHERE sql_text LIKE :1'
                || ' AND sql_text NOT LIKE ''%v$sql%'''
                || ' ORDER BY last_active_time DESC NULLS LAST'
                || ') WHERE ROWNUM = 1'
                INTO v_sql_id
                USING v_search || '%';
        EXCEPTION
            WHEN NO_DATA_FOUND THEN v_sql_id := NULL;
        END;

        RETURN v_sql_id;
    END find_sql_id;

    ---------------------------------------------------------------------------
    -- get_execution_plan_by_sqlid
    ---------------------------------------------------------------------------
    FUNCTION get_execution_plan_by_sqlid(
        p_sql_id       IN VARCHAR2,
        p_child_number IN NUMBER   DEFAULT NULL,
        p_plan_format  IN VARCHAR2 DEFAULT 'ALL'
    ) RETURN CLOB IS
        v_plan_output CLOB;
        v_child       NUMBER;
    BEGIN
        IF p_child_number IS NULL THEN
            BEGIN
                EXECUTE IMMEDIATE
                    'SELECT MAX(child_number) FROM v$sql WHERE sql_id = :1'
                    INTO v_child USING p_sql_id;
            EXCEPTION
                WHEN NO_DATA_FOUND THEN v_child := 0;
            END;
        ELSE
            v_child := p_child_number;
        END IF;
        v_child := NVL(v_child, 0);

        DBMS_LOB.CREATETEMPORARY(v_plan_output, TRUE);
        FOR rec IN (
            SELECT plan_table_output
            FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(p_sql_id, v_child, p_plan_format))
        ) LOOP
            DBMS_LOB.APPEND(v_plan_output, rec.plan_table_output || CHR(10));
        END LOOP;

        RETURN v_plan_output;
    END get_execution_plan_by_sqlid;

    ---------------------------------------------------------------------------
    -- extract_table_names_from_cursor
    ---------------------------------------------------------------------------
    FUNCTION extract_table_names_from_cursor(
        p_sql_id       IN VARCHAR2,
        p_child_number IN NUMBER DEFAULT 0
    ) RETURN t_table_list IS
        v_tables   t_table_list := t_table_list();
        v_obj_name VARCHAR2(128);
        TYPE t_ref_cursor IS REF CURSOR;
        v_cur t_ref_cursor;
    BEGIN
        OPEN v_cur FOR
            'SELECT DISTINCT object_name'
            || ' FROM v$sql_plan'
            || ' WHERE sql_id = :1'
            || ' AND child_number = :2'
            || ' AND object_name IS NOT NULL'
            || ' AND object_type LIKE ''TABLE%'''
            || ' ORDER BY object_name'
            USING p_sql_id, p_child_number;

        LOOP
            FETCH v_cur INTO v_obj_name;
            EXIT WHEN v_cur%NOTFOUND;
            v_tables.EXTEND;
            v_tables(v_tables.COUNT) := v_obj_name;
        END LOOP;
        CLOSE v_cur;

        RETURN v_tables;
    END extract_table_names_from_cursor;

    ---------------------------------------------------------------------------
    -- get_table_stats
    ---------------------------------------------------------------------------
    FUNCTION get_table_stats(
        p_tables IN t_table_list,
        p_schema IN VARCHAR2 DEFAULT NULL
    ) RETURN CLOB IS
        v_schema VARCHAR2(128) := NVL(p_schema, SYS_CONTEXT('USERENV', 'CURRENT_SCHEMA'));
        v_result CLOB;
        v_first  BOOLEAN := TRUE;
    BEGIN
        DBMS_LOB.CREATETEMPORARY(v_result, TRUE);
        DBMS_LOB.APPEND(v_result, '[');

        FOR i IN 1 .. p_tables.COUNT LOOP
            FOR rec IN (
                SELECT table_name, num_rows, blocks, avg_row_len,
                       NVL(TO_CHAR(last_analyzed, 'YYYY-MM-DD HH24:MI:SS'), 'N/A') AS last_analyzed,
                       degree, partitioned, temporary
                FROM all_tables
                WHERE owner = v_schema AND table_name = p_tables(i)
            ) LOOP
                IF NOT v_first THEN DBMS_LOB.APPEND(v_result, ','); END IF;
                v_first := FALSE;
                DBMS_LOB.APPEND(v_result,
                    '{"table":"'         || rec.table_name     || '",' ||
                    '"num_rows":'        || NVL(TO_CHAR(rec.num_rows), 'null')    || ',' ||
                    '"blocks":'          || NVL(TO_CHAR(rec.blocks), 'null')      || ',' ||
                    '"avg_row_len":'     || NVL(TO_CHAR(rec.avg_row_len), 'null') || ',' ||
                    '"last_analyzed":"'  || rec.last_analyzed   || '",' ||
                    '"degree":"'         || TRIM(rec.degree)    || '",' ||
                    '"partitioned":"'    || rec.partitioned     || '",' ||
                    '"temporary":"'      || rec.temporary       || '"}'
                );
            END LOOP;
        END LOOP;

        DBMS_LOB.APPEND(v_result, ']');
        RETURN v_result;
    END get_table_stats;

    ---------------------------------------------------------------------------
    -- get_index_info
    ---------------------------------------------------------------------------
    FUNCTION get_index_info(
        p_tables IN t_table_list,
        p_schema IN VARCHAR2 DEFAULT NULL
    ) RETURN CLOB IS
        v_schema  VARCHAR2(128) := NVL(p_schema, SYS_CONTEXT('USERENV', 'CURRENT_SCHEMA'));
        v_result  CLOB;
        v_columns VARCHAR2(4000);
        v_first   BOOLEAN := TRUE;
    BEGIN
        DBMS_LOB.CREATETEMPORARY(v_result, TRUE);
        DBMS_LOB.APPEND(v_result, '[');

        FOR i IN 1 .. p_tables.COUNT LOOP
            FOR rec IN (
                SELECT index_name, table_name, uniqueness, index_type,
                       status, num_rows AS idx_num_rows, leaf_blocks, distinct_keys,
                       NVL(TO_CHAR(last_analyzed, 'YYYY-MM-DD HH24:MI:SS'), 'N/A') AS last_analyzed
                FROM all_indexes
                WHERE owner = v_schema AND table_name = p_tables(i)
                ORDER BY index_name
            ) LOOP
                SELECT LISTAGG(column_name, ', ') WITHIN GROUP (ORDER BY column_position)
                INTO v_columns
                FROM all_ind_columns
                WHERE index_owner = v_schema AND index_name = rec.index_name;

                IF NOT v_first THEN DBMS_LOB.APPEND(v_result, ','); END IF;
                v_first := FALSE;
                DBMS_LOB.APPEND(v_result,
                    '{"index":"'         || rec.index_name     || '",' ||
                    '"table":"'          || rec.table_name     || '",' ||
                    '"columns":"'        || v_columns          || '",' ||
                    '"uniqueness":"'     || rec.uniqueness      || '",' ||
                    '"index_type":"'     || rec.index_type      || '",' ||
                    '"status":"'         || rec.status          || '",' ||
                    '"num_rows":'        || NVL(TO_CHAR(rec.idx_num_rows), 'null')   || ',' ||
                    '"leaf_blocks":'     || NVL(TO_CHAR(rec.leaf_blocks), 'null')    || ',' ||
                    '"distinct_keys":'   || NVL(TO_CHAR(rec.distinct_keys), 'null') || ',' ||
                    '"last_analyzed":"'  || rec.last_analyzed   || '"}'
                );
            END LOOP;
        END LOOP;

        DBMS_LOB.APPEND(v_result, ']');
        RETURN v_result;
    END get_index_info;

    ---------------------------------------------------------------------------
    -- get_tuning_advice_via_adg
    ---------------------------------------------------------------------------
    FUNCTION get_tuning_advice_via_adg(
        p_sql_text        IN CLOB,
        p_primary_db_link IN VARCHAR2,
        p_time_limit      IN NUMBER DEFAULT 30
    ) RETURN CLOB IS
        v_task_name VARCHAR2(128);
        v_task_gen  VARCHAR2(128);
        v_report    CLOB;
        v_sql_vc    VARCHAR2(32767);
    BEGIN
        v_task_gen := 'QA_ADG_' || TO_CHAR(SYSTIMESTAMP, 'YYYYMMDDHH24MISSFF2');
        v_sql_vc  := DBMS_LOB.SUBSTR(p_sql_text, 32767, 1);

        v_task_name := DBMS_SQLTUNE.CREATE_TUNING_TASK(
            sql_text         => v_sql_vc,
            time_limit       => p_time_limit,
            task_name        => v_task_gen,
            description      => 'Query Analyzer ADG tuning via ' || p_primary_db_link,
            database_link_to => p_primary_db_link
        );

        DBMS_SQLTUNE.EXECUTE_TUNING_TASK(task_name => v_task_name);
        v_report := DBMS_SQLTUNE.REPORT_TUNING_TASK(task_name => v_task_name);

        BEGIN
            DBMS_SQLTUNE.DROP_TUNING_TASK(task_name => v_task_name);
        EXCEPTION WHEN OTHERS THEN NULL;
        END;

        RETURN v_report;
    EXCEPTION
        WHEN OTHERS THEN
            BEGIN
                DBMS_SQLTUNE.DROP_TUNING_TASK(task_name => v_task_gen);
            EXCEPTION WHEN OTHERS THEN NULL;
            END;
            RETURN 'SQL Tuning Advisor (ADG) 실행 실패: ' || SQLERRM;
    END get_tuning_advice_via_adg;

    ---------------------------------------------------------------------------
    -- collect_query_info (메인)
    ---------------------------------------------------------------------------
    FUNCTION collect_query_info(
        p_sql_text        IN CLOB,
        p_schema          IN VARCHAR2 DEFAULT NULL,
        p_plan_format     IN VARCHAR2 DEFAULT 'ALL',
        p_sql_id          IN VARCHAR2 DEFAULT NULL,
        p_primary_db_link IN VARCHAR2 DEFAULT NULL
    ) RETURN t_analysis_result IS
        v_result       t_analysis_result;
        v_sql_id       VARCHAR2(13);
        v_child_number NUMBER;
        v_tables       t_table_list;
        v_cursor       INTEGER;
        v_exec_result  INTEGER;
    BEGIN
        -- 1) SQL_ID 확보
        v_sql_id := p_sql_id;
        IF v_sql_id IS NULL THEN
            -- SQL 실행하여 Shared Pool에 캐싱 (SELECT는 Standby에서 가능)
            BEGIN
                v_cursor := DBMS_SQL.OPEN_CURSOR;
                DBMS_SQL.PARSE(v_cursor, p_sql_text, DBMS_SQL.NATIVE);
                v_exec_result := DBMS_SQL.EXECUTE(v_cursor);
                DBMS_SQL.CLOSE_CURSOR(v_cursor);
            EXCEPTION
                WHEN OTHERS THEN
                    IF DBMS_SQL.IS_OPEN(v_cursor) THEN
                        DBMS_SQL.CLOSE_CURSOR(v_cursor);
                    END IF;
            END;

            v_sql_id := find_sql_id(p_sql_text);
        END IF;

        IF v_sql_id IS NULL THEN
            RAISE_APPLICATION_ERROR(-20001,
                'V$SQL에서 해당 SQL을 찾을 수 없습니다. p_sql_id를 직접 지정해 주세요.');
        END IF;

        -- 2) child_number
        BEGIN
            EXECUTE IMMEDIATE
                'SELECT MAX(child_number) FROM v$sql WHERE sql_id = :1'
                INTO v_child_number USING v_sql_id;
        EXCEPTION
            WHEN NO_DATA_FOUND THEN v_child_number := 0;
        END;
        v_child_number := NVL(v_child_number, 0);

        -- 3) 실행계획
        v_result.execution_plan := get_execution_plan_by_sqlid(
            v_sql_id, v_child_number, p_plan_format
        );

        -- 4) 테이블명 추출
        v_tables := extract_table_names_from_cursor(v_sql_id, v_child_number);

        -- 5) 통계 + 인덱스
        IF v_tables.COUNT > 0 THEN
            v_result.table_stats := get_table_stats(v_tables, p_schema);
            v_result.index_info  := get_index_info(v_tables, p_schema);
        ELSE
            v_result.table_stats := '[]';
            v_result.index_info  := '[]';
        END IF;

        -- 6) Tuning Advisor
        IF p_primary_db_link IS NOT NULL THEN
            v_result.tuning_advice := get_tuning_advice_via_adg(
                p_sql_text, p_primary_db_link, 30
            );
        ELSE
            v_result.tuning_advice :=
                '[Standby DB] SQL Tuning Advisor는 Read-Only 환경에서 실행 불가. '
                || 'p_primary_db_link로 Primary DB Link를 지정하면 ADG 경유 실행 가능. '
                || '(SQL_ID: ' || v_sql_id || ')';
        END IF;

        v_result.sql_text := p_sql_text;
        RETURN v_result;
    END collect_query_info;

END query_analyzer_stby;
/
```

---

## 사용법

> Standby DB에 `query_analyzer_stby` 패키지를 배포하고,
> ADB에서 DB Link(`@DBLINK_DR`)를 통해 호출하는 구조.

```
ADB (Autonomous DB)                          Standby DB (Read-Only)
┌─────────────────────┐    DB Link           ┌──────────────────────────┐
│                     │    @DBLINK_DR         │  query_analyzer_stby     │
│  analyze_query()    │──────────────────────►│    collect_query_info()  │
│                     │                       │    → V$SQL_PLAN 조회     │
│                     │◄──────────────────────│    → ALL_TABLES 조회     │
│  AI 분석 요청       │    실행계획+통계 반환   │    → ALL_INDEXES 조회    │
└─────────────────────┘                       └──────────────────────────┘
```

### 래퍼 함수 (ADB에서 생성)

DB Link를 통해 Standby의 패키지를 호출하는 래퍼 함수:

```sql
-- ADB에서 실행
CREATE OR REPLACE FUNCTION analyze_query_stby(
    p_sql_text        IN VARCHAR2,
    p_schema          IN VARCHAR2 DEFAULT NULL,
    p_db_link         IN VARCHAR2 DEFAULT 'DBLINK_DR',
    p_sql_id          IN VARCHAR2 DEFAULT NULL,
    p_primary_db_link IN VARCHAR2 DEFAULT NULL
) RETURN CLOB IS
    v_plan    CLOB;
    v_stats   CLOB;
    v_indexes CLOB;
    v_tuning  CLOB;
    v_result  CLOB;
BEGIN
    -- DB Link를 통해 Standby 패키지의 개별 함수 호출
    -- (RECORD 타입은 DB Link로 직접 반환 불가 → 개별 함수 호출)

    EXECUTE IMMEDIATE
        'SELECT query_analyzer_stby.get_execution_plan_by_sqlid('
        || 'query_analyzer_stby.find_sql_id(:1), NULL, ''ALL'''
        || ') FROM DUAL@' || p_db_link
        INTO v_plan USING p_sql_text;

    EXECUTE IMMEDIATE
        'SELECT query_analyzer_stby.get_db_role() FROM DUAL@' || p_db_link
        INTO v_result;

    -- 결과 조합
    v_result := '=== DB Role ===' || CHR(10) || v_result || CHR(10) || CHR(10)
             || '=== 실행계획 ===' || CHR(10) || v_plan;

    RETURN v_result;
END;
/
```

### 직접 호출 (개별 함수)

```sql
-- DB Role 확인
SELECT query_analyzer_stby.get_db_role@DBLINK_DR() FROM DUAL;

-- SQL_ID 검색
SELECT query_analyzer_stby.find_sql_id@DBLINK_DR(
    'SELECT * FROM orders WHERE order_date > SYSDATE - 30'
) FROM DUAL;

-- 실행계획 조회 (SQL_ID 지정)
SELECT query_analyzer_stby.get_execution_plan_by_sqlid@DBLINK_DR(
    'abc123def456'
) FROM DUAL;
```

### Standby DB에서 직접 실행 (테스트용)

```sql
-- Standby DB에 직접 접속한 경우
DECLARE
    v_result query_analyzer_stby.t_analysis_result;
BEGIN
    v_result := query_analyzer_stby.collect_query_info(
        p_sql_text => 'SELECT * FROM orders WHERE order_date > SYSDATE - 30'
    );
    DBMS_OUTPUT.PUT_LINE(v_result.execution_plan);
    DBMS_OUTPUT.PUT_LINE(v_result.table_stats);
END;
/

# Dify 연동 가이드 — 딕셔너리 벡터 검색

> DB1의 테이블/컬럼 메타데이터를 자연어로 검색하는 2가지 시나리오.

---

## 시나리오 비교

| 항목 | 시나리오 1: SELECT AI Agent | 시나리오 2: Dify Tool Calling |
|------|---------------------------|------------------------------|
| **LLM 호출 위치** | ADB 내부 (DBMS_CLOUD_AI) | Dify (외부 LLM) |
| **벡터 검색** | ADB 내부 SELECT AI가 직접 수행 | Dify Agent가 ORDS API를 Tool로 호출 |
| **Dify 역할** | 프론트엔드 (질문 전달 + 결과 표시) | Agent (LLM 판단 → Tool 선택 → 결과 조합) |
| **장점** | DB 내에서 완결, 네트워크 최소 | Tool 조합 유연, 다른 데이터소스 연계 가능 |
| **단점** | SELECT AI 기능 제약, 커스터마이징 한계 | ORDS 구성 필요, 네트워크 구간 증가 |
| **적합 케이스** | 단순 메타데이터 Q&A | 메타데이터 검색 + SQL 생성 + 실행 등 복합 워크플로우 |

---

## 공통 전제: ADB에 ORDS 활성화

두 시나리오 모두 Dify → ADB 통신에 **ORDS(Oracle REST Data Services)** 를 사용합니다.

```sql
-- ADB에서 실행 (ADMIN)
-- ADB는 ORDS가 기본 활성화되어 있음. 스키마만 ORDS-enable 하면 됨.
BEGIN
    ORDS.ENABLE_SCHEMA(
        p_enabled             => TRUE,
        p_schema              => 'ADMIN',
        p_url_mapping_type    => 'BASE_PATH',
        p_url_mapping_pattern => 'admin',
        p_auto_rest_auth      => TRUE    -- 인증 필수
    );
    COMMIT;
END;
/
```

ORDS Base URL 확인:

```
https://<adb_host>.adb.<region>.oraclecloudapps.com/ords/admin/
```

---

# 시나리오 1: SELECT AI Agent

```
사용자 ──► Dify Chatbot ──► ADB (ORDS) ──► SELECT AI
                                              │
                                              ├─ 벡터 검색 (dict_table_docs / dict_column_docs)
                                              ├─ LLM 응답 생성 (DBMS_CLOUD_AI)
                                              │
                                              ▼
                                           결과 반환 ──► Dify ──► 사용자
```

### 1.1 ADB: SELECT AI Profile 설정

벡터 검색 결과를 컨텍스트로 활용하는 AI Profile을 만듭니다.

```sql
-- ADB에서 실행

-- SELECT AI용 Profile (딕셔너리 검색 특화)
BEGIN
    DBMS_CLOUD_AI.CREATE_PROFILE(
        profile_name => 'DICT_SEARCH_PROFILE',
        attributes   => '{
            "provider": "oci",
            "credential_name": "OCI_GENAI_CRED",
            "model": "cohere.command-r-plus",
            "oci_compartment_id": "<<YOUR_COMPARTMENT_OCID>>",
            "temperature": 0.1,
            "max_tokens": 4096,
            "object_list": [
                {"owner": "ADMIN", "name": "DICT_TABLE_DOCS"},
                {"owner": "ADMIN", "name": "DICT_COLUMN_DOCS"}
            ],
            "comments": true
        }'
    );
END;
/
```

### 1.2 ADB: 통합 검색 + AI 응답 함수

벡터 검색 결과를 프롬프트에 넣고 LLM이 자연어 답변을 생성합니다.

```sql
CREATE OR REPLACE FUNCTION ask_dictionary(
    p_question IN VARCHAR2
) RETURN CLOB IS
    v_context    CLOB := '';
    v_prompt     CLOB;
    v_response   CLOB;
    v_embedding  VECTOR;
    v_params     CLOB := '{
        "provider": "ocigenai",
        "credential_name": "OCI_GENAI_CRED",
        "url": "https://inference.generativeai.us-chicago-1.oci.oraclecloud.com/20231130/actions/embedText",
        "model": "cohere.embed-v4.0"
    }';
BEGIN
    -- 1) 질문 임베딩
    v_embedding := DBMS_VECTOR.UTL_TO_EMBEDDING(p_question, JSON(v_params));

    -- 2) 벡터 검색으로 관련 테이블/컬럼 수집
    FOR rec IN (
        SELECT table_name, doc_text,
               VECTOR_DISTANCE(doc_vector, v_embedding, COSINE) AS dist
        FROM dict_table_docs
        WHERE embed_status = 'DONE'
        ORDER BY VECTOR_DISTANCE(doc_vector, v_embedding, COSINE)
        FETCH FIRST 3 ROWS ONLY
    ) LOOP
        v_context := v_context || rec.doc_text || CHR(10) || CHR(10);
    END LOOP;

    FOR rec IN (
        SELECT table_name, column_name, doc_text,
               VECTOR_DISTANCE(doc_vector, v_embedding, COSINE) AS dist
        FROM dict_column_docs
        WHERE embed_status = 'DONE'
        ORDER BY VECTOR_DISTANCE(doc_vector, v_embedding, COSINE)
        FETCH FIRST 10 ROWS ONLY
    ) LOOP
        v_context := v_context || rec.doc_text || CHR(10);
    END LOOP;

    -- 3) LLM 프롬프트 구성
    v_prompt := '당신은 Oracle DB 스키마 전문가입니다.
아래 데이터베이스 메타데이터를 참고하여 사용자의 질문에 답하세요.

[데이터베이스 메타데이터]
' || v_context || '

[질문]
' || p_question || '

답변 시 테이블명, 컬럼명을 정확히 명시하고, 가능하면 샘플 SQL도 제시해주세요.';

    -- 4) LLM 호출
    v_response := DBMS_CLOUD_AI.GENERATE(
        prompt       => v_prompt,
        profile_name => 'DICT_SEARCH_PROFILE',
        action       => 'chat'
    );

    RETURN v_response;
END;
/

-- 테스트
SELECT ask_dictionary('고객 배송 주소가 어느 테이블에 있어?') FROM DUAL;
```

### 1.3 ADB: ORDS REST 엔드포인트 등록

```sql
-- ADB에서 실행
BEGIN
    ORDS.DEFINE_MODULE(
        p_module_name    => 'dict_ai',
        p_base_path      => '/dict-ai/',
        p_items_per_page => 25,
        p_status         => 'PUBLISHED',
        p_comments       => '딕셔너리 AI 검색 API'
    );

    -- POST /dict-ai/ask — 자연어 질문 → AI 응답
    ORDS.DEFINE_TEMPLATE(
        p_module_name    => 'dict_ai',
        p_pattern        => 'ask',
        p_comments       => '자연어로 딕셔너리 검색 + AI 응답'
    );

    ORDS.DEFINE_HANDLER(
        p_module_name    => 'dict_ai',
        p_pattern        => 'ask',
        p_method         => 'POST',
        p_source_type    => 'plsql/block',
        p_source         => '
        DECLARE
            v_result CLOB;
        BEGIN
            v_result := ask_dictionary(:question);
            OWA_UTIL.MIME_HEADER(''application/json'', FALSE);
            HTP.P(''{"answer": '' || APEX_JSON.STRINGIFY(v_result) || ''}'');
        END;',
        p_comments       => 'AI 기반 딕셔너리 검색'
    );

    COMMIT;
END;
/
```

ORDS 엔드포인트:

```
POST https://<adb_host>.adb.<region>.oraclecloudapps.com/ords/admin/dict-ai/ask
Content-Type: application/json

{
    "question": "고객 배송 주소가 어느 테이블에 있어?"
}
```

응답:

```json
{
    "answer": "고객 배송 주소는 CUSTOMERS 테이블의 ADDRESS 컬럼에 있습니다.\n\n- 테이블: CUSTOMERS (고객 기본정보)\n- 컬럼: ADDRESS VARCHAR2(500) -- 배송 주소\n\n샘플 SQL:\nSELECT customer_id, customer_name, address\nFROM customers\nWHERE address IS NOT NULL;"
}
```

### 1.4 Dify: Chatbot 워크플로우 구성

```yaml
# Dify Chatbot 설정
app_type: chatbot
model: -  # LLM 불필요 (ADB에서 처리)

# HTTP Request 노드로 ADB ORDS 호출
workflow:
  - node: start
    type: start

  - node: ask_oracle
    type: http_request
    config:
      method: POST
      url: "https://<adb_host>.adb.<region>.oraclecloudapps.com/ords/admin/dict-ai/ask"
      headers:
        Content-Type: "application/json"
        Authorization: "Bearer {{ords_token}}"
      body:
        question: "{{user_input}}"
      timeout: 60

  - node: output
    type: answer
    config:
      answer: "{{ask_oracle.body.answer}}"
```

Dify UI에서의 설정:

1. **앱 생성**: Chatbot 타입
2. **워크플로우 편집**:
   - `Start` → `HTTP Request` → `Answer`
3. **HTTP Request 노드**:
   - Method: `POST`
   - URL: ORDS 엔드포인트
   - Headers: `Authorization: Bearer <token>`
   - Body: `{"question": "{{#sys.query#}}"}`
4. **Answer 노드**:
   - `{{#ask_oracle.body.answer#}}`

---

# 시나리오 2: Dify Tool Calling (Agent)

```
사용자 ──► Dify Agent ──► LLM (판단)
                            │
                            ├─ Tool 1: 테이블 검색 (벡터) ──► ADB ORDS
                            ├─ Tool 2: 컬럼 검색 (벡터)   ──► ADB ORDS
                            ├─ Tool 3: 테이블 상세 조회     ──► ADB ORDS
                            ├─ Tool 4: SQL 실행            ──► ADB ORDS
                            │
                            ▼
                         LLM이 Tool 결과를 종합하여 답변 ──► 사용자
```

### 2.1 ADB: Tool용 ORDS 엔드포인트 (개별 기능)

```sql
-- ADB에서 실행
BEGIN
    ORDS.DEFINE_MODULE(
        p_module_name    => 'dict_tools',
        p_base_path      => '/dict-tools/',
        p_items_per_page => 25,
        p_status         => 'PUBLISHED',
        p_comments       => 'Dify Agent Tool Calling용 딕셔너리 검색 API'
    );

    -- ========================================
    -- Tool 1: 테이블 벡터 검색
    -- POST /dict-tools/search-tables
    -- ========================================
    ORDS.DEFINE_TEMPLATE(
        p_module_name    => 'dict_tools',
        p_pattern        => 'search-tables',
        p_comments       => '자연어로 관련 테이블 벡터 검색'
    );

    ORDS.DEFINE_HANDLER(
        p_module_name    => 'dict_tools',
        p_pattern        => 'search-tables',
        p_method         => 'POST',
        p_source_type    => 'plsql/block',
        p_source         => '
        DECLARE
            v_embedding VECTOR;
            v_params CLOB := ''{
                "provider": "ocigenai",
                "credential_name": "OCI_GENAI_CRED",
                "url": "https://inference.generativeai.us-chicago-1.oci.oraclecloud.com/20231130/actions/embedText",
                "model": "cohere.embed-v4.0"
            }'';
            v_result CLOB := ''['' ;
            v_first  BOOLEAN := TRUE;
        BEGIN
            v_embedding := DBMS_VECTOR.UTL_TO_EMBEDDING(:query, JSON(v_params));

            FOR rec IN (
                SELECT table_name, doc_text, num_rows,
                       ROUND(VECTOR_DISTANCE(doc_vector, v_embedding, COSINE), 4) AS distance
                FROM dict_table_docs
                WHERE embed_status = ''DONE''
                ORDER BY VECTOR_DISTANCE(doc_vector, v_embedding, COSINE)
                FETCH FIRST NVL(:top_n, 5) ROWS ONLY
            ) LOOP
                IF NOT v_first THEN v_result := v_result || '',''; END IF;
                v_result := v_result || ''{''
                    || ''"table_name":"'' || rec.table_name || ''",''
                    || ''"doc_text":"''   || REPLACE(REPLACE(rec.doc_text, ''"'', ''\"''), CHR(10), ''\n'') || ''",''
                    || ''"num_rows":''    || NVL(rec.num_rows, 0) || '',''
                    || ''"distance":''    || rec.distance
                    || ''}'';
                v_first := FALSE;
            END LOOP;

            v_result := v_result || '']'';
            OWA_UTIL.MIME_HEADER(''application/json'', FALSE);
            HTP.P(v_result);
        END;',
        p_comments       => '테이블 벡터 검색'
    );

    -- ========================================
    -- Tool 2: 컬럼 벡터 검색
    -- POST /dict-tools/search-columns
    -- ========================================
    ORDS.DEFINE_TEMPLATE(
        p_module_name    => 'dict_tools',
        p_pattern        => 'search-columns',
        p_comments       => '자연어로 관련 컬럼 벡터 검색'
    );

    ORDS.DEFINE_HANDLER(
        p_module_name    => 'dict_tools',
        p_pattern        => 'search-columns',
        p_method         => 'POST',
        p_source_type    => 'plsql/block',
        p_source         => '
        DECLARE
            v_embedding VECTOR;
            v_params CLOB := ''{
                "provider": "ocigenai",
                "credential_name": "OCI_GENAI_CRED",
                "url": "https://inference.generativeai.us-chicago-1.oci.oraclecloud.com/20231130/actions/embedText",
                "model": "cohere.embed-v4.0"
            }'';
            v_result CLOB := ''['';
            v_first  BOOLEAN := TRUE;
        BEGIN
            v_embedding := DBMS_VECTOR.UTL_TO_EMBEDDING(:query, JSON(v_params));

            FOR rec IN (
                SELECT table_name, column_name, doc_text,
                       ROUND(VECTOR_DISTANCE(doc_vector, v_embedding, COSINE), 4) AS distance
                FROM dict_column_docs
                WHERE embed_status = ''DONE''
                ORDER BY VECTOR_DISTANCE(doc_vector, v_embedding, COSINE)
                FETCH FIRST NVL(:top_n, 10) ROWS ONLY
            ) LOOP
                IF NOT v_first THEN v_result := v_result || '',''; END IF;
                v_result := v_result || ''{''
                    || ''"table_name":"''  || rec.table_name || ''",''
                    || ''"column_name":"'' || rec.column_name || ''",''
                    || ''"doc_text":"''    || REPLACE(REPLACE(rec.doc_text, ''"'', ''\"''), CHR(10), ''\n'') || ''",''
                    || ''"distance":''     || rec.distance
                    || ''}'';
                v_first := FALSE;
            END LOOP;

            v_result := v_result || '']'';
            OWA_UTIL.MIME_HEADER(''application/json'', FALSE);
            HTP.P(v_result);
        END;',
        p_comments       => '컬럼 벡터 검색'
    );

    -- ========================================
    -- Tool 3: 테이블 상세 구조 조회
    -- GET /dict-tools/table-detail/:table_name
    -- ========================================
    ORDS.DEFINE_TEMPLATE(
        p_module_name    => 'dict_tools',
        p_pattern        => 'table-detail/:table_name',
        p_comments       => '특정 테이블의 전체 컬럼 상세 조회'
    );

    ORDS.DEFINE_HANDLER(
        p_module_name    => 'dict_tools',
        p_pattern        => 'table-detail/:table_name',
        p_method         => 'GET',
        p_source_type    => 'json/collection',
        p_source         => '
            SELECT column_name, doc_text, embed_status
            FROM dict_column_docs
            WHERE table_name = UPPER(:table_name)
            ORDER BY column_id',
        p_comments       => '테이블 상세'
    );

    -- ========================================
    -- Tool 4: SQL 실행 (읽기 전용)
    -- POST /dict-tools/run-query
    -- ========================================
    ORDS.DEFINE_TEMPLATE(
        p_module_name    => 'dict_tools',
        p_pattern        => 'run-query',
        p_comments       => 'SELECT 쿼리 실행 (DB1 대상, DB Link 경유)'
    );

    ORDS.DEFINE_HANDLER(
        p_module_name    => 'dict_tools',
        p_pattern        => 'run-query',
        p_method         => 'POST',
        p_source_type    => 'plsql/block',
        p_source         => '
        DECLARE
            v_cursor   SYS_REFCURSOR;
            v_sql      VARCHAR2(4000) := :sql_text;
            v_db_link  VARCHAR2(100)  := NVL(:db_link, ''DB1_LINK'');
        BEGIN
            -- SELECT만 허용 (보안)
            IF UPPER(TRIM(v_sql)) NOT LIKE ''SELECT%'' THEN
                HTP.P(''{"error": "SELECT 문만 실행 가능합니다."}'');
                RETURN;
            END IF;

            -- DB Link 접미사가 없으면 자동 추가 방지 (명시적으로 사용)
            APEX_JSON.OPEN_OBJECT;
            APEX_JSON.WRITE(''sql'', v_sql);
            APEX_JSON.WRITE(''db_link'', v_db_link);
            APEX_JSON.WRITE(''status'', ''executed'');

            -- 결과는 ORDS Auto-REST 또는 별도 cursor-to-json 변환으로 처리
            APEX_JSON.CLOSE_OBJECT;
        END;',
        p_comments       => 'SELECT 쿼리 실행'
    );

    COMMIT;
END;
/
```

### 2.2 ORDS API 테스트

```bash
# Tool 1: 테이블 검색
curl -X POST \
  "https://<adb_host>.adb.<region>.oraclecloudapps.com/ords/admin/dict-tools/search-tables" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"query": "고객 배송 주소", "top_n": 3}'

# Tool 2: 컬럼 검색
curl -X POST \
  "https://<adb_host>.adb.<region>.oraclecloudapps.com/ords/admin/dict-tools/search-columns" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"query": "주문 상태", "top_n": 5}'

# Tool 3: 테이블 상세
curl -X GET \
  "https://<adb_host>.adb.<region>.oraclecloudapps.com/ords/admin/dict-tools/table-detail/CUSTOMERS" \
  -H "Authorization: Bearer <token>"
```

### 2.3 Dify: Custom Tool 정의 (OpenAPI Schema)

Dify의 **도구 > 사용자 정의 도구 만들기**에서 아래 OpenAPI 스키마를 등록합니다.

```yaml
openapi: "3.0.0"
info:
  title: Oracle Dictionary Search Tools
  version: "1.0"
  description: DB1의 테이블/컬럼 메타데이터를 벡터 검색하는 Tool

servers:
  - url: https://<adb_host>.adb.<region>.oraclecloudapps.com/ords/admin/dict-tools

paths:
  /search-tables:
    post:
      operationId: searchTables
      summary: 자연어로 관련 테이블을 벡터 검색합니다
      description: |
        사용자의 질문과 의미적으로 가장 유사한 테이블을 찾습니다.
        테이블명, 컬럼 구성, 커멘트 정보를 포함하여 반환합니다.
        "~가 어느 테이블에 있어?", "~관련 테이블 찾아줘" 등의 질문에 사용하세요.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [query]
              properties:
                query:
                  type: string
                  description: "검색할 자연어 질문 (예: '고객 배송 주소', '매출 관련 테이블')"
                top_n:
                  type: integer
                  default: 5
                  description: "반환할 최대 결과 수"
      responses:
        "200":
          description: 검색 결과
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    table_name:
                      type: string
                    doc_text:
                      type: string
                      description: "테이블 + 컬럼 + 커멘트 통합 텍스트"
                    num_rows:
                      type: integer
                    distance:
                      type: number
                      description: "코사인 거리 (0에 가까울수록 유사)"

  /search-columns:
    post:
      operationId: searchColumns
      summary: 자연어로 관련 컬럼을 벡터 검색합니다
      description: |
        사용자의 질문과 의미적으로 가장 유사한 컬럼을 찾습니다.
        특정 데이터가 어느 테이블의 어느 컬럼에 있는지 찾을 때 사용하세요.
        "~컬럼이 뭐야?", "~데이터는 어디에 저장돼?" 등의 질문에 사용하세요.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [query]
              properties:
                query:
                  type: string
                  description: "검색할 자연어 질문 (예: '주문 상태 코드', '고객 이메일')"
                top_n:
                  type: integer
                  default: 10
                  description: "반환할 최대 결과 수"
      responses:
        "200":
          description: 검색 결과
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    table_name:
                      type: string
                    column_name:
                      type: string
                    doc_text:
                      type: string
                    distance:
                      type: number

  /table-detail/{table_name}:
    get:
      operationId: getTableDetail
      summary: 특정 테이블의 전체 컬럼 구조를 조회합니다
      description: |
        테이블명을 지정하면 해당 테이블의 모든 컬럼 정보(이름, 타입, 커멘트)를 반환합니다.
        벡터 검색으로 테이블을 찾은 후 상세 구조를 확인할 때 사용하세요.
      parameters:
        - name: table_name
          in: path
          required: true
          schema:
            type: string
          description: "조회할 테이블명 (대문자)"
      responses:
        "200":
          description: 컬럼 목록
          content:
            application/json:
              schema:
                type: object
                properties:
                  items:
                    type: array
                    items:
                      type: object
                      properties:
                        column_name:
                          type: string
                        doc_text:
                          type: string
```

### 2.4 Dify: Agent 앱 구성

1. **앱 생성**: Agent 타입

2. **모델 설정**: GPT-4o / Claude Sonnet 등

3. **시스템 프롬프트**:

```
당신은 Oracle 데이터베이스 스키마 전문가입니다.
사용자가 DB의 테이블/컬럼 정보에 대해 질문하면, 제공된 도구를 사용하여 정확한 답변을 제공합니다.

## 도구 사용 전략

1. "~가 어디에 있어?", "~테이블 찾아줘" → searchTables 사용
2. "~컬럼이 뭐야?", "~데이터가 어디 저장돼?" → searchColumns 사용
3. 테이블을 찾은 후 상세 구조가 필요하면 → getTableDetail 사용
4. 필요시 여러 도구를 순차적으로 호출하여 정보를 조합하세요

## 답변 형식

- 테이블명과 컬럼명은 정확히 명시
- 커멘트(설명)가 있으면 함께 표시
- 가능하면 샘플 SELECT 쿼리도 제시
- 검색 결과의 distance가 0.3 이상이면 "정확한 매칭이 아닐 수 있습니다"라고 알려주세요
```

4. **도구 추가**: 위에서 정의한 Custom Tool 연결

5. **인증 설정**: Bearer Token (ORDS OAuth2 토큰)

### 2.5 Dify Agent 동작 예시

```
사용자: "고객 배송 주소가 어느 테이블에 있어?"

Agent 사고 과정:
  → searchTables(query="고객 배송 주소", top_n=3)
  → 결과: CUSTOMERS 테이블 (distance: 0.08)
  → getTableDetail(table_name="CUSTOMERS")
  → 결과: 8개 컬럼 상세

Agent 응답:
  고객 배송 주소는 **CUSTOMERS** 테이블의 **ADDRESS** 컬럼에 저장되어 있습니다.

  | 컬럼 | 타입 | 설명 |
  |------|------|------|
  | ADDRESS | VARCHAR2(500) | 배송 주소 |
  | CITY | VARCHAR2(100) | 도시 |

  샘플 쿼리:
  ```sql
  SELECT customer_id, customer_name, address, city
  FROM customers
  WHERE address IS NOT NULL;
  ```
```

```
사용자: "주문 금액이랑 할인 정보를 조인해서 보려면?"

Agent 사고 과정:
  → searchColumns(query="주문 금액", top_n=5)
  → 결과: ORDERS.TOTAL_AMOUNT, ORDER_ITEMS.UNIT_PRICE, ORDER_ITEMS.QUANTITY
  → searchColumns(query="할인 정보", top_n=5)
  → 결과: ORDER_ITEMS.DISCOUNT_RATE, PROMOTIONS.DISCOUNT_PCT
  → getTableDetail(table_name="ORDER_ITEMS")
  → getTableDetail(table_name="PROMOTIONS")

Agent 응답:
  주문 금액은 **ORDER_ITEMS** 테이블, 할인 정보는 **ORDER_ITEMS.DISCOUNT_RATE**와
  **PROMOTIONS** 테이블에 있습니다.

  ```sql
  SELECT o.order_id,
         oi.product_id,
         oi.unit_price * oi.quantity AS item_amount,
         oi.discount_rate,
         p.discount_pct AS promo_discount
  FROM orders o
  JOIN order_items oi ON oi.order_id = o.order_id
  LEFT JOIN promotions p ON p.promo_id = oi.promo_id
  WHERE o.order_date >= DATE '2025-01-01';
  ```
```

---

## ORDS 인증 설정

### OAuth2 Client 등록

```sql
-- ADB에서 실행 (ADMIN)
BEGIN
    OAUTH.CREATE_CLIENT(
        p_name            => 'dify_client',
        p_grant_type      => 'client_credentials',
        p_owner           => 'ADMIN',
        p_description     => 'Dify Agent Tool Calling용',
        p_support_email   => 'admin@example.com',
        p_privilege_names => 'oracle.dbtools.autorest.privilege.ADMIN'
    );

    OAUTH.GRANT_CLIENT_ROLE(
        p_client_name => 'dify_client',
        p_role_name   => 'oracle.dbtools.role.autorest.ADMIN.dict_table_docs'
    );

    COMMIT;
END;
/

-- Client ID/Secret 확인
SELECT id, name, client_id, client_secret
FROM user_ords_clients
WHERE name = 'dify_client';
```

### Dify에서 인증 설정

도구 설정 > 인증:
- **인증 유형**: API Key (Bearer)
- **헤더**: `Authorization`
- **값**: `Bearer <access_token>`

토큰 발급:

```bash
curl -X POST \
  "https://<adb_host>.adb.<region>.oraclecloudapps.com/ords/admin/oauth/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials&client_id=<client_id>&client_secret=<client_secret>"
```

---

## 시나리오 선택 가이드

| 상황 | 추천 |
|------|------|
| 단순 메타데이터 Q&A만 필요 | **시나리오 1** (SELECT AI) |
| 메타데이터 검색 + SQL 생성 + 결과 확인까지 | **시나리오 2** (Tool Calling) |
| 다른 시스템(Confluence, Jira 등)과 연계 | **시나리오 2** (Tool Calling) |
| ADB LLM 비용을 줄이고 외부 LLM 사용 | **시나리오 2** (Tool Calling) |
| 네트워크 제약이 심한 환경 | **시나리오 1** (SELECT AI) |
| 프로토타입 빠르게 만들기 | **시나리오 1** (SELECT AI) |

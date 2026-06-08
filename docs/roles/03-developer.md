# [AI] Developer — 구현/API 호출 패턴

## 핵심 PL/SQL 패키지
| 위치 | 파일 | 역할 |
|------|------|------|
| DB1  | `src/db1/query_analyzer_pkg.sql` | V$SQL 후보 추출 + XPLAN + ADB enqueue |
| DB1  | `src/db1/analyze_query_func.sql` | 단건 SQL_ID 분석 함수 |
| DB1  | (예정) `src/db1/query_analyzer_stby.sql` | Standby 모드 (`analyze_sql_vc@DBLINK_DR`) — `docs/standby_query_analyzer_pkg.md` 참조 |
| ADB  | `src/adb/tables.sql` | `ai_analysis_request/result/log` |
| ADB  | `src/adb/process_ai_analysis.sql` | LLM 호출 + 결과 적재 |
| ADB  | `src/adb/ai_profile_setup.sql` | DBMS_CLOUD_AI profile 등록 |
| ADB  | `src/adb/scheduler_job.sql` | `AI_ANALYSIS_PROCESSOR_JOB` 5초 주기 |

## DB 패키지 / 뷰
- 패키지: DBMS_XPLAN, DBMS_SQL, DBMS_SQLTUNE, DBMS_LOB, DBMS_SESSION, DBMS_SCHEDULER, DBMS_CLOUD, DBMS_CLOUD_AI, DBMS_CLOUD_AI_AGENT
- 뷰: V$DATABASE, V$SQL, V$SQL_PLAN, V$SQL_PLAN_STATISTICS_ALL, ALL_TABLES, ALL_INDEXES, ALL_IND_COLUMNS

## Python 유틸 (검증/리포트)
- `src/db1/test_connection.py` — DB1 접속 헬스체크
- `src/db1/test_sqltune.py` — Case 2 (Tuning Pack) 단독 검증
- `src/db1/test_standby_mode.py` — Case 3 standby fetch 검증
- `src/db1/test_adg_sqltune.py` — Case 4 ADG SQLTune 검증
- `src/generate_report.py` — ADB pull → markdown report

## .env 변수 (요약)
| 변수 | 용도 |
|------|------|
| DB1_USER / DB1_PASSWORD / DB1_DSN | Exadata 접속 (full DESCRIPTION string) |
| ADB_USER / ADB_PASSWORD / ADB_DSN | ADB mTLS 접속 (`*_medium`) |
| ADB_WALLET_DIR | ADB Wallet 디렉토리 |
| REDMINE_* | 본 PoC 티켓 |
| GITEA_* | 본 PoC private mirror |

## 자주 쓰는 호출 패턴
1. **DB1 enqueue**: `query_analyzer_pkg.enqueue_top_sql(p_topN);` → `INSERT INTO ai_analysis_request@ADB_LINK ...`
2. **ADB 큐 polling**: scheduler가 `process_ai_analysis.run_pending();` 호출
3. **AI 호출**: `DBMS_CLOUD_AI.GENERATE(prompt, profile_name=>'AI_PROFILE_DEFAULT')`
4. **결과 조회 (ORDS 예정)**: `GET /ords/genai/query-analysis/result/:id`
5. **Standby**: `analyze_sql_vc@DBLINK_DR(p_sql_id)` — Wallet 경로 분리

## 주의
- DB1 password는 .env 평문 — 운영 시 OCI Vault / Oracle Key Vault 필수
- ADB Wallet `cwallet.sso` 권한 `600`
- `DBLINK_DR` 생성 후 `tnsping` 대신 실제 query로 검증 (`SELECT 1 FROM dual@DBLINK_DR`)

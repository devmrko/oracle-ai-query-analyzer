# [AI] Release — 배포 단계

## Release-0 (현재 — PoC)
- DB1: `query_analyzer_pkg`, `analyze_query_func` 배포
- ADB: `tables.sql`, `process_ai_analysis`, `ai_profile_setup`, `scheduler_job` 배포
- DB Link: `ADB_LINK` (DB1→ADB), `DBLINK_DR` (ADB→Standby)
- 검증 스크립트: `src/db1/test_*.py`
- 산출물: `docs/case[1-4]_*.md`, `docs/flow_case[1-4].md`, `docs/report_*.md`

## Release-1 (ORDS REST 레이어)
- [ ] `GENAI` schema 생성 + ORDS enable
- [ ] Module `query-analysis` + 4 templates (analyze/raw/history/result/:id)
- [ ] Auth: First-Party (PoC) → OAuth2 (운영)
- [ ] CORS: Dify origin 허용
- [ ] 배포 스크립트: `src/ords/` (예정)

## Release-2 (Dify 통합)
- [ ] Dify Tool JSON 등록 (`oracle_sql_analyzer`)
- [ ] Tool calling 시나리오 4개 (case 1~4)
- [ ] 응답 자연어 templating
- [ ] 상세: `docs/dify_integration.md`

## Release-3 (운영 준비)
- [ ] OCI Vault → DB password fetch (Python + PL/SQL 양쪽)
- [ ] Wallet 자동 회전 스크립트 (`DBLINK_DR`)
- [ ] DBMS_SCHEDULER 동시 실행 제한 + retry policy
- [ ] 모니터링: `ai_analysis_log` → OCI Monitoring / Logging
- [ ] SLO: enqueue → result < 15초 (Case 1/3), < 60초 (Case 2/4)

## 배포 순서 (Case별)
| Case | DB1 변경 | ADB 변경 | 추가 인프라 |
|------|---------|---------|------------|
| 1    | pkg 1개  | profile + pkg | DBMS_CLOUD_AI credential |
| 2    | pkg 1개  | pkg (Tuning Pack 호출) | Tuning Pack 라이선스 |
| 3    | stby pkg | DB Link DBLINK_DR | Standby TCPS Wallet + Exadata CA |
| 4    | pkg 분기 | pkg (ADG primary 우회) | ADG + Tuning Pack |

## 롤백 절차
- DB Link drop → pkg drop → scheduler job disable → table truncate (옵션)
- 운영 중에는 `ai_analysis_request` insert만 차단해도 즉시 OFF

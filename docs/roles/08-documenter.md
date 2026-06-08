# [AI] Documenter — 산출물 인벤토리 / 공유

## 저장소
- **GitHub origin (primary)**: https://github.com/devmrko/oracle-ai-query-analyzer
- **Gitea private mirror**: https://gittea.cloud-handson.com/joungmin/oracle-ai-query-analyzer
- **로컬**: `/Users/joungminko/claude-workspace/oracle-ai-query-analyzer/`

## 티켓 / 위키
- **Redmine 프로젝트**: `oracle-ai-query-analyzer`
  - URL: https://redmine.cloud-handson.com/projects/oracle-ai-query-analyzer
  - 이슈: [AI] Planner ~ Documenter 8개 (tracker=Support)
  - 위키: 작업 디렉토리, Catalog/DB 식별자, 진입 체크리스트

## 문서 인벤토리
| 파일 | 대상 | 목적 |
|------|------|------|
| `README.md` | 첫 방문자 | 4 case 개요 + 빠른 시작 |
| `docs/overview.md` | 전체 | 전체 흐름 한 페이지 |
| `docs/architecture.md` | Architect | 컴포넌트/통합 모델 |
| `docs/adb_setup_and_flow.md` | Dev | ADB 초기 세팅 |
| `docs/case1_ai_direct_analysis.md` | Dev/QA | DBMS_CLOUD_AI 경로 |
| `docs/case2_with_tuning_pack.md` | Dev/QA | DBMS_SQLTUNE 경로 |
| `docs/case3_standby_db.md` | Dev/QA | Standby TCPS 경로 |
| `docs/case4_adg_sqltune.md` | Dev/QA | ADG 우회 경로 |
| `docs/flow_case1.md ~ flow_case4.md` | 운영 | 각 case 단계별 흐름 |
| `docs/dblink_tcps_guide.md` | Ops | TCPS Wallet + tnsnames |
| `docs/dblink_exa_ca_guide.md` | Ops | Exadata CA cert 등록 |
| `docs/oracle_dictionary_queries.md` | Dev | Vector Search용 dictionary 추출 |
| `docs/dify_integration.md` | Designer/Dev | Tool calling 명세 |
| `docs/standby_query_analyzer_pkg.md` | Dev | `query_analyzer_stby` 사양 |
| `docs/report_001~003.md`, `report_comparison.md` | 보고 | 분석 결과 샘플 |
| `docs/roles/01..08-*.md` | (이 series) | 역할별 관점 |

## 공유 원칙
- DB password / API key는 어디에도 commit/log/문서 적지 않음 — `.env`만
- 오류 코드 원문 유지 (`ORA-XXXXX`, `DCAT-XXXXX`)
- 결정/실패 사항은 이유와 함께 기록 (다음 reviewer가 trade-off 재평가 가능하도록)
- GitHub origin에는 push하지 않고, Gitea private mirror로만 동기화 (PoC 단계)

## 후속 세션 진입 체크리스트
1. `git pull` (gitea 또는 github 둘 중 하나)
2. `cp .env.example .env` → 실제 값 채우기 (`chmod 600 .env`)
3. `docs/overview.md` → `docs/roles/01-planner.md` 순으로 읽기
4. `python3 src/db1/test_connection.py` 로 DB1 헬스체크
5. Redmine 이슈 상태 확인 → 다음 액션

## 갱신 책임
- DB1/ADB 패키지 변경 → Developer가 03 + case 문서 갱신
- 테스트 결과 변경 → QA가 04 + report 갱신
- 흐름 변경 → Architect가 02 + flow 문서 갱신
- 보안 항목 → Reviewer가 06 갱신
- 모든 변경은 Redmine 해당 [AI] 이슈에 코멘트

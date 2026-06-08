# [AI] Planner — Oracle AI Query Analyzer

> **Role**: 범위/마일스톤/우선순위 관리

## 최종 갱신
2026-06-08

## 프로젝트 한 줄
DB1(Exadata) Top SQL을 ADB의 DBMS_CLOUD_AI/Tuning Pack/Standby/ADG-SQLTune 4가지 경로로 분석해 보고서로 환원하고, ORDS REST + Dify Tool로 외부 노출하는 PoC.

## 마일스톤
| M | 상태 | 내용 |
|---|------|------|
| M1 | ✅ | DB1 ↔ ADB DB Link (`ADB_LINK`) 구성 |
| M2 | ✅ | DB1 `query_analyzer_pkg` — V$SQL 후보 추출 + DBMS_XPLAN + ADB로 전송 |
| M3 | ✅ | ADB `ai_analysis_request/result/log` 테이블 + `process_ai_analysis` 패키지 |
| M4 | ✅ | DBMS_SCHEDULER `AI_ANALYSIS_PROCESSOR_JOB` (5초 주기) |
| M5 | ✅ | Case 1 (AI direct via DBMS_CLOUD_AI) — `case1_ai_direct_analysis.md` |
| M6 | ✅ | Case 2 (Tuning Pack DBMS_SQLTUNE) — `case2_with_tuning_pack.md` |
| M7 | ✅ | Case 3 (Standby via `DBLINK_DR` TCPS) — `case3_standby_db.md` + `standby_query_analyzer_pkg.md` |
| M8 | ✅ | Case 4 (ADG + SQL Tuning Advisor) — `case4_adg_sqltune.md` |
| M9 | ✅ | DB Link 가이드 (TCPS Wallet + Exadata CA cert 등록) |
| M10 | 🔄 | ORDS REST 레이어: `query-analysis` 모듈 (analyze/raw/history/result/:id) |
| M11 | 🔄 | Dify Tool Calling 연동 (`dify_integration.md`) |
| M12 | ⏸️ | DBMS_CLOUD_AI_AGENT.RUN_TEAM 멀티 에이전트 시나리오 |

## P0 (이번 주)
1. ORDS module/templates 배포 스크립트 정리 (현재 문서 단계)
2. Standby package SQL 파일 추가 (`src/db1/query_analyzer_stby.sql` 신규)
3. Dify Tool JSON schema 확정

## 블로커 / 의존
- Exadata Tuning Pack 라이선스 확인 (Case 2 운영 전제)
- Standby TCPS wallet — `DBLINK_DR` cert 만료일 추적 필요
- ADG SQL Tuning Advisor 권한: ADG에서 직접 실행 불가 → primary 우회 필요

## 산출물 위치
- **GitHub origin**: https://github.com/devmrko/oracle-ai-query-analyzer
- **Gitea mirror (private)**: https://gittea.cloud-handson.com/joungmin/oracle-ai-query-analyzer
- **Redmine**: https://redmine.cloud-handson.com/projects/oracle-ai-query-analyzer
- **로컬**: `/Users/joungminko/claude-workspace/oracle-ai-query-analyzer/`

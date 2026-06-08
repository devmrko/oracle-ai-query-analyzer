# [AI] Architect — 데이터 흐름 / 통합 모델

## 핵심 흐름
```
DB1 (Exadata)
  └─ V$SQL / V$SQL_PLAN  →  query_analyzer_pkg (PL/SQL)
                              └─ DBMS_XPLAN / DBMS_SQLTUNE
                              └─ ADB_LINK (DB Link)
                                  ↓
ADB (Autonomous DB)
  ├─ ai_analysis_request  (queue 역할)
  ├─ ai_analysis_result   (LLM 응답)
  ├─ ai_analysis_log      (실행 trace)
  └─ DBMS_SCHEDULER (AI_ANALYSIS_PROCESSOR_JOB, 5s)
      └─ process_ai_analysis  →  DBMS_CLOUD_AI / DBMS_CLOUD_AI_AGENT
           ↓
   ORDS (Module: query-analysis)
      ├─ POST /analyze       — 신규 요청 enqueue
      ├─ GET  /raw           — V$SQL raw 조회
      ├─ GET  /history       — 분석 이력
      └─ GET  /result/:id    — 단건 결과
           ↓
   Dify (Tool Calling)
```

## 4 경로 매트릭스
| Case | Source | 분석 엔진 | 라이선스 / 전제 |
|------|--------|-----------|----------------|
| 1    | DB1 V$SQL | ADB DBMS_CLOUD_AI (LLM 직접) | EE only |
| 2    | DB1 V$SQL | DBMS_SQLTUNE (Exadata 측) | Tuning Pack 필요 |
| 3    | Standby (read-only) → ADB | `query_analyzer_stby` + `analyze_sql_vc@DBLINK_DR` | TCPS Wallet + Exadata CA |
| 4    | ADG primary | DBMS_SQLTUNE (primary 측) | ADG + Tuning Pack |

상세: `docs/case[1-4]_*.md`, `docs/flow_case[1-4].md`, `docs/architecture.md`

## 통합 결정
- **Polling 기반 큐**: ADB scheduler가 `ai_analysis_request`를 5초 주기로 폴링 → 단순함과 모니터링성 우선. 트리거 기반보다 ORDS/Dify 디버깅 용이.
- **DB Link 단방향**: DB1 → ADB only. ADB → DB1 역방향 호출은 ORDS 경유.
- **TCPS via DBLINK_DR**: Standby는 TCPS 필수. Wallet은 `ADB_WALLET_DIR`로 합치지 않고 별도 cert chain — `dblink_tcps_guide.md`, `dblink_exa_ca_guide.md` 참조.
- **결과 저장은 ADB**: Exadata 부담 최소화. 보고서 생성(`generate_report.py`)도 ADB pull.

## Catalog/외부 식별자
- DB Link 이름: `ADB_LINK` (DB1→ADB), `DBLINK_DR` (ADB→Standby)
- ADB 사용자: `admin` (PoC) / 운영 시 `GENAI` 분리 예정
- ADB Profile: `ai_profile_setup.sql`로 등록 (Cohere/OpenAI 선택)
- ORDS Schema: `GENAI` (생성 예정), Module: `query-analysis`

## Trade-off 메모
- DBMS_CLOUD_AI vs 외부 API 직접: DBMS_CLOUD_AI 선택 — credential을 DB 내부에 봉인.
- Case 3 standby 우회: primary write 부담 0이지만 cert 운영 비용 발생.

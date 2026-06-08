# [AI] Designer — REST/Tool 인터페이스 설계

## ORDS URL 패턴
Schema: `GENAI` · Module: `query-analysis` · Base: `/ords/genai/query-analysis/`

| Method | Path | 요청 | 응답 |
|--------|------|------|------|
| POST   | `/analyze`        | `{sql_id, case, options?}` | `{request_id, status:'QUEUED'}` |
| GET    | `/raw?sql_id=...` | — | V$SQL row + plan |
| GET    | `/history`        | `?limit=N` | 최근 분석 N건 |
| GET    | `/result/:id`     | — | LLM 응답 + plan diff + 권고 |

## JSON 계약
```json
{
  "request_id": "REQ-20260608-0001",
  "sql_id": "abcd1234ef567",
  "case": "case2",
  "status": "DONE",
  "submitted_at": "2026-06-08T05:00:00Z",
  "completed_at": "2026-06-08T05:00:07Z",
  "result": {
    "summary": "...",
    "issues": ["full table scan on T_LOG"],
    "recommendations": ["create index ...", "use bind variable"],
    "plan_explain": "...",
    "tuning_advice": "..."
  }
}
```

## 추적 시나리오 (UX)
1. **사용자 (PM/DBA)**: "이 SQL_ID 왜 느려요?" → POST `/analyze {sql_id, case:1}` → polling `/result/:id`
2. **Dify Agent**: Tool calling으로 `/analyze` 호출 → `/result/:id` polling → 자연어 응답
3. **회귀 모니터링**: `/history?limit=20` → 동일 sql_id 결과 trend

## 컨벤션
- request_id: `REQ-YYYYMMDD-NNNN`
- case 값: `case1` ~ `case4` (소문자, 문서 파일명과 일치)
- 결과 status: `QUEUED` → `RUNNING` → `DONE` / `FAILED`
- 에러 표시: `result.error = {code, message, ora_code?}` (ORA-XXXXX 원문 보존)

## Dify Tool 명세 (초안)
- Tool name: `oracle_sql_analyzer`
- Input schema: `{ sql_id: string, case: enum }`
- 동작: POST `/analyze` → 2초 간격 `/result/:id` polling (max 60초)
- 출력: `result.summary` + `result.recommendations` 결합

상세: `docs/dify_integration.md`

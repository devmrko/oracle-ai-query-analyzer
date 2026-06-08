# [AI] Reviewer — 보안 / 품질 검토

## 🔴 High
- **`.env` DB 평문 password** (`DB1_PASSWORD`, `ADB_PASSWORD`)
  - `.gitignore`로 제외됨 ✅
  - 운영 시 OCI Vault / Oracle Key Vault / 외부 secret manager 필수
  - 현재 본 repo의 `.env`는 PoC 한정 사용
- **GitHub origin (public 가능성)**: `devmrko/oracle-ai-query-analyzer` — `.env` 누락 여부 재확인 필요 (.gitignore 검증 완료)

## 🟡 Medium
- **Tuning Pack 라이선스**: Case 2/4는 Tuning Pack 필요 — 운영 배포 전 라이선스 확인
- **DBMS_CLOUD_AI credential 회전**: profile 등록 시 API key DB 내부 저장. 회전 주기 정책 미정
- **TCPS Wallet 만료**: `DBLINK_DR` Exadata CA cert 만료 모니터링 미구축
- **ORDS 권한**: `GENAI` schema 생성 시 최소 권한 원칙 적용 (DBA 금지)
- **DBMS_SCHEDULER 5초 폴링**: 큐 적체 시 결과 처리 지연 — 동시 실행 수 제한 필요

## 🟢 Info
- `.gitignore` 확인: `.env`, `__pycache__/`, `*.pyc` 제외 OK
- Gitea private mirror 추가 — credentials는 mirror에도 들어가지 않음
- Redmine API key는 `.env`에만, 코드 hardcode 금지

## 의사결정 가이드
- 고객 요구가 "단순 분석 보고서"면 → Case 1 (DBMS_CLOUD_AI) 가장 단순/저비용
- 고객 요구가 "정밀 튜닝 권고"면 → Case 2/4 (Tuning Pack) 필요
- 고객 요구가 "primary 무부하"면 → Case 3 (Standby)
- 고객 요구가 "운영 정확도 + 부하 분산"이면 → Case 4 (ADG)

## 회신 시 강조
- ORDS 레이어는 Dify/외부 도구 연동 핵심 — Case 무관 단일 API
- 5초 폴링은 PoC 한정. 운영 시 AQ/Streaming 검토

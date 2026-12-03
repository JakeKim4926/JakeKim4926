<p align="right">
  <b>한국어</b> | <a href="./README.en.md">English</a>
</p>

<div align="center">

# 김준섭 | Agentic Software Engineer

### AI 하네스와 루프를 설계하고, 검증합니다.

`Harness Engineering` · `System Design` · `Software Reliability`

</div>

## 엔지니어링 접근 방식

소프트웨어를 개발하고, 프로젝트의 규모와 위험에 맞는
AI 하네스 및 검증 루프를 설계합니다.

| 관리 대상 | 엔지니어링 접근 방식 |
| --- | --- |
| **기술 부채** | 아키텍처 규칙, 변경 범위 통제, 회귀 검증 |
| **인지 부채** | 설계 근거와 변경 이력 기록, 재현 가능한 검증 |
| **의도 부채** | 요구사항 추적, 데이터 계약, 완료 조건 검증 |

## 대표 업무 프로젝트

### EMS Platform

구급대원의 출동 · 응급 기록 · 병원 이송을 처리하고
관제 · 병원 · AI 시스템과 연동하는 응급의료 플랫폼

인수한 시스템의 Android · FastAPI 재개발, 하네스 · 루프 설계,
배포 및 운영을 1인으로 수행했습니다.

| 핵심 기술 성과 | 결과 |
| --- | --- |
| 외부 2초 지연 시 무관한 API 최악 응답 | 2,109ms → 134ms |
| 이송 시작 응답 (진행 중 5건, 3회 중앙값) | 2,425ms → 610ms |
| 동시 요청 3유형 × 20회 데이터 꼬임 | 19회 → 0회 |
| 과거 과제 76개 재실행 시 규칙 위반 | 31번 → 0번 |
| 배포 검증 실패 시 자동 복귀 | 병합부터 복구까지 약 2분 |

**하네스:** 구현 · 테스트 · 리뷰 · 배포 단계 통제,
리뷰 없는 develop 직접 커밋 69건 → 0건, 조건부 자동 롤백

`Kotlin` `Jetpack Compose` `FastAPI` `PostgreSQL` `Docker` `Jenkins`

> 업무 프로젝트로 소스코드는 비공개입니다.
> 시스템 아키텍처, 하네스 설계 및 기술적 문제 해결 과정은
> 상세 기술 포트폴리오에서 확인할 수 있습니다.

[EMS Platform 상세 기술 포트폴리오](https://jake492691.notion.site/EMS-Platform-42acb69b088b8144b440f03c8684a567)

## 공개 프로젝트

### [SageRemy](https://github.com/JakeKim4926/SageRemy)

네이버 · 쿠팡 · CAFE24 판매자 API 매출을 한 화면에서 비교하는 macOS 우선 Qt 데스크톱 앱

- **엔지니어링:** 빈 날짜 · 최근 7일만 재요청하는 매출 캐시,
  외부 API 요청 제한 및 오류 분류, macOS 글자 폭 차이 20~28% → ±4%
- **하네스:** Implementer · Tester · Reviewer 역할 및 도구 권한 분리,
  실패 · 반려 3회 시 중단 (병합 차단 게이트 없음)

`C++20` `Qt` `SQLite` `CMake`

### [SageLM](https://github.com/JakeKim4926/SageLM)

Excel 주문 원장을 SQLite로 이관하고 거래명세서 · 납품서를 자동 발행하는 프로그램

- **엔지니어링:** 35,197행 이관 및 금액 대조 불일치 0건,
  10만 행 필터링 0.46초 (개발 PC, Debug 측정)
- **하네스:** 요구사항 ID 기반 테스트 추적,
  Release 검증 실패 시 패키징 차단 (Hook · CI 없음)

`C++20` `MFC` `SQLite` `Excel COM`

### [SageLedger](https://github.com/JakeKim4926/SageLedger)

은행 거래내역으로 검증된 장부를 만드는 소모임 회비 관리 서비스

- **엔지니어링:** 입금 단위 멱등 반영, 은행 잔액 불일치 시 저장 중단,
  Python–TypeScript 데이터 계약 검증
- **하네스:** 로컬 Pre-commit 품질 게이트,
  읽기 전용 Reviewer 및 회귀 검사 지침 (PR CI 없음)

`Python` `TypeScript` `React` `Hono` `Cloudflare Workers`

### [SageTaechang](https://github.com/JakeKim4926/SageTaechang)

인쇄 업체의 문서 생성 및 법인별 단가 관리 업무 자동화 프로그램

- **엔지니어링:** Excel 프로세스 누수로 12초까지 늘던 문서 생성을 4초대로 복구,
  메인 View 1,873줄 → 302줄
- **하네스:** 변경 범위 지침, 수동 검증,
  변경 이력 및 기술부채 기록 (자동 게이트 없음)

`C++20` `MFC` `SQLite` `PowerShell`

각 저장소에서 실제 소스코드, 시스템 아키텍처,
개발 루프 및 검증 근거를 확인할 수 있습니다.

## 핵심 기술

| 분야 | 기술 및 역량 |
| --- | --- |
| Agentic Development | Claude Code |
| Languages | C++, C#, Python, Java, Kotlin, TypeScript |
| Backend & Data | FastAPI, Spring Boot, PostgreSQL, SQLite, MySQL |
| Application | Android, Jetpack Compose, Qt, MFC, Win32, .NET Desktop, React, Vue |
| Infrastructure | Docker, Jenkins, GitHub Actions, Cloudflare, Linux |
| Computer Vision | OpenCV |

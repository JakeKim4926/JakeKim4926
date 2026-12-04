<p align="right">
  <b>한국어</b> | <a href="./README.en.md">English</a>
</p>

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/header-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="./assets/header-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img src="./assets/header-light.svg" alt="김준섭 · Agentic Software Engineer · AI 하네스와 루프를 설계하고, 검증합니다. · Software Engineering · Harness Engineering">
</picture>
</p>

**개발자의 판단을 AI가 실행할 수 있는 기준으로 만듭니다.**  
응급의료 플랫폼(Android, FastAPI)을 AI 에이전트와 혼자 재개발해 운영하며, 그 과정을 통제하는 하네스와 루프를 설계했습니다.

[Email](mailto:jakekim1915@gmail.com) · [Notion 포트폴리오](https://jake492691.notion.site/2d2cb69b088b806b897bf9cd969d5f2c)

## 대표 프로젝트

### EMS Platform — 응급의료 통합 플랫폼

비공개 업무 프로젝트 | 2026.07 – 운영 중 | 1인 개발 + 루프 설계

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/ems-metrics-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="./assets/ems-metrics-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ems-metrics-dark.svg">
  <a href="https://jake492691.notion.site/EMS-Platform-42acb69b088b8144b440f03c8684a567"><img src="./assets/ems-metrics-light.svg" alt="외부 시스템 2초 지연 시 무관한 API 최대 응답 2,109ms에서 134ms, 동시 요청 3유형 각 20회 재현 시 유형마다 정합성 위반 19회에서 0회, 과거 과제 76개 재실행 시 새 규칙 위반이 남은 실행 31회에서 0회, 검토 없이 develop에 들어간 커밋 69건에서 0건"></a>
</picture>
</p>

`Claude Code` `Kotlin` `Python` `FastAPI` `PostgreSQL` `Docker` `Jenkins`

[**아키텍처, 루프 설계, 하네스 구조 자세히 보기 →**](https://jake492691.notion.site/EMS-Platform-42acb69b088b8144b440f03c8684a567)

## 공개 프로젝트

실제로 쓰이고 있는 프로그램입니다. 모두 Claude Code로 개발했고, 프로젝트마다 하네스 구성이 다릅니다.

### [SageLedger](https://github.com/JakeKim4926/SageLedger) — 소모임 회비 장부 서비스

`Python` `TypeScript` `React` `Hono` `Cloudflare Workers`

모임통장 거래내역으로 회비 장부를 만들고, 회원이 웹에서 확인하는 서비스입니다.  
**실데이터 보호와 데이터 계약** — 실제 은행 거래내역을 다루므로 pre-commit 훅으로 개인정보·비밀값 커밋을 막고, Python과 TypeScript가 공유하는 데이터 규격은 변경 절차 스킬과 양쪽 규격 테스트로 묶었습니다.

<a href="https://github.com/JakeKim4926/SageLedger"><img width="360" src="./assets/projects/sageledger-web-16x9.png" alt="SageLedger 웹 개인 입금 내역 화면 (예시 데이터)"></a>

### [SageRemy](https://github.com/JakeKim4926/SageRemy) — 쇼핑몰 통합 매출 분석 앱

`C++20` `Qt 6` `CMake` `SQLite`

네이버·쿠팡·CAFE24 매출을 한 화면에서 비교하는 macOS 앱으로, Windows MFC 앱을 Qt 6로 옮겨 고객사에 배포했습니다.  
**역할별 서브에이전트와 컴파일러 강제** — 테스터는 코드를 고치지 않고 리뷰어는 읽기·검색 도구만 쓰도록 서브에이전트를 나눴고, 계층 규칙은 CMake 타깃으로 나눠 어기면 컴파일 오류가 나게 했습니다.

<a href="https://github.com/JakeKim4926/SageRemy"><img width="360" src="./assets/projects/sageremy-dashboard-16x9.png" alt="SageRemy 매출 대시보드 (내장 데모 데이터)"></a>

### [SageLM](https://github.com/JakeKim4926/SageLM) — 주문 원장 관리와 문서 발행 자동화

`C++20` `MFC` `SQLite` `Excel COM`

시약 납품 업체의 엑셀 주문 원장을 DB로 옮기고, 거래명세서·납품서 발행을 자동화한 Windows 앱입니다.  
**요구사항 추적과 릴리스 게이트** — 고객사 규칙마다 ID를 붙여 테스트 이름에 넣고 미결 질문이 걸린 단계는 시작하지 않으며, 검증 스크립트가 실패하면 배포 묶음을 만들지 않습니다.

<a href="https://github.com/JakeKim4926/SageLM"><img width="360" src="./assets/projects/sagelm-ledger-16x9.png" alt="SageLM 원장 화면 (가상 데이터)"></a>

### [SageTaechang](https://github.com/JakeKim4926/SageTaechang) — 인쇄 업체 문서 발행과 단가 관리 도구

`C++20` `MFC` `SQLite` `PowerShell`

인쇄 업체의 미수금 내역서·납품서·견적서 발행과 법인별 단가 관리를 자동화한 Windows 도구입니다.  
**지침과 수동 검증 기록** — 자동 테스트가 없는 코드베이스라 승인 전 코드 작성과 추측값을 지침으로 막고, 빌드·화면 확인 결과는 병합 기록에, 범위 밖 위험은 기술부채 로그에 남깁니다.

<a href="https://github.com/JakeKim4926/SageTaechang"><img width="360" src="./assets/projects/sagetaechang-price-calc-16x9.png" alt="SageTaechang 단가 계산 화면 (예시 데이터)"></a>

<sub>화면은 모두 데모 또는 가상 데이터입니다.</sub>

## 기술 스택

**AI 개발**  
![Claude Code](https://img.shields.io/badge/Claude%20Code-334155?style=flat-square&logo=claude&logoColor=white)

**Backend**  
![Python](https://img.shields.io/badge/Python-334155?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-334155?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-334155?style=flat-square&logo=postgresql&logoColor=white)
![Java](https://img.shields.io/badge/Java-334155?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-334155?style=flat-square&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-334155?style=flat-square&logo=mysql&logoColor=white)

**Android**  
![Kotlin](https://img.shields.io/badge/Kotlin-334155?style=flat-square&logo=kotlin&logoColor=white)

**DevOps**  
![Docker](https://img.shields.io/badge/Docker-334155?style=flat-square&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-334155?style=flat-square&logo=jenkins&logoColor=white)

**Desktop·Vision**  
![C++](https://img.shields.io/badge/C%2B%2B-334155?style=flat-square&logo=cplusplus&logoColor=white)
![Qt](https://img.shields.io/badge/Qt-334155?style=flat-square&logo=qt&logoColor=white)
![MFC](https://img.shields.io/badge/MFC-334155?style=flat-square)
![C#](https://img.shields.io/badge/C%23-334155?style=flat-square&logo=dotnet&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-334155?style=flat-square&logo=opencv&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-334155?style=flat-square&logo=sqlite&logoColor=white)

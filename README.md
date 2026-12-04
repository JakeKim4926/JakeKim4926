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
AI에게 맡길 문제와 작업 범위를 먼저 정하고, 개발 원칙과 프로젝트 맥락을 지침, 스킬, 훅, 검사기로 옮겨 구현부터 배포까지 적용합니다. 위험한 결정은 직접 판단합니다.  
이 방식으로 응급의료 플랫폼의 Android 앱과 FastAPI 백엔드를 혼자 재개발해 운영하고 있습니다.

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

구급대원이 Android 앱으로 출동, 병원 이송, 자율주행 구급차 승인을 처리하고, 관제 센터·병원·AI 시스템과 연동하는 플랫폼입니다.
6개월간 개발됐지만 간단한 API 통신과 서류상 완료된 기능 다수가 실제로는 동작하지 않던 시스템을 인수했고, 한 달 뒤 자율주행 실증이 예정되어 있었습니다.
재개발과 함께 AI 에이전트의 구현, 테스트, 리뷰, 배포를 통제하는 하네스와 루프를 설계했습니다.

`Claude Code` `Kotlin` `Jetpack Compose` `Python` `FastAPI` `PostgreSQL` `Docker` `Jenkins`

**하네스로 통제한 4가지 문제**

| 하네스 전 | 하네스 후 |
|---|---|
| **01 맥락 유실**<br>문서마다 규칙을 복사해 두어 서로 어긋나고, 이전 개발 내용이 사라짐 | 루트 지침 한 곳과 영역별 스킬 자동 장착. 세션이 바뀌어도 같은 규칙에서 시작 |
| **02 품질의 비결정성**<br>과거 과제 76개를 다시 개발하게 하자 31회 실행에서 새 규칙 위반이 남음 | 같은 76개 과제에 검증·재시도 단계를 더해 새 규칙 위반 0회 |
| **03 기존 코드 파괴**<br>확인 창을 습관적으로 승인해 develop에 검토 없이 들어간 커밋 69건(6–7월) | git 훅이 보호 브랜치 직접 push를 막고 PR·리뷰로만 병합해 0건(8–11월). 최근 PR 26건 중 기존 기능을 깨뜨려 다시 고친 사례 0건 |
| **04 유지보수 불가**<br>자주 쓰는 구급차 상태 조회 10.9ms, 느려져도 알려 주는 장치 없음 | 인덱스로 0.9ms. 인덱스가 빠지면 테스트가 실패하도록 묶음 |

**하네스 구성**

- **같은 검사기, 네 시점** — 편집 직후, 에이전트 응답 종료, 커밋 전, PR에서 같은 코드 검사기를 돌리고 새로 생긴 위반만 막습니다.
- **사람이 보는 시점** — 직전 버전으로 되돌릴 수 있는 변경은 자동 병합·배포하고, DB 구조 변경처럼 되돌릴 수 없는 변경만 사람이 확인합니다. 배포 후 검증이 실패하면 직전 정상 버전으로 자동 복귀합니다.
- **MCP 보안** — 실기기 테스트 세션은 셸·파일 도구 없이 저장소 밖에서 실행하고, 허용 도구를 34개 중 12개로 제한하며, 결과에서 개인정보 형태를 가립니다.

**시스템 개선**

- 외부 시스템이 2초 늦어질 때, 외부와 무관한 API의 최대 응답시간을 2,109ms에서 134ms로 줄였습니다.
- 동시 요청 3유형을 각 20회 재현했을 때, 유형마다 19회 나던 정합성 위반을 0회로 없앴습니다.

[**EMS Platform 상세 — 아키텍처, 루프 설계, 하네스 구조 →**](https://jake492691.notion.site/EMS-Platform-42acb69b088b8144b440f03c8684a567)

## 공개 프로젝트

실사용자가 있는 프로그램을 혼자 개발하고 배포했습니다. 모두 Claude Code로 개발했고, 저장소마다 루프 설계와 함께 어떤 통제가 실제로 변경을 **막는지**, 검사만 하는지, 지침에 의존하는지 구분해 적었습니다.

| 프로젝트 | 자동 검사 | 지침과 수동 검증 |
|---|---|---|
| SageLedger | pre-commit 훅: 개인정보 검사, Ruff, pytest, 웹 변경 시 tsc·ESLint·Vitest **(로컬 차단, 우회 가능)** | 읽기 전용 reviewer 에이전트, 실제 데이터 회귀 검사 |
| SageRemy | CI: ctest, clang-tidy, clazy, 규칙 검사 (push 후 실행, 비차단) | 구현·테스트·리뷰 에이전트 분리, 계획 승인 후 코딩 |
| SageLM | 검증 스크립트 실패 시 릴리스 묶음 생성 중단 **(차단)** | 요구사항 ID와 테스트 이름 연결, 코딩 전 승인 |
| SageTaechang | 없음 | 에이전트 지침, 수동 검증 기록, 기술부채 로그 |

### [SageLedger](https://github.com/JakeKim4926/SageLedger) — 소모임 회비 장부 웹 서비스

운영 중 | 모임통장 회비를 엑셀에 손으로 정리하던 일을 자동화했습니다.

`Python` `TypeScript` `React` `Hono` `Cloudflare Workers`

- 기간이 겹치는 은행 거래내역을 입금 단위로 판정해 **멱등하게 반영**하고, 장부 잔액이 은행 잔액과 다르면 저장과 업로드를 중단합니다.
- IP별 Durable Object가 비밀번호를 확인하기 **전에** 시도를 먼저 기록해, 같은 IP에서 동시에 보낸 요청도 로그인 차단 한도를 넘지 못합니다.
- Python이 만들고 웹이 읽는 데이터를 JSON Schema 하나로 정의했습니다. 같은 예시를 pytest로 검증하고 tsc로 타입을 확인하며, Worker는 모르는 규격 버전을 거부합니다.

<a href="https://github.com/JakeKim4926/SageLedger"><img width="360" src="./assets/projects/sageledger-web-16x9.png" alt="SageLedger 웹 개인 입금 내역 화면 (예시 데이터)"></a>

### [SageRemy](https://github.com/JakeKim4926/SageRemy) — 쇼핑몰 통합 매출 분석 앱

고객사 macOS 환경에 v1.0–v1.2 배포 | 네이버, 쿠팡, CAFE24 매출을 한 화면에서 비교합니다.

`C++20` `Qt 6` `CMake` `SQLite`

- Windows 전용 MFC 앱을 C++20, Qt 6 단일 코드베이스로 옮기고, 계층을 CMake 타깃으로 나눠 의존 방향을 어기면 컴파일 오류가 나게 했습니다.
- 몰 API의 요청 간격 제한과, 취소·반품으로 지난 매출이 바뀌는 점을 고려해 시간별 매출을 SQLite에 캐시하고 빈 날과 최근 7일만 다시 요청합니다.
- macOS에서만 포인트 크기 글자가 20–28% 작게 그려지는 것을 세 OS에서 측정하고, 픽셀 크기 지정으로 바꿔 폭 차이를 ±4% 안으로 줄였습니다.

<a href="https://github.com/JakeKim4926/SageRemy"><img width="360" src="./assets/projects/sageremy-dashboard-16x9.png" alt="SageRemy 매출 대시보드 (내장 데모 데이터)"></a>

### [SageLM](https://github.com/JakeKim4926/SageLM) — 주문 원장 관리와 문서 발행 자동화

고객사 v1.0–v1.1 릴리스 | 연구실 시약 납품 업체의 엑셀 원장 관리와 문서 양식 옮겨 적기를 자동화했습니다.

`C++20` `MFC` `SQLite` `Excel COM`

- 4년치 엑셀 35,197행(12.6MB)을 SQLite로 옮기고, 원본에서 따로 계산한 금액과 대조해 **불일치 0건**을 확인했습니다.
- 금액을 0.01원 단위 정수로 계산해 엑셀과 일치시키고, "장당 합계 300만 원 미만" 같은 고객사 규칙은 편집할 때마다 다시 검사해 위반 시 저장을 막습니다.
- 보이는 행만 그리는 가상 그리드와 워커 스레드로, 실데이터의 약 3배인 10만 행 시험 DB에서 첫 표시 0.70초, 필터 0.46초를 기록했습니다(Debug, 개발 PC).

<a href="https://github.com/JakeKim4926/SageLM"><img width="360" src="./assets/projects/sagelm-ledger-16x9.png" alt="SageLM 원장 화면 (가상 데이터)"></a>

### [SageTaechang](https://github.com/JakeKim4926/SageTaechang) — 인쇄 업체 문서 발행과 단가 관리 도구

v2.0 | 엑셀 주문 데이터로 미수금 내역서, 납품서, 견적서를 만들고 법인별 단가를 관리합니다.

`C++20` `MFC` `SQLite` `PowerShell`

- 미수금 내역서를 반복 생성하면 남은 Excel 프로세스가 쌓여 4초에서 12초까지 늘던 문제를, 새로 뜬 Excel 프로세스만 종료하도록 고쳐 연속 3회 4초대로 확인했습니다(수동 측정).
- Excel 처리를 별도 PowerShell 프로세스와 워커 스레드로 분리해, COM이 멈춰도 화면은 그대로 쓸 수 있고 10분을 넘기면 프로세스를 종료합니다.
- 1,873줄 View를 패널과 문서 유형별 핸들러로 나눠 302줄로 줄이고, View 안의 문서 유형 분기를 23곳에서 3곳으로 줄였습니다.

<a href="https://github.com/JakeKim4926/SageTaechang"><img width="360" src="./assets/projects/sagetaechang-price-calc-16x9.png" alt="SageTaechang 단가 계산 화면 (예시 데이터)"></a>

<sub>화면은 모두 데모 또는 가상 데이터로 그린 것입니다.</sub>

## 경력

- **연세대학교 의료원 산학협력단** · 연구원 · Agentic Engineering (2026.05 – 현재)  
  Claude Code 기반 개발 하네스 설계, Android·Backend 개발과 검증 운영
- **LNS** · 대리 · 영상처리 (2025.07 – 2025.12)  
  Cognex ViDi 기반 AI 비전 검사 알고리즘 개발
- **삼성 청년 SW 아카데미** · 교육생 · 웹 백엔드 (2023.07 – 2024.06)  
  Spring Boot 팀 프로젝트 3회 (7주, 5~6인)
- **(주)덕인** · 주임 · 영상처리 (2020.12 – 2023.03)  
  OpenCV 비전 검사 알고리즘, PLC·로봇 연동

## 기술 스택

**AI 개발**  
![Claude Code](https://img.shields.io/badge/Claude%20Code-334155?style=flat-square&logo=claude&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-334155?style=flat-square&logo=modelcontextprotocol&logoColor=white)

**Backend**  
![Python](https://img.shields.io/badge/Python-334155?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-334155?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-334155?style=flat-square&logo=postgresql&logoColor=white)
![Java](https://img.shields.io/badge/Java-334155?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-334155?style=flat-square&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-334155?style=flat-square&logo=mysql&logoColor=white)

**Android**  
![Kotlin](https://img.shields.io/badge/Kotlin-334155?style=flat-square&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-334155?style=flat-square&logo=jetpackcompose&logoColor=white)

**DevOps**  
![Docker](https://img.shields.io/badge/Docker-334155?style=flat-square&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-334155?style=flat-square&logo=jenkins&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-334155?style=flat-square&logo=cloudflare&logoColor=white)

**Web**  
![TypeScript](https://img.shields.io/badge/TypeScript-334155?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-334155?style=flat-square&logo=react&logoColor=white)

**Desktop·Vision**  
![C++](https://img.shields.io/badge/C%2B%2B-334155?style=flat-square&logo=cplusplus&logoColor=white)
![Qt](https://img.shields.io/badge/Qt-334155?style=flat-square&logo=qt&logoColor=white)
![MFC](https://img.shields.io/badge/MFC-334155?style=flat-square)
![C#](https://img.shields.io/badge/C%23-334155?style=flat-square&logo=dotnet&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-334155?style=flat-square&logo=opencv&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-334155?style=flat-square&logo=sqlite&logoColor=white)

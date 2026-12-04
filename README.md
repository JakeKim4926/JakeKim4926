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

개발자의 의도와 요구사항이 구현·검증·배포 전반에 걸쳐 일관되게 유지될 수 있도록 하네스 엔지니어링과 개발 루프 설계를 통해 체계적인 개발 환경을 구축해 나가고 있습니다.<br>

현재 공식 업무 외에 인연이 닿은 분들을 돕기 위한 소프트웨어 개발 또한 진행 중입니다.

[(sageastro.co.kr)](https://sageastro.co.kr/)

## 대표 프로젝트

### EMS Platform — 응급의료 통합 플랫폼

연세대학교 의료원 비공개 프로젝트 | 2026.07 – 운영 중 | 1인 개발 + 루프 설계

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/ems-metrics-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="./assets/ems-metrics-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ems-metrics-dark.svg">
  <img src="./assets/ems-metrics-light.svg" alt="외부 시스템 2초 지연 시 무관한 API 최대 응답 2,109ms에서 134ms, 동시 요청 3유형 각 20회 재현 시 유형마다 정합성 위반 19회에서 0회, 과거 과제 76개 재실행 시 새 규칙 위반이 남은 실행 31회에서 0회, 검토 없이 develop에 들어간 커밋 69건에서 0건">
</picture>
</p>

`Claude Code` `Kotlin` `Python` `FastAPI` `PostgreSQL` `Docker` `Jenkins`

[**EMS-Platform Portfolio**](https://jake492691.notion.site/EMS-Platform-42acb69b088b8144b440f03c8684a567)

## 공개 프로젝트

프로젝트마다 기술 스택, 요구사항, 운영 리스크에 적합한 AI 하네스를 설계합니다. 아래 프로젝트는 이러한 설계를 실제 소프트웨어의 개발 및 운영 과정에 적용한 사례입니다.

### [SageLedger](https://github.com/JakeKim4926/SageLedger) — 회비 장부 서비스

`Python` `TypeScript` `React` `Hono` `Cloudflare Workers`

<table>
<tr><td width="72" valign="top"><b>서비스</b></td><td>모임통장 거래내역으로 회비 장부를 만들고, 회원이 웹에서 확인하는 서비스입니다.</td></tr>
<tr><td width="72" valign="top"><b>하네스</b></td><td><b>실데이터 보호와 데이터 계약</b><br>실제 은행 거래내역을 다루므로 pre-commit 훅으로 개인정보·비밀값 커밋을 막고, Python과 TypeScript가 공유하는 데이터 규격은 변경 절차 스킬과 양쪽 규격 테스트로 묶었습니다.</td></tr>
</table>

---

### [SageRemy](https://github.com/JakeKim4926/SageRemy) — 통합 매출 분석 앱

`C++20` `Qt 6` `CMake` `SQLite`

<table>
<tr><td width="72" valign="top"><b>서비스</b></td><td>네이버·쿠팡·CAFE24 매출을 한 화면에서 비교하는 macOS 앱으로, Windows MFC 앱을 Qt 6로 옮겨 고객사에 배포했습니다.</td></tr>
<tr><td width="72" valign="top"><b>하네스</b></td><td><b>역할별 서브에이전트와 컴파일러 강제</b><br>테스터는 코드를 고치지 않고 리뷰어는 읽기·검색 도구만 쓰도록 서브에이전트를 나눴고, 계층 규칙은 CMake 타깃으로 나눠 어기면 컴파일 오류가 나게 했습니다.</td></tr>
</table>

---

### [SageLM](https://github.com/JakeKim4926/SageLM) — 주문 원장 관리

`C++20` `MFC` `SQLite` `Excel COM`

<table>
<tr><td width="72" valign="top"><b>서비스</b></td><td>시약 납품 업체의 엑셀 주문 원장을 DB로 옮기고, 거래명세서·납품서 발행을 자동화한 Windows 앱입니다.</td></tr>
<tr><td width="72" valign="top"><b>하네스</b></td><td><b>요구사항 추적과 릴리스 게이트</b><br>고객사 규칙마다 ID를 붙여 테스트 이름에 넣고 미결 질문이 걸린 단계는 시작하지 않으며, 검증 스크립트가 실패하면 배포 묶음을 만들지 않습니다.</td></tr>
</table>

---

### [SageTaechang](https://github.com/JakeKim4926/SageTaechang) — 인쇄 문서 발행

`C++20` `MFC` `SQLite` `PowerShell`

<table>
<tr><td width="72" valign="top"><b>서비스</b></td><td>인쇄 업체의 미수금 내역서·납품서·견적서 발행과 법인별 단가 관리를 자동화한 Windows 도구입니다.</td></tr>
<tr><td width="72" valign="top"><b>하네스</b></td><td><b>지침과 수동 검증 기록</b><br>자동 테스트가 없는 코드베이스라 승인 전 코드 작성과 추측값을 지침으로 막고, 빌드·화면 확인 결과는 병합 기록에, 범위 밖 위험은 기술부채 로그에 남깁니다.</td></tr>
</table>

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

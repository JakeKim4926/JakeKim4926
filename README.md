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

실제로 쓰이고 있는 프로그램입니다. 저장소마다 아키텍처, 개발 루프, 측정 기록과 한계를 정리했습니다.

### [SageLedger](https://github.com/JakeKim4926/SageLedger) — 소모임 회비 장부 서비스

은행 거래내역을 입금 단위로 멱등 반영하고, 장부 잔액이 은행 잔액과 다르면 반영을 중단합니다.

<a href="https://github.com/JakeKim4926/SageLedger"><img width="360" src="./assets/projects/sageledger-web-16x9.png" alt="SageLedger 웹 개인 입금 내역 화면 (예시 데이터)"></a>

### [SageRemy](https://github.com/JakeKim4926/SageRemy) — 쇼핑몰 통합 매출 분석 앱

Windows 전용 MFC 앱을 Qt 6로 옮겨 고객사 macOS에 배포하고, 네이버·쿠팡·CAFE24 매출을 한 화면에서 비교합니다.

<a href="https://github.com/JakeKim4926/SageRemy"><img width="360" src="./assets/projects/sageremy-dashboard-16x9.png" alt="SageRemy 매출 대시보드 (내장 데모 데이터)"></a>

### [SageLM](https://github.com/JakeKim4926/SageLM) — 주문 원장 관리와 문서 발행 자동화

4년치 엑셀 주문 35,197행을 SQLite로 옮겨 원본과 금액 불일치 0건을 확인하고, 고객사 규칙에 맞는 문서 발행을 자동화했습니다.

<a href="https://github.com/JakeKim4926/SageLM"><img width="360" src="./assets/projects/sagelm-ledger-16x9.png" alt="SageLM 원장 화면 (가상 데이터)"></a>

### [SageTaechang](https://github.com/JakeKim4926/SageTaechang) — 인쇄 업체 문서 발행과 단가 관리 도구

미수금 내역서·납품서·견적서 발행과 법인별 단가 관리를 자동화하고, 반복 생성 시 4초에서 12초까지 늘던 Excel 처리를 4초대로 되돌렸습니다.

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

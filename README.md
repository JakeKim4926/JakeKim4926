<p align="right">
  <b>한국어</b> | <a href="./README.en.md">English</a>
</p>

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/header-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="./assets/header-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img src="./assets/header-light.svg" alt="김준섭 · Agentic Software Engineer · AI 하네스와 루프를 설계하고, 검증합니다. · Software Engineering · Harness Engineering">
</picture>

## About

영상처리, Windows 애플리케이션, Android, 웹, 백엔드와 배포 · 운영 환경을 개발해왔습니다.

소프트웨어를 직접 설계하고 구현하며, AI 에이전트의 개발 과정과 결과를 통제하는 하네스를 구축합니다.
이를 통해 한 명의 개발자가 Android · Backend · 배포까지 넓은 범위를 안정적으로 다룰 수 있도록 합니다.

## Featured Project

### EMS Platform

**응급의료 통합 플랫폼** · 비공개 업무 프로젝트

Android · Backend 재개발, 시스템 통합, 하네스 설계와 배포 · 운영을 1인으로 수행했습니다.

<a href="https://jake492691.notion.site/EMS-Platform-42acb69b088b8144b440f03c8684a567">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/ems-metrics-mobile-dark.svg">
    <source media="(max-width: 600px)" srcset="./assets/ems-metrics-mobile-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/ems-metrics-dark.svg">
    <img src="./assets/ems-metrics-light.svg" alt="Software Engineering: API 응답 시간 개선 2,109ms → 134ms, 동시 요청 데이터 오류 19회 → 0회 · Harness Engineering: 과제 재실행 시 규칙 위반 31번 → 0번, 리뷰 없는 develop 직접 커밋 69건 → 0건">
  </picture>
</a>

`Kotlin` `Jetpack Compose` `FastAPI` `PostgreSQL` `Docker` `Jenkins`

[**EMS Platform 상세 기술 포트폴리오 →**](https://jake492691.notion.site/EMS-Platform-42acb69b088b8144b440f03c8684a567)

## Selected Projects

### [SageRemy](https://github.com/JakeKim4926/SageRemy)

<a href="https://github.com/JakeKim4926/SageRemy"><img align="right" width="230" src="./assets/projects/sageremy-dashboard-16x9.png" alt="SageRemy 매출 대시보드 (내장 데모 데이터)"></a>

**쇼핑몰 통합 매출 분석 프로그램**

Windows 전용 MFC 앱을 Qt로 이식해 macOS에 배포하고, 외부 API 통합 및 매출 캐시를 최적화했습니다. 구현·테스트·리뷰 에이전트를 분리한 개발 루프를 적용했습니다.

`C++20` `Qt` `SQLite`

<br clear="all">

### [SageLM](https://github.com/JakeKim4926/SageLM)

<a href="https://github.com/JakeKim4926/SageLM"><img align="right" width="230" src="./assets/projects/sagelm-ledger-16x9.png" alt="SageLM 원장 화면"></a>

**주문 원장 관리 및 문서 발행 자동화**

35,197행의 Excel 데이터를 이관하고 정합성을 검증했습니다. 가상 그리드를 구현하고 요구사항 기반 테스트 및 릴리스 검증 체계를 구축했습니다.

`C++20` `MFC` `SQLite`

<br clear="all">

### [SageLedger](https://github.com/JakeKim4926/SageLedger)

<a href="https://github.com/JakeKim4926/SageLedger"><img align="right" width="230" src="./assets/projects/sageledger-web-16x9.png" alt="SageLedger 웹 개인 입금 내역 (예시 데이터)"></a>

**소모임 회비 관리 및 정산 자동화**

거래내역의 멱등 반영, 잔액 정합성 및 데이터 계약을 검증합니다. Pre-commit 품질 게이트로 코드 변경을 검사합니다.

`Python` `TypeScript` `Cloudflare`

<br clear="all">

### [SageTaechang](https://github.com/JakeKim4926/SageTaechang)

<a href="https://github.com/JakeKim4926/SageTaechang"><img align="right" width="230" src="./assets/projects/sagetaechang-price-calc-16x9.png" alt="SageTaechang 단가 계산 화면 (예시 데이터)"></a>

**인쇄 업체 업무 자동화 프로그램**

문서 생성 성능을 개선하고 Excel 프로세스 누수 문제를 해결했습니다. 에이전트 지침으로 코딩 규칙과 파일 배치, 변경 범위를 명시하고 수동 검증 및 기술부채 기록으로 관리합니다.

`C++20` `MFC` `PowerShell`

<br clear="all">

<sub>각 저장소에서 소스코드, 시스템 아키텍처, 개발 루프와 검증 근거를 확인할 수 있습니다. SageRemy, SageLedger, SageTaechang의 화면에는 데모 또는 예시 데이터가 사용되었습니다.</sub>

## Engineering Principles

프로젝트의 규모와 위험에 맞게 에이전트의 역할, 작업 범위, 검증 기준을 설계합니다.

- **기술 부채** — 구조를 보존하고 변경 범위를 통제합니다.
- **인지 부채** — 판단 근거와 검증 증거를 기록합니다.
- **의도 부채** — 요구사항과 실제 구현의 일치를 검증합니다.

## Technical Skills

**Languages**  
![C++](https://img.shields.io/badge/C%2B%2B-334155?style=flat-square&logo=cplusplus&logoColor=white)
![C#](https://img.shields.io/badge/C%23-334155?style=flat-square&logo=dotnet&logoColor=white)
![Python](https://img.shields.io/badge/Python-334155?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-334155?style=flat-square&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-334155?style=flat-square&logo=kotlin&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-334155?style=flat-square&logo=typescript&logoColor=white)

**Application**  
![Android](https://img.shields.io/badge/Android-334155?style=flat-square&logo=android&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-334155?style=flat-square&logo=jetpackcompose&logoColor=white)
![Qt](https://img.shields.io/badge/Qt-334155?style=flat-square&logo=qt&logoColor=white)
![MFC](https://img.shields.io/badge/MFC-334155?style=flat-square)
![React](https://img.shields.io/badge/React-334155?style=flat-square&logo=react&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-334155?style=flat-square&logo=vuedotjs&logoColor=white)

**Backend & Data**  
![FastAPI](https://img.shields.io/badge/FastAPI-334155?style=flat-square&logo=fastapi&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-334155?style=flat-square&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-334155?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-334155?style=flat-square&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-334155?style=flat-square&logo=sqlite&logoColor=white)

**Infrastructure**  
![Docker](https://img.shields.io/badge/Docker-334155?style=flat-square&logo=docker&logoColor=white)
![CI/CD](https://img.shields.io/badge/CI%2FCD-334155?style=flat-square)
![Cloudflare](https://img.shields.io/badge/Cloudflare-334155?style=flat-square&logo=cloudflare&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-334155?style=flat-square&logo=linux&logoColor=white)

**Computer Vision**  
![OpenCV](https://img.shields.io/badge/OpenCV-334155?style=flat-square&logo=opencv&logoColor=white)

**AI Tooling**  
![Claude Code](https://img.shields.io/badge/Claude%20Code-0F766E?style=flat-square&logo=claude&logoColor=white)

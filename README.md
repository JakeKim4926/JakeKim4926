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

응급의료 통합 플랫폼 · 비공개 업무 프로젝트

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

→ [EMS Platform 상세 기술 포트폴리오](https://jake492691.notion.site/EMS-Platform-42acb69b088b8144b440f03c8684a567)

## Selected Projects

<table>
  <tr>
    <td width="45%" valign="top">
      <a href="https://github.com/JakeKim4926/SageRemy"><img src="./assets/projects/sageremy-dashboard-16x9.png" width="100%" alt="SageRemy 매출 대시보드 화면 (내장 데모 데이터)"></a>
      <br><sub>내장 데모 데이터 화면</sub>
    </td>
    <td width="55%" valign="top">
      <h3><a href="https://github.com/JakeKim4926/SageRemy">SageRemy</a></h3>
      <b>쇼핑몰 통합 매출 분석 프로그램</b>
      <p>Windows 전용 MFC 앱을 Qt로 이식해 macOS에 배포, 외부 API 통합 및 매출 캐시 최적화. 구현·테스트·리뷰 에이전트를 분리한 개발 루프 적용.</p>
      <code>C++20</code> <code>Qt</code> <code>SQLite</code>
    </td>
  </tr>
  <tr>
    <td width="45%" valign="top">
      <a href="https://github.com/JakeKim4926/SageLM"><img src="./assets/projects/sagelm-ledger-16x9.png" width="100%" alt="SageLM 원장 화면"></a>
      <br><sub>원장 화면</sub>
    </td>
    <td width="55%" valign="top">
      <h3><a href="https://github.com/JakeKim4926/SageLM">SageLM</a></h3>
      <b>주문 원장 관리 및 문서 발행 자동화</b>
      <p>35,197행의 Excel 데이터 이관 및 정합성 검증. 가상 그리드 구현, 요구사항 기반 테스트 및 릴리스 검증 체계 구축.</p>
      <code>C++20</code> <code>MFC</code> <code>SQLite</code>
    </td>
  </tr>
  <tr>
    <td width="45%" valign="top">
      <a href="https://github.com/JakeKim4926/SageLedger"><img src="./assets/projects/sageledger-web-16x9.png" width="100%" alt="SageLedger 웹 개인 입금 내역 화면 (예시 데이터)"></a>
      <br><sub>예시 데이터 화면</sub>
    </td>
    <td width="55%" valign="top">
      <h3><a href="https://github.com/JakeKim4926/SageLedger">SageLedger</a></h3>
      <b>소모임 회비 관리 및 정산 자동화</b>
      <p>거래내역의 멱등 반영, 잔액 정합성 및 데이터 계약 검증. Pre-commit 품질 게이트를 통한 변경 검증.</p>
      <code>Python</code> <code>TypeScript</code> <code>Cloudflare</code>
    </td>
  </tr>
  <tr>
    <td width="45%" valign="top">
      <a href="https://github.com/JakeKim4926/SageTaechang"><img src="./assets/projects/sagetaechang-price-calc-16x9.png" width="100%" alt="SageTaechang 단가 계산 화면 (예시 데이터)"></a>
      <br><sub>예시 데이터 화면</sub>
    </td>
    <td width="55%" valign="top">
      <h3><a href="https://github.com/JakeKim4926/SageTaechang">SageTaechang</a></h3>
      <b>인쇄 업체 업무 자동화 프로그램</b>
      <p>문서 생성 성능 개선 및 Excel 프로세스 누수 해결. 코딩 규칙·파일 배치·변경 범위를 에이전트 지침으로 명시화하고, 수동 검증 및 기술부채 추적으로 관리.</p>
      <code>C++20</code> <code>MFC</code> <code>PowerShell</code>
    </td>
  </tr>
</table>

각 저장소에서 소스코드, 아키텍처, 개발 루프와 검증 근거를 확인할 수 있습니다.

## Engineering Principles

프로젝트의 규모와 위험에 맞게 에이전트의 역할, 작업 범위, 검증 기준을 설계합니다.

| 관리 대상 | 접근 방식 |
| --- | --- |
| **기술 부채** | 구조와 변경 범위 통제 |
| **인지 부채** | 판단 근거와 검증 증거 기록 |
| **의도 부채** | 요구사항과 구현의 일치 검증 |

## Technical Skills

- **Languages** — C++, C#, Python, Java, Kotlin, TypeScript
- **Application** — Android, Jetpack Compose, Qt, MFC, React, Vue
- **Backend & Data** — FastAPI, Spring Boot, PostgreSQL, MySQL, SQLite
- **Infrastructure** — Docker, CI/CD, Cloudflare, Linux
- **Computer Vision** — OpenCV
- **AI Tooling** — Claude Code

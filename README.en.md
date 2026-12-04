<p align="right">
  <a href="./README.md">한국어</a> | <b>English</b>
</p>

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/header-en-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="./assets/header-en-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-en-dark.svg">
  <img src="./assets/header-en-light.svg" alt="Junseob Kim · Agentic Software Engineer · I design and verify AI harnesses and loops. · Software Engineering · Harness Engineering">
</picture>
</p>

**I turn a developer's judgment into standards AI can act on.** 

Through harness engineering and development-loop design, I am building a systematic development environment that keeps a developer's intent and requirements consistent across implementation, verification, and deployment.<br>

Outside my day job, I also build software to help people I have crossed paths with.

[(sageastro.co.kr)](https://sageastro.co.kr/)

## Featured Project

### EMS Platform — Integrated Emergency Medical Services Platform

Private project for Yonsei University Health System | 2026.07 – In production | Solo development + loop design

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/ems-metrics-en-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="./assets/ems-metrics-en-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ems-metrics-en-dark.svg">
  <img src="./assets/ems-metrics-en-light.svg" alt="Max response time of unrelated APIs under a 2-second external-system delay: 2,109ms to 134ms; consistency violations per type when reproducing 3 concurrent-request types 20 times each: 19 to 0; runs left with new rule violations when re-running 76 past tasks: 31 to 0; commits that reached develop without review: 69 to 0">
</picture>
</p>

`Claude Code` `Kotlin` `Python` `FastAPI` `PostgreSQL` `Docker` `Jenkins`

[**EMS-Platform Portfolio**](https://jake492691.notion.site/EMS-Platform-42acb69b088b8144b440f03c8684a567)

## Public Projects

For each project, I design an AI harness that fits its tech stack, requirements, and operational risks. The projects below show that design applied to building and running real software.

### [SageLedger](https://github.com/JakeKim4926/SageLedger) — Membership Dues Ledger

`Python` `TypeScript` `React` `Hono` `Cloudflare Workers`

<table>
<tr><td width="72" valign="top"><b>Service</b></td><td>A service that builds a membership dues ledger from a shared group account's transaction history and lets members check it on the web.</td></tr>
<tr><td width="72" valign="top"><b>Harness</b></td><td><b>Real-data protection and data contracts</b><br>Because it handles real bank transactions, a pre-commit hook blocks commits of personal data and secrets. The data schema shared by Python and TypeScript is governed by a change-procedure skill and covered by schema tests on both sides.</td></tr>
</table>

---

### [SageRemy](https://github.com/JakeKim4926/SageRemy) — Unified Sales Analytics App

`C++20` `Qt 6` `CMake` `SQLite`

<table>
<tr><td width="72" valign="top"><b>Service</b></td><td>A macOS app that compares Naver, Coupang, and CAFE24 sales on one screen. I ported a Windows MFC app to Qt 6 and delivered it to the client.</td></tr>
<tr><td width="72" valign="top"><b>Harness</b></td><td><b>Role-specific subagents and compiler enforcement</b><br>Subagents are split so the tester never edits code and the reviewer uses only read and search tools. Layering rules are enforced through separate CMake targets, so any violation fails to compile.</td></tr>
</table>

---

### [SageLM](https://github.com/JakeKim4926/SageLM) — Order Ledger Management

`C++20` `MFC` `SQLite` `Excel COM`

<table>
<tr><td width="72" valign="top"><b>Service</b></td><td>A Windows app that moves a reagent supplier's Excel order ledger into a database and automates issuing transaction statements and delivery notes.</td></tr>
<tr><td width="72" valign="top"><b>Harness</b></td><td><b>Requirements traceability and release gates</b><br>Each client rule gets an ID that appears in test names, stages blocked by open questions are not started, and no release package is built if the verification script fails.</td></tr>
</table>

---

### [SageTaechang](https://github.com/JakeKim4926/SageTaechang) — Print Shop Document Automation

`C++20` `MFC` `SQLite` `PowerShell`

<table>
<tr><td width="72" valign="top"><b>Service</b></td><td>A Windows tool that automates issuing receivables statements, delivery notes, and quotes for a print shop, and manages unit prices per client company.</td></tr>
<tr><td width="72" valign="top"><b>Harness</b></td><td><b>Instructions and manual verification records</b><br>The codebase has no automated tests, so instructions forbid writing code before approval or relying on guessed values. Build and on-screen check results go into the merge record, and out-of-scope risks into a tech-debt log.</td></tr>
</table>

## Tech Stack

**AI Development**  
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

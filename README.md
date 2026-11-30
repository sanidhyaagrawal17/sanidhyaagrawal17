<div align="center">

# Sanidhya Agrawal

### B.Tech CSE '27 · Python Backend, Web-Portal & REST API Integrations, Serverless AWS

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/sanidhya-agrawal17)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:sanidhyaagrawal2005@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/sanidhyaagrawal17)

<p align="center">
  <b>Medi-Caps University, Indore (2023–2027)</b> · Available full-time Jan–Jun 2027 (8th Semester NOC).
</p>

---

</div>

## Engineering Focus

- **Serverless AWS & Stateless Integrations**: Deploying Python 3.12 services on **AWS Lambda + API Gateway HTTP API (v2) + DynamoDB (TTL) + SSM Parameter Store** with least-privilege IAM, stage throttling, and secret-redacting structured **CloudWatch JSON logs**.
- **Web-Portal Replay, Browser Automation & API Contracts**: Multi-step HTTP session replay (`requests.Session`, `BeautifulSoup` CSRF extraction, cookie/header lifecycle, `GET`-only transient retries), multi-step **HAR trace analysis**, `PyMuPDF` + regex document parsing, **Playwright** browser automation, and external REST API integrations (Cisco Meraki Cloud, arXiv).
- **Fail-Closed Verification & Offline CI**: Explicit refusal (`HTTP 501 pending_capture`) on unverified irreversible endpoints, read-only SQLite URI locks (`?mode=ro`) + lexical SQL guards, deterministic grounding gates, Docker packaging, and offline fixture `pytest` suites in **GitHub Actions CI**.

---

## Verified Tech Stack

| Category | Technologies & Tools |
| :--- | :--- |
| **Core Languages** | `Python`, `SQL`, `JavaScript` |
| **Cloud & Serverless** | `AWS Lambda`, `API Gateway (HTTP API v2)`, `DynamoDB`, `SSM Parameter Store`, `CloudWatch Logs`, `IAM`, `AWS SAM`, `Docker` |
| **Backend & Integrations** | `FastAPI`, `requests`, `BeautifulSoup`, `PyMuPDF`, `Playwright`, `Pydantic v2`, `REST APIs`, `SQLite`, `MCP (JSON-RPC 2.0)` |
| **Frontend (SPA)** | `React`, `Next.js` |
| **Testing, CI & Networking** | `pytest`, `GitHub Actions`, `Git`, `TCP/IP`, `Cisco Meraki REST API`, `Cisco CCNAv7 Curriculum` |

---

## Featured Projects

### [PortalBridge](https://github.com/sanidhyaagrawal17/portal-bridge) — Stateless AWS Lambda Web-Portal Integration & HAR Engine
- **Live AWS Endpoint (`eu-north-1`):** `https://ebo5647vtg.execute-api.eu-north-1.amazonaws.com/health`
- Deployed a stateless **AWS Lambda (Python 3.12) + API Gateway HTTP API (v2)** service with `$default` stage throttling (`burst=5`, `rate=2 req/s`), **DynamoDB** session persistence (with TTL + read-time expiry checks), **SSM Parameter Store** config loading, and recursive secret-redacting **CloudWatch JSON logs**.
- Implemented a polymorphic 2-adapter registry covering both **HTML form / CSRF / cookie replay** (`requests.Session` + `BeautifulSoup`, `GET`-only `urllib3.Retry`, bounded pagination) and **SPA JSON XHR / Bearer token** portals, plus a multi-step **HAR CLI analyzer**, **`PyMuPDF` + regex** PDF extraction with a 6 MB Lambda payload guard (`HTTP 413`), and **fail-closed `HTTP 501 (pending_capture)`** refusal on unverified irreversible writes.
- **Verification**: `27/27` offline `pytest` tests in GitHub Actions CI + live AWS `eu-north-1` smoke tests verifying DynamoDB state reuse and zero secret leakage in CloudWatch Logs.
- **Stack**: `Python` · `AWS Lambda` · `API Gateway` · `DynamoDB` · `SSM` · `BeautifulSoup` · `PyMuPDF` · `Docker` · `GitHub Actions`

### [Playwright QA Suite](https://github.com/sanidhyaagrawal17/playwright-qa-suite) — Browser Automation & REST API Contract Testing
- Built an automated end-to-end browser testing and REST API contract verification suite in Python using **Playwright** (Page Object Model) and `pytest`, executed continuously in **GitHub Actions CI**.
- **Stack**: `Python` · `Playwright` · `pytest` · `REST APIs` · `GitHub Actions`

### [NetPass Gateway](https://github.com/sanidhyaagrawal17/netpass-gateway) — Cisco Meraki Cloud REST API Integration & Captive Portal
- Built a `FastAPI` + `React` External Captive Portal (EXCAP) integrating **Cisco Meraki Cloud REST APIs** to replace static Wi-Fi passwords with approval-based guest device authorization.
- Implemented session and auth lifecycle workflows with `Pydantic` request validation, visitor token verification, session expiration enforcement, and an ACID-compliant `SQLite` audit log.
- **Stack**: `Python` · `FastAPI` · `Cisco Meraki REST API` · `React` · `SQLite` · `Pydantic`

### [GameData MCP](https://github.com/sanidhyaagrawal17/game-data-analyst-mcp) — Secure LLM Tool-Calling SQL Server & Eval Suite
- Built a Python JSON-RPC 2.0 stdio Model Context Protocol (`MCP`) server exposing 4 structured SQL tools over a 257-title `SQLite` database with schema discovery and chart payload generation.
- Enforced fail-closed SQL security via C-level read-only URI locks (`?mode=ro`) and a lexical `SELECT` guard blocking stacked queries and writes (50-row cap); verified via offline `pytest` tests in GitHub Actions CI and `20/20` citation evals (`sub-2ms` latency).
- **Stack**: `Python` · `MCP` · `SQL` · `SQLite` · `Pydantic` · `pytest` · `GitHub Actions`

### [PaperPulse AI](https://github.com/sanidhyaagrawal17/paperpulse-ai) — Automated arXiv REST API Ingestion & Grounding Engine
- Built an automated REST API ingestion pipeline fetching arXiv papers and indexing dense embeddings in `ChromaDB` behind an asynchronous `FastAPI` service containerized with `Docker`.
- Engineered a deterministic `35%` token-overlap verification gate flagging unsupported outputs rather than fabricating answers, paired with a `Next.js 14` SPA and `NetworkX` citation graphs.
- **Stack**: `Python` · `FastAPI` · `REST APIs` · `ChromaDB` · `NetworkX` · `Next.js 14` · `Docker`

---

## Coursework & Participation

- **Cisco Networking Academy — CCNAv7 (ITN, SRWE, ENSA)**: Completed coursework covering TCP/IP, VLANs, inter-VLAN routing, OSPF, NAT, DHCP, and CIDR subnetting *(course completion; certification exam not taken)*.
- **Cisco Networking Academy & OpenEDG — Python Essentials 1 & 2**: Completed coursework covering Python fundamentals, OOP, modules, and exception handling.
- **Cisco Networking Academy — Introduction to Cybersecurity** & **IBM SkillsBuild — Introduction to Modern AI**.
- **Smart India Hackathon (SIH) 2025**: Top 50 teams in the college-level institutional round at Medi-Caps University.
- **TATA AIG InnoVent 2026**: Participant (Team Cygnus) — `AeroSentinel` surface defect detection (`YOLO11n` on AWS EC2).

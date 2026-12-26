<div align="center">

# Sanidhya Agrawal

### B.Tech CSE '27 | Python, FastAPI, AI Security & Verification, Serverless AWS & MCP

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/sanidhya-agrawal17)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:sanidhyaagrawal2005@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/sanidhyaagrawal17)

<p align="center">
  <b>Medi-Caps University, Indore (2023-2027)</b> · Open to Remote Internships (Jan-Jun 2027) and Full-Time New Grad Software Engineering Roles (June 2027+).
</p>

---

</div>

## Verified Tech Stack

| Category | Technologies & Tools |
| :--- | :--- |
| **Languages** | `Python`, `SQL`, `TypeScript`, `JavaScript` |
| **Backend & Data** | `FastAPI (REST + SSE)`, `PostgreSQL 16`, `SQLAlchemy 2.0`, `Alembic`, `SQLite (WAL / FTS5)`, `ChromaDB`, `NetworkX`, `Pydantic v2` |
| **AI, Security & Verification** | `MCP (JSON-RPC 2.0)`, `RAG`, `CEGIS`, `OWASP LLM01 Guards`, `AES-256-GCM / scrypt`, `Ollama (GGUF)` |
| **Cloud & Frontend** | `AWS Lambda`, `API Gateway (HTTP API v2)`, `DynamoDB`, `SSM Parameter Store`, `CloudWatch Logs`, `Docker`, `k3s`, `Terraform HCL`, `React 18`, `Next.js 14`, `Vite` |
| **Testing, Data & Networking** | `pytest`, `GitHub Actions`, `Git`, `Playwright`, `Alteryx Designer Core & Cloud Core`, `TCP/IP`, `Cisco CCNAv7 Curriculum` |

---

## Featured Projects

### 1. [VeriSpec](https://github.com/sanidhyaagrawal17/verispec) - Deterministic PR Specification Verifier & Closed-Loop CEGIS Auto-Repair
*Live Showcase: [sanidhyaagrawal17.github.io/verispec](https://sanidhyaagrawal17.github.io/verispec/) | Release: [`v1.1.1`](https://github.com/sanidhyaagrawal17/verispec/releases/tag/v1.1.1) (`d23cd3d`, Apache-2.0)*
- Engineered a zero-LLM 8-rule `StrictClaimVerifier` over Python AST, OpenAPI 3.0/3.1, SQL DDL, and `pytest` logs (**1.00 P/R/F1**, **0.21 ms** mean latency across 2,874 claims), featuring 2-pass repo-wide FastAPI/Flask AST route extraction (`39` routes, `113` symbols) and AST-based inline Python SQLite DDL extraction (`10` tables + `10` indexes, `10/10` real-repo match).
- Built a `NetworkX` 2-hop context-cone slicer (**72.52%** token reduction in **0.247 ms**), closed-loop CEGIS auto-repair with a deterministic-gated `remove_ungroundable` action, Target-Hijack (`>= 0.72`) & Vacuous-Auth CEGIS guards + JSON schema decoding, an OWASP LLM01 indirect prompt-injection shield (NFKC, BiDi stripping, 64-bit nonce envelopes, deterministic verdict guards), and AES-256-GCM / `scrypt` IAM.
- **`VeriSpec-RealWorld-120` v2.1 sequential distillation** (`Qwen3.8-27B -> Gemma-4-26B-A4B -> Gemma-4-E4B-it`): 4B student hits **97.5% CEGIS-3 / 70-75% 1-Shot** BF16 (`N=120`, beating 26B/27B teachers at `95.8%`) and **100.0% CEGIS-3 (`24/24` stratified)** on local RTX 4050 `Q4_K_M` (`1.00` Retract F1, `3,497 MiB` peak VRAM, `100%` GPU), **100% LLM01**, **4/4** anti-forgetting; verified with **163 passing `pytest` tests (0 warnings)** and green CI + GitHub Pages.

### 2. [StrataCut](https://github.com/sanidhyaagrawal17/stratacut) - Offline IaC & Kubernetes Attack-Graph Security Verifier
- Built an offline multi-cloud (`AWS`/`GCP` Terraform HCL) and Kubernetes (`k3s` / `NetworkPolicy` / RBAC) policy verifier that builds unified `NetworkX` attack graphs and synthesizes least-privilege patches, reducing attack paths from **124 to 4 (96.8%)** with **0/8 false positives** and **75.5 ms** median latency across **48 scenarios**.
- Backed by `Python 3.12`, `FastAPI`, `PostgreSQL 16`, `SQLAlchemy 2.0`, `Alembic`, and hardened non-root `Docker`; verified by **114 passing `pytest` tests** and **0 `pip-audit` CVEs**.

### 3. [NetSage AI](https://github.com/sanidhyaagrawal17/netsage-ai) - Multimodal Neuro-Symbolic AIOps & Network Digital Twin Studio
- Built an interactive `React 18` + `Vite` + `FastAPI` Network Digital Twin Studio featuring Multi-Building Fault-Cone v2 + CEGIS (**100% on 20 campus cases**, **87.7% token reduction** in 14.9 ms), zero-VRAM `SQLite FTS5` multi-vendor offline RAG, and deterministic L1-L7 verification (**0.54 ms**, 0 false positives).
- Powered by a personally trained domain-distilled 4B edge SLM (`NetSage-Gemma4-E4B v2`: **86.0% BF16** / **73.0% Q4_K_M** in 6 GB VRAM) with BCNF-normalized `SQLite` audit storage (**61.02%** size reduction) and **110/110 passing `pytest` tests**.

### 4. [PortalBridge](https://github.com/sanidhyaagrawal17/portal-bridge) - Live Serverless AWS Integration & Session Bridge
- Deployed a stateless `AWS Lambda` + `API Gateway` HTTP API (v2) + `DynamoDB` (TTL) service in `eu-north-1` (`https://ebo5647vtg.execute-api.eu-north-1.amazonaws.com/health`) with secret-redacting CloudWatch JSON logs, HAR trace analysis, PyMuPDF parsing (6 MB cap, HTTP 413), and fail-closed `HTTP 501` guards.
- Verified with **27/27 `pytest` tests** in GitHub Actions CI alongside AWS SAM and Docker configurations.

### 5. [GameData MCP](https://github.com/sanidhyaagrawal17/game-data-analyst-mcp) - Read-Only JSON-RPC 2.0 MCP Server over SQLite
- Built a stdio Model Context Protocol (`MCP`) server exposing 4 structured analytical tools over a 257-title `SQLite` database with dual-layer read-only protection (`?mode=ro` URI lock + lexical SQL validator blocking stacked queries, non-SELECT writes, and responses over 50 rows).
- Verified with **7 `pytest` unit tests** in GitHub Actions CI and a 20-case evaluation suite (**20/20 passing**, **sub-2ms** average end-to-end latency).

### 6. [PaperPulse AI](https://github.com/sanidhyaagrawal17/paperpulse-ai) - Citation-Grounded Research Assistant
- Engineered an async `FastAPI` arXiv ingestion and retrieval service using `ChromaDB` (384-dim HNSW cosine search) and a `NetworkX` citation similarity graph (`0.40` edge threshold), paired with a `Next.js 14`, `React`, and `TypeScript` UI and Dockerized backend.
- Enforces a deterministic **0.35 token-overlap guardrail** to flag unsupported LLM claims instead of fabricating citations.

---

## Additional Notable Projects

- **[PatchSight](https://github.com/sanidhyaagrawal17/patchsight)** - Autonomous visual & full-stack bug-repair agent with parallel ReAct branching (`B=2` isolated git worktrees), Tavily live docs grounding, 3-tier sandboxed execution, Playwright (`1280x720`) visual verification, **87/100** Core-100 benchmark (`v0.2`), and **75 `pytest` tests** (MIT).
- **[NetPass Gateway](https://github.com/sanidhyaagrawal17/netpass-gateway)** - Full-stack Network Access Control (NAC) & External Captive Portal (`React`/`Vite`, `FastAPI`, `SQLite`) interfacing with Cisco Meraki infrastructure.
- **[TrustDesk](https://github.com/sanidhyaagrawal17/trustdesk)** - Synthetic loan assistant with streaming SSE, auditability, PII masking, hybrid intent routing, and honest evaluation.
- **[Playwright QA Suite](https://github.com/sanidhyaagrawal17/playwright-qa-suite)** - Automated browser E2E and REST API contract verification suite using Playwright and `pytest`.

---

## Certifications, Competitions & Coursework

- **Alteryx Designer Core Certified** & **Alteryx Designer Cloud Core Certified** *(verified exam badges, valid through Jul 2028; plus Alteryx One Workspace/Account Administrator & Data Foundations exams)*.
- **Smart India Hackathon (SIH) 2026**: Cleared college-level round (**Team AeroMantle**).
- **Smart India Hackathon (SIH) 2025**: Top 50 teams, college-level round.
- **Cisco Networking Academy - CCNAv7 (ITN, SRWE, ENSA)**: Completed coursework covering TCP/IP, VLANs, OSPF, NAT, DHCP, and subnetting *(coursework; certification exam not taken)*.
- **Cisco Networking Academy - Introduction to Cybersecurity**.
- **OpenEDG - Python Essentials 1 & 2**.
- **IBM SkillsBuild - Introduction to Modern AI**.

---

## Connect

- **LinkedIn:** [linkedin.com/in/sanidhya-agrawal17](https://linkedin.com/in/sanidhya-agrawal17)
- **Email:** [sanidhyaagrawal2005@gmail.com](mailto:sanidhyaagrawal2005@gmail.com)

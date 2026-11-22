<div align="center">

# Sanidhya Agrawal

### B.Tech CSE '27 Undergraduate · Python Backend, Applied AI / RAG & Evaluation Systems

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/sanidhya-agrawal17)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:sanidhyaagrawal2005@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/sanidhyaagrawal17)

<p align="center">
  <b>Medi-Caps University, Indore (2023–2027)</b> · 8th Semester (from Jan 2027) dedicated to full-time industry internship.
</p>

---

</div>

## Technical Focus

- **Applied AI, RAG & Evaluation**: Retrieval-augmented pipelines (`ChromaDB`, `NetworkX` similarity graphs), hybrid `LangGraph` + `scikit-learn` intent routing, structured outputs (`Pydantic v2`), prompt-injection refusal, token-overlap grounding guardrails, and reproducible CI evaluation harnesses.
- **Python Backend & SQL Tooling**: `FastAPI` REST/SSE APIs, Model Context Protocol (`MCP`) JSON-RPC 2.0 servers, dual-layer read-only SQLite + lexical SQL validation, and optional Redis/PostgreSQL persistence with in-memory/SQLite fallback.
- **Computer Vision & Model Verification**: Ultralytics `YOLO11n` defect detection trained on AWS EC2 Tesla T4 GPUs with held-out test-split verification, `pandas` CSV result extraction, and automated `pytest` / `Vitest` suites.

---

## Tech Stack

| Category | Technologies & Tools |
| :--- | :--- |
| **Languages** | `Python`, `SQL`, `TypeScript`, `JavaScript` |
| **LLM, RAG & ML** | `LangGraph`, `ChromaDB`, `Google Gemini API`, `Pydantic v2`, `scikit-learn`, `NetworkX`, `NumPy`, `pandas`, `YOLO / Ultralytics`, `MCP (Model Context Protocol)` |
| **Backend & Databases** | `FastAPI`, `REST APIs / SSE`, `SQLite`, `Optional Redis / PostgreSQL (in-memory/SQLite fallback)` |
| **Frontend** | `React 18`, `Tailwind CSS`, `Vite` |
| **Testing & CI/CD** | `pytest`, `Vitest`, `GitHub Actions`, `Docker`, `AWS EC2 (GPU training)` |

---

## Featured Projects

### [TrustDesk](https://github.com/sanidhyaagrawal17/trustdesk) — Streaming Loan-FAQ Assistant (Synthetic Data)
- Built on synthetic loan data with real `ChromaDB` retrieval (35 FAQs), hybrid `LangGraph` and `scikit-learn` TF-IDF/LogisticRegression intent routing (120-query synthetic dataset, 90/30 stratified split, `0.9661` macro F1 with per-class precision/recall and confusion matrix), prompt-injection refusal, PII masking, and a `35%` token-overlap grounding guardrail, paired with a deterministic mock LLM for reproducible CI evaluation.
- Implemented dual-mode persistence (optional Redis/PostgreSQL backends with in-memory/SQLite default fallback and trace IDs); verified by **74 unit tests** and **2 Redis/PostgreSQL integration tests** in GitHub Actions CI, **16 local Vitest tests**, and a **15-query held-out routing set** (authored by me, evaluated on router frozen at commit `3eebf52`: 9 pass, 4 clarify, 2 false refusals, 0 misroutes).
- **Stack**: `Python` · `FastAPI` · `LangGraph` · `ChromaDB` · `scikit-learn` · `React 18` · `TypeScript` · `Docker`

### [PaperPulse AI](https://github.com/sanidhyaagrawal17/paperpulse-ai) — Automated arXiv Research & Similarity Graph Platform
- Built an end-to-end Python RAG pipeline with `FastAPI` and `ChromaDB` (cosine similarity retrieval over dense embeddings) ingesting and cleaning unstructured arXiv Atom XML paper abstracts, containerized with `Docker`.
- Computed pairwise cosine similarity matrices in `NumPy` to construct a `NetworkX` similarity graph for 1-hop neighbor context expansion, paired with a `35%` token-overlap citation grounding guardrail.
- **Stack**: `Python` · `FastAPI` · `ChromaDB` · `NetworkX` · `NumPy` · `Docker`

### [Multimodal Construction Platform](https://github.com/sanidhyaagrawal17/multimodal-construction-platform) — AI Jobsite Intelligence & Hazard Screening
- Built a full-stack AI jobsite-inspection platform with `FastAPI` REST APIs and `React 18`, calling live **Google Gemini** multimodal APIs with `Pydantic v2` structured output schemas and deterministic offline fallback.
- Added computer vision post-processing (coordinate clamping, IoU duplicate-box removal) for OSHA 1926 hazard screening and ACI 224R crack triage; verified by **23 backend `pytest` tests** in GitHub Actions CI and **9 local `Vitest` tests**.
- **Stack**: `Python` · `FastAPI` · `Google Gemini API` · `Pydantic v2` · `React 18` · `Vite` · `Tailwind CSS`

### [GameData MCP](https://github.com/sanidhyaagrawal17/game-data-analyst-mcp) — Tool-Calling Analytics Agent & MCP Server
- Built a Python JSON-RPC 2.0 stdio Model Context Protocol (`MCP`) server and OOP `DatabaseEngine` exposing 4 analytical SQL tools over a 257-title SQLite database.
- Enforced dual-layer SQL validation (read-only URI `?mode=ro` and lexical `SELECT` validator capping results at 50 rows); verified by **7 `pytest` tests** in GitHub Actions CI and a **20-query eval suite** (`20/20` pass, `4/4` SQL attacks blocked, `0.58 ms` average latency).
- **Stack**: `Python` · `MCP` · `SQLite` · `SQL` · `pytest` · `GitHub Actions`

### [AeroSentinel](https://github.com/sanidhyaagrawal17/AeroSentinel) — Industrial Surface Defect Detection (TATA AIG InnoVent 2026, Team Cygnus)
- Trained Ultralytics `YOLO11n` defect detection models on AWS EC2 Tesla T4 GPU instances across 6 surface defect classes on the NEU-DET benchmark (1,799 images, 70/20/10 split across 15 experimental phases), with `pandas` CSV result extraction and automated bounding-box dataset auditing.
- Kept the simpler 3-head `YOLO11n` over a 4-head P2 variant that scored higher on validation (`62.2%`) but lower on the 180-image held-out test split (`59.4%` mAP50 as reported in the project README vs `57.3%` for Phase 15 P2), at `1.4 ms` model-only forward-pass latency (`416x416`, batched validation, NVIDIA T4).
- **Stack**: `Python` · `YOLO11 / Ultralytics` · `pandas` · `AWS EC2 (T4)`

---

## Coursework & Training

- **Cisco Networking Academy Courses (CCNA Curriculum)**: Instructor-led coursework covering routing, switching, IP addressing, subnetting, and network fundamentals *(certification exam not taken)*.
- **Python Essentials 1 and 2 (Cisco Networking Academy)**: Coursework covering Python fundamentals, modules, and object-oriented programming *(course completion; certification exam not taken)*.

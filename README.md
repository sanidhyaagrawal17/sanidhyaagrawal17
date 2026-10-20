<div align="center">

# Sanidhya Agrawal

### Final-Year CS Undergraduate · Backend Systems & Network Protocols

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sanidhya-agrawal17)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:sanidhyaagrawal2005@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/sanidhyaagrawal17)

<p align="center">
  <b>B.Tech CSE '27 @ Medi-Caps University</b> · Focusing on Asynchronous APIs, Network Protocols, and Applied Machine Learning.
</p>

---

</div>

## 📌 Technical Focus

- **Backend Architecture & APIs**: Designing asynchronous microservices, rate-limiting systems, and data pipelines using **Python (FastAPI)** and **Node.js (Express)**.
- **Computer Networking & Protocols**: Socket programming, ICMP latency/telemetry monitoring, CIDR subnetting calculations, and Cisco Meraki API integrations.
- **Applied Machine Learning & Safety**: Production ML pipelines using **XGBoost** and **SMOTE** on tabular datasets, model interpretability with **SHAP**, and strict **Human-in-the-Loop (HITL)** safeguards.

---

## 🛠 Tech Stack

| Category | Technologies & Tools |
| :--- | :--- |
| **Languages** | `Python`, `JavaScript (ES6+)`, `SQL` |
| **Backend & APIs** | `FastAPI`, `Uvicorn`, `Node.js`, `Express`, `REST APIs`, `Socket.IO` |
| **Networking & Systems** | `Socket Programming`, `Cisco NetAcad (SRWE, ITN, ENSA)`, `Cisco Meraki API`, `CIDR / Subnetting` |
| **Data & Databases** | `SQLite`, `MongoDB (Mongoose)`, `Pandas`, `NumPy` |
| **Machine Learning** | `XGBoost`, `Scikit-Learn`, `SHAP`, `SMOTE (imbalanced-learn)` |
| **DevOps & Tooling** | `Docker`, `Docker Compose`, `Git`, `Postman`, `Nginx` |

---

## 🚀 Key Architectures & Repositories

### 🛡️ [Project Nexus — Real-Time Fraud Telemetry Platform](https://github.com/sanidhyaagrawal17/project-nexus)
> **Distributed transaction scoring & risk analytics system with decoupled ML microservices and human safeguards.**
- **Pipeline**: Express API gateway ingesting transaction streams, forwarding to an isolated **FastAPI ML service** scoring events with **XGBoost**.
- **Safeguards**: Dual-threshold architecture (`0.85` analyst review queue, `0.95` automated account freeze) enforcing **zero automated account deletion** without manual human administrator confirmation.
- **Explainability**: Integrated **SHAP TreeExplainer** for real-time local feature impact reporting on flagged transactions.
- **Stack**: `FastAPI` · `XGBoost` · `Docker Compose` · `MongoDB` · `Socket.IO` · `React`

### 🌐 [NetPass Gateway — Cisco Meraki Network Access Control](https://github.com/sanidhyaagrawal17/netpass-gateway)
> **Full-stack Network Access Control (NAC) and External Captive Portal (EXCAP) interfacing with Cisco Meraki infrastructure.**
- **Session Lifecycle**: Replaces static Wi-Fi passwords with an approval-based guest access portal enforcing device-level session validation.
- **Integration**: Interfaces with Cisco Meraki APIs for automated authorization state synchronization and client lifecycle management.
- **Stack**: `React` · `Vite` · `Node.js` · `REST APIs` · `Cisco Meraki Infrastructure`

### ⚡ [Cadence — Dual-Layer Biometric Security Core](https://github.com/sanidhyaagrawal17/cadence-A-new-approach-to-biometric-security)
> **Localized, offline multi-modal biometric authentication combining facial verification with keystroke behavioral dynamics.**
- **Computer Vision**: Real-time facial alignment and blink liveness detection using **MediaPipe FaceMesh (468 landmarks)** and Eye Aspect Ratio (EAR) gating.
- **Behavioral Biometrics**: Analyzes user-specific keystroke flight times and dwell dynamics to provide secondary behavioral verification.
- **Stack**: `Python` · `OpenCV` · `MediaPipe` · `DeepFace` · `Scikit-Learn`

---

## 📜 Verified Coursework & Credentials

- **Cisco Networking Academy**: Switching, Routing, and Wireless Essentials (SRWE) · Introduction to Networks (ITN) · Enterprise Networking, Security, and Automation (ENSA)
- **Cisco Networking Academy**: Introduction to Cybersecurity
- **OpenEDG Python Institute**: Python Essentials 1 & 2 Coursework

---

<div align="center">
  <sub>Open to Software Engineering, Backend Systems, and Network/API Engineering internship and graduate roles.</sub>
</div>

# Hi, I'm NhuY 👋

Final-year Information Technology student at **Saigon University** (available full-time), having completed the **VinUni AI Thực Chiến program – Track 4: Computer Vision & Robotics** and a **Forward Deployed Engineer (FDE) internship at Vinmec Ocean Park 2, Hanoi**.

I focus on the intersection of **Software Engineering, Systems & Infrastructure, and Security** — building CI/CD pipelines, containerized cloud deployments, internal CLI/testing tools, networked services, and security-first backends, with additional hands-on experience in AI & Computer Vision.

## 🔭 Currently
- **Completed Internship:** Forward Deployed Engineer Intern at **Vinmec Ocean Park 2, Hanoi** — shadowed clinical & hospital operations workflows and prototyped secure, privacy-conscious software/AI tooling with clinicians and operations staff.
- **Featured Systems Work:**
  - **[MoMo AgentShield](https://github.com/nhuY02/MoMo-AgentShield)** — Payment security gateway & automated CI/CD platform (FastAPI + PostgreSQL 17 + Docker Compose + Caddy 2 HTTPS + GitHub Actions → AWS EC2)
  - **[Electric Motorbike Platform (P-148)](https://github.com/nhuY02/P-148)** — Backend, internal CLI tooling, multi-stage non-root Docker, GitHub Actions CI & operational runbook (FastAPI + PostgreSQL/Alembic + LangGraph + React)
  - **[Real-time 1v1 Number Search Game](https://github.com/nhuY02/NumberSearchGame)** — Multi-module Java 17 Client–Server networking app over raw TCP Sockets (Maven + MySQL/JDBC + jBCrypt)
  - **[CoSuRe — Container Surveillance & Report](https://github.com/Vision-Now/CoSuRe)** — Multi-stream Smart Gate CV system detecting container damage (`dent`, `hole`, `rust`) via two-stage ONNX Runtime + ROI Trigger (Python + YOLO26 + RTSP/MediaMTX)
- **Open to full-time roles:** Fresher System Development Engineer / DevOps / Backend & Infrastructure / AI Systems.

## 🏆 Honors, Awards & Certifications
![MoMo TechDay 2026 - Top 100/500+ Teams](https://img.shields.io/badge/MoMo_TechDay_2026-Top_100_%2F_500%2B_Teams-A50064?style=flat-square)
![IT Got Talent 2026 - Semifinalist](https://img.shields.io/badge/IT_Got_Talent_2026-Semifinalist-0F766E?style=flat-square)
![VinUniversity - AI Thuc Chien Level 3 to 4](https://img.shields.io/badge/VinUniversity-AI_Thuc_Chien_(Level_3_%E2%86%92_4)-1E3A5F?style=flat-square)
- **Top 100 / 500+ Teams — MoMo Tech Contest 2026 (Student Track):** Awarded *Certificate of Achievement* (Team **404 Not Found**, Cert No. `TD26-BR8HYF-1`, issued Dec 15, 2026) for **[MoMo AgentShield](https://github.com/nhuY02/MoMo-AgentShield)**
- **Semifinalist — IT Got Talent 2026 (11th Edition, HUTECH, Dec 2026):** Advanced to the Semifinal Round in the IT innovation competition.
- **Vingroup 20,000 Practical AI Talents Program — VinUniversity (Dec 2026):** Completed all 3 phases (*Foundation → Practical Simulation → Enterprise Internship*, **Level 3 → Level 4** under VinUni's 7-Level AI Competency Framework; Cert No. `13287/2026/VINUNI/CC-AI20K`) 

## 🚀 Core Engineering Projects
| Project | Stack | Highlights |
|---|---|---|
| **[MoMo AgentShield](https://github.com/nhuY02/MoMo-AgentShield)** | Python, FastAPI, PostgreSQL 17, Docker Compose, Caddy 2, GitHub Actions, AWS EC2, React/TS | **🏆 Top 100 / 500+ teams (MoMo TechDay 2026)**; multi-job CI/CD with PostgreSQL service containers, OpenAPI contract checks & gated SSH auto-deploy to AWS EC2 (Ubuntu 24.04); least-privilege DB roles, Ed25519 signing, append-only SHA-256 audit hash-chain, WebAuthn, HTTP 429 rate limiting & HSTS/CSP hardening; E2E QA **9.53/10** with 6 security/reliability fixes |
| **[Electric Motorbike Platform (P-148)](https://github.com/nhuY02/P-148)** | Python, FastAPI, PostgreSQL, Alembic, Docker, GitHub Actions, LangGraph, React | Multi-stage non-root `Dockerfile` (`HEALTHCHECK`), operational `RUNBOOK.md`, interactive diagnostic CLI (`app.cli --offline`), automation scripts (`setup.sh`, `check_production_security.py`, `Makefile`), PR-gated CI (`ruff`, `pytest`), JWT/RBAC security & 57+ case offline eval suite |
| **[Number Search Game (1v1)](https://github.com/nhuY02/NumberSearchGame)** | Java 17, TCP Socket, Apache Maven, JavaFX 21, MySQL/MariaDB, JDBC, jBCrypt | 3-module Maven Client–Server architecture over raw TCP Sockets (`port 12345`) with custom Base64 UTF-8 protocol, heartbeat & disconnect handling, multi-threaded `ClientHandler`, 1v1 `MatchMaker` queue, and BCrypt auth |
| **[CoSuRe — Container Surveillance & Report](https://github.com/Vision-Now/CoSuRe)** | Python, ONNX Runtime, YOLO26 (`seg` + `cls`), RTSP / MediaMTX, OpenCV | Multi-stream Smart Gate system running 4 parallel camera streams with ROI Trigger (`< 0.3 ms`); two-stage ONNX pipeline (`YOLO26n-seg` + `YOLO26n-cls`, 16.5 MB total) detecting `dent`/`hole`/`rust` with `R%` severity & zone localization; **86.13% Test Top-1 accuracy** (2,366 deduplicated images, 70/20/10 split), **~15.7 FPS total on CPU**, structured JSONL handoff for backend/dashboard |

## 🧪 Computer Vision, AI & Security Labs
| Project | Description |
|---|---|
| **[2D Perception](https://github.com/nhuY02/Track04-Day18-2D-perception-detection-segmentation-keypoints)** | Detection, segmentation, and pose estimation; implemented IoU, NMS, and OKS from scratch; auto-labeling with YOLO + SAM 2.1; fine-tuned YOLO-pose |
| **[Multi-Object Tracking](https://github.com/nhuY02/K4-Track4-Day22-Tracking-Student)** | Compared ByteTrack, OC-SORT, BoT-SORT, StrongSORT, and DeepOCSORT on 5 video scenarios; evaluated with HOTA/MOTA/IDF1 |
| **[Kalman Filter Fusion](https://github.com/nhuY02/K4-Track4-Day5-TranThiNhuY-2A202602372)** | Kalman filter in NumPy, LiDAR + radar + camera fusion, sensor fault diagnosis with NIS |
| **[LiDAR–Camera Projection](https://github.com/nhuY02/TranThiNhuY-2A202602372-Track4-Day21)** | Projected point clouds onto images and analyzed calibration failure cases on KITTI / nuScenes |
| **[Sensor Fusion on Waymo](https://github.com/nhuY02/K4-L2L3-DAY23-TranThiNhuY-2A202602372-SensorFusion)** | 6D EKF tracker with Mahalanobis gating for LiDAR + camera vehicle tracking |
| **[RAG Chatbot & Eval Pipeline](https://github.com/nhuY02/K4-L3A-RAG-Pipeline-DaiDaiDi)** | Hybrid retrieval (dense + BM25 + RRF) with citations, LLM-as-a-Judge rubric & regression evaluation |

## 🛠️ Skills
![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white)
![Java](https://img.shields.io/badge/-Java_17-ED8B00?logo=openjdk&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/-GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![AWS](https://img.shields.io/badge/-AWS_EC2-232F3E?logo=amazonwebservices&logoColor=white)
![Linux](https://img.shields.io/badge/-Linux-FCC624?logo=linux&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Caddy](https://img.shields.io/badge/-Caddy_2-00ADD8?logo=caddy&logoColor=white)
![Git](https://img.shields.io/badge/-Git-F05032?logo=git&logoColor=white)
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/-OpenCV-5C3EE8?logo=opencv&logoColor=white)

## 🌐 Socials:
[![Facebook](https://img.shields.io/badge/Facebook-%231877F2.svg?logo=Facebook&logoColor=white)](https://facebook.com/YOUR_FACEBOOK_USERNAME)
[![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:tranthinhuy@codelor.io.vn)


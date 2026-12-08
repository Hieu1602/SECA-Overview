<p align="center">
  <img src="assets/logo.png" alt="Smart Elderly Care AI (SECA) Logo" width="110" />
</p>

<p align="center">
  <strong>CAPSTONE PROJECT 1 — TEAM C1SE.34 | DUY TAN UNIVERSITY (2026)</strong>
</p>

# Smart Elderly Care AI (SECA)

**System Overview, Architecture & Quick Start Guide**

A multi-sensor AI system for real-time fall detection, 24/7 vital signs monitoring, two-way clinical care coordination (Family – Doctor), and instant emergency alerts for the elderly—combining Edge AI Computing with AWS Cloud and Google Firebase.

> [!NOTE]
> Sensitive infrastructure endpoints (EC2 public IP, RDS hostname, S3 bucket name) have been redacted, and all specifications are synchronized with the A0 Capstone Poster.

---

## 1. Core Features

- **Privacy-First Fall Detection (Edge AI + Multi-Sensor Fusion):**
  - **Multimodal Inference:** Combines YOLOv8n-Pose (17-keypoint skeletal pose estimation), YAMNet (TFLite ambient audio classification), and wearable biometrics via a Decision Matrix to detect falls in < 0.6 s while minimizing false alarms.
  - **Zero Continuous Cloud Streaming:** All video and audio inference runs locally on the Edge Hub. Only 5-second encrypted incident clips (AES-256) are uploaded to a private AWS S3 bucket and accessed via time-limited Presigned URLs.
  - **Live View & Two-Way Talk:** Supports low-latency live viewing and two-way audio communication via WebRTC (`go2rtc`).
- **24/7 Vital Signs Monitoring & Arrhythmia Detection:**
  - **Continuous Tracking:** Monitors heart rate, SpO2, and daily steps from BLE smart wearables.
  - **Stateful Episode Detection:** Powered by a 4-tier Redis State Machine (`secai:lock/state/episodes/cooldown`) and PostgreSQL + TimescaleDB hypertables to detect recurring abnormal episodes with personalized thresholds.
- **Two-Way Healthcare Coordination (Family – Doctor):**
  - **Bidirectional Appointments:** Create, mutually confirm, reschedule/cancel with reasons, and manage recurring clinical visits.
  - **E-Prescriptions & Voice Reminders:** Digital prescriptions synced across mobile and web portals, paired with automated Vietnamese voice reminders played through the room speaker.
  - **Role-Based Medical Records (RBAC):** Secure electronic health logs shared seamlessly between caregivers and family doctors.
- **Real-Time Emergency Alerts & Auto-Escalation:**
  - **Instant Multi-Channel Alerts:** Delivers alerts in < 2 s over WebSocket (`/ws/alerts`, `/ws/vitals/{device_id}`) and high-priority Firebase Cloud Messaging (FCM).
  - **Auto-Escalation:** Automatically triggers an escalation alert/call if an emergency incident remains unacknowledged after 45 s.
- **Medical AI Assistant (RAG + Gemini):**
  - **Grounded Guidance:** Retrieval-Augmented Generation (RAG) grounded in curated medical guidelines and powered by Google Gemini (with medical safety disclaimers).
- **Three Synchronized Client Platforms:**
  - **Mobile App (`apps/mobile`):** React Native / Expo application for Family, Elderly (one-tap SOS & voice reminders), and Doctors.
  - **Doctor Web Portal (`apps/doctor-web`):** Clinical workspace for patient records, vital sign trends, and prescriptions.
  - **Web Admin Portal (`apps/web`):** System administration, RBAC policies, audit logs, and infrastructure monitoring.

---

## 2. System Architecture

End-to-End 4-Tier System Architecture

```text
          ┌───────────────────────────────────────────────────────────┐
          │                    1. APPLICATION LAYER                   │
          │  • Mobile App (Family · Doctor · Elderly)                 │
          │  • Web Portal (Doctor Web · Web Admin)                    │
          └─────────────────────────────┬─────────────────────────────┘
                                        │ HTTPS REST · WebSocket · FCM Push
                                        ▼
┌───────────────────────────────────────────────────────────────────────────────┐
│                      2. CLOUD LAYER — AWS & EXTERNAL SERVICES                 │
│  • AWS EC2 (Docker): FastAPI Backend · EMQX 5.6 Broker · Redis 7.2            │
│  • Database: PostgreSQL + TimescaleDB (Hypertables for vitals & EHR)          │
│  • Storage: AWS S3 Private Bucket (5 s evidence clips · AES-256)              │
│  • External: Firebase (Hosting, FCM Push) · eSMS (OTP) · RAG + Gemini         │
└───────────────────────────────────────┬───────────────────────────────────────┘
                                        │ MQTTS :8883 · HTTPS Clip · WebRTC
                                        ▼
          ┌───────────────────────────────────────────────────────────┐
          │             3. EDGE PROCESSING LAYER (LOCAL HUB)          │
          │  [Privacy Guard: No continuous video streaming to cloud]  │
          │  • YOLOv8n-Pose (17-keypoint pose) · YAMNet (TFLite)      │
          │  • Decision Matrix (Sensor Fusion) · go2rtc (WebRTC)      │
          └─────────────────────────────┬─────────────────────────────┘
                                        │ RTSP :554 · BLE GATT
                                        ▼
          ┌───────────────────────────────────────────────────────────┐
          │                      4. DEVICE LAYER                      │
          │  • IP Camera (RTSP) · Smart Wearable (HR · SpO2) · Mic    │
          └───────────────────────────────────────────────────────────┘
```

| Layer / Service | Technologies | Core Responsibilities |
| :--- | :--- | :--- |
| **Compute & Broker** | AWS EC2, Docker, FastAPI, EMQX, Redis 7.2 | REST APIs, real-time WebSockets, MQTTS telemetry ingestion, state machine & caching. |
| **Database** | PostgreSQL + TimescaleDB | Relational EHR data & high-frequency time-series vital signs storage. |
| **Media Storage** | AWS S3 (Private, AES-256) | Encrypted storage for 5-second fall evidence clips served via Presigned URLs. |
| **Edge AI Runtime** | YOLOv8n-Pose, YAMNet, go2rtc | On-premise multimodal fall inference & local WebRTC streaming. |
| **Client & Push** | React Native, React 18, Firebase Hosting & FCM | Cross-platform UIs and sub-2-second emergency push notifications. |

---

## 3. Project Structure

*Note: Full source code and internal engineering specifications (`ARCHITECTURE.md`, `DATABASE_SCHEMA.md`, `REDIS_ARCHITECTURE.md`) are hosted in the team's private repository.*

```text
Capstone1_C1SE34/
├── .github/workflows/deploy.yml   # Automated CI/CD pipeline (Firebase Hosting & AWS EC2)
├── docs/                          # System architecture, DB schema & Redis design docs
├── smart-elderly-care-ai/
│   ├── apps/
│   │   ├── mobile/                # Mobile App (React Native / Expo)
│   │   ├── web/                   # Web Admin Portal (React 18 + Vite + Tailwind CSS)
│   │   └── doctor-web/            # Doctor Web Portal (React 18 + Vite + Tailwind CSS)
│   ├── backend/                   # Cloud API (FastAPI, Python 3.11, SQLAlchemy)
│   ├── edge/                      # Edge AI Gateway (YOLOv8n-Pose, YAMNet, Sensor Fusion)
│   ├── docker-compose.yml         # Backend, Redis, EMQX & TimescaleDB services
│   └── .env.example               # Environment configuration template
├── start.bat / start.ps1          # One-command launcher for Windows
└── start.sh                       # One-command launcher for macOS / Linux
```

---

## 4. Quick Start & Installation

### 4.1. Prerequisites
- **Node.js:** `20.x` or higher & `npm`
- **Python:** `3.11+`
- **Docker:** Docker Engine & Docker Compose V2

### 4.2. Environment Setup
```bash
cd smart-elderly-care-ai
cp .env.example .env
# Configure DATABASE_URL, REDIS_PASSWORD, SECRET_KEY, AWS_*, LLM_API_KEY, and Firebase credentials
```

### 4.3. One-Command Startup
```bash
# Windows (PowerShell):
.\start.ps1 -Target all

# macOS / Linux:
chmod +x start.sh
./start.sh
```

### 4.4. Run Individual Services Manually
```bash
# 1. Docker Infrastructure & FastAPI Backend (:8000)
cd smart-elderly-care-ai
docker compose up -d timescaledb redis emqx backend
# API Docs: http://localhost:8000/docs | EMQX Dashboard: http://localhost:18083

# 2. Web Admin Portal (:3000) & Doctor Web Portal (:3001)
cd smart-elderly-care-ai/apps/web && npm install && npm run dev
cd smart-elderly-care-ai/apps/doctor-web && npm install && npm run dev

# 3. Mobile App (:8081)
cd smart-elderly-care-ai/apps/mobile && npm install && npx expo start

# 4. Edge AI Gateway
cd smart-elderly-care-ai/edge
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt && python src/main.py
```

---

## 5. Team Members (Team C1SE.34)

| No. | Full Name | Role & Responsibilities |
| :---: | :--- | :--- |
| 1 | **Duong Van Hieu** | Scrum Master / Team Leader — System Architecture, Cloud Backend & AI Integration |
| 2 | **Nguyen Huu Nghia** | Cloud Infrastructure (AWS EC2/S3, Firebase) & Backend Services |
| 3 | **Tran Van Duy** | Cross-Platform Mobile Application (React Native Expo) & UI/UX |
| 4 | **Ngo Le Vinh** | Edge AI Computing Module (YOLOv8n-Pose, YAMNet, Multi-Sensor Fusion) |
| 5 | **Phan Nguyen Giang My** | Web Admin Portal, Medical RAG Knowledge Base & System Documentation |

**Supervisor:** PhD. Huynh Ba Dieu | **Institution:** International School — Duy Tan University (2026)

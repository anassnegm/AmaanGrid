# AmaanGrid: Real-Time Driver Safety & Emergency Response Platform

> **Honors & Awards (AASTMT CCIT, Fall 2026)**
> - **Outstanding Project Award: Digital Innovation Category**
> - **Best Project Award: Designing Human Centered Software**
> - **Best Project Award: Project Management**

> **Live 1080p System Demo:** Watch the full unedited 1080p AmaanGrid Demo live on my portfolio: **[https://anas-negm.vercel.app](https://anas-negm.vercel.app/#projects)**  
> **Source Code Notice:** Source code for AmaanGrid is kept private in a shared team repository and is available for live technical walkthroughs during interviews.

---

## Overview
**AmaanGrid** is a 4-tier edge-to-cloud driver safety and emergency response monorepo governed by frozen **Pydantic v2** schema contracts (`shared/schemas.py`). A real-time cabin computer-vision engine monitors driver state and posts severe events to a directional geofencing **FastAPI** emergency backend, fanning out **WebSocket** alerts and cached Egyptian Arabic TTS guidance to an installable **React / MapLibre 3D HUD PWA** while streaming 60-second H.264 black-box packages to a **Flask / Gunicorn** forensics replay dashboard.

## Screenshots

| Speed-Adaptive 3D Geofencing HUD | Real-Time Hazard & Arabic Voice Alert |
| :---: | :---: |
| ![Speed-adaptive 3D MapLibre geofencing HUD](screenshots/01-speed-adaptive-geofencing-hud.jpg) | ![Real-time emergency collision and Arabic voice alert](screenshots/02-emergency-alert-arabic-voice.jpg) |
| *Dynamic protection radius scaling with speed (25s TTC cone + 3D HUD).* | *Automated HazMat/collision alert with live ETA, distance, and Arabic audio guidance.* |

| Cabin Computer Vision & EAR Triage | Black-Box Forensics Replay Dashboard |
| :---: | :---: |
| ![Real-time cabin driver monitoring CV HUD and EAR waveform](screenshots/03-driver-monitoring-cv-hud.jpg) | ![Black-box 60s forensics replay dashboard with telemetry](screenshots/04-blackbox-forensics-dashboard.jpg) |
| *Live OpenCV/MediaPipe/YOLOv8 cabin monitoring with EAR threshold tracking and Arabic voice triage.* | *Synced 60s H.264 MP4/JSON/CSV incident replay and telemetry timeline analytics.* |

## System Architecture

```mermaid
flowchart LR
    A["01 / Edge Vision Engine\nOpenCV · MediaPipe Face Mesh · YOLOv8n\n6-Class Triage & 60s Arabic Loop"]
    B["02 / FastAPI Emergency Backend\nRailway · Pydantic v2 Contracts\n25s TTC 3-Tier Directional Geofencing\n73 SHA-256 Cached Arabic TTS"]
    C["03 / 3D Mobile HUD PWA\nVercel · React 18 · Vite · MapLibre GL\nOSRM Routing · Bystander Roles\nJSON-Grounded First-Aid Q&A"]
    D["04 / Forensics & Benchmarks\nRailway · Flask · Gunicorn · Pandas\n60s H.264 MP4 / JSON / CSV Replay\nScikit-Learn ROC-AUC Suite"]

    A -->|"Non-blocking HTTP (shared/schemas.py)"| B
    B -->|"WebSockets Alert & TTS Fan-Out"| C
    B -->|"7-Column CSV + 60s Black-Box Package"| D
```

## Verified Benchmarks & Quality Proof
| Metric | Verified Result |
| :--- | :--- |
| **6-Class Cabin Classification Accuracy** | **83.89%** (`Normal`, `Drowsy`, `Distracted`, `Using Phone`, `Eating`, `Drinking`) |
| **Drowsy Detection F1-Score / Recall** | **0.9508 F1** (**96.67% recall**) |
| **EAR ROC-AUC** | **0.883** (`0.00` FPR at `EAR = 0.21`) |
| **Automated Test Suite** | **60/60 passing `pytest` tests** (`20` vision, `37` backend/geofencing/TTS, `3` analytics) |
| **HUD Layout Verification** | **0 px overlap** across `640×480` and `1280×720` |
| **Cached Arabic Audio Clips** | **73** pre-warmed SHA-256 disk-cached clips (`edge-tts` / ElevenLabs API) |
| **Cloud Infrastructure Cost** | **$0.00 USD** (Railway + Vercel) |

## Key Engineering Highlights
- **Real-Time Cabin Monitoring & Voice Triage:** EAR/blink and 3D head-pose tracking with wall-clock grace timers (`2.0s` to `3.5s`), cabin-only Egyptian Arabic coaching, and a 60-second local voice triage loop (`"تمام"` cancel) before external escalation.
- **Physics-Based Directional Geofencing:** 25-second Time-to-Collision speed-adaptive 3-tier geofencing (`250` to `1,000 m`, `600 m` HazMat floor) with opposite-lane suppression (`≥135°`) and `300 m` both-sides HazMat override.
- **Safety & Forensics:** Zero-hallucination JSON-grounded First-Aid Q&A (`fuel_fire`, `hypoglycemia`, `bleeding`), HTTP 403 anti-spoofed EMT Lane Clear, and 60-second black-box video/EAR timeline forensics replay.

## Tech Stack
`Python 3.11` · `FastAPI` · `Uvicorn` · `Pydantic v2` · `WebSockets` · `OpenCV` · `MediaPipe Face Mesh` · `Ultralytics YOLOv8n (PyTorch)` · `React 18` · `Vite` · `Tailwind CSS` · `React Router` · `MapLibre GL JS` · `Flask` · `Gunicorn` · `Pandas` · `Scikit-Learn` · `Matplotlib` · `Seaborn` · `ElevenLabs API` · `edge-tts` · `pytest` · `Railway` · `Vercel`

## Role & Contributions
**Anas Omar Negm** (*Project Manager & Lead Systems Engineer*): Built the `vision-engine/` CV pipeline, temporal smoothing, probabilistic risk fusion, 3-zone HUD, 60s cabin triage, and black-box recorder; developed the `analytics/` benchmark suite and Flask Replay Dashboard; integrated ElevenLabs Arabic TTS caching and MapLibre 3D updates; governed `shared/schemas.py` contracts and the 12-week CPM/WBS baseline.

---
**Contact:** `anasnegm7@gmail.com` · [Portfolio](https://anas-negm.vercel.app) · [LinkedIn](https://www.linkedin.com/in/anas-negm-691163349) · [GitHub](https://github.com/anassnegm)

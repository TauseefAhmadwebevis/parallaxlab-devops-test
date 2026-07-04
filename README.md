# 📦 Containerization Task – Nginx Reverse Proxy + Backend

## 📌 Project Overview

This project demonstrates a containerized application using Docker Compose where:

- A Python Flask backend returns: **"Hello from Backend"**
- An Nginx container acts as a **reverse proxy**
- Both services communicate using Docker Compose internal networking

---

## 🏗️ Architecture

Client (Browser)
        │
        ▼
http://localhost:8080
        │
        ▼
[Nginx Container]
        │ (Reverse Proxy)
        ▼
[Backend Container - Flask App on port 5000]
        │
        ▼
"Hello from Backend"

---

## ⚙️ How It Works (Networking Explained)

- Docker Compose creates a private internal network for all services.
- Services communicate using their **service names**.
- Backend service runs on port **5000 (internal only)**.
- Nginx listens on port **80 inside container** and is exposed on **8080 on host**.

Nginx forwards requests to:

http://backend:5000

Where:
- `backend` = Docker Compose service name
- `5000` = backend container port

This setup is called a **Reverse Proxy Architecture**.

---

## 🚀 How to Run

### 1. Clone repository
```bash
git clone https://github.com/TauseefAhmadwebevis/parallaxlab-devops-test.git
cd paralallax-devops-test

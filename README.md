# 🍪 Cookie Clicker – DevOps Project

## Overview

This project is a simple Cookie Clicker web game used as a **DevOps practice project**.

The goal is not just the game itself, but to demonstrate how to:

* Containerize an application using Docker
* Run it locally using Docker Compose
* Automate build & deployment using Jenkins

---

## Architecture

```text
Code → Docker → Docker Compose → Jenkins → Deployment
```

Flow:

1. Code is pushed to GitHub
2. Jenkins pulls the latest version
3. Jenkins builds a Docker image
4. Jenkins deploys a container automatically

---

## Tech Stack

* HTML / CSS / JavaScript (frontend app)
* Docker (containerization)
* Docker Compose (local multi-container setup)
* Nginx (serving the app)
* Jenkins (CI/CD pipeline)

---

## How to Run Locally (Docker)

### 1. Clone the repository

```bash
git clone https://github.com/Malhah/cookie-clicker.git
cd cookie-clicker
```

### 2. Run with Docker Compose

```bash
docker compose up --build
```

### 3. Open in browser

```text
http://localhost:8081
```

---

## Jenkins CI/CD Pipeline

The project includes a Jenkins pipeline that automates deployment.

### Pipeline Stages:

1. **Checkout** – Pull code from GitHub
2. **Build** – Build Docker image
3. **Stop Old Container** – Clean previous deployment
4. **Deploy** – Run new container

### After Jenkins Build:

```text
http://localhost:8082
```

========> Every build redeploys the latest version automatically <========

---

## Docker Setup

The app is served using **Nginx inside a container**.

### Key Points:

* Static frontend → no backend needed
* Nginx serves files from `/usr/share/nginx/html`
* Port mapping:

  * `8081` → manual Docker run
  * `8082` → Jenkins deployment

---

## Project Structure

```
cookie-clicker/
├── index.html
├── style.css
├── script.js
├── Dockerfile
├── docker-compose.yml
├── Jenkinsfile
└── nginx.conf
```

---

## What I Learned

* Difference between **building vs running containers**
* How Docker networking and ports work
* Why CI/CD pipelines automate real workflows
* Debugging real issues:

  * Port conflicts
  * Docker build failures
  * Jenkins branch issues
* Difference between:

  * Manual deployment
  * Automated deployment (Jenkins)

---

## Challenges

* Docker build errors (`npm ci`, missing dependencies)
* Port conflicts (8080 / 8081 / 8082)
* Jenkins pulling wrong branch (`master` vs `main`)
* Git permissions between different accounts

---

## Future Improvements

* Push Docker image to Docker Hub
* Add automated tests in pipeline
* Deploy to Kubernetes instead of Docker run
* Add monitoring (Prometheus / Grafana)

---

## 🎮 Game Info

Basic Cookie Clicker mechanics:

* Click to earn cookies
* Buy upgrades for passive income
* Auto-save every few seconds

Run without Docker:

```bash
open index.html
```

---

## Notes

This project focuses on **learning DevOps**, not game complexity.

The goal is to simulate a real pipeline:

> Build → Package → Deploy → Update

---

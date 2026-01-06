# Docker Containerization Assignment

This repository contains two simple containerized applications using Docker:

- Next.js Application
- FastAPI Application

Both applications are built using Dockerfiles and run successfully using Docker Desktop.

---

## Part 1: Next.js Docker

### Description
A simple Next.js application containerized with Docker for easy deployment and development.

### Commands Used
```bash
docker build -t nextjs-docker .
docker run -p 3000:3000 nextjs-docker
```

### Screenshots

![Next.js running on localhost](screenshots/nextjs-localhost.png)

![Docker Container (Next.js)](screenshots/nextjs-container.png)

![Docker Image (Next.js)](screenshots/nextjs-image.png)

---

## Part 2: FastAPI Docker

### Description
A simple FastAPI backend application containerized with Docker.

### Commands Used
```bash
docker build -t fastapi-docker .
docker run -p 8000:8000 fastapi-docker
```

### Screenshots

![FastAPI running on localhost](screenshots/fastapi-localhost.png)

![Docker Container (FastAPI)](screenshots/fastapi-container.png)

![Docker Image (FastAPI)](screenshots/fastapi-image.png)

---

## Tools & Technologies Used
- Docker & Docker Desktop
- Next.js (Node.js)
- FastAPI (Python)
- Git & GitHub

---

## Author
Huriya Syed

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
# Build the Docker image
docker build -t nextjs-docker .

# Run the container
docker run -p 3000:3000 nextjs-docker

Screenshots
Next.js running on localhost
![Next.js Localhost](screenshots/nextjs-localhost.png)

Docker Container (Next.js)
![Next.js Docker-Container](screenshots/nextjs-container.png)

Docker Image (Next.js)
![Next.js Docker-Image](screenshots/nextjs-image.png)

Part 2: FastAPI Docker
Description
A simple FastAPI backend application containerized with Docker.
Commands Used
Bash# Build the Docker image
docker build -t fastapi-docker .

# Run the container
docker run -p 8000:8000 fastapi-docker

Screenshots
FastAPI running on localhost
![Fast-API Localhost](screenshots/fastapi-localhost.png)

Docker Container (FastAPI)
![Fast-API Docker-Container](screenshots/fastapi-container.png)

Docker Image (FastAPI)
![Fast-API Docker-Image](screenshots/fastapi-image.png)

Tools & Technologies Used

Docker & Docker Desktop
Next.js (Node.js)
FastAPI (Python)
Git & GitHub

Author
Huriya Syed
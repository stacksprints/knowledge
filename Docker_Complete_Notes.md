# Docker Complete Notes — Beginner to Advanced

---

## Table of Contents

1. [Introduction to Docker](#1-introduction-to-docker)
2. [Installation and Setup](#2-installation-and-setup)
3. [Docker Architecture](#3-docker-architecture)
4. [Docker Images](#4-docker-images)
5. [Docker Containers](#5-docker-containers)
6. [Dockerfile](#6-dockerfile)
7. [Docker Volumes](#7-docker-volumes)
8. [Docker Networks](#8-docker-networks)
9. [Docker Compose](#9-docker-compose)
10. [Docker Registry](#10-docker-registry)
11. [Multi-Stage Builds](#11-multi-stage-builds)
12. [Docker Swarm](#12-docker-swarm)
13. [Docker Security](#13-docker-security)
14. [Docker Monitoring and Logging](#14-docker-monitoring-and-logging)
15. [Docker Objects Reference](#15-docker-objects-reference)
16. [Best Practices](#16-best-practices)
17. [Sample Use Cases and Scenarios](#17-sample-use-cases-and-scenarios)
18. [Questions and Answers](#18-questions-and-answers)

---

## 1. Introduction to Docker

### What is Docker?

Docker is an open-source **containerization platform** that packages applications and their dependencies into lightweight, portable **containers**. Containers run consistently across any environment — developer laptop, staging, or production.

### Containers vs Virtual Machines

```
Virtual Machines                        Containers
┌─────────────────────────┐            ┌─────────────────────────┐
│  App A  │  App B        │            │  App A  │  App B        │
├─────────┼───────────────┤            ├─────────┼───────────────┤
│  Libs   │  Libs         │            │  Libs   │  Libs         │
├─────────┼───────────────┤            ├─────────┴───────────────┤
│  OS     │  OS           │            │     Docker Engine       │
├─────────┴───────────────┤            ├─────────────────────────┤
│    Hypervisor           │            │      Host OS            │
├─────────────────────────┤            ├─────────────────────────┤
│    Hardware             │            │      Hardware           │
└─────────────────────────┘            └─────────────────────────┘
   Heavy (~GBs), slow boot                Light (~MBs), fast boot
   Full OS per VM                         Shared kernel
```

| Feature | Containers | Virtual Machines |
|---|---|---|
| **Boot time** | Seconds | Minutes |
| **Size** | MBs | GBs |
| **Isolation** | Process-level | Full OS-level |
| **Kernel** | Shared (host) | Own kernel |
| **Portability** | Excellent | Good |
| **Overhead** | Low | High |
| **Use case** | Microservices, CI/CD | Full OS isolation, legacy apps |

### Core Concepts

| Concept | Description |
|---|---|
| **Image** | Read-only template/blueprint for creating containers |
| **Container** | Running instance of an image |
| **Dockerfile** | Text file with instructions to build an image |
| **Layer** | Each instruction in a Dockerfile creates a layer (cached) |
| **Volume** | Persistent data storage for containers |
| **Network** | Communication layer between containers |
| **Registry** | Storage for Docker images (Docker Hub, ECR, GCR) |
| **Compose** | Tool to define and run multi-container apps |
| **Swarm** | Docker's native container orchestration |

### Docker Benefits

- **Consistency** — "Works on my machine" problem solved
- **Isolation** — Each app runs in its own environment
- **Speed** — Fast start times vs VMs
- **Portability** — Run anywhere Docker is installed
- **Scalability** — Easily scale containers horizontally
- **Efficiency** — Better resource utilization than VMs
- **DevOps** — Bridges dev and ops with identical environments

---

## 2. Installation and Setup

### Install Docker Engine (Linux — Ubuntu)

```bash
# Remove old versions
sudo apt remove docker docker-engine docker.io containerd runc

# Install dependencies
sudo apt update
sudo apt install -y ca-certificates curl gnupg lsb-release

# Add Docker GPG key
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Add Docker repository
echo "deb [arch=$(dpkg --print-architecture) \
  signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin

# Add user to docker group (no sudo needed)
sudo usermod -aG docker $USER
newgrp docker

# Verify
docker --version
docker compose version
```

### Install on CentOS/RHEL

```bash
sudo dnf remove docker docker-client docker-client-latest \
  docker-common docker-latest docker-engine

sudo dnf install -y yum-utils
sudo yum-config-manager --add-repo \
  https://download.docker.com/linux/centos/docker-ce.repo

sudo dnf install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin

sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER
```

### Post-Install Verification

```bash
# Check version
docker version
docker info

# Run hello-world
docker run hello-world

# Check Docker daemon status
sudo systemctl status docker

# Docker system info
docker system info

# Docker disk usage
docker system df
```

### Docker Desktop (Windows/macOS)

- Download from [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)
- Includes Docker Engine, CLI, Compose, Buildx, and Kubernetes
- Uses a lightweight VM (WSL2 on Windows, HyperKit on macOS)

---

## 3. Docker Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                     Docker Client (CLI)                       │
│   docker build │ docker run │ docker pull │ docker push       │
└────────────────────────────┬─────────────────────────────────┘
                             │ REST API
┌────────────────────────────▼─────────────────────────────────┐
│                   Docker Daemon (dockerd)                      │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │   Images     │  │  Containers  │  │   Networks       │   │
│  └──────────────┘  └──────────────┘  └──────────────────┘   │
│  ┌──────────────┐  ┌──────────────┐                          │
│  │   Volumes    │  │   Plugins    │                          │
│  └──────────────┘  └──────────────┘                          │
│                                                              │
│            containerd → runc (OCI runtime)                   │
└──────────────────────────────────────────────────────────────┘
                             │
            ┌────────────────▼────────────────┐
            │         Registry                 │
            │  (Docker Hub / ECR / GCR / ACR)  │
            └──────────────────────────────────┘
```

### Component Breakdown

| Component | Role |
|---|---|
| **Docker Client** | CLI tool (`docker`) that sends commands to the daemon via REST API |
| **Docker Daemon** (`dockerd`) | Background service managing images, containers, networks, volumes |
| **containerd** | High-level container runtime — manages container lifecycle |
| **runc** | Low-level OCI runtime — creates and runs containers |
| **Docker Registry** | Stores and distributes Docker images |
| **Docker Objects** | Images, containers, networks, volumes, configs, secrets |

### Image Layers

```
Image Layer Stack (read-only)
┌─────────────────────────────┐
│  Layer 4: COPY app.py /app  │  ← your code
├─────────────────────────────┤
│  Layer 3: RUN pip install   │  ← dependencies
├─────────────────────────────┤
│  Layer 2: COPY requirements │  ← requirements file
├─────────────────────────────┤
│  Layer 1: FROM python:3.11  │  ← base image
└─────────────────────────────┘

Container (adds writable layer on top)
┌─────────────────────────────┐
│  Container Layer (R/W)      │  ← all writes go here
├─────────────────────────────┤
│  Image Layers (read-only)   │
└─────────────────────────────┘
```

**Union File System** (OverlayFS) merges all layers into a single view. Layers are **cached** and **shared** between images.

---

## 4. Docker Images

### Image Commands

```bash
# Pull image from registry
docker pull nginx
docker pull nginx:1.24
docker pull nginx:alpine
docker pull ubuntu:22.04

# List local images
docker images
docker image ls
docker image ls --all                  # Include intermediate
docker image ls --filter "dangling=true"  # Untagged images

# Inspect image details
docker image inspect nginx
docker image inspect nginx --format '{{.Config.Cmd}}'
docker image inspect nginx --format '{{json .Config}}'

# Image history (layers)
docker image history nginx
docker image history nginx --no-trunc

# Tag an image
docker tag nginx:latest myrepo/nginx:v1.0
docker tag abc123def456 myrepo/myapp:latest

# Remove image
docker image rm nginx
docker rmi nginx:1.24
docker rmi $(docker images -q)         # Remove all images

# Remove dangling images
docker image prune
docker image prune -a                  # Remove all unused images

# Save image to tar
docker save -o nginx.tar nginx:latest
docker save nginx:latest | gzip > nginx.tar.gz

# Load image from tar
docker load -i nginx.tar
docker load < nginx.tar.gz

# Build image from Dockerfile
docker build -t myapp:1.0 .
docker build -t myapp:1.0 -f Dockerfile.prod .
docker build -t myapp:1.0 --no-cache .
docker build -t myapp:1.0 --build-arg VERSION=1.5 .

# Search Docker Hub
docker search nginx
docker search --filter is-official=true python
```

### Image Naming Convention

```
registry/repository:tag

Examples:
  nginx                         → docker.io/library/nginx:latest
  nginx:1.24                    → docker.io/library/nginx:1.24
  ubuntu:22.04                  → docker.io/library/ubuntu:22.04
  myuser/myapp:v1.0             → docker.io/myuser/myapp:v1.0
  gcr.io/myproject/myapp:1.0    → Google Container Registry
  123456.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0  → AWS ECR
```

### Popular Base Images

```bash
# Minimal images (prefer for production)
scratch          # Empty image — for statically compiled binaries
alpine:3.19      # ~5MB — minimal Linux
distroless       # No shell/package manager — Google's minimal images
busybox          # ~1MB — tiny utilities

# Standard images
ubuntu:22.04
debian:bookworm-slim
centos:stream9
amazonlinux:2023

# Language runtimes
python:3.12-slim
node:20-alpine
openjdk:21-jdk-slim
golang:1.22-alpine
ruby:3.3-slim
php:8.3-fpm-alpine
rust:1.77-slim

# Web servers
nginx:alpine
httpd:alpine          # Apache

# Databases
postgres:16-alpine
mysql:8.0
redis:7-alpine
mongodb/mongodb-community-server:latest
```

---

## 5. Docker Containers

### Container Lifecycle

```
         docker create
              │
         ┌───▼────┐
         │Created │
         └───┬────┘
     docker start│
         ┌───▼────┐       docker stop/kill
         │Running │──────────────────────→ ┌────────┐
         └───┬────┘                         │Stopped │
     docker pause│◄── docker unpause        └───┬────┘
         ┌───▼────┐                         docker start│
         │Paused  │                              (back to running)
         └────────┘
```

### Container Commands

```bash
# ─── Create and Run ─────────────────────────────────────

# Run container (pull + create + start)
docker run nginx

# Run in background (detached)
docker run -d nginx

# Run with name
docker run -d --name webserver nginx

# Run with port mapping
docker run -d -p 8080:80 nginx             # host:container
docker run -d -p 127.0.0.1:8080:80 nginx  # bind to localhost only

# Run with environment variables
docker run -d -e APP_ENV=production -e DB_HOST=db nginx

# Run with .env file
docker run -d --env-file .env nginx

# Run interactive with terminal
docker run -it ubuntu:22.04 /bin/bash
docker run -it --rm python:3.12 python3   # --rm removes after exit

# Run with volume mount
docker run -d -v /host/path:/container/path nginx
docker run -d -v myvolume:/data nginx
docker run -d --mount type=bind,source=/host,target=/container nginx

# Run with memory and CPU limits
docker run -d --memory="512m" --cpus="1.5" nginx
docker run -d --memory-reservation="256m" --memory="512m" nginx

# Run with restart policy
docker run -d --restart always nginx
docker run -d --restart unless-stopped nginx
docker run -d --restart on-failure:3 nginx

# Run with network
docker run -d --network mynetwork nginx

# Run with custom hostname
docker run -d --hostname web01 nginx

# Run and remove after exit
docker run --rm -it ubuntu:22.04 bash

# ─── Manage Containers ──────────────────────────────────

# List running containers
docker ps
docker container ls

# List all containers (including stopped)
docker ps -a
docker container ls -a

# List only container IDs
docker ps -q

# Stop container (SIGTERM → SIGKILL after 10s)
docker stop webserver
docker stop -t 30 webserver    # Wait 30s before kill

# Kill container (SIGKILL immediately)
docker kill webserver

# Start stopped container
docker start webserver

# Restart container
docker restart webserver

# Pause/Unpause container
docker pause webserver
docker unpause webserver

# Remove container
docker rm webserver
docker rm -f webserver         # Force remove running container
docker rm $(docker ps -aq)     # Remove all stopped containers
docker container prune         # Remove all stopped containers

# ─── Inspect and Monitor ────────────────────────────────

# View container details
docker inspect webserver
docker inspect --format '{{.NetworkSettings.IPAddress}}' webserver
docker inspect --format '{{.State.Status}}' webserver
docker inspect --format '{{json .HostConfig}}' webserver

# View logs
docker logs webserver
docker logs -f webserver          # Follow logs (live)
docker logs --tail 100 webserver  # Last 100 lines
docker logs --since 1h webserver  # Logs from last 1 hour
docker logs --timestamps webserver

# Resource usage
docker stats
docker stats webserver            # Single container
docker stats --no-stream         # One-time snapshot

# Processes in container
docker top webserver

# Container resource usage details
docker container stats --format \
  "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"

# ─── Execute in Container ───────────────────────────────

# Execute command in running container
docker exec webserver ls /etc/nginx
docker exec -it webserver /bin/bash
docker exec -it webserver sh       # Smaller images without bash
docker exec -u root webserver id   # Run as specific user

# Copy files to/from container
docker cp ./local/file.conf webserver:/etc/nginx/conf.d/
docker cp webserver:/etc/nginx/nginx.conf ./backup/

# Diff — see changes in container filesystem
docker diff webserver
# A = Added, C = Changed, D = Deleted

# Commit container to image
docker commit webserver myimage:modified

# Export container as tar
docker export webserver > webserver.tar

# Import tar as image
docker import webserver.tar myimage:imported
```

### Restart Policies

| Policy | Behavior |
|---|---|
| `no` | Never restart (default) |
| `on-failure[:n]` | Restart only on non-zero exit, optional max retry count |
| `always` | Always restart; also starts on daemon restart |
| `unless-stopped` | Always restart unless manually stopped |

---

## 6. Dockerfile

### Dockerfile Instruction Reference

```dockerfile
# ─── FROM ──────────────────────────────────────────────
# Base image — must be first instruction
FROM ubuntu:22.04
FROM python:3.12-slim AS builder    # Named stage for multi-stage

# ─── LABEL ─────────────────────────────────────────────
# Metadata (replaces deprecated MAINTAINER)
LABEL maintainer="team@example.com"
LABEL version="1.0"
LABEL description="My Application"

# ─── ARG ───────────────────────────────────────────────
# Build-time variable (not available at runtime)
ARG APP_VERSION=1.0
ARG BUILD_DATE
# Usage: docker build --build-arg APP_VERSION=2.0 .

# ─── ENV ───────────────────────────────────────────────
# Environment variable (available at runtime)
ENV APP_ENV=production
ENV APP_PORT=8080
ENV PATH="/opt/app/bin:${PATH}"

# ─── WORKDIR ───────────────────────────────────────────
# Set working directory (creates if not exists)
WORKDIR /app
WORKDIR /opt/myapp    # Absolute path preferred

# ─── RUN ───────────────────────────────────────────────
# Execute command during build (creates new layer)
# Shell form
RUN apt-get update && apt-get install -y curl

# Exec form (preferred — no shell interpretation)
RUN ["apt-get", "install", "-y", "nginx"]

# Best practice: chain commands to reduce layers
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
       curl \
       nginx \
       python3 \
    && rm -rf /var/lib/apt/lists/*

# ─── COPY ──────────────────────────────────────────────
# Copy files from build context into image
COPY requirements.txt .
COPY . .
COPY src/ /app/src/
COPY --chown=appuser:appuser . .    # Set ownership
COPY --from=builder /app/dist .    # Copy from another stage

# ─── ADD ───────────────────────────────────────────────
# Like COPY but also handles URLs and tar auto-extraction
# Prefer COPY unless you need ADD's special features
ADD https://example.com/file.tar.gz /tmp/
ADD archive.tar.gz /opt/               # Auto-extracts

# ─── EXPOSE ────────────────────────────────────────────
# Document which port the container listens on (does NOT publish)
EXPOSE 80
EXPOSE 8080/tcp
EXPOSE 5353/udp

# ─── VOLUME ────────────────────────────────────────────
# Create mount point for external volume
VOLUME ["/data"]
VOLUME /var/log/app

# ─── USER ──────────────────────────────────────────────
# Set user for subsequent RUN, CMD, ENTRYPOINT
RUN groupadd -r appgroup && useradd -r -g appgroup appuser
USER appuser
USER 1001:1001     # UID:GID format

# ─── CMD ───────────────────────────────────────────────
# Default command when container starts (can be overridden)
CMD ["nginx", "-g", "daemon off;"]
CMD ["python3", "app.py"]
CMD ["node", "server.js"]
# Only last CMD in Dockerfile takes effect

# ─── ENTRYPOINT ────────────────────────────────────────
# Container's main executable (harder to override)
ENTRYPOINT ["python3"]
CMD ["app.py"]      # Default argument to ENTRYPOINT
# docker run myimage script.py   → runs python3 script.py

# ─── HEALTHCHECK ───────────────────────────────────────
# How Docker tests if container is healthy
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD curl -f http://localhost/health || exit 1

HEALTHCHECK NONE    # Disable inherited healthcheck

# ─── SHELL ─────────────────────────────────────────────
# Override default shell for RUN/CMD/ENTRYPOINT shell form
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# ─── STOPSIGNAL ────────────────────────────────────────
# Signal to stop container (default: SIGTERM)
STOPSIGNAL SIGQUIT

# ─── ONBUILD ───────────────────────────────────────────
# Triggers when image is used as base in another Dockerfile
ONBUILD COPY . /app
ONBUILD RUN pip install -r requirements.txt
```

### CMD vs ENTRYPOINT

| | CMD | ENTRYPOINT |
|---|---|---|
| **Override** | Easily overridden by `docker run` args | Needs `--entrypoint` flag to override |
| **Purpose** | Default arguments | Main executable |
| **Use together** | CMD provides default args to ENTRYPOINT | |

```dockerfile
# Pattern 1: CMD only
CMD ["nginx", "-g", "daemon off;"]
# docker run myimage               → runs nginx
# docker run myimage /bin/bash     → runs /bin/bash (override)

# Pattern 2: ENTRYPOINT + CMD
ENTRYPOINT ["python3"]
CMD ["app.py"]
# docker run myimage               → runs python3 app.py
# docker run myimage test.py       → runs python3 test.py
# docker run --entrypoint bash myimage  → runs bash (full override)

# Pattern 3: ENTRYPOINT only
ENTRYPOINT ["nginx", "-g", "daemon off;"]
# docker run myimage               → runs nginx (always)
```

### .dockerignore

```
# .dockerignore — prevent files from being sent to build context

# Version control
.git
.gitignore
.svn

# Dependencies (rebuilt during build)
node_modules/
vendor/
venv/
__pycache__/
*.pyc

# Build outputs
dist/
build/
target/
*.egg-info/

# Secrets and local config
.env
.env.*
*.key
*.pem
secrets/

# Test files
tests/
test/
*.test.js
*.spec.js

# Documentation
docs/
*.md

# Docker files themselves
Dockerfile*
docker-compose*.yml

# IDE files
.idea/
.vscode/
*.swp

# OS files
.DS_Store
Thumbs.db
```

### Sample Dockerfiles

#### Python Flask Application

```dockerfile
# Dockerfile
FROM python:3.12-slim

# Set environment variables
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

# Create non-root user
RUN groupadd -r appgroup && useradd -r -g appgroup -m appuser

WORKDIR /app

# Install dependencies first (layer caching)
COPY requirements.txt .
RUN pip install --upgrade pip \
    && pip install -r requirements.txt

# Copy application code
COPY --chown=appuser:appgroup . .

# Switch to non-root user
USER appuser

EXPOSE 5000

HEALTHCHECK --interval=30s --timeout=10s --retries=3 \
  CMD curl -f http://localhost:5000/health || exit 1

CMD ["python3", "-m", "flask", "run", "--host=0.0.0.0", "--port=5000"]
```

#### Node.js Application

```dockerfile
# Dockerfile
FROM node:20-alpine

# Set working directory
WORKDIR /app

# Create non-root user
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production \
    && npm cache clean --force

# Copy application
COPY --chown=appuser:appgroup . .

# Switch to non-root
USER appuser

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget -qO- http://localhost:3000/health || exit 1

CMD ["node", "server.js"]
```

#### Nginx Static Site

```dockerfile
# Dockerfile
FROM node:20-alpine AS build

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM nginx:alpine AS production

# Copy custom nginx config
COPY nginx.conf /etc/nginx/nginx.conf

# Copy built static files
COPY --from=build /app/dist /usr/share/nginx/html

# Create non-root user and adjust permissions
RUN chown -R nginx:nginx /usr/share/nginx/html \
    && chmod -R 755 /usr/share/nginx/html

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost/ || exit 1

CMD ["nginx", "-g", "daemon off;"]
```

#### Java Spring Boot Application

```dockerfile
# Dockerfile
FROM eclipse-temurin:21-jdk-alpine AS build

WORKDIR /app
COPY mvnw .
COPY .mvn .mvn
COPY pom.xml .

# Download dependencies
RUN ./mvnw dependency:go-offline -B

# Build application
COPY src ./src
RUN ./mvnw package -DskipTests -B

# Production stage
FROM eclipse-temurin:21-jre-alpine AS production

# Install security updates
RUN apk update && apk upgrade && rm -rf /var/cache/apk/*

# Create non-root user
RUN addgroup -S spring && adduser -S spring -G spring

WORKDIR /app

# Copy JAR from build stage
COPY --from=build --chown=spring:spring /app/target/*.jar app.jar

USER spring

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=10s --start-period=30s --retries=3 \
  CMD wget -qO- http://localhost:8080/actuator/health || exit 1

ENTRYPOINT ["java"]
CMD ["-jar", "app.jar"]
```

#### Go Application (Minimal)

```dockerfile
# Dockerfile
FROM golang:1.22-alpine AS build

WORKDIR /app

# Download dependencies
COPY go.mod go.sum ./
RUN go mod download

# Build binary
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-w -s" -o myapp .

# Minimal production image
FROM scratch AS production

# Copy CA certificates for HTTPS
COPY --from=build /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/

# Copy binary
COPY --from=build /app/myapp /myapp

EXPOSE 8080

ENTRYPOINT ["/myapp"]
```

---

## 7. Docker Volumes

### Why Volumes?

Containers are **ephemeral** — data written inside a container is lost when the container is removed. Volumes provide **persistent storage** that outlives containers.

### Volume Types

```
┌─────────────────────────────────────────────────────────┐
│                      Container                           │
│  ┌─────────────────────────────────────────────────┐    │
│  │           Container Filesystem                   │    │
│  │                                                  │    │
│  │  /data ──────────────────────────── Volume      │    │
│  │  /config ─────────────────────────── Bind Mount │    │
│  │  /tmp ────────────────────────────── tmpfs       │    │
│  └──────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘

Volume     → Managed by Docker (/var/lib/docker/volumes/)
Bind Mount → Maps to specific host filesystem path
tmpfs      → In-memory only (lost on stop)
```

| Type | Managed By | Use Case |
|---|---|---|
| **Named Volume** | Docker | Databases, persistent app data |
| **Bind Mount** | Host OS | Development (live code sync) |
| **tmpfs** | Memory | Secrets, temporary data |

### Volume Commands

```bash
# Create a named volume
docker volume create mydata
docker volume create --driver local mydata
docker volume create --opt type=nfs \
  --opt o=addr=192.168.1.100,rw \
  --opt device=:/path/on/nfs \
  nfsvolume

# List volumes
docker volume ls
docker volume ls --filter "dangling=true"

# Inspect volume
docker volume inspect mydata

# Remove volume
docker volume rm mydata
docker volume prune              # Remove all unused volumes
docker volume prune -a           # Remove all volumes

# Run container with named volume
docker run -d \
  --name postgres \
  -v pgdata:/var/lib/postgresql/data \
  postgres:16

# Run with bind mount
docker run -d \
  --name webapp \
  -v /host/code:/app \
  -v /host/logs:/app/logs \
  myapp

# Run with --mount (explicit, verbose syntax)
docker run -d \
  --name postgres \
  --mount type=volume,source=pgdata,target=/var/lib/postgresql/data \
  postgres:16

docker run -d \
  --name webapp \
  --mount type=bind,source=$(pwd),target=/app,readonly \
  myapp

# Read-only mount
docker run -d \
  -v /host/config:/app/config:ro \
  myapp

# tmpfs mount (in-memory)
docker run -d \
  --mount type=tmpfs,destination=/tmp,tmpfs-size=100m \
  myapp

# Backup a volume
docker run --rm \
  -v pgdata:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/pgdata-backup.tar.gz -C /data .

# Restore a volume
docker run --rm \
  -v pgdata:/data \
  -v $(pwd):/backup \
  alpine sh -c "cd /data && tar xzf /backup/pgdata-backup.tar.gz"
```

### Volume in Dockerfile

```dockerfile
# Declare volume mount point
VOLUME ["/var/lib/mysql"]
VOLUME /app/data

# Docker will create anonymous volume at this path if not specified at run
```

---

## 8. Docker Networks

### Network Types

| Driver | Description | Use Case |
|---|---|---|
| `bridge` | Default. Isolated network on host. NAT to outside | Single-host container communication |
| `host` | Container shares host network namespace | Performance-critical apps, no port mapping needed |
| `none` | No network interface except loopback | Completely isolated containers |
| `overlay` | Multi-host network (Swarm) | Distributed apps across multiple hosts |
| `macvlan` | Container gets its own MAC/IP on network | Legacy apps needing direct network access |
| `ipvlan` | Similar to macvlan, L2/L3 modes | Fine-grained network control |

### Network Commands

```bash
# List networks
docker network ls

# Inspect network
docker network inspect bridge
docker network inspect mynetwork --format '{{json .Containers}}'

# Create network
docker network create mynetwork
docker network create --driver bridge mynetwork
docker network create --subnet 172.20.0.0/16 --gateway 172.20.0.1 mynetwork
docker network create \
  --driver bridge \
  --subnet 172.20.0.0/16 \
  --ip-range 172.20.10.0/24 \
  --gateway 172.20.10.1 \
  --opt "com.docker.network.bridge.name"="docker1" \
  mynetwork

# Remove network
docker network rm mynetwork
docker network prune                 # Remove unused networks

# Connect container to network
docker network connect mynetwork webserver
docker network connect --ip 172.20.0.10 mynetwork webserver
docker network connect --alias web mynetwork webserver

# Disconnect from network
docker network disconnect mynetwork webserver

# Run container in specific network
docker run -d --network mynetwork nginx

# Run with static IP
docker run -d --network mynetwork --ip 172.20.0.10 nginx
```

### Container DNS Resolution

```bash
# Containers on same user-defined bridge network
# can communicate by container name (DNS)

docker network create appnet

docker run -d --name db --network appnet postgres:16
docker run -d --name app --network appnet \
  -e DB_HOST=db \        # Use container name as hostname!
  myapp

# Verify DNS
docker exec app ping db
docker exec app nslookup db
```

### Host Network Mode

```bash
# Container shares host network (no isolation, no port mapping)
docker run -d --network host nginx
# Nginx listens on host's port 80 directly

# Verify
netstat -tlnp | grep 80
```

### Network Diagram (Multi-Container)

```
┌─────────────────────────────────────────────────────┐
│                    appnet (172.20.0.0/16)             │
│                                                     │
│  ┌──────────────┐    ┌──────────────┐               │
│  │  nginx       │    │  flask-app   │               │
│  │  172.20.0.2  │───►│  172.20.0.3  │               │
│  └──────────────┘    └──────┬───────┘               │
│                             │                       │
│                      ┌──────▼───────┐               │
│                      │  postgres    │               │
│                      │  172.20.0.4  │               │
│                      └──────────────┘               │
└─────────────────────────────────────────────────────┘
```

---

## 9. Docker Compose

### What is Docker Compose?

Docker Compose is a tool for defining and running **multi-container** Docker applications using a single `docker-compose.yml` (or `compose.yml`) file.

### Compose File Structure

```yaml
# docker-compose.yml
version: "3.9"           # Compose file format version

services:                # Define each container
  web:                   # Service name
    image: nginx:alpine
    ...
  db:
    image: postgres:16
    ...

volumes:                 # Named volumes
  pgdata:

networks:                # Custom networks
  appnet:

configs:                 # Configs (Swarm mode)
secrets:                 # Secrets (Swarm mode)
```

### Compose Commands

```bash
# Start services (in background)
docker compose up -d
docker compose up -d --build       # Rebuild images first
docker compose up -d --force-recreate  # Recreate all containers

# Start specific service
docker compose up -d web

# Stop services
docker compose down
docker compose down -v             # Also remove volumes
docker compose down --rmi all      # Also remove images

# Stop without removing
docker compose stop
docker compose stop web

# Start stopped services
docker compose start

# Restart services
docker compose restart
docker compose restart web

# View logs
docker compose logs
docker compose logs -f             # Follow
docker compose logs -f web         # Specific service
docker compose logs --tail=50 web

# List containers
docker compose ps
docker compose ps -a               # All including stopped

# Execute command in service
docker compose exec web bash
docker compose exec db psql -U postgres

# Run one-off command (new container)
docker compose run --rm web python manage.py migrate
docker compose run --rm web flask db upgrade

# View processes
docker compose top

# Build images
docker compose build
docker compose build --no-cache web
docker compose build --parallel

# Pull latest images
docker compose pull

# Scale service
docker compose up -d --scale web=3

# Config validation
docker compose config
docker compose config --quiet

# View environment variables
docker compose run --rm web env
```

### Complete Web Application Example

```yaml
# docker-compose.yml
version: "3.9"

services:

  # ─── Nginx Reverse Proxy ────────────────────────────
  nginx:
    image: nginx:alpine
    container_name: nginx_proxy
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - static_files:/usr/share/nginx/html/static:ro
      - ./ssl:/etc/nginx/ssl:ro
    depends_on:
      web:
        condition: service_healthy
    networks:
      - frontend
    restart: unless-stopped
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  # ─── Web Application ────────────────────────────────
  web:
    build:
      context: .
      dockerfile: Dockerfile
      args:
        APP_VERSION: ${APP_VERSION:-latest}
    container_name: flask_app
    expose:
      - "5000"
    environment:
      - FLASK_ENV=${FLASK_ENV:-production}
      - DATABASE_URL=postgresql://appuser:${DB_PASSWORD}@db:5432/appdb
      - REDIS_URL=redis://redis:6379/0
      - SECRET_KEY=${SECRET_KEY}
    env_file:
      - .env
    volumes:
      - static_files:/app/static
      - media_files:/app/media
      - ./logs:/app/logs
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - frontend
      - backend
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 30s
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
        reservations:
          cpus: "0.25"
          memory: 128M

  # ─── Celery Worker ──────────────────────────────────
  worker:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: celery_worker
    command: celery -A app.celery worker --loglevel=info --concurrency=4
    environment:
      - DATABASE_URL=postgresql://appuser:${DB_PASSWORD}@db:5432/appdb
      - REDIS_URL=redis://redis:6379/0
    env_file:
      - .env
    volumes:
      - media_files:/app/media
      - ./logs:/app/logs
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - backend
    restart: unless-stopped

  # ─── PostgreSQL Database ────────────────────────────
  db:
    image: postgres:16-alpine
    container_name: postgres_db
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      PGDATA: /var/lib/postgresql/data/pgdata
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./db/init:/docker-entrypoint-initdb.d:ro
    networks:
      - backend
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d appdb"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s

  # ─── Redis Cache ────────────────────────────────────
  redis:
    image: redis:7-alpine
    container_name: redis_cache
    command: redis-server --appendonly yes --requirepass ${REDIS_PASSWORD}
    volumes:
      - redisdata:/data
    networks:
      - backend
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "redis-cli", "--no-auth-warning", "-a", "${REDIS_PASSWORD}", "ping"]
      interval: 10s
      timeout: 5s
      retries: 3

  # ─── Adminer (DB GUI) ───────────────────────────────
  adminer:
    image: adminer:latest
    container_name: adminer
    ports:
      - "8080:8080"
    networks:
      - backend
    restart: unless-stopped
    profiles:
      - debug           # Only starts with: docker compose --profile debug up

volumes:
  pgdata:
    driver: local
  redisdata:
    driver: local
  static_files:
    driver: local
  media_files:
    driver: local

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true   # No external access
```

### Environment Files

```bash
# .env (used by docker compose automatically)
APP_VERSION=1.5.0
FLASK_ENV=production
DB_PASSWORD=supersecretpassword
REDIS_PASSWORD=redispassword
SECRET_KEY=your-long-random-secret-key

# .env.development
FLASK_ENV=development
DB_PASSWORD=devpassword
SECRET_KEY=dev-secret-key

# .env.production
FLASK_ENV=production
DB_PASSWORD=prodpassword
SECRET_KEY=prod-long-secret-key
```

### Multiple Compose Files (Override Pattern)

```yaml
# docker-compose.yml (base)
services:
  web:
    image: myapp:latest
    environment:
      - APP_ENV=production

# docker-compose.override.yml (auto-loaded in dev)
services:
  web:
    build: .
    volumes:
      - .:/app        # Live code reload
    environment:
      - APP_ENV=development
      - DEBUG=true
    ports:
      - "5000:5000"

# docker-compose.prod.yml (explicit for production)
services:
  web:
    restart: always
    deploy:
      replicas: 3
```

```bash
# Development (loads base + override automatically)
docker compose up -d

# Production (explicit override)
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

### Compose with Init SQL

```sql
-- db/init/01_schema.sql
CREATE TABLE IF NOT EXISTS users (
  id SERIAL PRIMARY KEY,
  username VARCHAR(50) UNIQUE NOT NULL,
  email VARCHAR(100) UNIQUE NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id INTEGER REFERENCES users(id),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expires_at TIMESTAMP NOT NULL
);
```

---

## 10. Docker Registry

### Docker Hub

```bash
# Login
docker login
docker login -u myusername -p mypassword   # Not recommended (password in shell history)
echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin

# Push image
docker tag myapp:1.0 myusername/myapp:1.0
docker push myusername/myapp:1.0
docker push myusername/myapp:latest

# Pull image
docker pull myusername/myapp:1.0

# Logout
docker logout
```

### Private Registry (Self-Hosted)

```bash
# Run private registry
docker run -d \
  --name registry \
  -p 5000:5000 \
  --restart unless-stopped \
  -v /opt/registry:/var/lib/registry \
  registry:2

# With TLS and auth
docker run -d \
  --name registry \
  -p 5000:5000 \
  -v /opt/registry/data:/var/lib/registry \
  -v /opt/registry/certs:/certs \
  -v /opt/registry/auth:/auth \
  -e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/domain.crt \
  -e REGISTRY_HTTP_TLS_KEY=/certs/domain.key \
  -e REGISTRY_AUTH=htpasswd \
  -e REGISTRY_AUTH_HTPASSWD_REALM="Registry Realm" \
  -e REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd \
  registry:2

# Tag for private registry
docker tag myapp:1.0 localhost:5000/myapp:1.0
docker tag myapp:1.0 registry.example.com:5000/myapp:1.0

# Push to private registry
docker push localhost:5000/myapp:1.0

# Pull from private registry
docker pull localhost:5000/myapp:1.0

# List images in registry
curl http://localhost:5000/v2/_catalog
curl http://localhost:5000/v2/myapp/tags/list
```

### AWS ECR

```bash
# Authenticate
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS \
  --password-stdin 123456789.dkr.ecr.us-east-1.amazonaws.com

# Create repository
aws ecr create-repository --repository-name myapp --region us-east-1

# Tag and push
docker tag myapp:1.0 \
  123456789.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0
docker push \
  123456789.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0
```

---

## 11. Multi-Stage Builds

### Why Multi-Stage?

Multi-stage builds produce **lean production images** by using multiple FROM statements. Build tools, source code, and test artifacts stay in intermediate stages — only the final runtime artifact is copied to the production image.

```
Without multi-stage:
  java:21-jdk + JDK + Maven + Source + target → ~700MB

With multi-stage:
  Final image: java:21-jre + JAR only → ~250MB
```

### Python Multi-Stage Build

```dockerfile
# ──── Stage 1: Build/Test ──────────────────────────────
FROM python:3.12-slim AS build

WORKDIR /app

# Install build dependencies
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
       gcc \
       python3-dev \
    && rm -rf /var/lib/apt/lists/*

COPY requirements*.txt ./

# Install all deps (including dev)
RUN pip install --upgrade pip \
    && pip install --user -r requirements.txt

# Copy source
COPY . .

# Run tests
RUN python -m pytest tests/ -v

# ──── Stage 2: Production ─────────────────────────────
FROM python:3.12-slim AS production

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

RUN groupadd -r appgroup \
    && useradd -r -g appgroup -d /app appuser

WORKDIR /app

# Copy only installed packages from build stage
COPY --from=build /root/.local /home/appuser/.local
ENV PATH=/home/appuser/.local/bin:$PATH

# Copy only application code (no tests, no dev dependencies)
COPY --chown=appuser:appgroup src/ ./src/
COPY --chown=appuser:appgroup gunicorn.conf.py .

USER appuser

EXPOSE 5000

HEALTHCHECK --interval=30s --timeout=10s --retries=3 \
  CMD curl -f http://localhost:5000/health || exit 1

CMD ["gunicorn", "--config", "gunicorn.conf.py", "src.app:create_app()"]
```

### Node.js Multi-Stage Build

```dockerfile
# ──── Stage 1: Dependencies ───────────────────────────
FROM node:20-alpine AS deps

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# ──── Stage 2: Build ──────────────────────────────────
FROM node:20-alpine AS build

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build && npm run test:unit

# ──── Stage 3: Production ─────────────────────────────
FROM node:20-alpine AS production

ENV NODE_ENV=production

RUN addgroup -S nodegroup && adduser -S nodeuser -G nodegroup

WORKDIR /app

# Copy production dependencies
COPY --from=deps --chown=nodeuser:nodegroup /app/node_modules ./node_modules
# Copy built application
COPY --from=build --chown=nodeuser:nodegroup /app/dist ./dist
COPY --from=build --chown=nodeuser:nodegroup /app/package.json .

USER nodeuser

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD wget -qO- http://localhost:3000/health || exit 1

CMD ["node", "dist/server.js"]
```

### Build Specific Stage

```bash
# Build only up to 'build' stage (for testing)
docker build --target build -t myapp:test .

# Build full production image
docker build --target production -t myapp:prod .

# Build with BuildKit (parallel stages)
DOCKER_BUILDKIT=1 docker build -t myapp:latest .
```

---

## 12. Docker Swarm

### What is Docker Swarm?

Docker Swarm is Docker's native **container orchestration** solution for managing a cluster of Docker hosts (nodes). It allows deploying, scaling, and managing containers across multiple machines.

> **Note:** For production-grade orchestration at scale, Kubernetes is more widely used. Docker Swarm is simpler and built into Docker.

### Swarm Architecture

```
┌─────────────────────────────────────────────────┐
│                  Swarm Cluster                   │
│                                                 │
│  Manager Nodes            Worker Nodes          │
│  ┌───────────────┐        ┌─────────────────┐  │
│  │  Manager 1   │        │   Worker 1      │  │
│  │  (Leader)    │        │                 │  │
│  └──────┬───────┘        └────────┬────────┘  │
│         │   ┌────────────────────┘            │
│  ┌──────▼───▼────┐        ┌─────────────────┐  │
│  │  Manager 2   │        │   Worker 2      │  │
│  └───────────────┘        └─────────────────┘  │
│  (Raft Consensus)         (Execute tasks)      │
└─────────────────────────────────────────────────┘
```

### Swarm Commands

```bash
# Initialize swarm (on first manager)
docker swarm init
docker swarm init --advertise-addr 192.168.1.10

# Get join tokens
docker swarm join-token worker
docker swarm join-token manager

# Join as worker
docker swarm join --token SWMTKN-1-xxx 192.168.1.10:2377

# Join as manager
docker swarm join --token SWMTKN-1-yyy 192.168.1.10:2377

# List nodes
docker node ls

# Inspect node
docker node inspect manager1
docker node inspect --pretty manager1

# Promote/demote node
docker node promote worker1
docker node demote manager2

# Remove node
docker node rm worker1

# Leave swarm
docker swarm leave
docker swarm leave --force    # On manager

# Update swarm settings
docker swarm update --autolock=true   # Encrypt manager data at rest
```

### Services (Swarm)

```bash
# Create a service
docker service create --name webserver nginx
docker service create \
  --name webserver \
  --replicas 3 \
  --publish 80:80 \
  --network myoverlay \
  nginx:alpine

# List services
docker service ls

# Inspect service
docker service inspect webserver
docker service inspect --pretty webserver

# Scale service
docker service scale webserver=5

# Update service
docker service update --image nginx:1.24 webserver
docker service update --replicas 5 webserver
docker service update --env-add APP_ENV=prod webserver
docker service update --publish-add 8080:80 webserver

# Rolling update
docker service update \
  --image myapp:2.0 \
  --update-parallelism 2 \
  --update-delay 10s \
  --update-failure-action rollback \
  webserver

# Rollback service
docker service rollback webserver

# Remove service
docker service rm webserver

# List tasks
docker service ps webserver
docker service ps --no-trunc webserver
```

### Stack (Swarm Compose)

```yaml
# docker-stack.yml
version: "3.9"

services:
  web:
    image: myapp:latest
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s
        failure_action: rollback
        monitor: 30s
      rollback_config:
        parallelism: 1
        delay: 5s
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
      placement:
        constraints:
          - node.role == worker
          - node.labels.zone == us-east
        preferences:
          - spread: node.labels.zone
      resources:
        limits:
          cpus: "0.5"
          memory: 256M
        reservations:
          cpus: "0.1"
          memory: 64M
    ports:
      - "80:5000"
    networks:
      - frontend
    secrets:
      - db_password
    configs:
      - source: app_config
        target: /app/config.yaml

  db:
    image: postgres:16-alpine
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - backend

networks:
  frontend:
    driver: overlay
  backend:
    driver: overlay
    internal: true

volumes:
  pgdata:
    driver: local

secrets:
  db_password:
    external: true           # Pre-created: docker secret create db_password -

configs:
  app_config:
    file: ./config/app.yaml
```

```bash
# Create secrets
echo "mysecretpassword" | docker secret create db_password -
docker secret ls

# Deploy stack
docker stack deploy -c docker-stack.yml myapp

# List stacks
docker stack ls

# List stack services
docker stack services myapp

# List stack tasks
docker stack ps myapp

# Remove stack
docker stack rm myapp
```

---

## 13. Docker Security

### Security Best Practices

#### 1. Use Non-Root User

```dockerfile
# Create and use non-root user
RUN groupadd -r appgroup && useradd -r -g appgroup -m appuser
USER appuser

# Or with Alpine
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser
```

```bash
# Verify running as non-root
docker exec mycontainer id
# uid=1001(appuser) gid=1001(appgroup) groups=1001(appgroup)
```

#### 2. Read-Only Filesystem

```bash
# Run container with read-only root filesystem
docker run -d \
  --read-only \
  --tmpfs /tmp \
  --tmpfs /run \
  -v appdata:/app/data \
  myapp

# In compose
services:
  web:
    read_only: true
    tmpfs:
      - /tmp
      - /run
```

#### 3. Limit Capabilities

```bash
# Drop ALL capabilities, add back only needed
docker run -d \
  --cap-drop ALL \
  --cap-add NET_BIND_SERVICE \
  nginx

# In compose
services:
  web:
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE
```

#### 4. Limit Resources

```bash
docker run -d \
  --memory="512m" \
  --memory-swap="512m" \
  --cpus="1.0" \
  --pids-limit=100 \
  --ulimit nofile=1024:1024 \
  myapp
```

#### 5. Security Scanning

```bash
# Scan image with Docker Scout
docker scout cves myapp:latest
docker scout recommendations myapp:latest

# Scan with Trivy (open-source)
trivy image myapp:latest
trivy image --severity CRITICAL,HIGH myapp:latest

# Scan with Snyk
snyk container test myapp:latest

# Scan Dockerfile with Hadolint
hadolint Dockerfile
```

#### 6. Secrets Management

```bash
# Docker secrets (Swarm)
echo "mypassword" | docker secret create db_password -
docker secret ls

# Use in container
docker service create \
  --name db \
  --secret db_password \
  -e POSTGRES_PASSWORD_FILE=/run/secrets/db_password \
  postgres:16

# For development with compose (NOT production)
# secrets:
#   db_password:
#     file: ./secrets/db_password.txt
```

#### 7. Content Trust (Image Signing)

```bash
# Enable Docker Content Trust
export DOCKER_CONTENT_TRUST=1

# Sign and push
docker push myuser/myapp:1.0   # Signs automatically when DCT=1

# Pull verified image only
docker pull myuser/myapp:1.0
```

#### 8. Network Security

```bash
# Use internal networks (no external access)
docker network create --internal backend

# Limit which containers can communicate
# Use --icc=false in daemon.json to disable inter-container communication by default
```

#### 9. Docker Daemon Security

```json
// /etc/docker/daemon.json
{
  "icc": false,
  "userns-remap": "default",
  "no-new-privileges": true,
  "live-restore": true,
  "log-level": "warn",
  "seccomp-profile": "/etc/docker/seccomp.json",
  "userland-proxy": false
}
```

#### 10. CIS Benchmark

```bash
# Run Docker CIS Benchmark
docker run -it --rm \
  --pid host \
  --userns host \
  --cap-add audit_control \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /usr/lib/systemd:/usr/lib/systemd \
  -v /etc:/etc \
  docker/docker-bench-security
```

---

## 14. Docker Monitoring and Logging

### Container Logging

```bash
# Built-in log drivers
docker run -d \
  --log-driver json-file \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  nginx

# Syslog
docker run -d \
  --log-driver syslog \
  --log-opt syslog-address=tcp://192.168.1.100:514 \
  nginx

# Fluentd
docker run -d \
  --log-driver fluentd \
  --log-opt fluentd-address=localhost:24224 \
  --log-opt tag="docker.{{.Name}}" \
  nginx

# Configure globally in daemon.json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3",
    "labels": "production_status",
    "env": "APP_ENV"
  }
}
```

### Monitoring Stack (Prometheus + Grafana)

```yaml
# docker-compose.monitoring.yml
version: "3.9"

services:

  # cAdvisor — container metrics
  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    container_name: cadvisor
    privileged: true
    ports:
      - "8090:8080"
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
      - /dev/disk/:/dev/disk:ro
    networks:
      - monitoring

  # Prometheus — metrics collection
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--storage.tsdb.retention.time=30d'
      - '--web.enable-lifecycle'
    networks:
      - monitoring
    restart: unless-stopped

  # Grafana — dashboards
  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_PASSWORD:-admin}
      - GF_USERS_ALLOW_SIGN_UP=false
    volumes:
      - grafana_data:/var/lib/grafana
      - ./monitoring/grafana/dashboards:/etc/grafana/provisioning/dashboards:ro
      - ./monitoring/grafana/datasources:/etc/grafana/provisioning/datasources:ro
    depends_on:
      - prometheus
    networks:
      - monitoring
    restart: unless-stopped

  # Node Exporter — host metrics
  node-exporter:
    image: prom/node-exporter:latest
    container_name: node_exporter
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.rootfs=/rootfs'
      - '--path.sysfs=/host/sys'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'
    networks:
      - monitoring
    restart: unless-stopped

  # Loki — log aggregation
  loki:
    image: grafana/loki:latest
    container_name: loki
    ports:
      - "3100:3100"
    volumes:
      - ./monitoring/loki.yml:/etc/loki/local-config.yaml:ro
      - loki_data:/loki
    networks:
      - monitoring

  # Promtail — log collector
  promtail:
    image: grafana/promtail:latest
    container_name: promtail
    volumes:
      - ./monitoring/promtail.yml:/etc/promtail/config.yml:ro
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks:
      - monitoring

volumes:
  prometheus_data:
  grafana_data:
  loki_data:

networks:
  monitoring:
    driver: bridge
```

```yaml
# monitoring/prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']

  - job_name: 'myapp'
    static_configs:
      - targets: ['web:5000']
    metrics_path: /metrics
```

### Useful Monitoring Commands

```bash
# Real-time stats
docker stats
docker stats --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.NetIO}}\t{{.BlockIO}}"

# Container events
docker events
docker events --filter container=webserver
docker events --filter event=die
docker events --since 1h

# System info
docker system df                   # Disk usage
docker system df -v                # Verbose
docker system prune                # Clean everything unused
docker system prune -a --volumes   # CAUTION: removes volumes too

# Health status
docker inspect --format='{{.State.Health.Status}}' webserver
docker inspect --format='{{json .State.Health}}' webserver
```

---

## 15. Docker Objects Reference

### Complete Object List

| Object | Description | Key Commands |
|---|---|---|
| **Image** | Read-only template | `pull`, `push`, `build`, `tag`, `rmi` |
| **Container** | Running instance of image | `run`, `start`, `stop`, `exec`, `rm` |
| **Volume** | Persistent storage | `create`, `inspect`, `ls`, `rm`, `prune` |
| **Network** | Communication layer | `create`, `connect`, `disconnect`, `rm` |
| **Service** | Swarm task definition | `create`, `scale`, `update`, `rm` |
| **Stack** | Group of Swarm services | `deploy`, `ls`, `ps`, `rm` |
| **Secret** | Sensitive data (Swarm) | `create`, `inspect`, `ls`, `rm` |
| **Config** | Non-sensitive config (Swarm) | `create`, `inspect`, `ls`, `rm` |
| **Node** | Swarm cluster member | `ls`, `inspect`, `promote`, `demote` |
| **Plugin** | Docker extension | `install`, `ls`, `enable`, `disable` |
| **Context** | Docker endpoint config | `create`, `ls`, `use`, `rm` |

### Secrets and Configs (Swarm)

```bash
# Create secret
echo "mypassword" | docker secret create db_password -
docker secret create ssl_cert ./certs/server.crt

# List secrets
docker secret ls

# Inspect secret (cannot view value after creation)
docker secret inspect db_password

# Use in service
docker service create \
  --name myapp \
  --secret db_password \
  --secret ssl_cert \
  myapp:latest

# Secret available in container at: /run/secrets/<secret_name>

# Create config
docker config create nginx_config ./nginx.conf

# List configs
docker config ls

# Use in service
docker service create \
  --name nginx \
  --config source=nginx_config,target=/etc/nginx/nginx.conf \
  nginx

# Remove
docker secret rm db_password
docker config rm nginx_config
```

### Docker Contexts

```bash
# List contexts
docker context ls

# Create context for remote Docker host
docker context create remote-server \
  --docker "host=ssh://user@remote-host"

# Create context for Docker Swarm
docker context create myswarm \
  --docker "host=tcp://swarm-manager:2376,ca=~/.docker/ca.pem,cert=~/.docker/cert.pem,key=~/.docker/key.pem"

# Switch context
docker context use remote-server

# Use context for single command
docker --context remote-server ps

# Remove context
docker context rm remote-server
```

---

## 16. Best Practices

### Image Build Best Practices

```dockerfile
# ─── 1. Use specific image tags ─────────────────────────
FROM python:3.12.3-slim-bookworm    # Pinned — Good
FROM python:latest                  # Unpinned — Avoid

# ─── 2. Minimize layers by combining RUN ────────────────
# Good
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
       curl \
       nginx \
    && rm -rf /var/lib/apt/lists/* \
    && apt-get clean

# Bad (3 separate layers)
RUN apt-get update
RUN apt-get install -y nginx
RUN rm -rf /var/lib/apt/lists/*

# ─── 3. Order by change frequency (cache optimization) ──
# Rarely changing (low in Dockerfile)
COPY requirements.txt .
RUN pip install -r requirements.txt

# Frequently changing (higher in Dockerfile)
COPY . .

# ─── 4. Always use .dockerignore ────────────────────────
# Prevent unnecessary files from entering build context

# ─── 5. Use --no-install-recommends ─────────────────────
RUN apt-get install -y --no-install-recommends nginx

# ─── 6. Clean up in same RUN layer ──────────────────────
RUN curl -O https://example.com/large.tar.gz \
    && tar xzf large.tar.gz \
    && rm large.tar.gz    # Must be in SAME RUN to save space

# ─── 7. Use multi-stage builds ──────────────────────────
# Keep build tools out of production image

# ─── 8. Run as non-root ─────────────────────────────────
RUN useradd -r -u 1001 appuser
USER 1001

# ─── 9. Use COPY instead of ADD ─────────────────────────
COPY ./app /app        # Preferred
ADD ./app /app         # Only for URLs and auto-extract tar

# ─── 10. Set WORKDIR explicitly ─────────────────────────
WORKDIR /app           # Don't rely on default /
```

### Container Runtime Best Practices

```bash
# 1. Always set resource limits
docker run -d \
  --memory="512m" \
  --cpus="1.0" \
  myapp

# 2. Use health checks
docker run -d \
  --health-cmd="curl -f http://localhost/health" \
  --health-interval=30s \
  --health-timeout=10s \
  --health-retries=3 \
  myapp

# 3. Use restart policies for production
docker run -d --restart unless-stopped myapp

# 4. Never use --privileged unless absolutely necessary
docker run --privileged myapp   # Avoid!

# 5. Use read-only filesystem where possible
docker run -d --read-only --tmpfs /tmp myapp

# 6. Limit capabilities
docker run -d --cap-drop ALL --cap-add NET_BIND_SERVICE myapp

# 7. Bind to localhost for internal services
docker run -d -p 127.0.0.1:5432:5432 postgres

# 8. Use named volumes for data persistence
docker run -d -v pgdata:/var/lib/postgresql/data postgres

# 9. Label containers for organization
docker run -d \
  --label env=production \
  --label team=platform \
  --label version=1.0 \
  myapp

# 10. Use --init for proper signal handling
docker run -d --init myapp
```

### Compose Best Practices

```yaml
# Use version 3.9 or later
version: "3.9"

services:
  web:
    # 1. Always use health checks
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 30s

    # 2. Use depends_on with condition
    depends_on:
      db:
        condition: service_healthy

    # 3. Set resource limits
    deploy:
      resources:
        limits:
          memory: 512M
          cpus: "1.0"

    # 4. Use restart policy
    restart: unless-stopped

    # 5. Configure logging
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

    # 6. Use env_file for secrets
    env_file:
      - .env            # Never hardcode secrets in compose

    # 7. Use named volumes
    volumes:
      - appdata:/app/data   # Named volume — Good
      # - /host/data:/app/data  # Absolute bind — use only for dev
```

### Security Checklist

```
✅ Use non-root user in container
✅ Use specific image tags (no :latest in production)
✅ Scan images for vulnerabilities (Trivy, Scout, Snyk)
✅ Never hardcode secrets — use Docker secrets or external vault
✅ Use read-only filesystem where possible
✅ Drop all unnecessary Linux capabilities
✅ Set resource limits (memory, CPU)
✅ Use multi-stage builds to minimize attack surface
✅ Keep base images updated
✅ Use .dockerignore to prevent leaking sensitive files
✅ Enable Docker Content Trust for image signing
✅ Use internal networks for backend services
✅ Regularly prune unused images and containers
✅ Enable user namespace remapping (userns-remap)
✅ Run Docker bench security regularly
```

### CI/CD Best Practices

```yaml
# Example GitHub Actions workflow for Docker
# .github/workflows/docker.yml
name: Build and Push Docker Image

on:
  push:
    branches: [main]
    tags: ['v*']
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}

      - name: Lint Dockerfile
        uses: hadolint/hadolint-action@v3.1.0

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: ${{ github.event_name != 'pull_request' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Run Trivy vulnerability scan
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:main
          format: sarif
          output: trivy-results.sarif
          severity: CRITICAL,HIGH
```

---

## 17. Sample Use Cases and Scenarios

### Scenario 1: Microservices Application Stack

```yaml
# docker-compose.yml — E-commerce Microservices

version: "3.9"

services:

  # API Gateway (nginx)
  gateway:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./gateway/nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - user-service
      - product-service
      - order-service
    networks:
      - public
    restart: unless-stopped

  # User Service
  user-service:
    build: ./services/user
    environment:
      - DB_URL=postgresql://userdb_user:${USERDB_PASS}@userdb:5432/userdb
      - JWT_SECRET=${JWT_SECRET}
      - REDIS_URL=redis://redis:6379/1
    depends_on:
      userdb:
        condition: service_healthy
    networks:
      - public
      - user-net
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8001/health"]
      interval: 30s
      timeout: 5s
      retries: 3

  # Product Service
  product-service:
    build: ./services/product
    environment:
      - DB_URL=postgresql://productdb_user:${PRODUCTDB_PASS}@productdb:5432/productdb
      - ELASTICSEARCH_URL=http://elasticsearch:9200
    depends_on:
      productdb:
        condition: service_healthy
      elasticsearch:
        condition: service_healthy
    networks:
      - public
      - product-net
    restart: unless-stopped

  # Order Service
  order-service:
    build: ./services/order
    environment:
      - DB_URL=postgresql://orderdb_user:${ORDERDB_PASS}@orderdb:5432/orderdb
      - RABBITMQ_URL=amqp://guest:${RABBITMQ_PASS}@rabbitmq:5672/
    depends_on:
      orderdb:
        condition: service_healthy
      rabbitmq:
        condition: service_healthy
    networks:
      - public
      - order-net
    restart: unless-stopped

  # Notification Service (event-driven)
  notification-service:
    build: ./services/notification
    environment:
      - RABBITMQ_URL=amqp://guest:${RABBITMQ_PASS}@rabbitmq:5672/
      - SMTP_HOST=${SMTP_HOST}
      - SMTP_PASSWORD=${SMTP_PASSWORD}
    depends_on:
      rabbitmq:
        condition: service_healthy
    networks:
      - order-net
    restart: unless-stopped

  # Databases (separate per service — microservice pattern)
  userdb:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: userdb
      POSTGRES_USER: userdb_user
      POSTGRES_PASSWORD: ${USERDB_PASS}
    volumes:
      - userdb_data:/var/lib/postgresql/data
    networks:
      - user-net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U userdb_user"]
      interval: 10s
      retries: 5

  productdb:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: productdb
      POSTGRES_USER: productdb_user
      POSTGRES_PASSWORD: ${PRODUCTDB_PASS}
    volumes:
      - productdb_data:/var/lib/postgresql/data
    networks:
      - product-net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U productdb_user"]
      interval: 10s
      retries: 5

  orderdb:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: orderdb
      POSTGRES_USER: orderdb_user
      POSTGRES_PASSWORD: ${ORDERDB_PASS}
    volumes:
      - orderdb_data:/var/lib/postgresql/data
    networks:
      - order-net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U orderdb_user"]
      interval: 10s
      retries: 5

  # Redis (shared cache)
  redis:
    image: redis:7-alpine
    command: redis-server --requirepass ${REDIS_PASS}
    volumes:
      - redis_data:/data
    networks:
      - user-net
      - product-net
    restart: unless-stopped

  # RabbitMQ (message broker)
  rabbitmq:
    image: rabbitmq:3-management-alpine
    environment:
      RABBITMQ_DEFAULT_PASS: ${RABBITMQ_PASS}
    ports:
      - "15672:15672"   # Management UI
    volumes:
      - rabbitmq_data:/var/lib/rabbitmq
    networks:
      - order-net
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "check_port_connectivity"]
      interval: 30s
      retries: 5

  # Elasticsearch
  elasticsearch:
    image: elasticsearch:8.12.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
    volumes:
      - es_data:/usr/share/elasticsearch/data
    networks:
      - product-net
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9200/_cluster/health"]
      interval: 30s
      retries: 5

volumes:
  userdb_data:
  productdb_data:
  orderdb_data:
  redis_data:
  rabbitmq_data:
  es_data:

networks:
  public:
    driver: bridge
  user-net:
    driver: bridge
    internal: true
  product-net:
    driver: bridge
    internal: true
  order-net:
    driver: bridge
    internal: true
```

### Scenario 2: Local Development Environment

```yaml
# docker-compose.dev.yml

version: "3.9"

services:
  # App with live reload
  app:
    build:
      context: .
      dockerfile: Dockerfile.dev
      target: development
    volumes:
      - .:/app                   # Mount source code
      - /app/node_modules        # Prevent overwriting installed modules
    ports:
      - "3000:3000"
      - "9229:9229"              # Node.js debug port
    environment:
      - NODE_ENV=development
      - DEBUG=app:*
    command: npm run dev         # Nodemon/hot-reload
    networks:
      - devnet
    stdin_open: true
    tty: true

  # Database
  db:
    image: postgres:16-alpine
    ports:
      - "5432:5432"             # Expose for local clients (pgAdmin, DBeaver)
    environment:
      POSTGRES_DB: devdb
      POSTGRES_USER: devuser
      POSTGRES_PASSWORD: devpassword
    volumes:
      - devdb_data:/var/lib/postgresql/data
      - ./db/init:/docker-entrypoint-initdb.d
    networks:
      - devnet

  # pgAdmin — DB management UI
  pgadmin:
    image: dpage/pgadmin4:latest
    ports:
      - "5050:80"
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@dev.local
      PGADMIN_DEFAULT_PASSWORD: admin
    networks:
      - devnet
    profiles:
      - tools

  # Redis
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    networks:
      - devnet

  # Redis Commander — Redis GUI
  redis-commander:
    image: rediscommander/redis-commander
    ports:
      - "8081:8081"
    environment:
      - REDIS_HOSTS=local:redis:6379
    networks:
      - devnet
    profiles:
      - tools

  # Mailhog — Email testing
  mailhog:
    image: mailhog/mailhog
    ports:
      - "1025:1025"   # SMTP
      - "8025:8025"   # Web UI
    networks:
      - devnet

volumes:
  devdb_data:

networks:
  devnet:
    driver: bridge
```

### Scenario 3: CI/CD Pipeline Container

```dockerfile
# Dockerfile.ci — All tools needed for CI/CD pipeline
FROM ubuntu:22.04

ARG TERRAFORM_VERSION=1.7.0
ARG KUBECTL_VERSION=v1.29.0
ARG HELM_VERSION=v3.14.0
ARG ANSIBLE_VERSION=9.2.0

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    wget \
    git \
    unzip \
    python3 \
    python3-pip \
    python3-venv \
    jq \
    awscli \
    && rm -rf /var/lib/apt/lists/*

# Install Terraform
RUN wget -O terraform.zip https://releases.hashicorp.com/terraform/${TERRAFORM_VERSION}/terraform_${TERRAFORM_VERSION}_linux_amd64.zip \
    && unzip terraform.zip -d /usr/local/bin \
    && rm terraform.zip

# Install kubectl
RUN curl -LO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl" \
    && chmod +x kubectl \
    && mv kubectl /usr/local/bin/

# Install Helm
RUN curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | \
    DESIRED_VERSION=${HELM_VERSION} bash

# Install Ansible
RUN pip3 install --no-cache-dir ansible==${ANSIBLE_VERSION}

# Install Docker CLI
RUN curl -fsSL https://get.docker.com | sh

WORKDIR /workspace

CMD ["/bin/bash"]
```

### Scenario 4: Database Backup and Restore

```bash
# backup.sh — Automated backup script using Docker

#!/bin/bash

CONTAINER="postgres_db"
DB_NAME="appdb"
DB_USER="appuser"
BACKUP_DIR="/backups"
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="${BACKUP_DIR}/backup_${DB_NAME}_${DATE}.sql.gz"

# Create backup
docker exec $CONTAINER pg_dump \
  -U $DB_USER \
  -d $DB_NAME \
  --no-owner \
  --no-acl | gzip > $BACKUP_FILE

echo "Backup created: $BACKUP_FILE"

# Keep only last 7 days of backups
find $BACKUP_DIR -name "backup_${DB_NAME}_*.sql.gz" -mtime +7 -delete

# restore.sh — Restore from backup
# docker exec -i $CONTAINER psql -U $DB_USER $DB_NAME < <(gzip -dc $BACKUP_FILE)
```

### Scenario 5: Nginx Configuration for Docker

```nginx
# nginx/nginx.conf

worker_processes auto;
error_log /var/log/nginx/error.log warn;
pid /tmp/nginx.pid;

events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    # Logging
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent"';
    access_log /var/log/nginx/access.log main;

    # Performance
    sendfile on;
    keepalive_timeout 65;
    gzip on;
    gzip_types text/plain application/json application/javascript text/css;

    # Rate limiting
    limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

    # Upstream — Docker service name resolves via DNS
    upstream web_app {
        server web:5000;
        keepalive 32;
    }

    server {
        listen 80;
        server_name _;

        # Redirect HTTP to HTTPS
        return 301 https://$host$request_uri;
    }

    server {
        listen 443 ssl http2;
        server_name app.example.com;

        ssl_certificate /etc/nginx/ssl/cert.pem;
        ssl_certificate_key /etc/nginx/ssl/key.pem;
        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_ciphers HIGH:!aNULL:!MD5;

        # Security headers
        add_header X-Frame-Options DENY;
        add_header X-Content-Type-Options nosniff;
        add_header X-XSS-Protection "1; mode=block";
        add_header Strict-Transport-Security "max-age=31536000";

        # Static files
        location /static/ {
            alias /usr/share/nginx/html/static/;
            expires 30d;
            add_header Cache-Control "public, immutable";
        }

        # API with rate limiting
        location /api/ {
            limit_req zone=api burst=20 nodelay;
            proxy_pass http://web_app;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        # Application
        location / {
            proxy_pass http://web_app;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_connect_timeout 30s;
            proxy_read_timeout 60s;
        }
    }
}
```

### Scenario 6: Automated Blue-Green Deployment

```bash
#!/bin/bash
# blue_green_deploy.sh

set -e

IMAGE="myapp"
NEW_VERSION=$1
NGINX_CONTAINER="nginx_proxy"

if [ -z "$NEW_VERSION" ]; then
  echo "Usage: $0 <version>"
  exit 1
fi

# Determine current active color
if docker ps | grep -q "${IMAGE}_blue"; then
  ACTIVE="blue"
  INACTIVE="green"
else
  ACTIVE="green"
  INACTIVE="blue"
fi

echo "Active: $ACTIVE → Deploying to: $INACTIVE"

# Start new (inactive) environment
docker run -d \
  --name "${IMAGE}_${INACTIVE}" \
  --network appnet \
  --health-cmd="curl -f http://localhost:5000/health" \
  --health-interval=10s \
  --health-retries=5 \
  "${IMAGE}:${NEW_VERSION}"

# Wait for new container to be healthy
echo "Waiting for ${INACTIVE} to be healthy..."
TIMEOUT=120
ELAPSED=0
while [ $ELAPSED -lt $TIMEOUT ]; do
  STATUS=$(docker inspect --format='{{.State.Health.Status}}' "${IMAGE}_${INACTIVE}")
  if [ "$STATUS" = "healthy" ]; then
    echo "${INACTIVE} is healthy!"
    break
  fi
  echo "Status: $STATUS (${ELAPSED}s/${TIMEOUT}s)"
  sleep 5
  ELAPSED=$((ELAPSED + 5))
done

if [ "$STATUS" != "healthy" ]; then
  echo "ERROR: ${INACTIVE} did not become healthy. Rolling back."
  docker stop "${IMAGE}_${INACTIVE}"
  docker rm "${IMAGE}_${INACTIVE}"
  exit 1
fi

# Switch nginx upstream to inactive (now new active)
docker exec $NGINX_CONTAINER \
  sed -i "s/server ${IMAGE}_${ACTIVE}:5000/server ${IMAGE}_${INACTIVE}:5000/" \
  /etc/nginx/conf.d/upstream.conf

docker exec $NGINX_CONTAINER nginx -s reload
echo "Traffic switched to ${INACTIVE}"

# Wait briefly then stop old container
sleep 10
docker stop "${IMAGE}_${ACTIVE}"
docker rm "${IMAGE}_${ACTIVE}"

echo "Blue-green deployment complete. Active: ${INACTIVE} (${NEW_VERSION})"
```

---

## 18. Questions and Answers

### Beginner Level Q&A

**Q1: What is the difference between an image and a container?**
> An **image** is a read-only template (like a class) — it's a snapshot of a filesystem and configuration. A **container** is a running instance of that image (like an object) — it's an isolated process with its own writable layer on top of the image layers.

**Q2: What does `docker run -d -p 8080:80 nginx` do?**
> It runs nginx in detached (background) mode and maps **host port 8080** to **container port 80**. Accessing `http://localhost:8080` on the host goes to nginx inside the container.

**Q3: What is the difference between `COPY` and `ADD` in a Dockerfile?**
> `COPY` copies files/directories from the build context into the image — simple and transparent. `ADD` does everything `COPY` does plus: auto-extracts tar archives and supports URLs. Prefer `COPY` for clarity; use `ADD` only when you need tar extraction.

**Q4: What is a Docker volume and why is it needed?**
> A volume is persistent storage that exists independently of containers. Since containers are ephemeral (data lost when removed), volumes store data that must survive container restarts and removals — like database files, uploaded files, or logs.

**Q5: What is the difference between `CMD` and `ENTRYPOINT`?**
> `CMD` provides the default command that can be easily overridden by passing arguments to `docker run`. `ENTRYPOINT` defines the main executable — it runs always, and `CMD` provides default arguments to it. Overriding `ENTRYPOINT` requires the `--entrypoint` flag.

**Q6: How do you view logs of a running container?**
> `docker logs <container>` shows stdout/stderr logs. Use `-f` to follow in real-time, `--tail=100` for last N lines, `--since 1h` for recent logs.

**Q7: What is `docker-compose.yml` used for?**
> It defines a multi-container application — all services, networks, and volumes — in a single YAML file. `docker compose up -d` starts the entire stack, `docker compose down` stops it.

**Q8: What does `--rm` flag do in `docker run`?**
> It automatically removes the container and its writable layer when the container exits. Useful for one-off tasks to avoid accumulating stopped containers.

---

### Intermediate Level Q&A

**Q9: Explain Docker image layers and layer caching.**
> Each `RUN`, `COPY`, `ADD` instruction creates a new read-only layer. Layers are **cached** by Docker — if a layer hasn't changed, Docker reuses it from cache during subsequent builds (much faster). The cache is invalidated when an instruction changes or files being copied change. Order instructions from least-to-most frequently changing to maximize cache hits.

**Q10: What is the difference between `docker stop` and `docker kill`?**
> `docker stop` sends **SIGTERM** (graceful shutdown signal) and waits up to 10 seconds for the container to exit, then sends SIGKILL. `docker kill` sends **SIGKILL** (immediate termination) without waiting. Always prefer `docker stop` for graceful shutdown.

**Q11: What is the difference between bridge, host, and overlay networks?**
> - **bridge**: Default. Container gets its own network namespace, communicates with other containers via virtual bridge. Requires port mapping for external access.
> - **host**: Container shares the host's network namespace — no isolation, no port mapping needed.
> - **overlay**: Multi-host networking for Swarm — containers on different hosts communicate as if on same network.

**Q12: How do bind mounts differ from named volumes?**
> **Bind mounts** map a specific host path into the container — great for development (live code sync) but ties you to a specific host path structure. **Named volumes** are managed by Docker (`/var/lib/docker/volumes/`) — portable, can be backed up/restored with Docker commands, preferred for production data.

**Q13: What is a multi-stage build and what problem does it solve?**
> Multi-stage builds use multiple `FROM` statements in one Dockerfile. Each stage can copy artifacts from previous stages. This keeps build tools (compilers, test frameworks, package managers) out of the final image — resulting in smaller, more secure production images. A Java app might go from ~700MB (with JDK+Maven) to ~250MB (JRE + JAR only).

**Q14: How does Docker handle secrets vs environment variables?**
> Environment variables are visible in `docker inspect`, process lists, and logs — risky for secrets. Docker Secrets (Swarm mode) mount secrets as files in `/run/secrets/` with mode 0400 — never stored in image layers, encrypted in transit, accessible only to services that need them. For non-Swarm, use external secrets managers (Vault, AWS Secrets Manager).

**Q15: What is a Docker health check and how does it work?**
> A health check is a command Docker runs periodically to determine if a container is healthy. States: `starting` (before first check), `healthy` (passed), `unhealthy` (failed N retries). `depends_on: condition: service_healthy` in Compose waits for the dependency to be healthy before starting.

**Q16: Explain the `depends_on` directive in Docker Compose.**
> `depends_on` controls service startup order. Without `condition`, it only waits for the container to start — not for the app inside to be ready. With `condition: service_healthy`, it waits for the health check to pass. Use with health checks for reliable startup ordering (e.g., wait for Postgres to accept connections before starting the app).

---

### Advanced Level Q&A

**Q17: How do you achieve zero-downtime deployments with Docker?**
> Options:
> 1. **Blue-Green**: Run two identical environments; switch traffic from old (blue) to new (green) after health check passes; stop blue.
> 2. **Rolling update (Swarm)**: `docker service update --update-parallelism 1 --update-delay 10s` — updates containers one-at-a-time.
> 3. **Canary**: Route small percentage of traffic to new version first, monitor, then gradually increase.
> All approaches require a load balancer (nginx, HAProxy, Traefik) in front.

**Q18: What is Docker BuildKit and what are its advantages?**
> BuildKit (`DOCKER_BUILDKIT=1`) is the modern build engine with:
> - **Parallel stage execution** in multi-stage builds
> - **Better caching** (more granular, mount cache)
> - **Secret mounting** (`--mount=type=secret`) — secrets during build without adding to image
> - **SSH agent forwarding** for private repos
> - **Build cache export/import** for CI/CD
> - Faster builds overall
> BuildKit is the default since Docker 23.0.

**Q19: How do you handle persistent data in Docker at scale?**
> Options by scale:
> 1. **Single host**: Named volumes (`local` driver) — simplest
> 2. **Multi-host**: Volume plugins — NFS (`docker volume create --opt type=nfs`), cloud-native (AWS EFS, Azure Files, GCP Filestore)
> 3. **Managed databases**: Don't run stateful services in containers at scale; use managed services (RDS, Cloud SQL)
> 4. **Object storage**: S3-compatible storage for media files instead of local volumes
> Always implement regular volume backups regardless of approach.

**Q20: How does Docker networking work internally?**
> Docker uses Linux kernel features:
> - **Network namespaces**: Each container gets isolated network stack
> - **veth pairs**: Virtual Ethernet device pairs connect container namespace to bridge
> - **iptables**: NAT rules for port publishing, filtering
> - **Bridge interface** (`docker0`): Software switch connecting containers
> - **DNS**: Docker runs an embedded DNS server for user-defined networks resolving container names
> - **overlay networks**: Use VXLAN (virtual extensible LAN) to tunnel traffic between hosts

**Q21: What are Docker namespaces and cgroups?**
> **Namespaces** provide isolation — each container has its own:
> - `pid` namespace (own process tree)
> - `net` namespace (own network stack)
> - `mnt` namespace (own filesystem mounts)
> - `uts` namespace (own hostname)
> - `ipc` namespace (own IPC resources)
> - `user` namespace (own user IDs — optional)
>
> **cgroups** (control groups) provide **resource limits**:
> - CPU time/shares
> - Memory limits (hard and soft)
> - Block I/O
> - Network bandwidth (with tc)
> Together, namespaces provide isolation, cgroups provide resource control.

**Q22: How do you debug a container that immediately exits?**
> 1. Check exit code: `docker inspect <container> --format='{{.State.ExitCode}}'`
> 2. Check logs: `docker logs <container>`
> 3. Override entrypoint to get a shell: `docker run --entrypoint sh -it myimage`
> 4. Check with `--rm` flag removed so container stays after exit
> 5. Common causes: missing required ENV vars, file not found, permission denied, port already in use, invalid config file

**Q23: What is the difference between Docker Swarm and Kubernetes?**
| Feature | Docker Swarm | Kubernetes |
|---|---|---|
| **Complexity** | Simple (built into Docker) | Complex but powerful |
| **Setup** | Minutes | Hours/days |
| **Scaling** | Good | Excellent |
| **Auto-healing** | Yes | Yes (more advanced) |
| **Config** | docker-stack.yml | YAML manifests |
| **Ecosystem** | Limited | Huge (Helm, Operators, etc.) |
| **Load balancing** | Built-in (VIP/DNS) | External (Ingress, LB) |
| **Storage** | Volume plugins | PV/PVC, StorageClass |
| **Best for** | Simple workloads, small teams | Complex, large-scale production |

**Q24: How do you optimize Docker image size?**
> 1. Use minimal base images (alpine, slim, distroless)
> 2. Multi-stage builds — only copy final artifacts
> 3. Combine RUN commands — fewer layers
> 4. Remove package cache in same RUN layer: `rm -rf /var/lib/apt/lists/*`
> 5. Use `--no-install-recommends` for apt
> 6. Use `.dockerignore` to exclude unnecessary files
> 7. Remove build dependencies after use
> 8. Use `COPY` instead of `ADD`
> 9. Flatten layers with `docker export/import` (last resort)
> Tool: `dive myapp:latest` to inspect layer-by-layer image content

**Q25: How do you handle logging in a distributed Docker environment?**
> **Centralized logging pattern**:
> 1. Configure containers to output to **stdout/stderr** (not files)
> 2. Use Docker log drivers to forward: `fluentd`, `syslog`, `awslogs`, `splunk`
> 3. Aggregation stack:
>    - **ELK**: Fluentd → Elasticsearch → Kibana
>    - **PLG**: Promtail → Loki → Grafana (lighter weight)
>    - **Cloud**: CloudWatch (AWS), Azure Monitor, GCP Logging
> 4. Include structured logging (JSON) with context fields: `container_name`, `service`, `env`, `version`

**Q26: How do you implement secrets in a non-Swarm Docker environment?**
> Options in order of security:
> 1. **External secrets manager** — HashiCorp Vault, AWS Secrets Manager, Azure Key Vault (inject at runtime via env or files)
> 2. **Docker BuildKit secrets** — for build-time secrets that don't persist in image layers: `RUN --mount=type=secret,id=npmrc cat /run/secrets/npmrc`
> 3. **Kubernetes secrets** — if using K8s
> 4. **.env files** — acceptable for local development only; add to `.gitignore`, never to image
> Never: hardcode in Dockerfile, in ENV instructions (visible in `docker history`), or in docker-compose.yml checked into git.

**Q27: What is a distroless image and when should you use it?**
> Distroless images (Google) contain only the application and its runtime dependencies — no shell, no package manager, no unnecessary OS tools. 
> Benefits: minimal attack surface, very small size, no CVEs from unused packages.
> Use when: running statically compiled Go binaries, Java apps, Node.js apps in production.
> Tradeoff: harder to debug (no shell — use `docker exec ... /busybox sh` for ephemeral debug containers via `docker debug` or sidecar pattern).

**Q28: How does Docker content trust (DCT) work?**
> Docker Content Trust uses **Notary** (based on The Update Framework - TUF) to sign images. When `DOCKER_CONTENT_TRUST=1`:
> - `docker push` signs the image with a private key
> - `docker pull` verifies the signature against a trusted public key from Notary server
> - Unsigned or tampered images are rejected
> This prevents pulling maliciously modified images from a compromised registry.

**Q29: How do you perform a health check for different application types?**
```dockerfile
# HTTP application
HEALTHCHECK --interval=30s --timeout=10s --start-period=30s --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1

# Database (PostgreSQL)
HEALTHCHECK --interval=10s --timeout=5s --retries=5 \
  CMD pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB} || exit 1

# Redis
HEALTHCHECK --interval=10s --timeout=5s --retries=3 \
  CMD redis-cli ping | grep -q PONG || exit 1

# TCP port check (generic)
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD nc -z localhost 8080 || exit 1

# Custom script
HEALTHCHECK --interval=30s --timeout=10s --retries=3 \
  CMD /app/healthcheck.sh || exit 1
```

**Q30: Explain Docker's copy-on-write (CoW) strategy.**
> When a container reads a file, it reads directly from the image layer (no copy). When a container **writes** a file that exists in a lower image layer, Docker copies it up to the container's writable layer first (CoW), then modifies it there. This means:
> - First write to an existing file is slightly slower (copy operation)
> - Image layers remain unchanged and shared among all containers using that image
> - Container's writable layer is unique and temporary
> - Volumes bypass CoW — writes go directly to the volume without copying, which is why volumes are preferred for high I/O workloads (databases).

---

## Quick Reference Cheat Sheet

```bash
# ─── Images ─────────────────────────────────────────────
docker pull nginx:alpine
docker images
docker build -t myapp:1.0 .
docker build -t myapp:1.0 --no-cache .
docker tag myapp:1.0 registry/myapp:1.0
docker push registry/myapp:1.0
docker rmi myapp:1.0
docker image prune -a

# ─── Containers ─────────────────────────────────────────
docker run -d --name web -p 8080:80 nginx
docker run -it --rm ubuntu:22.04 bash
docker ps
docker ps -a
docker stop web
docker start web
docker restart web
docker rm web
docker rm -f web
docker container prune
docker exec -it web bash
docker logs -f web
docker inspect web
docker stats

# ─── Volumes ────────────────────────────────────────────
docker volume create mydata
docker volume ls
docker volume inspect mydata
docker run -d -v mydata:/data nginx
docker volume rm mydata
docker volume prune

# ─── Networks ───────────────────────────────────────────
docker network create appnet
docker network ls
docker network inspect appnet
docker network connect appnet web
docker network disconnect appnet web
docker network rm appnet
docker network prune

# ─── Compose ────────────────────────────────────────────
docker compose up -d
docker compose up -d --build
docker compose down
docker compose down -v
docker compose ps
docker compose logs -f
docker compose exec web bash
docker compose run --rm web python manage.py migrate
docker compose build --no-cache
docker compose pull
docker compose config

# ─── System ─────────────────────────────────────────────
docker system df
docker system info
docker system prune
docker system prune -a --volumes
docker version
docker info

# ─── Registry ───────────────────────────────────────────
docker login
docker logout
docker search nginx
echo $PASS | docker login -u $USER --password-stdin

# ─── Swarm ──────────────────────────────────────────────
docker swarm init
docker swarm join --token TOKEN manager:2377
docker node ls
docker service create --name web --replicas 3 -p 80:80 nginx
docker service ls
docker service scale web=5
docker service update --image nginx:1.24 web
docker service rollback web
docker stack deploy -c stack.yml myapp
docker stack ls
docker stack rm myapp
```

---

*These notes cover Docker from beginner fundamentals to advanced production patterns. For official documentation visit [docs.docker.com](https://docs.docker.com). For community images visit [hub.docker.com](https://hub.docker.com).*

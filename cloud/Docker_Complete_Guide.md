# Docker Complete Guide - Basic to Advanced

## Table of Contents
1. [Docker Kya Hai?](#docker-kya-hai)
2. [Docker Kaise Kaam Karta Hai?](#docker-kaise-kaam-karta-hai)
3. [Docker Architecture](#docker-architecture)
4. [Installation](#installation)
5. [Basic Commands](#basic-commands)
6. [Dockerfile](#dockerfile)
7. [Docker Images](#docker-images)
8. [Docker Containers](#docker-containers)
9. [Docker Networking](#docker-networking)
10. [Docker Volumes](#docker-volumes)
11. [Docker Compose](#docker-compose)
12. [Docker Swarm](#docker-swarm)
13. [Best Practices](#best-practices)
14. [Advanced Topics](#advanced-topics)
15. [Troubleshooting](#troubleshooting)

---

## Docker Kya Hai?

Docker ek **containerization platform** hai jo applications ko containers mein package karta hai. Container ek lightweight, standalone, executable package hai jisme application aur uski saari dependencies hoti hain.

### Simple Example:
Socho tumhare paas ek Python app hai. Normally tumhe Python install karna padta, libraries install karni padti, environment setup karna padta. Docker ke saath ye sab ek container mein pack ho jaata hai - kahi bhi chalo, same tarike se chalega!

### Containers vs Virtual Machines

| Feature | Containers | Virtual Machines |
|---------|------------|------------------|
| **Size** | MBs (Lightweight) | GBs (Heavy) |
| **Boot Time** | Seconds | Minutes |
| **OS** | Shares Host OS Kernel | Full Guest OS |
| **Isolation** | Process Level | Complete Hardware Level |
| **Performance** | Near Native | Overhead due to Hypervisor |
| **Portability** | Highly Portable | Less Portable |

```
+------------------------------------------+
|            Virtual Machines              |
+------------------------------------------+
| +--------+ +--------+ +--------+         |
| |  App A | |  App B | |  App C |         |
| +--------+ +--------+ +--------+         |
| | Bins/  | | Bins/  | | Bins/  |         |
| | Libs   | | Libs   | | Libs   |         |
| +--------+ +--------+ +--------+         |
| | Guest  | | Guest  | | Guest  |         |
| |   OS   | |   OS   | |   OS   |         |
| +--------+ +--------+ +--------+         |
| |         Hypervisor          |         |
| +-----------------------------+         |
| |        Host OS              |         |
| +-----------------------------+         |
| |        Hardware             |         |
+------------------------------------------+

+------------------------------------------+
|              Containers                  |
+------------------------------------------+
| +--------+ +--------+ +--------+         |
| |  App A | |  App B | |  App C |         |
| +--------+ +--------+ +--------+         |
| | Bins/  | | Bins/  | | Bins/  |         |
| | Libs   | | Libs   | | Libs   |         |
| +--------+ +--------+ +--------+         |
| |       Docker Engine         |         |
| +-----------------------------+         |
| |        Host OS              |         |
| +-----------------------------+         |
| |        Hardware             |         |
+------------------------------------------+
```

---

## Docker Kaise Kaam Karta Hai?

### Docker Workflow

```
+-------------+     +-------------+     +-------------+
|  Dockerfile | --> | Docker Image| --> |  Container  |
|  (Recipe)   |     |  (Template) |     |  (Running)  |
+-------------+     +-------------+     +-------------+
                           |
                           v
                    +-------------+
                    |  Registry   |
                    | (Docker Hub)|
                    +-------------+
```

### Step-by-Step Process:

1. **Dockerfile Likho** - Instructions likho ki image kaise bane
2. **Image Build Karo** - `docker build` se Dockerfile se image banti hai
3. **Image Push Karo** - Registry (Docker Hub, ECR) pe store karo
4. **Container Run Karo** - Image se container start hota hai

### Core Concepts:

| Concept | Description |
|---------|-------------|
| **Image** | Read-only template with instructions |
| **Container** | Running instance of an image |
| **Dockerfile** | Text file with build instructions |
| **Registry** | Storage for Docker images |
| **Volume** | Persistent data storage |
| **Network** | Container communication |

---

## Docker Architecture

```
+----------------------------------------------------------+
|                      Docker Client                        |
|  (docker build, docker pull, docker run)                 |
+----------------------------------------------------------+
                           |
                           | REST API
                           v
+----------------------------------------------------------+
|                      Docker Host                          |
| +------------------------------------------------------+ |
| |                   Docker Daemon                      | |
| |  (dockerd)                                           | |
| +------------------------------------------------------+ |
| |                                                      | |
| |  +------------+  +------------+  +------------+     | |
| |  | Container 1|  | Container 2|  | Container 3|     | |
| |  +------------+  +------------+  +------------+     | |
| |                                                      | |
| |  +------------+  +------------+  +------------+     | |
| |  |  Image 1   |  |  Image 2   |  |  Image 3   |     | |
| |  +------------+  +------------+  +------------+     | |
| +------------------------------------------------------+ |
+----------------------------------------------------------+
                           |
                           v
+----------------------------------------------------------+
|                    Docker Registry                        |
|  (Docker Hub, AWS ECR, Google GCR, Azure ACR)            |
+----------------------------------------------------------+
```

### Components:

1. **Docker Client** - CLI tool jo Docker daemon se baat karta hai
2. **Docker Daemon (dockerd)** - Background service jo containers manage karta hai
3. **Docker Registry** - Images store hoti hain (Docker Hub default hai)
4. **Docker Objects** - Images, Containers, Networks, Volumes

### Linux Features Docker Uses:

- **Namespaces** - Process isolation (PID, NET, MNT, UTS, IPC, USER)
- **Control Groups (cgroups)** - Resource limiting (CPU, Memory)
- **Union File Systems** - Layered file system (OverlayFS)

---

## Installation

### Windows

```powershell
# Docker Desktop download karo: https://www.docker.com/products/docker-desktop

# Ya winget se install karo
winget install Docker.DockerDesktop

# Verify installation
docker --version
docker run hello-world
```

### Linux (Ubuntu/Debian)

```bash
# Update packages
sudo apt-get update

# Install required packages
sudo apt-get install ca-certificates curl gnupg lsb-release

# Add Docker's official GPG key
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Set up repository
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker Engine
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Add user to docker group (no sudo needed)
sudo usermod -aG docker $USER

# Verify
docker --version
docker run hello-world
```

### macOS

```bash
# Homebrew se install karo
brew install --cask docker

# Ya Docker Desktop download karo
# https://www.docker.com/products/docker-desktop

# Verify
docker --version
```

---

## Basic Commands

### Image Commands

```bash
# Images list karo
docker images
docker image ls

# Image pull karo (download)
docker pull nginx
docker pull nginx:1.24          # Specific version
docker pull ubuntu:22.04

# Image search karo
docker search nginx

# Image delete karo
docker rmi nginx
docker rmi -f nginx             # Force delete
docker image rm nginx

# Image history dekho
docker history nginx

# Image inspect karo
docker inspect nginx

# Unused images delete karo
docker image prune
docker image prune -a           # All unused images
```

### Container Commands

```bash
# Container run karo
docker run nginx                         # Foreground
docker run -d nginx                      # Detached (background)
docker run -d --name my-nginx nginx      # With name
docker run -d -p 80:80 nginx             # Port mapping
docker run -d -p 8080:80 nginx           # Host:Container port
docker run -it ubuntu bash               # Interactive terminal

# Running containers dekho
docker ps
docker ps -a                             # All containers (including stopped)

# Container stop karo
docker stop my-nginx
docker stop $(docker ps -q)              # All containers stop

# Container start karo
docker start my-nginx

# Container restart karo
docker restart my-nginx

# Container delete karo
docker rm my-nginx
docker rm -f my-nginx                    # Force (even if running)
docker rm $(docker ps -aq)               # All containers delete

# Container logs dekho
docker logs my-nginx
docker logs -f my-nginx                  # Follow logs (real-time)
docker logs --tail 100 my-nginx          # Last 100 lines

# Container mein command run karo
docker exec my-nginx ls /etc/nginx
docker exec -it my-nginx bash            # Interactive shell
docker exec -it my-nginx sh              # For alpine images

# Container stats dekho
docker stats                             # All containers
docker stats my-nginx                    # Specific container

# Container inspect karo
docker inspect my-nginx

# Container ke andar files copy karo
docker cp file.txt my-nginx:/app/        # Host to container
docker cp my-nginx:/app/file.txt ./      # Container to host

# Container se image banao
docker commit my-nginx my-custom-nginx
```

### System Commands

```bash
# Docker info dekho
docker info
docker version

# Disk usage dekho
docker system df

# Cleanup (unused resources delete karo)
docker system prune                      # Stopped containers, unused networks, dangling images
docker system prune -a                   # All unused images
docker system prune -a --volumes         # Including volumes

# Docker events dekho
docker events
```

---

## Dockerfile

Dockerfile ek text file hai jo step-by-step instructions deti hai image banane ke liye.

### Basic Dockerfile Structure

```dockerfile
# Base image
FROM ubuntu:22.04

# Maintainer info (optional)
LABEL maintainer="your-email@example.com"

# Environment variables
ENV APP_HOME=/app
ENV NODE_ENV=production

# Working directory set karo
WORKDIR /app

# Files copy karo
COPY . .
# Ya
ADD . .

# Commands run karo (build time)
RUN apt-get update && apt-get install -y \
    curl \
    vim \
    && rm -rf /var/lib/apt/lists/*

# Port expose karo
EXPOSE 3000

# Container start hone pe ye command chalega
CMD ["node", "server.js"]
```

### Dockerfile Instructions

| Instruction | Description | Example |
|-------------|-------------|---------|
| `FROM` | Base image specify karo | `FROM node:18-alpine` |
| `LABEL` | Metadata add karo | `LABEL version="1.0"` |
| `ENV` | Environment variable set karo | `ENV NODE_ENV=production` |
| `WORKDIR` | Working directory set karo | `WORKDIR /app` |
| `COPY` | Files copy karo | `COPY package*.json ./` |
| `ADD` | Copy + extract archives + URLs | `ADD app.tar.gz /app` |
| `RUN` | Build time commands | `RUN npm install` |
| `EXPOSE` | Port document karo | `EXPOSE 3000` |
| `CMD` | Default command | `CMD ["npm", "start"]` |
| `ENTRYPOINT` | Fixed command | `ENTRYPOINT ["python"]` |
| `ARG` | Build time variables | `ARG VERSION=1.0` |
| `USER` | User switch karo | `USER node` |
| `VOLUME` | Volume mount point | `VOLUME /data` |
| `HEALTHCHECK` | Health check define karo | `HEALTHCHECK CMD curl -f http://localhost/` |

### Example Dockerfiles

#### Node.js Application

```dockerfile
# Use official Node.js image
FROM node:18-alpine

# Create app directory
WORKDIR /app

# Install dependencies first (layer caching)
COPY package*.json ./
RUN npm ci --only=production

# Copy app source
COPY . .

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001
USER nodejs

# Expose port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s \
    CMD wget --no-verbose --tries=1 --spider http://localhost:3000/health || exit 1

# Start command
CMD ["node", "server.js"]
```

#### Python Flask Application

```dockerfile
FROM python:3.11-slim

# Set environment variables
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY . .

# Create non-root user
RUN useradd -m appuser && chown -R appuser:appuser /app
USER appuser

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
```

#### Java Spring Boot Application

```dockerfile
# Build stage
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src ./src
RUN mvn package -DskipTests

# Runtime stage
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar

# Create non-root user
RUN addgroup -S spring && adduser -S spring -G spring
USER spring

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

#### Multi-stage Build (Optimized)

```dockerfile
# Stage 1: Build
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production
FROM node:18-alpine AS production
WORKDIR /app

# Copy only necessary files
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./

USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

### Build Commands

```bash
# Basic build
docker build -t myapp .

# With tag
docker build -t myapp:1.0 .
docker build -t myapp:latest -t myapp:1.0 .

# Different Dockerfile
docker build -f Dockerfile.prod -t myapp .

# Build arguments
docker build --build-arg VERSION=1.0 -t myapp .

# No cache (fresh build)
docker build --no-cache -t myapp .

# Target specific stage
docker build --target builder -t myapp:builder .

# Platform specific
docker build --platform linux/amd64 -t myapp .
```

---

## Docker Images

### Image Layers

Docker images layers mein banti hain. Har instruction ek layer create karti hai.

```
+----------------------------+
|   Container Layer (R/W)    |  <-- Writable
+----------------------------+
|   CMD ["node","server.js"] |  Layer 5
+----------------------------+
|   COPY . .                 |  Layer 4
+----------------------------+
|   RUN npm install          |  Layer 3
+----------------------------+
|   WORKDIR /app             |  Layer 2
+----------------------------+
|   FROM node:18-alpine      |  Layer 1 (Base)
+----------------------------+
```

### Image Tagging

```bash
# Tag image
docker tag myapp:latest myapp:1.0
docker tag myapp:latest username/myapp:1.0
docker tag myapp:latest 123456789.dkr.ecr.ap-south-1.amazonaws.com/myapp:1.0

# Push to Docker Hub
docker login
docker push username/myapp:1.0

# Push to AWS ECR
aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin 123456789.dkr.ecr.ap-south-1.amazonaws.com
docker push 123456789.dkr.ecr.ap-south-1.amazonaws.com/myapp:1.0

# Pull image
docker pull username/myapp:1.0
```

### Image Optimization Tips

```dockerfile
# BAD - Multiple RUN commands (multiple layers)
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get install -y vim
RUN rm -rf /var/lib/apt/lists/*

# GOOD - Single RUN command (one layer)
RUN apt-get update && apt-get install -y \
    curl \
    vim \
    && rm -rf /var/lib/apt/lists/*

# BAD - Copy everything first
COPY . .
RUN npm install

# GOOD - Copy package.json first (better caching)
COPY package*.json ./
RUN npm install
COPY . .
```

---

## Docker Containers

### Container Lifecycle

```
+--------+     +--------+     +---------+     +---------+
| Created| --> | Running| --> | Stopped | --> | Removed |
+--------+     +--------+     +---------+     +---------+
     |              |              |
     |              v              |
     |         +--------+          |
     +-------> | Paused | <--------+
               +--------+
```

### Run Options

```bash
# Basic run options
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]

# Common options:
-d, --detach          # Background mein run karo
-it                   # Interactive terminal
--name                # Container name
-p, --publish         # Port mapping (host:container)
-P                    # Publish all exposed ports
-e, --env             # Environment variable
--env-file            # Environment file
-v, --volume          # Volume mount
--mount               # Mount (verbose syntax)
-w, --workdir         # Working directory
--rm                  # Auto remove when stopped
--restart             # Restart policy
--network             # Network connect karo
--memory              # Memory limit
--cpus                # CPU limit
--user                # User specify karo
--privileged          # Extended privileges
```

### Examples

```bash
# Port mapping
docker run -d -p 80:80 nginx                    # Single port
docker run -d -p 80:80 -p 443:443 nginx         # Multiple ports
docker run -d -p 8080-8090:80-90 nginx          # Port range

# Environment variables
docker run -d -e MYSQL_ROOT_PASSWORD=secret mysql
docker run -d --env-file .env myapp

# Volume mounting
docker run -d -v /host/path:/container/path nginx
docker run -d -v myvolume:/data nginx            # Named volume
docker run -d -v $(pwd):/app node                # Current directory

# Resource limits
docker run -d --memory=512m --cpus=1 nginx
docker run -d --memory=1g --memory-reservation=512m nginx

# Restart policies
docker run -d --restart=no nginx                 # Default (no restart)
docker run -d --restart=always nginx             # Always restart
docker run -d --restart=unless-stopped nginx     # Unless manually stopped
docker run -d --restart=on-failure:5 nginx       # On failure, max 5 times

# Network
docker run -d --network=mynetwork nginx
docker run -d --network=host nginx               # Host network
docker run -d --network=none nginx               # No network

# Cleanup
docker run --rm -it ubuntu bash                  # Auto remove after exit
```

---

## Docker Networking

### Network Types

| Type | Description | Use Case |
|------|-------------|----------|
| **bridge** | Default network, containers isolated | Single host applications |
| **host** | Container uses host's network | Performance critical |
| **none** | No networking | Security isolation |
| **overlay** | Multi-host networking | Docker Swarm |
| **macvlan** | Assign MAC address | Legacy applications |

### Network Commands

```bash
# Networks list karo
docker network ls

# Network create karo
docker network create mynetwork
docker network create --driver bridge mynetwork
docker network create --subnet=172.20.0.0/16 mynetwork

# Network inspect karo
docker network inspect mynetwork

# Container ko network se connect karo
docker network connect mynetwork my-container
docker network disconnect mynetwork my-container

# Network delete karo
docker network rm mynetwork
docker network prune                    # Unused networks delete karo
```

### Examples

```bash
# Custom bridge network
docker network create app-network

# Containers run karo same network pe
docker run -d --name db --network app-network postgres
docker run -d --name api --network app-network -e DB_HOST=db myapi
docker run -d --name web --network app-network -p 80:80 nginx

# DNS automatically kaam karta hai - containers name se access ho sakte hain
# api container se: ping db (works!)
```

### Network Diagram

```
+--------------------------------------------+
|              Host Machine                   |
|                                            |
|  +--------------------------------------+  |
|  |         Docker Bridge Network        |  |
|  |          (app-network)               |  |
|  |  172.18.0.0/16                       |  |
|  |                                      |  |
|  |  +----------+  +----------+          |  |
|  |  |   db     |  |   api    |          |  |
|  |  |172.18.0.2|  |172.18.0.3|          |  |
|  |  +----------+  +----------+          |  |
|  |         |            |               |  |
|  +---------|------------|---------------+  |
|            |            |                  |
|  +---------v------------v---------+        |
|  |      Docker DNS                |        |
|  |  (Container name resolution)   |        |
|  +--------------------------------+        |
+--------------------------------------------+
```

---

## Docker Volumes

Volumes containers ke data ko persist karne ke liye use hote hain.

### Volume Types

1. **Named Volumes** - Docker manage karta hai
2. **Bind Mounts** - Host filesystem ka path
3. **tmpfs** - Memory mein store (temporary)

### Volume Commands

```bash
# Volume create karo
docker volume create mydata

# Volumes list karo
docker volume ls

# Volume inspect karo
docker volume inspect mydata

# Volume delete karo
docker volume rm mydata
docker volume prune                     # Unused volumes delete karo
```

### Using Volumes

```bash
# Named volume
docker run -d -v mydata:/data nginx
docker run -d --mount source=mydata,target=/data nginx

# Bind mount
docker run -d -v /host/path:/container/path nginx
docker run -d -v $(pwd):/app node
docker run -d --mount type=bind,source=/host/path,target=/container/path nginx

# Read-only volume
docker run -d -v mydata:/data:ro nginx

# tmpfs (memory)
docker run -d --tmpfs /tmp nginx
docker run -d --mount type=tmpfs,destination=/tmp nginx
```

### Volume Use Cases

```bash
# Database data persist karo
docker run -d \
    --name postgres \
    -v pgdata:/var/lib/postgresql/data \
    -e POSTGRES_PASSWORD=secret \
    postgres

# Development - code changes reflect karo
docker run -d \
    --name dev-app \
    -v $(pwd):/app \
    -v /app/node_modules \
    -p 3000:3000 \
    node npm run dev

# Configuration files mount karo
docker run -d \
    --name nginx \
    -v $(pwd)/nginx.conf:/etc/nginx/nginx.conf:ro \
    -p 80:80 \
    nginx
```

---

## Docker Compose

Docker Compose multi-container applications ko define aur run karne ke liye use hota hai.

### Installation

```bash
# Docker Desktop ke saath already installed hota hai

# Linux pe separately install karo
sudo apt-get install docker-compose-plugin

# Verify
docker compose version
```

### docker-compose.yml Structure

```yaml
version: '3.8'

services:
  web:
    image: nginx
    ports:
      - "80:80"
    
  api:
    build: ./api
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
    depends_on:
      - db
    
  db:
    image: postgres:15
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      POSTGRES_PASSWORD: secret

volumes:
  pgdata:

networks:
  default:
    driver: bridge
```

### Compose Commands

```bash
# Start services
docker compose up
docker compose up -d                    # Detached
docker compose up --build               # Rebuild images

# Stop services
docker compose down
docker compose down -v                  # Remove volumes too
docker compose down --rmi all           # Remove images too

# Service management
docker compose start
docker compose stop
docker compose restart
docker compose pause
docker compose unpause

# Logs dekho
docker compose logs
docker compose logs -f                  # Follow
docker compose logs api                 # Specific service

# Status dekho
docker compose ps
docker compose top

# Scale services
docker compose up -d --scale api=3

# Execute command
docker compose exec api bash
docker compose run api npm test

# Build images
docker compose build
docker compose build --no-cache
```

### Complete Example: Full-Stack Application

```yaml
# docker-compose.yml
version: '3.8'

services:
  # Frontend - React
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    volumes:
      - ./frontend:/app
      - /app/node_modules
    environment:
      - REACT_APP_API_URL=http://localhost:5000
    depends_on:
      - backend

  # Backend - Node.js
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    ports:
      - "5000:5000"
    volumes:
      - ./backend:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
      - DB_HOST=database
      - DB_PORT=5432
      - DB_NAME=myapp
      - DB_USER=postgres
      - DB_PASSWORD=secret
      - REDIS_HOST=redis
    depends_on:
      - database
      - redis

  # Database - PostgreSQL
  database:
    image: postgres:15-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: secret
    ports:
      - "5432:5432"

  # Cache - Redis
  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
    ports:
      - "6379:6379"

  # Reverse Proxy - Nginx
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/ssl:/etc/nginx/ssl:ro
    depends_on:
      - frontend
      - backend

  # Admin - pgAdmin
  pgadmin:
    image: dpage/pgadmin4
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@admin.com
      PGADMIN_DEFAULT_PASSWORD: admin
    ports:
      - "8080:80"
    depends_on:
      - database

volumes:
  postgres_data:
  redis_data:

networks:
  default:
    driver: bridge
```

### Environment Files

```bash
# .env file
POSTGRES_PASSWORD=secret
NODE_ENV=production
API_KEY=your-api-key
```

```yaml
# docker-compose.yml mein use karo
services:
  api:
    env_file:
      - .env
    environment:
      - DB_PASSWORD=${POSTGRES_PASSWORD}
```

### Profiles (Conditional Services)

```yaml
services:
  web:
    image: nginx
    
  debug:
    image: busybox
    profiles:
      - debug
      
  test:
    image: node
    profiles:
      - test
```

```bash
# Default services
docker compose up

# With debug profile
docker compose --profile debug up

# Multiple profiles
docker compose --profile debug --profile test up
```

---

## Docker Swarm

Docker Swarm Docker ka native clustering aur orchestration tool hai.

### Swarm Setup

```bash
# Initialize swarm (manager node)
docker swarm init
docker swarm init --advertise-addr 192.168.1.100

# Worker add karo
docker swarm join --token <token> <manager-ip>:2377

# Manager token get karo
docker swarm join-token manager

# Worker token get karo
docker swarm join-token worker

# Nodes dekho
docker node ls

# Leave swarm
docker swarm leave
docker swarm leave --force    # Manager ke liye
```

### Services

```bash
# Service create karo
docker service create --name web --replicas 3 -p 80:80 nginx

# Services list karo
docker service ls

# Service details
docker service ps web
docker service inspect web

# Scale service
docker service scale web=5

# Update service
docker service update --image nginx:1.24 web
docker service update --replicas 5 web

# Rollback
docker service rollback web

# Remove service
docker service rm web
```

### Stack (Compose for Swarm)

```yaml
# docker-stack.yml
version: '3.8'

services:
  web:
    image: nginx
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure
      placement:
        constraints:
          - node.role == worker
    ports:
      - "80:80"
    networks:
      - webnet

networks:
  webnet:
    driver: overlay
```

```bash
# Deploy stack
docker stack deploy -c docker-stack.yml mystack

# Stacks list karo
docker stack ls

# Stack services
docker stack services mystack

# Stack tasks
docker stack ps mystack

# Remove stack
docker stack rm mystack
```

---

## Best Practices

### Dockerfile Best Practices

```dockerfile
# 1. Use specific image tags
# BAD
FROM node:latest
# GOOD
FROM node:18.19-alpine3.19

# 2. Use multi-stage builds
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:18-alpine
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/index.js"]

# 3. Use .dockerignore
# .dockerignore file
node_modules
.git
*.log
.env

# 4. Don't run as root
RUN addgroup -S app && adduser -S app -G app
USER app

# 5. Minimize layers - combine RUN commands
RUN apt-get update && \
    apt-get install -y curl vim && \
    rm -rf /var/lib/apt/lists/*

# 6. Use COPY instead of ADD (unless extracting)
COPY package.json .     # Preferred
ADD archive.tar.gz /app # Only for extraction

# 7. Set HEALTHCHECK
HEALTHCHECK --interval=30s --timeout=3s \
    CMD curl -f http://localhost:3000/health || exit 1

# 8. Use ARG for build-time variables
ARG NODE_ENV=production
ENV NODE_ENV=$NODE_ENV

# 9. Order instructions by change frequency
# (Least changing first for better caching)
COPY package*.json ./    # Changes rarely
RUN npm install          # Cached if package.json same
COPY . .                 # Changes often
```

### Security Best Practices

```bash
# 1. Scan images for vulnerabilities
docker scan myimage
docker scout cves myimage

# 2. Don't store secrets in images
# BAD
ENV API_KEY=secret123
# GOOD - use secrets at runtime
docker run -e API_KEY=$API_KEY myapp

# 3. Use read-only filesystem
docker run --read-only myapp

# 4. Limit resources
docker run --memory=512m --cpus=1 myapp

# 5. Use non-root user
docker run --user 1000:1000 myapp

# 6. Use trusted base images
FROM cgr.dev/chainguard/node:latest

# 7. Keep images updated
docker pull myimage:latest

# 8. Use Docker Content Trust
export DOCKER_CONTENT_TRUST=1
docker push myimage
```

### Performance Best Practices

```dockerfile
# 1. Use alpine images (smaller size)
FROM node:18-alpine

# 2. Remove unnecessary files
RUN rm -rf /var/cache/apk/*

# 3. Use .dockerignore
node_modules
.git
*.md
tests/

# 4. Combine commands to reduce layers
RUN npm ci --only=production && \
    npm cache clean --force

# 5. Use build cache effectively
COPY package*.json ./
RUN npm install
COPY . .
```

---

## Advanced Topics

### Docker BuildKit

```bash
# Enable BuildKit
export DOCKER_BUILDKIT=1

# Ya docker build ke saath
DOCKER_BUILDKIT=1 docker build -t myapp .

# BuildKit features
# - Parallel stage execution
# - Better caching
# - Secret mounting
# - SSH forwarding
```

```dockerfile
# syntax=docker/dockerfile:1

# Secret mount karo (build time only)
RUN --mount=type=secret,id=npm_token \
    NPM_TOKEN=$(cat /run/secrets/npm_token) npm install

# SSH mount karo
RUN --mount=type=ssh git clone git@github.com:user/repo.git

# Cache mount karo
RUN --mount=type=cache,target=/root/.npm \
    npm install
```

### Multi-Platform Builds

```bash
# Builder create karo
docker buildx create --name mybuilder --use
docker buildx inspect --bootstrap

# Multi-platform build
docker buildx build --platform linux/amd64,linux/arm64 -t myapp:latest .

# Push with multiple platforms
docker buildx build --platform linux/amd64,linux/arm64 -t username/myapp:latest --push .
```

### Docker Security Scanning

```bash
# Docker Scout (new)
docker scout cves myimage
docker scout recommendations myimage

# Trivy (popular scanner)
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
    aquasec/trivy image myimage:latest

# Snyk
docker scan myimage
```

### Container Logging

```bash
# Logging drivers
docker run --log-driver=json-file --log-opt max-size=10m myapp
docker run --log-driver=syslog myapp
docker run --log-driver=awslogs --log-opt awslogs-group=myapp myapp

# Daemon level configuration (daemon.json)
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

### Docker Context (Multiple Hosts)

```bash
# List contexts
docker context ls

# Create new context
docker context create remote --docker "host=ssh://user@remote-host"

# Switch context
docker context use remote

# Run commands on remote host
docker ps    # Shows containers on remote host
```

---

## Troubleshooting

### Common Issues & Solutions

```bash
# 1. Container exits immediately
# Check logs
docker logs <container-id>

# Run interactively to debug
docker run -it myimage bash

# 2. Permission denied
# Add user to docker group
sudo usermod -aG docker $USER
# Logout and login again

# 3. Port already in use
# Find process using port
netstat -tulpn | grep :80
# Kill process or use different port
docker run -p 8080:80 nginx

# 4. No space left on device
# Clean up
docker system prune -a --volumes

# Check disk usage
docker system df

# 5. Cannot connect to Docker daemon
# Start Docker service
sudo systemctl start docker
# Check status
sudo systemctl status docker

# 6. Image won't build
# Build without cache
docker build --no-cache -t myapp .

# Check Dockerfile syntax
docker build --progress=plain -t myapp .

# 7. Container can't reach internet
# Check DNS
docker run --rm alpine ping google.com

# Use custom DNS
docker run --dns 8.8.8.8 myapp

# 8. Volume permission issues
# Match UID/GID
docker run -u $(id -u):$(id -g) -v $(pwd):/app myapp
```

### Debugging Commands

```bash
# Container mein shell
docker exec -it <container> bash
docker exec -it <container> sh

# Process list
docker exec <container> ps aux

# Network debugging
docker exec <container> ip addr
docker exec <container> netstat -tulpn
docker exec <container> curl localhost:3000

# File system debugging
docker exec <container> ls -la /app
docker exec <container> cat /etc/hosts

# Real-time stats
docker stats <container>

# Events
docker events

# Inspect everything
docker inspect <container>
docker inspect --format='{{.NetworkSettings.IPAddress}}' <container>
```

### Useful One-Liners

```bash
# Stop all containers
docker stop $(docker ps -q)

# Remove all containers
docker rm $(docker ps -aq)

# Remove all images
docker rmi $(docker images -q)

# Remove dangling images
docker images -f "dangling=true" -q | xargs docker rmi

# Get container IP
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container>

# Copy file from container
docker cp <container>:/path/to/file ./file

# Enter stopped container
docker commit <stopped-container> debug-image
docker run -it debug-image bash

# Export container filesystem
docker export <container> > container.tar

# Save image
docker save myimage > myimage.tar

# Load image
docker load < myimage.tar
```

---

## Quick Reference Card

```
+----------------------------------------------------------+
|                    DOCKER CHEAT SHEET                     |
+----------------------------------------------------------+

IMAGES
  docker images                    List images
  docker pull <image>              Download image
  docker build -t <name> .         Build image
  docker push <image>              Push to registry
  docker rmi <image>               Remove image

CONTAINERS
  docker run -d <image>            Run detached
  docker run -it <image> bash      Run interactive
  docker ps                        List running
  docker ps -a                     List all
  docker stop <container>          Stop container
  docker rm <container>            Remove container
  docker logs <container>          View logs
  docker exec -it <container> sh   Enter container

VOLUMES
  docker volume create <name>      Create volume
  docker volume ls                 List volumes
  docker run -v <vol>:/path        Mount volume

NETWORKS
  docker network create <name>     Create network
  docker network ls                List networks
  docker run --network <net>       Use network

COMPOSE
  docker compose up -d             Start services
  docker compose down              Stop services
  docker compose logs              View logs
  docker compose ps                List services

CLEANUP
  docker system prune              Clean up
  docker system prune -a           Clean all unused

+----------------------------------------------------------+
```

---

*Document Created: February 14, 2026*
*Docker version referenced: 24.x*

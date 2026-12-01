# UrbanAlert — Cloud Deployment

## Overview

UrbanAlert is a web application deployed using containerization technologies as part of the Virtualization and Cloud Computing academic module at ENIAD.

This repository contains the infrastructure and configuration required to deploy the application without accessing its source code.

## Technology Stack

- Backend: Spring Boot, Java 21
- Frontend: Angular, Nginx
- Database: PostgreSQL 16
- Containerization: Docker
- Orchestration: Docker Compose
- Container Registry: Docker Hub
- Cloud Provider: Microsoft Azure (planned)

## Prerequisites

- Docker
- Docker Compose
- Git
- Access to the private Docker Hub repository

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/USERNAME/urbanalert-cloud-deployment.git
cd urbanalert-cloud-deployment
```

### 2. Configure environment variables

```bash
cp .env.example .env
cp backend/.env.example backend/.env
```

Configure database credentials, a valid Base64-encoded JWT signing key, and the required external service credentials.

### 3. Authenticate with Docker Hub

```bash
docker login
```

### 4. Pull Docker images

```bash
docker compose pull
```

### 5. Start the application

```bash
docker compose up -d
```

### 6. Check container status

```bash
docker compose ps
```

## Application Access

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Backend | http://localhost:8080/api |
| PostgreSQL | localhost:5433 |

## Useful Commands

```bash
# View logs
docker compose logs -f

# Stop services
docker compose stop

# Restart services
docker compose start

# Update images
docker compose pull
docker compose up -d

# Remove containers while preserving database volumes
docker compose down
```

## Security

- Environment files must not be committed to Git.
- JWT secrets and API credentials must be supplied at runtime.
- Docker images are hosted in a private repository.
- Database data is persisted using Docker volumes.

## Current Limitations

The Similarity Service and SMTP server are not included in the current Docker Compose configuration.

## Roadmap

- [x] Backend containerization
- [x] Frontend containerization
- [x] PostgreSQL integration
- [x] Docker Compose orchestration
- [ ] Team deployment validation
- [ ] Microsoft Azure deployment
- [ ] CI/CD pipeline
- [ ] Monitoring and observability

## Academic Context

- Institution: ENIAD
- Module: Virtualization and Cloud Computing
- Project: UrbanAlert Cloud Deployment
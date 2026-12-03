# ElectroMart – Electronics E-Commerce Platform

A microservices-based electronics e-commerce platform designed to organise product management, user services, order processing, payments, search and notifications through independently structured backend services.

## Project Overview

ElectroMart is an electronics shopping platform built around a distributed microservices architecture. It separates major e-commerce functionalities into individual services to support modular development, service management and scalable deployment.

The platform combines a React frontend with backend services developed using Python, Node.js and Java, supported by multiple database and infrastructure technologies.

## Key Modules

- **Frontend:** User-facing electronics shopping interface.
- **API Gateway:** Centralised API routing and request handling.
- **User Service:** User registration, authentication and profile management.
- **Product Service:** Product catalogue and inventory management.
- **Order Service:** Order processing and status management.
- **Payment Service:** Payment-related operations.
- **Search Service:** Product search and filtering.
- **Notification Service:** Email, SMS and order notifications.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js, TypeScript |
| API Gateway | Node.js, Express.js |
| Product Service | Python, FastAPI |
| User Service | Node.js, MongoDB |
| Order Service | Java, Spring Boot |
| Payment Service | Node.js, Redis |
| Search Service | Python, FastAPI, Elasticsearch |
| Notification Service | Python, FastAPI, MongoDB |
| Databases | PostgreSQL, MongoDB, Redis |
| Containerisation | Docker, Docker Compose |
| Orchestration | Kubernetes |
| Monitoring | Prometheus, Grafana |

## Architecture

```text
                 React Frontend
                       |
                  API Gateway
                       |
       +---------------+---------------+
       |               |               |
   User Service   Product Service   Order Service
       |               |               |
    MongoDB        PostgreSQL      PostgreSQL
       |
       +---------- Payment Service
       |                  |
       |                Redis
       |
       +---------- Search Service
       |                  |
       |             Elasticsearch
       |
       +---------- Notification Service
                          |
                        MongoDB
```

## Project Structure

```text
ElectroMart/
│
├── services/
│   ├── frontend/
│   ├── api-gateway/
│   ├── user-service/
│   ├── product-service/
│   ├── order-service/
│   ├── payment-service/
│   ├── search-service/
│   └── notification-service/
│
├── k8s/
│   ├── frontend/
│   ├── api-gateway/
│   ├── user-service/
│   ├── product-service/
│   ├── order-service/
│   ├── payment-service/
│   ├── search-service/
│   ├── notification-service/
│   ├── shared/
│   └── monitoring/
│
├── init-scripts/
├── monitoring/
├── performance-tests/
├── docker-compose.yml
├── deploy.sh
├── QUICK_START.md
├── KUBERNETES_STRUCTURE.md
└── README.md
```

## Getting Started

### Prerequisites

- Docker and Docker Compose
- Node.js 18+
- Python 3.9+
- Java 17+
- Git

### Clone the Repository

```bash
git clone <repository-url>
cd electromart-main
```

### Run with Docker Compose

```bash
docker-compose up -d
```

Refer to `QUICK_START.md` for the project-specific setup instructions.

## Deployment and Infrastructure

The project includes configuration for:

- Docker-based service containerisation
- Docker Compose orchestration
- Kubernetes deployments and services
- Kubernetes ConfigMaps
- Database deployment configurations
- Prometheus monitoring
- Grafana dashboards
- CI/CD workflow configuration

## Learning and Development Areas

- Microservices architecture
- REST API development
- Python FastAPI
- PostgreSQL database integration
- Node.js and Express.js
- Java Spring Boot
- Docker and Kubernetes
- Distributed application architecture
- Monitoring and deployment practices

## Future Enhancements

- Improve service-to-service communication.
- Expand product catalogue and inventory functionality.
- Strengthen authentication and payment security.
- Improve automated testing and monitoring.
- Enhance deployment automation.

## Security

Sensitive configuration values should be maintained through environment variables or secure secret-management solutions. Review Kubernetes Secret manifests and configuration files before deployment or public publication.

## Project Status

The repository contains application services, infrastructure configurations and deployment resources. Individual services and deployment workflows should be tested and configured before production use.

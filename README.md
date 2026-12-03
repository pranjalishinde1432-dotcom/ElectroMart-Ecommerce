# ElectroMart – Electronics E-Commerce Platform

An electronics e-commerce platform organised around a microservices architecture, with separate services for product management, users, orders, payments, search and notifications.

> **Project attribution:** This repository contains an existing project codebase used for reference and learning. It is not presented as an independently developed project. Original source: [Add the original repository or author link here].

## Overview

ElectroMart demonstrates how an e-commerce application can be organised into multiple services, with each service responsible for a specific business function.

The project includes a React-based frontend, an API Gateway and backend services developed using Node.js, Python and Java. It also includes database, containerisation, orchestration and monitoring configurations.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js, TypeScript |
| API Gateway | Node.js, Express.js |
| User Service | Node.js, Express.js, MongoDB |
| Product Service | Python, FastAPI, PostgreSQL |
| Order Service | Java, Spring Boot, PostgreSQL |
| Payment Service | Node.js, Express.js, Redis |
| Search Service | Python, FastAPI, Elasticsearch |
| Notification Service | Python, FastAPI, MongoDB |
| Containerisation | Docker, Docker Compose |
| Orchestration | Kubernetes |
| Monitoring | Prometheus, Grafana |

## Architecture

The application follows a microservices-based structure.

Each service handles a separate responsibility:

- **Frontend:** Provides the user interface for the e-commerce application.
- **API Gateway:** Acts as the central entry point for API requests and service routing.
- **User Service:** Handles user registration, authentication and profile management.
- **Product Service:** Manages product catalogue and inventory-related operations.
- **Order Service:** Handles order processing and order status management.
- **Payment Service:** Provides payment-related service functionality.
- **Search Service:** Supports product search and filtering.
- **Notification Service:** Handles email, SMS and order-related notifications.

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

## Infrastructure and Deployment

The repository includes configuration files for:

- Docker Compose-based service orchestration.
- Kubernetes deployments and service configurations.
- ConfigMaps and environment configuration.
- Redis and Elasticsearch infrastructure.
- Prometheus and Grafana monitoring configurations.
- CI/CD workflow configuration.

These files provide a starting point for exploring containerised microservices deployment. Actual deployment readiness and functionality should be verified in the target environment.

## Getting Started

### Prerequisites

The project documentation identifies the following prerequisites:

- Docker and Docker Compose
- Node.js 18+
- Python 3.9+
- Java 17+
- Git

### Clone the Repository

```bash
git clone <repository-url>
cd electromart
```

### Start Using Docker Compose

```bash
docker-compose up -d
```

The original project documentation lists the following local endpoints:

| Component | URL |
|---|---|
| Frontend | http://localhost:3000 |
| API Gateway | http://localhost:8000 |
| API Documentation | http://localhost:8000/docs |

**Note:** These endpoints and startup instructions are documented in the supplied codebase and have not been independently verified.

For further instructions, refer to `QUICK_START.md`.

## Learning Areas

This codebase can be used as a reference for exploring:

- Microservices architecture
- REST API communication
- Python FastAPI services
- PostgreSQL database integration
- Docker containerisation
- Kubernetes deployment configuration
- Monitoring with Prometheus and Grafana

## Repository Status

This repository is provided as a reference codebase. Its services, integrations, security configuration and deployment instructions require independent review and testing before production use.

## Security Notice

- Do not commit real passwords, API keys, access tokens or payment credentials.
- Review Kubernetes Secret manifests before publishing.
- Use environment variables or an appropriate secret-management solution.
- Verify database access controls and application security settings.

## Licence and Attribution

The original licence and redistribution permissions must be confirmed before publishing or redistributing this codebase. Refer to the original author's repository for applicable licence and attribution information.

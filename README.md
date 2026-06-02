# Distributed-E-Commerce Backend

A production-grade microservices-based e-commerce backend built with **ASP.NET Core (.NET 8)**, 
demonstrating real-world patterns including event-driven architecture, distributed tracing, 
gRPC inter-service communication, and automated CI/CD pipelines.

---

## Architecture Overview

Client
│
▼
API Gateway (Ocelot + Keycloak Auth)
│
├──REST──→ Order Service
│               │
│               ├──gRPC──→ Inventory Service (stock check)
│               ├──gRPC──→ Payment Service (initiate payment)
│               └──Kafka──→ "order.created"
│
├──REST──→ Inventory Service
├──REST──→ Payment Service
└──REST──→ Notification Service
Kafka Events:
order.created     → Inventory Service (deduct stock)
→ Notification Service (order placed email)
payment.success   → Order Service (mark CONFIRMED)
→ Notification Service (receipt email)
payment.failed    → Order Service (mark FAILED)
→ Notification Service (retry email)

---

## Services

| Service | Responsibility | Port |
|---|---|---|
| **API Gateway** | Route requests, Keycloak token validation | 5000 |
| **Order Service** | Create and manage orders | 5001 |
| **Inventory Service** | Stock management, Redis caching | 5002 |
| **Payment Service** | Razorpay integration, webhook handling | 5003 |
| **Notification Service** | Consume events, send notifications | 5004 |

---

## Order Flow
User Places Order
│
▼
API Gateway (REST)
│
▼
Order Service
├──gRPC──→ Inventory Service → Stock Available? Yes/No
│
├──gRPC──→ Payment Service → Create Razorpay Order
│                                │
│                          Return Payment Link to User
│
└──Kafka──→ "order.created"
│
├──→ Inventory Service (deduct stock)
└──→ Notification Service (order placed)
User Pays via Razorpay
│
▼
Razorpay Webhook → Payment Service (HMAC SHA256 verified)
│
├── Payment Success → Kafka "payment.success"
│         ├──→ Order Service (CONFIRMED)
│         └──→ Notification Service (receipt)
│
└── Payment Failed → Kafka "payment.failed"
├──→ Order Service (FAILED)
└──→ Notification Service (retry)

---

## Tech Stack

| Category | Technology |
|---|---|
| Backend | ASP.NET Core (.NET 8) |
| API Gateway | Ocelot |
| Auth | Keycloak (OAuth 2.0) |
| Inter-service (sync) | gRPC |
| Message Broker | Apache Kafka |
| Cache | Redis |
| Payment | Razorpay |
| Databases | PostgreSQL, MongoDB |
| Observability | OpenTelemetry + Prometheus + Loki + Grafana |
| CI/CD | Jenkins |
| Containers | Docker + Docker Compose |
| Version Control | Git |

---

## Observability Stack

All Services
│
▼
OpenTelemetry Collector
├── Traces  ──→ Tempo
├── Metrics ──→ Prometheus
└── Logs    ──→ Loki
│
▼
Grafana
(Unified Dashboard)

**Grafana Dashboards:**
- Order success/failure rate
- Payment processing latency
- Kafka consumer lag
- Redis cache hit/miss ratio
- End-to-end request trace per order

---

## Database Design

| Service | Database | Why |
|---|---|---|
| Order Service | PostgreSQL | Transactional, ACID compliance |
| Inventory Service | PostgreSQL | Stock consistency |
| Payment Service | PostgreSQL | Financial records |
| Notification Service | MongoDB | Flexible log schema |
| Caching | Redis | High-speed stock queries |

---

## Project Structure
Ecommerce-backend/
│
├── services/
│   ├── OrderService/
│   ├── InventoryService/
│   ├── PaymentService/
│   ├── NotificationService/
│   └── ApiGateway/
│
├── infrastructure/
│   ├── prometheus/
│   │   └── prometheus.yml
│   ├── grafana/
│   └── loki/
│
├── jenkins/
│   └── Jenkinsfile
│
├── docker-compose.yml
└── README.md

---

## Getting Started

### Prerequisites
- Docker Desktop
- .NET 8 SDK
- Git

### Run Infrastructure

```bash
git clone https://github.com/Kushagra926/Distributed-E-Commerce.git
cd ecommerce-backend
docker-compose up -d
```
---

## CI/CD Pipeline (Jenkins)

Each service has its own pipeline:
Git Push
│
▼
Jenkins Pipeline
├── Build .NET Service
├── Run Unit Tests
├── Build Docker Image
├── Push to Docker Hub
└── Deploy via Docker Compose

---

## Screenshots

> _Grafana Dashboard, Swagger UI, and Keycloak screenshots will be added after deployment_

---

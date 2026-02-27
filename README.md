# Shopizer Infrastructure

Local Kubernetes infrastructure for the [Shopizer](https://shopizer.com/) e-commerce platform, managed with Terraform and deployed via Colima on macOS.

## Architecture

```mermaid
graph TB
    subgraph User["User / Browser"]
        U1["Storefront<br/>localhost:30030"]
        U2["Admin Panel<br/>localhost:30042"]
        U3["API / Swagger<br/>localhost:30080"]
    end

    subgraph Colima["macOS — Colima (Kubernetes)"]
        subgraph NS["Namespace: shopizer"]
            SHOP["shopizer-shop<br/>React SPA<br/>Nginx · NodePort 30030"]
            ADMIN["shopizer-admin<br/>Angular SPA<br/>Nginx · NodePort 30042"]
            API["shopizer-backend<br/>Spring Boot (Java 11)<br/>NodePort 30080"]

            subgraph DB["StatefulSet"]
                MYSQL["MySQL 8.0<br/>Database: SALESMANAGER<br/>Port 3306 (headless)"]
                PVC["PersistentVolumeClaim<br/>5 Gi · local-path"]
            end

            CM_SHOP["ConfigMap<br/>shop-config"]
            CM_ADMIN["ConfigMap<br/>admin-config"]
            CM_API["ConfigMap<br/>backend-config"]
            SEC["Secret<br/>mysql-secret"]
        end
    end

    subgraph IaC["Infrastructure as Code"]
        TF["Terraform<br/>Kubernetes Provider"]
        MK["Makefile<br/>build · deploy · teardown"]
        DK["Docker Images<br/>backend / admin / shop"]
    end

    U1 --> SHOP
    U2 --> ADMIN
    U3 --> API

    SHOP -- "HTTP API calls" --> API
    ADMIN -- "HTTP API calls" --> API
    API -- "JDBC :3306" --> MYSQL
    MYSQL --- PVC

    CM_SHOP -.->|env inject| SHOP
    CM_ADMIN -.->|env inject| ADMIN
    CM_API -.->|env vars| API
    SEC -.->|root password| MYSQL

    TF -- "applies" --> NS
    MK -- "orchestrates" --> TF
    MK -- "builds" --> DK
    DK -- "pulls into" --> NS
```

## Services

| Service | URL | Technology |
|---|---|---|
| React Storefront | http://localhost:30030 | React · Nginx |
| Angular Admin | http://localhost:30042 | Angular · Nginx |
| Spring Boot API | http://localhost:30080 | Java 11 · Spring Boot |
| Swagger UI | http://localhost:30080/swagger-ui.html | SpringDoc |
| MySQL | localhost:3306 (cluster-internal) | MySQL 8.0 |

## Stack

- **Orchestration** — Kubernetes (k3s via [Colima](https://github.com/abiosoft/colima))
- **IaC** — Terraform (Kubernetes Provider)
- **Backend** — Spring Boot REST API, stateless, Spring profile `mysql`
- **Frontend** — React storefront + Angular admin, both served by Nginx
- **Database** — MySQL 8.0 StatefulSet with a 5 Gi persistent volume
- **Config** — Kubernetes ConfigMaps (env injection) + Secrets (credentials)

## Quick Start

```bash
# Bring everything up (starts Colima, builds images, applies Terraform)
make up

# Check running pods and services
make status

# Tail logs
make logs-backend
make logs-admin
make logs-shop

# Tear everything down
make down
```

## Project Layout

```
shopizer-infra/
├── Makefile              # Deployment orchestration
├── terraform/
│   ├── main.tf           # Provider config & namespace
│   ├── backend.tf        # Spring Boot API deployment
│   ├── mysql.tf          # MySQL StatefulSet & PVC
│   ├── admin.tf          # Angular admin deployment
│   ├── shop.tf           # React storefront deployment
│   ├── dashboard.tf      # Kubernetes dashboard access
│   ├── variables.tf      # Input variables
│   └── outputs.tf        # Exposed URLs & tokens
└── docker/
    ├── backend/Dockerfile # Java 11 (Eclipse Temurin) runtime
    ├── admin/Dockerfile   # Nginx + Angular
    └── shop/Dockerfile    # Nginx + React
```

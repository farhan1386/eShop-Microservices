# 🛒 eShop — Cloud-Native Microservices Learning Lab (.NET 10)

A hands-on distributed systems engineering repository built from scratch to master **Microservices Architecture**, **RabbitMQ & MassTransit**, **Docker**, and **Kubernetes** using **.NET 10**, **C# 14**, **YARP API Gateway**, **Dapper**, and **SQL Server 2022** across **45 modular projects**.

---

## 🎯 Core Learning Pillars & Hands-On Goals

| Pillar | Technologies | What This Repository Practices |
| :--- | :--- | :--- |
| **1. Microservices Architecture** | .NET 10, YARP, Dapper, SQL Server | Bounded contexts, Database-per-Service isolation (9 DBs), YARP reverse-proxy routing, Correlation IDs, and Optimistic Concurrency (`ROWVERSION`). |
| **2. Event-Driven Messaging** | RabbitMQ, MassTransit | Asynchronous publish/subscribe choreography, incremental retries, dead-letter queues, and the **Transactional Outbox Pattern** (`t_outbox_event`). |
| **3. Containerization** | Docker, Docker Compose | Multi-stage `.NET` Dockerfiles, isolated container bridge networks (`eshop.mesh`), persistent SQL volumes, and sequential port mapping. |
| **4. Container Orchestration** | Kubernetes (`k8s`) | Service Deployments, `ClusterIP`/`LoadBalancer` services, `ConfigMap`, `Secret`, readiness/liveness probes (`/healthz`), and horizontal pod scaling. |

---

## 📑 Table of Contents

1. [The 5 Golden Rules of Microservices](#-the-5-golden-rules-of-microservices)
2. [Introduction & Architectural Vision](#1-introduction--architectural-vision)
3. [Technology Stack](#2-technology-stack)
4. [Database Design & Isolation Matrix](#3-database-design--isolation-matrix)
5. [Solution Architecture & Project Layout (45 Projects)](#4-solution-architecture--project-layout-45-projects)
6. [Event-Driven Messaging (RabbitMQ & MassTransit)](#5-event-driven-messaging-rabbitmq--masstransit)
7. [Docker & Local Orchestration Topology](#6-docker--local-orchestration-topology)
8. [Docker & Kubernetes (`Deployment/`) Learning Blueprint](#7-docker--kubernetes-deployment-learning-blueprint)

---

## 💡 The 5 Golden Rules of Microservices

Building a production-grade distributed architecture requires a shift in mindset from traditional monolithic thinking. To maintain system uptime, data integrity, and engineering velocity, this architecture strictly enforces **5 Golden Rules**:

### 1. Database Per Service (Strict Data Isolation)
* **The Rule:** Each microservice **must** completely own its own database (`eShop_OrderDb`, `eShop_InventoryDb`, etc.).
* **The Constraint:** A microservice is strictly forbidden from directly connecting to, querying, or modifying another service's database tables.
* **Why it matters:** Direct cross-database joins create tight coupling. If the Product team changes a column schema, it breaks the Order Service instantly. Data synchronization between services happens *only* via public APIs or asynchronous integration events.

### 2. Asynchronous Event-Driven Communication over HTTP
* **The Rule:** Use message brokers (**RabbitMQ** via **MassTransit**) for cross-service transactions and downstream notifications. Avoid synchronous chaining (`Service A` → `Service B` → `Service C` over HTTP).
* **The Constraint:** Use HTTP/HTTPS (via **YARP API Gateway**) *only* for direct client-to-backend ingress requests or quick data lookups.
* **Why it matters:** Synchronous HTTP chains introduce cascading runtime failures. If `NotificationService` goes offline or slows down, it will not block `PaymentService` or lock up checkout execution in `OrderService`.

### 3. Centralized Ingress (The API Gateway Pattern)
* **The Rule:** Frontend clients (React, Mobile apps) must communicate **exclusively** with a single entry point: the **YARP API Gateway**.
* **The Constraint:** Frontend clients never talk directly to individual backend microservices or expose their internal port ranges.
* **Why it matters:** The Gateway centralizes cross-cutting concerns—CORS policies, Correlation ID propagation, rate limiting, and reverse-proxy routing—keeping downstream services clean and isolated behind the firewall.

### 4. Protect Against the "Dual Write" Fallacy
* **The Rule:** Never write to a local database and publish an event to a message broker in the same standard code block without atomic guarantees. Always use the **Transactional Outbox Pattern**.
* **The Constraint:** Persist the integration event inside the microservice's local database (`t_outbox_event`) within the exact same atomic transaction scope (`IUnitOfWork`) as your business data.
* **Why it matters:** If the database commits right before a transient RabbitMQ network drop, downstream services miss the event and data drifts out of sync. A background outbox worker guarantees **at-least-once** message delivery.

### 5. Design for Concurrency and Eventual Consistency
* **The Rule:** Accept that data across distributed systems is **eventually consistent**, and enforce defensive concurrency protections at the storage tier using **Optimistic Concurrency Control**.
* **The Constraint:** High-traffic services such as `InventoryService` enforce row-version checks using SQL Server `ROWVERSION` byte tokens inside update filters (`WHERE [f_row_version] = @f_row_version`).
* **Why it matters:** Multiple service instances running in parallel can process concurrent orders at the exact same millisecond. Version verification prevents lost updates, race conditions, and negative stock balances.
---

## 1. Introduction & Architectural Vision

**eShop** is a hands-on reference blueprint for practicing distributed systems engineering in modern .NET. The platform emphasizes runtime decoupling, transactional data safety, and high-throughput SQL persistence.

* **Domain-Aligned Microservices:** 9 cohesive bounded contexts with isolated SQL Server databases and standardized 5-project layering (`API`, `BusinessLogic`, `Database`, `Models`, `Tests`).
* **Asynchronous Choreography:** Event-driven workflows powered by **MassTransit** and **RabbitMQ** with automatic retry policies and Transactional Outbox persistence.
* **High-Throughput Persistence:** Lightweight **Dapper** data access paired with explicit SQL Server Database Projects (`.sqlproj`) and Unit of Work (`IUnitOfWork`) transaction management.
* **Unified Edge Ingress:** Centralized routing, rate limiting, CORS, and Correlation ID injection via **YARP Reverse Proxy**.

---

## 2. Technology Stack

| Layer / Concern | Technology |
| :--- | :--- |
| **Runtime & Language** | .NET 10 (ASP.NET Core 10 Web API), C# 14 |
| **Data Access & Storage** | Dapper, Microsoft SQL Server 2022, SQL Server Database Projects (`.Database`) |
| **Messaging & Event Bus** | RabbitMQ (AMQP 0-9-1), MassTransit |
| **API Gateway & Routing** | YARP (Yet Another Reverse Proxy) |
| **Containerization & Orchestration** | Docker Engine, Docker Compose, Kubernetes (`k8s`) |
| **Observability & Testing** | Serilog, OpenTelemetry, Correlation ID Middleware, xUnit, Moq |

---

## 3. Database Design & Isolation Matrix

Every microservice owns its dedicated SQL Server database schema. Cross-database queries are prohibited; state synchronization occurs strictly via integration events.

```text
  ┌─────────────────────────────────────────────────────────────────────┐
  │                        eShop Distributed Mesh                       │
  └─────────────────────────────────────────────────────────────────────┘
           │                  │                  │                  │
           ▼                  ▼                  ▼                  ▼
    [eShop_AuthDb]     [eShop_CartDb]     [eShop_OrderDb]   [eShop_InventoryDb]
    - Credentials      - Active Baskets   - Order Ledger     - Stock Levels
    - Tokens & Roles   - Price Snapshots  - Outbox Events    - ROWVERSION Locks
```

| Database Name | Owner Service | Concurrency Strategy | Core Tables |
| :--- | :--- | :--- | :--- |
| **`eShop_AuthDb`** | `AuthService` | Unique Constraints / Optimistic | `t_user_credentials`, `t_refresh_token`, `t_role`, `t_user_role` |
| **`eShop_CartDb`** | `CartService` | State Replacement | `t_cart`, `t_cart_item` |
| **`eShop_CustomerDb`** | `CustomerService` | Standard Row State | `t_customer`, `t_customer_address` |
| **`eShop_InventoryDb`** | `InventoryService` | **Optimistic (`ROWVERSION`)** | `t_inventory_stock`, `t_inventory_history` |
| **`eShop_NotificationDb`** | `NotificationService` | Append-Only Audit | `t_notification_history` |
| **`eShop_OrderDb`** | `OrderService` | **Transactional Outbox** | `t_order`, `t_order_item`, `t_order_history`, `t_outbox_event` |
| **`eShop_PaymentDb`** | `PaymentService` | Transactional Ledger | `t_payment` |
| **`eShop_ProductDb`** | `ProductService` | Read-Optimized Indexing | `t_product`, `t_product_category` |
| **`eShop_ShippingDb`** | `ShippingService` | State Machine Tracking | `t_shipping_manifest`, `t_shipping_history` |

### 🗺️ Entity-Relationship (ER) Diagrams by Bounded Context

> **Legend:** Solid lines (`||--o{`) represent physical SQL Server `FOREIGN KEY` constraints within the same database; dashed lines (`||..o{`) represent logical cross-service UUID links synchronized via MassTransit/RabbitMQ events.

#### 1. Identity & Customer Contexts (`eShop_AuthDb` & `eShop_CustomerDb`)
```mermaid
erDiagram
    t_user_credentials {
        int f_iid PK
        uniqueidentifier f_uid UK
        uniqueidentifier f_customer_uid FK
        nvarchar f_username UK
        bit f_is_locked_out
    }
    t_role {
        int f_iid PK
        uniqueidentifier f_uid UK
        nvarchar f_name UK
    }
    t_user_role {
        int f_iid PK
        uniqueidentifier f_uid UK
        uniqueidentifier f_user_credentials_uid FK
        uniqueidentifier f_role_uid FK
    }
    t_refresh_token {
        int f_iid PK
        uniqueidentifier f_uid UK
        uniqueidentifier f_user_credentials_uid FK
        nvarchar f_token UK
        datetime2 f_expires_date
        bit f_is_revoked
    }
    t_customer {
        int f_iid PK
        uniqueidentifier f_uid UK
        nvarchar f_email UK
        nvarchar f_fname
        nvarchar f_lname
    }
    t_customer_address {
        int f_iid PK
        uniqueidentifier f_uid UK
        uniqueidentifier f_customer_uid FK
        nvarchar f_street
        nvarchar f_city
        nvarchar f_postal_code
    }

    t_user_credentials ||--o{ t_user_role : "assigned"
    t_role ||--o{ t_user_role : "grants"
    t_user_credentials ||--o{ t_refresh_token : "issues"
    t_customer ||--o{ t_customer_address : "has"
    t_customer ||..|| t_user_credentials : "logical f_customer_uid"
```

#### 2. Catalog, Cart & Inventory Contexts (`eShop_ProductDb`, `eShop_CartDb` & `eShop_InventoryDb`)
```mermaid
erDiagram
    t_product_category {
        int f_iid PK
        uniqueidentifier f_uid UK
        nvarchar f_name UK
    }
    t_product {
        int f_iid PK
        uniqueidentifier f_uid UK
        uniqueidentifier f_category_uid FK
        nvarchar f_name
        nvarchar f_sku UK
        decimal f_price
    }
    t_cart {
        int f_iid PK
        uniqueidentifier f_uid UK
        uniqueidentifier f_customer_uid UK
    }
    t_cart_item {
        int f_iid PK
        uniqueidentifier f_uid UK
        uniqueidentifier f_cart_uid FK
        uniqueidentifier f_product_uid
        int f_quantity
        decimal f_price_snapshot
    }
    t_inventory_stock {
        int f_iid PK
        uniqueidentifier f_uid UK
        uniqueidentifier f_product_uid UK
        int f_quantity
        int f_reserved
        rowversion f_row_version
    }

    t_product_category ||--o{ t_product : "categorizes"
    t_cart ||--o{ t_cart_item : "contains"
    t_product ||..o{ t_cart_item : "logical f_product_uid"
    t_product ||..|| t_inventory_stock : "logical f_product_uid"
```

#### 3. Order, Outbox, Payment & Shipping Contexts (`eShop_OrderDb`, `eShop_PaymentDb` & `eShop_ShippingDb`)
```mermaid
erDiagram
    t_order {
        int f_iid PK
        uniqueidentifier f_uid UK
        uniqueidentifier f_customer_uid
        datetime2 f_order_date
        decimal f_total_price
        nvarchar f_status
    }
    t_order_item {
        int f_iid PK
        uniqueidentifier f_uid UK
        uniqueidentifier f_order_uid FK
        uniqueidentifier f_product_uid
        int f_quantity
        decimal f_unit_price
    }
    t_order_history {
        int f_iid PK
        uniqueidentifier f_uid UK
        uniqueidentifier f_order_uid FK
        nvarchar f_old_status
        nvarchar f_new_status
    }
    t_outbox_event {
        int f_iid PK
        uniqueidentifier f_uid UK
        nvarchar f_event_type
        nvarchar f_payload
        nvarchar f_status
    }
    t_payment {
        int f_iid PK
        uniqueidentifier f_uid UK
        uniqueidentifier f_order_uid
        decimal f_amount
        nvarchar f_method
        nvarchar f_status
    }
    t_shipping_manifest {
        int f_iid PK
        uniqueidentifier f_uid UK
        uniqueidentifier f_order_uid UK
        nvarchar f_carrier_name
        nvarchar f_tracking_number
        nvarchar f_shipping_status
    }
    t_shipping_history {
        int f_iid PK
        uniqueidentifier f_uid UK
        uniqueidentifier f_shipping_manifest_uid FK
        nvarchar f_old_status
        nvarchar f_new_status
        nvarchar f_status_location
    }

    t_order ||--o{ t_order_item : "includes"
    t_order ||--o{ t_order_history : "tracks"
    t_order ||..o{ t_outbox_event : "atomic outbox"
    t_order ||..o{ t_payment : "logical f_order_uid"
    t_order ||..|| t_shipping_manifest : "logical f_order_uid"
    t_shipping_manifest ||--o{ t_shipping_history : "logs transit"
```

---


## 4. Solution Architecture & Project Layout (45 Projects)

The `eShop` solution comprises **45 projects** organized cleanly across Edge Gateways, Shared Infrastructure, Deployment Manifests, and 9 Domain Microservices:

```text
eShop Solution (45 Projects)
│
├── Deployment/                                # Dockerfiles, Docker Compose & Kubernetes manifests
│
├── Gateways/
│   └── eShop.APIGateway                       # YARP Reverse Proxy, CORS, Rate Limiting & Correlation IDs
│
├── Infrastructure/
│   ├── eShop.Contracts                        # Shared Integration Events, Common Base Models & Status Enums
│   ├── eShop.EventBus                         # MassTransit + RabbitMQ Configuration & Serialization Helpers
│   └── eShop.Shared                           # UnitOfWork, BaseRepository, Result<T>, Middleware & Logging
│
└── Services/
    ├── AuthService/                           # Identity, JWT Authentication & Role Management
    │   ├── eShop.AuthService.API
    │   ├── eShop.AuthService.BusinessLogic
    │   ├── eShop.AuthService.Database
    │   ├── eShop.AuthService.Models
    │   └── eShop.AuthService.Tests
    │
    ├── CartService/                           # Shopper Basket State & Checkout Initialization
    │   ├── eShop.CartService.API
    │   ├── eShop.CartService.BusinessLogic
    │   ├── eShop.CartService.Database
    │   ├── eShop.CartService.Models
    │   └── eShop.CartService.Tests
    │
    ├── CustomerService/                       # Customer Profiles & Shipping Address Book
    │   ├── eShop.CustomerService.API
    │   ├── eShop.CustomerService.BusinessLogic
    │   ├── eShop.CustomerService.Database
    │   ├── eShop.CustomerService.Models
    │   └── eShop.CustomerService.Tests
    │
    ├── InventoryService/                      # Warehouse Stock Tracking & Optimistic Concurrency
    │   ├── eShop.InventoryService.API
    │   ├── eShop.InventoryService.BusinessLogic
    │   ├── eShop.InventoryService.Database
    │   ├── eShop.InventoryService.Models
    │   └── eShop.InventoryService.Tests
    │
    ├── NotificationService/                   # Event-Driven Background Email/SMS/Alert Worker
    │   └── eShop.NotificationService.Worker
    │
    ├── OrderService/                          # Order Lifecycle & Transactional Outbox Persistence
    │   ├── eShop.OrderService.API
    │   ├── eShop.OrderService.BusinessLogic
    │   ├── eShop.OrderService.Database
    │   ├── eShop.OrderService.Models
    │   └── eShop.OrderService.Tests
    │
    ├── PaymentService/                        # Payment Processing & Financial Audit Ledger
    │   ├── eShop.PaymentService.API
    │   ├── eShop.PaymentService.BusinessLogic
    │   ├── eShop.PaymentService.Database
    │   ├── eShop.PaymentService.Models
    │   └── eShop.PaymentService.Tests
    │
    ├── ProductService/                        # Product Catalog, Pricing & Category Management
    │   ├── eShop.ProductService.API
    │   ├── eShop.ProductService.BusinessLogic
    │   ├── eShop.ProductService.Database
    │   ├── eShop.ProductService.Models
    │   └── eShop.ProductService.Tests
    │
    └── ShippingService/                       # Fulfillment Manifests & Delivery Tracking
        ├── eShop.ShippingService.API
        ├── eShop.ShippingService.BusinessLogic
        ├── eShop.ShippingService.Database
        ├── eShop.ShippingService.Models
        └── eShop.ShippingService.Tests
```

### Standard Microservice Layer Responsibilities
* **`.API`:** Thin ASP.NET Core HTTP endpoints, request validation, OpenAPI/Swagger metadata, and DI composition root.
* **`.BusinessLogic`:** Core domain workflows, orchestration services, Dapper repositories, and MassTransit event consumers/publishers.
* **`.Database`:** Declarative SQL Server Database Project (`.sqlproj`) managing tables, indexes, constraints, and `ROWVERSION` columns.
* **`.Models`:** Domain entities, request/response DTOs, and database parameter models.
* **`.Tests`:** Automated unit and behavioral verification suites powered by **xUnit** and **Moq**.

---

## 5. Event-Driven Messaging (RabbitMQ & MassTransit)

Cross-service workflows use **MassTransit over RabbitMQ** to broadcast domain events asynchronously without tight HTTP coupling.

```text
 [OrderService]
       │
 (Saves Outbox Row in eShop_OrderDb)
       │
 [OutboxPublisherWorker] ───(Publish)───► [ RabbitMQ Exchange ]
                                                  │
                        ┌─────────────────────────┴────────────────────────┐
                        ▼                                                  ▼
               [CartService Queue]                             [NotificationService Queue]
             (Clears Customer Cart)                           (Dispatches Order Confirmation)
```

### Integration Event Routing Matrix

| Integration Event | Producer Service | Consumer Services | System Side Effect |
| :--- | :--- | :--- | :--- |
| **`OrderSubmittedEvent`** | `OrderService` | `CartService`, `NotificationService` | Clears active shopper cart; sends order confirmation alert. |
| **`OrderPaidEvent`** | `OrderService` | `NotificationService` | Dispatches payment receipt notification. |
| **`PaymentCompletedEvent`** | `PaymentService` | `OrderService`, `NotificationService`, `ShippingService` | Confirms payment state; initiates fulfillment manifest. |
| **`InventoryReservedEvent`** | `InventoryService` | `OrderService` | Confirms stock allocation for order progression. |
| **`InventoryReleasedEvent`** | `InventoryService` | `OrderService`, `NotificationService` | Compensates stock reservation on payment/order cancellation. |
| **`CustomerRegisteredEvent`** | `CustomerService` | `NotificationService` | Sends onboarding welcome notification. |

### Reliability & Resiliency Guarantees
* **Incremental Retry Policy:** MassTransit consumers apply incremental retries (`Incremental(3, 5s, 5s)`) to absorb transient SQL locks or brief broker hiccups.
* **Transactional Outbox Pattern:** `OrderService` writes events to `t_outbox_event` inside the same `IUnitOfWork` SQL transaction as order records. `OutboxPublisherWorker` polls and publishes pending records to guarantee **at-least-once delivery**.

---

## 6. Docker & Local Orchestration Topology

All services follow a predictable **sequential port numbering scheme** so YARP reverse-proxy routes and local debugging stay clean and conflict-free.

```text
                        Inbound Client Traffic (HTTPS :7000 / HTTP :5000)
                                               │
                                               ▼
                                  ┌─────────────────────────┐
                                  │   eShop.APIGateway      │
                                  │   (YARP Reverse Proxy)  │
                                  └─────────────────────────┘
                                               │
        ┌──────────────┬──────────────┬────────┴───────┬──────────────┬──────────────┐
        ▼              ▼              ▼                ▼              ▼              ▼
  AuthService    CartService   CustomerService  InventoryService OrderService  Payment/Product/Shipping
  5010 / 7010    5020 / 7020     5030 / 7030      5040 / 7040    5050 / 7050    5060–5080 / 7060–7080
```

### Network Port & YARP Gateway Route Matrix

| Service / Gateway | HTTP Port | HTTPS Port | YARP Gateway Ingress Route |
| :--- | :---: | :---: | :--- |
| **YARP API Gateway** | `5000` | `7000` | Edge Entry Point `/` |
| **Auth Service** | `5010` | `7010` | `/api/auth/{**catch-all}` |
| **Cart Service** | `5020` | `7020` | `/api/carts/{**catch-all}` |
| **Customer Service** | `5030` | `7030` | `/api/customers/{**catch-all}` |
| **Inventory Service** | `5040` | `7040` | `/api/inventory/{**catch-all}` |
| **Order Service** | `5050` | `7050` | `/api/orders/{**catch-all}` |
| **Payment Service** | `5060` | `7060` | `/api/payments/{**catch-all}` |
| **Product Service** | `5070` | `7070` | `/api/products/{**catch-all}` |
| **Shipping Service** | `5080` | `7080` | `/api/shipping/{**catch-all}` |

### Local Infrastructure via Docker Compose

Start SQL Server 2022 and RabbitMQ locally using `docker-compose.yml`:

```yaml
services:
  eshop.sqlserver:
    image: https://microsoft.com
    container_name: eshop.sqlserver
    environment:
      ACCEPT_EULA: "Y"
      MSSQL_SA_PASSWORD: "YourSecurePassword123!"
    ports:
      - "1433:1433"
    volumes:
      - eshop_sqlserver_data:/var/opt/mssql
    networks:
      - eshop.mesh

  eshop.rabbitmq:
    image: rabbitmq:3-management-alpine
    container_name: eshop.rabbitmq
    ports:
      - "5672:5672"   # AMQP Broker Port
      - "15672:15672" # Management Dashboard UI (guest / guest)
    environment:
      RABBITMQ_DEFAULT_USER: "guest"
      RABBITMQ_DEFAULT_PASS: "guest"
    networks:
      - eshop.mesh

volumes:
  eshop_sqlserver_data:

networks:
  eshop.mesh:
    driver: bridge
```

Launch the infrastructure containers from the `Deployment` directory:
```bash
docker compose up -d
```

---

## 7. Docker & Kubernetes (`Deployment/`) Learning Blueprint

The **`Deployment/`** folder houses the containerization and orchestration manifests for running `eShop` locally via **Docker Compose** or in a **Kubernetes** cluster (Docker Desktop K8s / Minikube / AKS):

### Stage 1: Docker & Docker Compose (Local Multi-Container Mesh)
* **Multi-Stage Dockerfiles:** Builds lean ASP.NET Core runtime images for `eShop.APIGateway`, all 8 `.API` services, and `eShop.NotificationService.Worker`.
* **Container Networking:** Connects all services, SQL Server, and RabbitMQ over a dedicated `eshop.mesh` bridge network using container DNS names instead of `localhost`.

### Stage 2: Kubernetes (`k8s`) Cluster Orchestration
* **Deployments & Services:** Runs stateless microservice pods behind internal `ClusterIP` services, exposing only `eShop.APIGateway` externally via `LoadBalancer` / `Ingress`.
* **Configuration & Secrets:** Injects connection strings, JWT signing keys, and RabbitMQ credentials cleanly via Kubernetes `ConfigMap` and `Secret` manifests.
* **Self-Healing & Scaling:** Uses `/healthz` liveness/readiness probes for automatic pod restarts and supports horizontal replica scaling (`kubectl scale deployment order-service --replicas=3`) with `ROWVERSION` concurrency safety.

# E-Commerce Microservices Platform

A distributed, cloud-native e-commerce backend built with **Java 17**, **Spring Boot 4.1** and **Spring Cloud 2025**. It implements API gateway routing and JWT security, service discovery, centralized configuration with bus refresh, polyglot persistence (PostgreSQL + MongoDB), Keycloak identity provisioning, synchronous service-to-service communication with resilience patterns, and event-driven order notifications over Apache Kafka.

## Architecture

```mermaid
flowchart TB
    Client["Client / OAuth2 PKCE"] -->|"HTTPS + Bearer JWT"| GW["API Gateway :8080<br/>WebFlux · JWT · Rate Limit · Circuit Breaker"]
    KC["Keycloak :8443<br/>realm: ecom_app"] -.->|"JWT issuer / OIDC"| GW
    GW -->|"lb:// discovery"| US["User Service :8082"]
    GW -->|"lb:// discovery"| PS["Product Service :8081"]
    GW -->|"lb:// discovery"| OS["Order Service :8083"]

    US -->|"Admin REST API<br/>create user + assign role"| KC
    US --> DB1[("MongoDB<br/>userdb.users")]
    PS --> DB2[("PostgreSQL<br/>productdb")]
    OS --> DB3[("PostgreSQL<br/>orderdb")]

    OS -->|"Declarative RestClient<br/>+ LoadBalancer + Retry"| PS
    OS -->|"Declarative RestClient<br/>+ LoadBalancer + Retry"| US
    OS -->|"StreamBridge<br/>createOrder-out-0"| KF["Kafka :9092<br/>order.exchange"]
    KF -->|"notification-group"| NS["Notification Service :8084<br/>Cloud Stream Consumer"]

    CS["Config Server :8888<br/>native profile"] -.->|"per-service YAML<br/>+ docker profile"| GW & US & PS & OS
    ER["Eureka :8761<br/>Service Registry"] -.->|"register / discover"| GW & US & PS & OS
    RMQ["RabbitMQ / Cloud Bus"] -.->|"/actuator/busrefresh"| CS & US & PS

    GW & US & PS & OS -.->|"Micrometer · /actuator/prometheus · Zipkin"| OBS["Prometheus · Grafana · Loki<br/>Alloy · Zipkin"]
```

## Services

| Module | Port | Responsibility | Storage / Integration |
| --- | --- | --- | --- |
| `configserver` | 8888 | Native Spring Cloud Config Server; serves `application.yaml` and `*-docker.yaml` per service; `/actuator/busrefresh` broadcasts changes | Filesystem `config/` + RabbitMQ Cloud Bus |
| `eureka` | 8761 | Service registry for dynamic discovery and client-side load balancing | Standalone Eureka server |
| `gateway` | 8080 | Reactive Spring Cloud Gateway; OAuth2 JWT resource server, Redis rate limiting, Resilience4j circuit breakers with fallbacks, request logging | Keycloak OIDC, Redis, Eureka |
| `user` | 8082 | User profile CRUD; provisions credentials and `USER` role in Keycloak on signup and links `keycloakId` to the profile | MongoDB (`users`, unique email index) + Keycloak Admin REST |
| `product` | 8081 | Catalog CRUD, soft delete via `active` flag, keyword search filtered by active status and stock | PostgreSQL (`productdb`) + Spring Data JPA |
| `order` | 8083 | Cart management, stock/user validation, order checkout, `OrderCreatedEvent` publishing | PostgreSQL (`orderdb`) + JPA + Kafka |
| `notificaton` | 8084 | Event-driven notification consumer logging confirmed orders (Spring Cloud Stream functional bean) | Kafka (`order.exchange`, `notification-group`) |

> `configserver`, `eureka`, `gateway`, `user`, `product`, `order` are orchestrated by `deploy/docker/docker-compose.yml`; `notificaton` runs standalone with local or Docker Kafka settings.

## Key Flows

**1. Authenticated request**
Client obtains a JWT from Keycloak (`ecom_app` realm) → Gateway validates it with `ReactiveJwtDecoder` and maps `resource_access.oauth2-pkce.roles` to Spring authorities → applies per-route filters → resolves `lb://<SERVICE>` through Eureka + Spring Cloud LoadBalancer → forwards the request. All routes require authentication; `LoggingFilter` traces incoming paths.

**2. User registration**
`POST /api/users` → `UserService` obtains a Keycloak admin token (`KeycloakAdminService`), creates the Keycloak account, assigns the `USER` client role, and persists the profile (with `keycloakId`, address, `CUSTOMER` role, audit timestamps) in MongoDB.

**3. Add to cart → Checkout → Notification**
- `POST /api/cart` requires `X-User-ID`; `CartService` calls `product-service` to verify stock and `user-service` to verify the user via declarative `@HttpExchange` interfaces backed by load-balanced `RestClient` + `HttpServiceProxyFactory`, protected by Resilience4j `@Retry` with fallback. A custom `ClientHttpRequestInterceptor` injects tracing headers into outbound calls.
- `POST /api/orders` (`X-User-Id`) reads the cart, creates an `Order` with `OrderItem`s (`CONFIRMED`), clears the cart, and publishes `OrderCreatedEvent` through `StreamBridge` to `order.exchange`.
- `notificaton`'s `orderCreated` consumer receives the event from `notification-group` and logs the order/user IDs.

## Resilience, Security & Observability

- **Fault tolerance:** Gateway `ecomService` circuit breaker (50% failure threshold, 10s open state, count-based window) with `/fallback/products`, `/fallback/users`, `/fallback/orders` returning HTTP 503; `RedisRateLimiter` (10 replenish/s, burst 15, keyed by client host) on product routes; order service `@Retry` (`retryBreaker`) on cart operations.
- **Security:** Keycloak 26.8 OIDC/OAuth2 JWT validation at the edge; role extraction from token claims; config secrets injected via environment variables (`.env` is gitignored).
- **Observability:** Spring Boot Actuator (`/actuator/health`, `prometheus`, `busrefresh`, `circuitbreakers`), Micrometer + Prometheus scrape config (3s interval), Brave/Zipkin distributed tracing (100% sampling), rolling file logs (5 MB × 7 days), and `evaluate-prometheus/` with Grafana, Loki (read/write/backend + MinIO S3), Grafana Alloy and Zipkin.

## Tech Stack

Java 17 · Spring Boot 4.1.1 · Spring Cloud 2025.1.3 (Gateway WebFlux, Config, Bus AMQP, Netflix Eureka, LoadBalancer, Stream + Kafka binder, Resilience4j CircuitBreaker) · Maven Wrapper · Lombok · PostgreSQL 15 / Hibernate JPA · MongoDB · Keycloak · Apache Kafka 7.5 (KRaft) · RabbitMQ (Cloud Bus) · Redis · Docker Compose · Prometheus · Grafana · Loki · Alloy · Zipkin.

## Running Locally

```bash
# 1. Provide env values in deploy/docker/.env (DB_USER, DB_PASSWORD, MONGO_URI, RABBITMQ_*).
#    init-multi-db.sql creates productdb and orderdb on first Postgres start.
cd deploy/docker && docker compose up --build

# 2. Optional observability stack (Prometheus :9090, Grafana :3000, Zipkin :9411, Loki :3100)
cd evaluate-prometheus && docker compose up -d

# Build individual services with Maven Wrapper (pre-build jars before Docker build):
cd product && ./mvnw clean package
```

Key endpoints: Eureka `:8761`, Config Server `:8888`, Gateway `:8080`, Keycloak `:8443`, pgAdmin `:5050`, Kafka `:9092`. In the Docker profile (`SPRING_PROFILES_ACTIVE=docker`), service configs use container hostnames (`postgres`, `eureka`, `keycloak`, `kafka`) and `ConfigserverApplication` mounts `config/` from the host.

## API Surface (via Gateway :8080)

| Service | Endpoints |
| --- | --- |
| Products | `GET /api/products`, `GET /api/products/{id}`, `GET /api/products/search?keyword=`, `POST /api/products`, `PUT /api/products/{id}`, `DELETE /api/products/{id}` |
| Users | `GET /api/users`, `GET /api/users/{id}`, `POST /api/users`, `PUT /api/users/{id}` |
| Cart | `GET /api/cart`, `POST /api/cart`, `DELETE /api/cart/items/{productId}` (`X-User-ID` header) |
| Orders | `POST /api/orders` (`X-User-Id` header) |

## Implementation Notes

This codebase documents a working migration path and has a few intentional/incremental edges worth knowing:

- Messaging was migrated from RabbitMQ (`RabbitMQConfiguration` classes and AMQP settings remain commented out) to Spring Cloud Stream + Kafka; RabbitMQ is retained for Spring Cloud Bus config refresh.
- `gateway` declares a `/cart/**` route while `CartController` is mapped to `/api/cart`; the gateway's OAuth2 issuer is also hardcoded in `SecurityConfig`, so Docker deployments need the Keycloak hostname reachable accordingly.
- `notificaton` is not yet part of `docker-compose.yml`, and user identity on cart/order endpoints is passed via `X-User-ID` header — in a production hardening pass this would be derived from the authenticated JWT principal, with secrets moved to a vault/managed secret store.

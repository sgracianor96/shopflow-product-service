# C4 Level 2 — Container Diagram (product + inventory focus)

## Containers (high level)
- **API Gateway** — JWT validation, routing (Ingress + k8s or AWS ALB).
- **product-service** — Spring WebFlux, R2DBC/Postgres, OpenAPI, publishes ProductCreated/ProductUpdated.
- **inventory-service** — Spring WebFlux, Redis cache + Postgres for durable state, handles reservations.
- **admin-ui** — React app (admin dashboard).
- **supporting infra** — Postgres (RDS), Redis (ElastiCache), Kafka (MSK), S3, Prometheus/Grafana.

## ASCII container view
+------------------+        +---------------------+        +------------------+
| admin-ui (React) | <----> |      API Gateway    | <----> | product-service  |
+------------------+        +---------------------+        +------------------+
                                                           |
                                                           v
                                                  +-------------------+
                                                  | inventory-service |
                                                  +-------------------+

## Mermaid container diagram
\`\`\`mermaid
graph TD
  Admin[Admin UI (React)]
  Gateway[API Gateway]
  Product[product-service (Spring WebFlux)]
  Inventory[inventory-service (Spring WebFlux)]
  Postgres[(Postgres RDS)]
  Redis[(Redis)]
  Kafka[(Kafka)]
  Admin --> Gateway
  Gateway --> Product
  Gateway --> Inventory
  Product --> Postgres
  Inventory --> Postgres
  Inventory --> Redis
  Product --> Kafka
\`\`\`
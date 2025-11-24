# C4 Level 1 — System Context (ShopFlow)

**System name:** ShopFlow — Product Catalog Subsystem (initial)

## Summary
ShopFlow is an e-commerce platform ("Amazon-lite") that supports a large product catalog, orders, inventory, and AI-powered recommendations.
This repository contains the **product-service**: the catalog microservice.

## Actors
- **Customers (web/mobile)** — browse catalog, view product details.
- **Admins (web)** — manage product data, images and metadata.
- **External systems** — (simulated) payment provider, email provider.
- **Observability tools** — Prometheus, Grafana, OpenTelemetry.

## High-level ASCII diagram
+------------------------------------------------------------------------------------+
|                                  ShopFlow System                                   |
|  Customers (web/mobile) <--> Web UI (React) <--> API Gateway (auth, routing)      |
|                                                             |                    |
|                                           +-----------------v----------------+   |
|                                           |      ShopFlow Backend Platform   |   |
|                                           |  (ProductSvc, InventorySvc, Order)|
|                                           +-----------------+----------------+   |
|                                                             |                    |
|  Admins (web) <--> Admin UI (React) <-----------------------+                    |
|                                                                                    |
|  External systems: Stripe (simulated), Email provider (SES/Sandbox),             |
|  Observability: Prometheus/Grafana, Tracing: OpenTelemetry                       |
+------------------------------------------------------------------------------------+

## Mermaid diagram (renders in GitHub)
\`\`\`mermaid
flowchart LR
  A[Customers (web/mobile)] -->|Browses| UI[Web UI (React)]
  UI -->|Calls| GW[API Gateway]
  GW --> B[Product Service]
  GW --> C[Inventory Service]
  AdminUI[Admin UI] -->|Admin APIs| GW
  B -->|events| Kafka[Kafka (product.events)]
  C -->|events| Kafka
  External[External Systems] -->|email/payment| GW
  Observability -->|scrapes| Prometheus
\`\`\`

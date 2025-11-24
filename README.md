# shopflow-product-service

**ShopFlow — Product Service**  
Microservice for product catalog. Java 17, Spring Boot (WebFlux), R2DBC/Postgres, OpenAPI.

## Purpose
This repository contains the product-service for ShopFlow (an Amazon-lite e-commerce platform).
It implements product CRUD, publishes product domain events, and serves OpenAPI documentation.

## Architecture docs
- C4 Level 1 (System Context): `docs/architecture/01-system-context.md`
- C4 Level 2 (Containers): `docs/architecture/02-container-diagram.md`

## OpenAPI
OpenAPI spec: `openapi/product-service.yaml`

## Getting started (dev)
1. Install Docker and Docker Compose
2. Start Postgres: `docker-compose up -d` (we will add compose file in next steps)
3. Build and run via your IDE (we will add project skeleton in Day 1)

## Next steps
- Day 1: generate project skeleton (Maven), add dependencies, application.yml
- Day 2–6: implement domain, controllers, tests, CI
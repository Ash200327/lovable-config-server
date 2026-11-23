# Lovable Config Server

Centralized Spring Cloud Configuration repository for the Distributed Lovable Microservices ecosystem.

## Managed Microservices
- `account-service.yml`: Port 9050, PostgreSQL, JWT, Razorpay subscription billing & mock payment simulator.
- `workspace-service.yml`: Port 9020, PostgreSQL, Redis routing, MinIO object storage.
- `intelligence-service.yml`: Port 9030, PostgreSQL, Native OpenAI GPT-4o chat completion engine.
- `api-gateway.yml`: Port 8080, Dynamic routing, public routes, and CORS configuration.
- `application.yml`: Shared configuration (Kafka, Eureka, JWT secret, previews namespace).

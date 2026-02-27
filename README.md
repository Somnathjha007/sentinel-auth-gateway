# Sentinel Auth Gateway

Centralized Identity and API Gateway infrastructure for distributed systems.

Sentinel provides a reusable foundation for authentication, authorization, and edge routing across multiple backend services. It is designed to be portable across projects and environments while maintaining strong separation of concerns.

---

## Overview

Sentinel is responsible for:

- Identity and user management
- OAuth2 / OpenID Connect flows
- JWT issuance and validation
- API Gateway routing
- Rate limiting and traffic policies
- Centralized authentication enforcement

It is intended to sit at the edge of your infrastructure and protect internal services such as:

- Fastify APIs
- Python aiohttp services
- WebSocket servers
- Background workers
- Future microservices

---

## Architecture

High-level flow:

User → Identity Provider → JWT → API Gateway → Internal Services

Key principles:

- Stateless services
- Centralized token validation
- Internal network isolation
- Vendor-agnostic configuration
- Reusable across projects

Detailed diagrams are available in `/docs/architecture.md`.

---

## Core Components

### Identity Layer

Responsible for:

- User registration and login
- OAuth2 flows
- JWT token issuance
- Role and claim management

The identity configuration is isolated under: `/identity`

This allows reuse across independent systems.

---

### API Gateway Layer

Responsible for:

- JWT validation
- Route mapping
- Traffic shaping
- Rate limiting
- Access control enforcement

Gateway configuration is isolated under: `/gateway`

Internal services must not be exposed directly to the public network.

---
### Security Model

Sentinel enforces:

- Edge-level JWT validation
- Private service networking
- Centralized access control
- Config-driven policy management

Internal services trust only traffic originating from the gateway.

Future enhancement options:

- Service-to-service JWT validation
- Zero-trust internal verification
- Fine-grained RBAC expansion

---

### Usage Philosophy

This repository is not application-specific.

It is a reusable infrastructure layer designed to:

- Be cloned into new projects
- Be extended with project-specific claims
- Remain environment-agnostic
- Evolve independently from application code

---

## Integration Pattern

Example integration flow:

1. User authenticates via Identity Provider.
2. JWT is issued.
3. Client sends JWT to Gateway.
4. Gateway validates token signature and claims.
5. Gateway forwards request to protected service.

Example integrations are provided in:



## License

MIT
<h1 align="center">Pablo Órdenes</h1>

<p align="center">
  <b>.NET Backend Engineer | Distributed Systems & Cloud Infrastructure</b><br/>
  Santiago, Chile · Open to Remote & Local Roles · English C1 Advanced
</p>

<p align="center">
  <a href="[https://www.linkedin.com/in/pabloordenes](https://www.linkedin.com/in/pabloordenes)" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:pabloordenesu@gmail.com" target="_blank"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Gmail"/></a>
  <a href="[https://learn.microsoft.com/en-us/users/pabloordenes](https://learn.microsoft.com/en-us/users/pabloordenes)" target="_blank"><img src="https://img.shields.io/badge/Microsoft%20Learn-0078D4?style=flat-square&logo=microsoft&logoColor=white" alt="Microsoft Learn"/></a>
</p>

---

Backend engineer focused on building reliable, maintainable systems in **.NET**. My work centers on data consistency under concurrency, multi-tenant isolation, event-driven integration with message brokers, automated architecture/integration testing, and production deployments on Linux and Azure.

### Core Stack
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=c-sharp&logoColor=white)
![.NET 10](https://img.shields.io/badge/.NET%2010-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoft-sql-server&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ%20%2F%20MassTransit-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)
![Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=flat-square&logo=microsoft-azure&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

---

### Featured Backend Systems

#### [event-driven-ai-orchestrator](https://github.com/pabloordenes/event-driven-ai-orchestrator)
> Multi-tenant asynchronous event orchestrator (API + Worker Services) combining deterministic JSON rule evaluation with multi-provider LLM orchestration and Human-in-the-Loop resolution workflows.
- **Engineering highlights:** Strict contract validation, reasoning trace & cost persistence, Polly retry policies, per-tenant webhook signing, and DNS-validated SSRF protection covered by integration tests.
- **Stack:** `.NET 10` · `MassTransit / RabbitMQ` · `Semantic Kernel` · `PostgreSQL` · `Polly`

#### [medcare-cqrs-clinical-api](https://github.com/pabloordenes/medcare-cqrs-clinical-api)
> Clinical transactional core built with Clean Architecture, DDD, and CQRS, decoupled from asynchronous orchestration via RabbitMQ and deployed in Docker.
- **Engineering highlights:** Read-side `AsNoTracking()` projections, idempotent Inbox / notification Outbox, `Idempotency-Key` middleware, DLQ handling, and CI-enforced layer boundaries with `NetArchTest`.
- **Stack:** `.NET 10` · `EF Core` · `PostgreSQL` · `MediatR` · `MassTransit` · `xUnit` · `NetArchTest`

#### [fixflow-multitenant-saas](https://github.com/pabloordenes/fixflow-multitenant-saas)
> Multi-tenant B2B SaaS platform for Field Service Management (modular monolith backend + ASP.NET web layer + offline-first .NET MAUI client with SQLite sync).
- **Engineering highlights:** Tenant resolution middleware, EF Core Global Query Filters for strict cross-tenant isolation, tenant-scoped JWT RBAC, and containerized CI/CD.
- **Stack:** `.NET 10` · `EF Core` · `Multi-Tenancy` · `JWT RBAC` · `Docker` · `.NET MAUI`

#### [event-driven-booking-engine](https://github.com/pabloordenes/event-driven-booking-engine)
> High-concurrency booking backend focused on preventing double-booking and lost events without distributed two-phase commits.
- **Engineering highlights:** Transactional Outbox pattern, SQL Server optimistic concurrency controls, and automated architectural guardrails in CI via `NetArchTest`.
- **Stack:** `.NET 10` · `SQL Server` · `Outbox Pattern` · `Optimistic Concurrency` · `NetArchTest`

---

### Verified Credentials
- **Microsoft Applied Skills:** Deploy Cloud-Native Apps Using Azure Container Apps · Identities and Access Using Microsoft Entra · Data-Driven Apps with Azure SQL Database
- **Microsoft Certification:** Back-End Development with .NET
- **English Proficiency:** C1 Advanced — British Council EnglishScore (537 pts)

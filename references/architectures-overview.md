# Reference Guide: Architectural Styles and Legacy Distortions

Use this guide in **Phase 2** to classify the architecture observed in the codebase based on concrete evidence. Avoid labeling a codebase with a single pattern when styles are mixed or when folder layout diverges from actual runtime execution flow.

---

## 1. Common Architectural Styles

### MVC (Model–View–Controller) and Derivatives (MVVM, MVP, Action-Domain-Responder)
- **Structural signals:** Folders such as `models/`, `views/`, `controllers/` (or `requests/`, `resources/`, `components/`).
- **Expected flow:** Entrypoint (route/controller) validates and delegates -> Model/Service manipulates data and rules -> View/Response renders or serializes.
- **Legacy distortions:**
  - *Fat Controllers:* controllers mixing validation, complex queries, business rules, and formatting.
  - *Fat Models / Bloated Active Record:* models concentrating validations, webhooks, emails, and cross-cutting rules.
  - *View/DTO leakage:* persistence entities returned directly in HTTP/API responses.

### Layered / N-Tier (Service-Driven)
- **Structural signals:** Horizontal layers such as `controllers`/`api`, `services`, `repositories`, `models`/`entities`, `dtos`.
- **Expected flow:** Unidirectional top-down dependencies (e.g., Interface/Controller -> Service -> Repository -> Database).
- **Legacy distortions:**
  - *Pass-through layers:* services or repositories that merely forward calls without adding value, or are bypassed directly by controllers.
  - *Circular or inverted dependencies:* repositories calling services, or business rules scattered across database queries/triggers.

### Clean Architecture / Onion Architecture
- **Structural signals:** Separation by dependency rings/layers (`Domain`/`Entities`, `Application`/`UseCases`, `Infrastructure`/`Persistence`/`External`, `Presentation`/`API`), with port interfaces defined in inner layers.
- **Expected flow:** Dependencies point **strictly inward** (outer layers depend on inner abstractions/use cases; domain does not depend on frameworks or databases).
- **Legacy distortions:**
  - *Clean in name only:* `Domain` or `UseCases` folders exist, but entities carry ORM/HTTP/serialization annotations or `UseCase` instantiates HTTP/SQL clients directly.
  - *Excessive empty mapping:* dozens of identical DTOs/Mappers for trivial entities with no real isolation benefit.

### Hexagonal (Ports & Adapters)
- **Structural signals:** Application/domain core with *Ports* (inbound/outbound interfaces) and *Adapters* (HTTP/REST, messaging, database, queues, files).
- **Expected flow:** External adapters translate protocols and invoke core ports/use cases; outbound adapters implement ports used by the core.
- **Legacy distortions:**
  - *Disguised coupling:* adapters call one another directly, or the domain imports infrastructure packages directly.
  - *Artificial ports:* single-implementation interfaces used solely as boilerplate.

### CQRS (Command Query Responsibility Segregation)
- **Structural signals:** Explicit separation between write operations (`Commands` / `CommandHandlers`) and read operations (`Queries` / `QueryHandlers`), often with mediators, projections, or separate read models.
- **Expected flow:** Commands mutate state and enforce rules/events; queries read optimized data without mutating business state.
- **Legacy distortions:**
  - *CQRS without real separation:* `Command` and `Query` point to the same generic service/repository and differ only in class suffix.
  - *Side-effecting queries:* read handlers executing writes, impure caches, or heavy business rules.

### Modular Monolith
- **Structural signals:** Single deployable application divided into well-bounded domain/business modules (e.g., `billing`, `inventory`, `auth`, `users`), with internal package/namespace/API boundaries.
- **Expected flow:** Each module encapsulates its own lifecycle/data and communicates with other modules through explicit interfaces, events, or contracts, avoiding unrestricted access to internal tables of other modules.
- **Legacy distortions:**
  - *Big Ball of Mud disguised as modules:* domain folders exist, but all modules import internal classes from one another and share tables with no boundaries.

### Microservices / Distributed Services / Event-Driven
- **Structural signals:** Multiple independent services or asynchronous workers/consumers (internal HTTP/gRPC, queues, brokers such as RabbitMQ/Kafka/SQS, domain events, outbox/inbox).
- **Expected flow:** Services have independent deployment lifecycles or asynchronous flows decoupled via events/messages with clear contracts.
- **Legacy distortions:**
  - *Distributed monolith:* multiple services coupled via chained synchronous calls and shared databases, requiring coordinated deployments.
  - *Orphan events:* event publishing/consumption without schema traceability, idempotency, or failure handling.

---

## 2. How to Classify in Phase 2

1. **Declared vs. Actual Architecture:** Compare what folder structure/documentation suggests against what flow files (routes, controllers, services, use cases, models, queries) actually do.
2. **Identify Hybridism:** Combining styles by context is common (e.g., **Modular Monolith** with **MVC/Layered** in standard modules, **CQRS** in critical flows, and asynchronous **workers**). Record both the **predominant** pattern and **secondary** patterns.
3. **Record Distortions with Evidence:** Point out where implementation deviates from the pattern (e.g., business rules in controllers, direct ORM coupling, free cross-module imports) citing observed paths.
4. **Flag Uncertainties (`⚠️ Uncertain`):** When structure remains ambiguous before deeply inspecting entities and rules, explicitly note what will be validated in **Phase 3**.

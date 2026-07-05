# Architecture

MartPOS follows **Clean Architecture**, organized into four distinct layers with a strictly enforced, one-directional dependency flow: every layer may only depend on the layer beneath it, and all dependencies point inward toward the Domain layer at the center.

```
┌───────────────────────────────────────────────┐
│  Presentation                                  │
│  Desktop UI, view models, composition root      │
└───────────────────────┬─────────────────────────┘
                        │ depends on
┌───────────────────────▼─────────────────────────┐
│  Infrastructure                                  │
│  Persistence, hardware integration, reporting,    │
│  backup and update mechanisms                     │
└───────────────────────┬─────────────────────────┘
                        │ depends on
┌───────────────────────▼─────────────────────────┐
│  Application                                     │
│  Business rules, service contracts, data          │
│  transfer objects                                 │
└───────────────────────┬─────────────────────────┘
                        │ depends on
┌───────────────────────▼─────────────────────────┐
│  Domain                                          │
│  Core entities, enumerations, domain exceptions    │
└───────────────────────────────────────────────────┘
```

## Layer Responsibilities

### Domain
The innermost layer. It contains the core business entities (products, sales, cash sessions, expenses, suppliers, audit records, and similar concepts), the enumerations that describe their states, and the domain-specific exceptions that represent business rule violations. This layer has no dependency on any external framework, database, or UI technology — it is pure business modeling.

### Application
Defines the business rules and use cases of the system: how a sale is completed, how a cash session is reconciled, how inventory is adjusted, and so on. This layer defines contracts (interfaces) for persistence and external services, along with the data transfer objects used to move information between layers. Because this layer has no dependency on the database or the UI framework, its business logic can be verified independently of both.

### Infrastructure
Implements the contracts defined by the Application layer. This includes data persistence, hardware integration (receipt printers, cash drawers, barcode scanners), PDF report generation, backup and restore mechanisms, and the self-update pipeline. This is the only layer that depends on external frameworks and platform-specific technology.

### Presentation
The desktop user interface, built with a view-model-driven UI pattern. This layer is responsible for presenting data to the user, capturing input, and composing the application at startup by wiring the other three layers together. It contains no business logic of its own — it delegates all business decisions to the Application layer.

## Design Principles Behind the Architecture

- **Inward dependency direction.** Business rules never depend on infrastructure details such as the database engine or hardware drivers, which means the core logic can evolve independently of the technology used to store data or render the UI.
- **Interface-driven boundaries.** Every cross-layer interaction happens through an interface owned by the inner layer, allowing infrastructure components to be replaced without touching business logic.
- **Separation of business logic from UI state.** The Presentation layer is a thin, reactive shell over the Application layer's use cases, keeping business rules centralized and consistent regardless of which screen or workflow triggers them.
- **A single, framework-independent core.** The Domain and Application layers together form a self-contained business model that could, in principle, be reused behind a different UI or a different database without modification.

## Data Flow at a High Level

A typical operation — for example, completing a sale — flows through the layers as follows:

1. The user interacts with the Presentation layer (e.g., scanning items and confirming checkout).
2. The Presentation layer invokes a use case exposed by the Application layer.
3. The Application layer applies business rules (stock availability, pricing rules, session state) and coordinates persistence through the interfaces it defines.
4. The Infrastructure layer fulfills those interfaces — writing to the database, printing a receipt, or triggering the cash drawer — inside a single consistent transaction.
5. The result flows back up through the Application layer to the Presentation layer, which updates what the user sees.

This flow is consistent across every feature area of the system, which keeps the overall behavior of the application predictable and auditable.

## Cross-Cutting Architectural Concerns

A small number of principles are enforced consistently across the entire system rather than being left to individual features:

- **Financial correctness.** All monetary calculations are centralized through a single rounding and precision strategy, so financial figures are guaranteed to be consistent everywhere they are calculated or displayed.
- **Non-destructive history.** Records with financial or audit significance are never deleted outright; they are voided, superseded, or archived, preserving a complete and trustworthy history.
- **Automatic auditability.** System-level interception ensures that meaningful data changes are recorded in an audit trail automatically, rather than relying on every feature to remember to log itself.
- **Consistent asynchronous data access** throughout the persistence and service layers, keeping the UI responsive under load.

For details on *why* these principles were chosen, see [`DESIGN_DECISIONS.md`](DESIGN_DECISIONS.md). For the specific engineering problems this architecture helped solve, see [`CHALLENGES_SOLVED.md`](CHALLENGES_SOLVED.md).

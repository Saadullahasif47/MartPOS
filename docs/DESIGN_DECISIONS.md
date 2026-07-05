# Design Decisions

This document explains the reasoning behind the significant technical and product choices made while building MartPOS. Where [`ARCHITECTURE.md`](ARCHITECTURE.md) describes *what* the system looks like, this document explains *why* it looks that way.

## Offline-First, Single-Database Design

**Decision:** MartPOS runs entirely on one PC against a single embedded database, with no server or cloud dependency.

**Why:** The target market — small and mid-size retail stores — often has unreliable internet access and is unwilling to pay recurring SaaS fees for core operational software. An offline-first design removes connectivity as a point of failure entirely and gives store owners full ownership of their own data.

## Long-Term-Support Runtime

**Decision:** Built on a long-term-support release of the .NET platform.

**Why:** MartPOS is deployed to many independently maintained store PCs that may not be updated frequently. A long-support-window runtime minimizes the risk of the platform reaching end-of-life while still in active use in the field.

## Retaining Full Sales History Indefinitely

**Decision:** Sales and financial history are never automatically purged.

**Why:** Store owners need to be able to look back at historical performance and resolve disputes at any point in the future. Given how compact the data footprint remains even over several years, there is no meaningful cost to retaining it indefinitely, and doing so removes an entire class of "we don't have that record anymore" problems.

## Voiding Instead of Deleting

**Decision:** Sales are never hard-deleted — they are voided. Products and categories are soft-deleted rather than removed. Expenses can only be deleted before a session is closed.

**Why:** This mirrors the auditability standards of established commercial POS systems. It protects the integrity of the cash-reconciliation and audit trail, and ensures that a mistake or a dispute can always be traced back to what actually happened, rather than what a record was edited to say afterward.

## Designing for a Wide Range of Store Sizes

**Decision:** The system is designed to remain fast and usable whether a store stocks a few hundred products or well over ten thousand.

**Why:** Retail partners vary enormously in catalog size, and a design that only performs well at small scale would limit which stores the product could serve. Planning for the upper end of that range up front avoided a costly re-architecture later.

## Including Returns, Refunds, and Sales History from the Start

**Decision:** Returns/refunds, sales history with reprint, split payments, and a no-sale drawer action were included in the initial scope rather than deferred.

**Why:** These are baseline expectations for real-world grocery and retail POS systems. Leaving them out of an early release would have produced a product that felt incomplete against the systems it was meant to replace, so the underlying data model was designed to support them from day one even where the interface for them arrived in a later development phase.

## Clean Architecture with Strict Layering

**Decision:** The system is organized into four layers with dependencies enforced to point inward, rather than a simpler, more tightly coupled design.

**Why:** This keeps business rules fully independent of both the database and the UI framework, which makes the core logic verifiable in isolation and allows infrastructure components to be replaced without touching business rules. For a product expected to evolve over many releases, this trade-off of additional structure for long-term maintainability was judged worthwhile.

## Strict Build and Dependency Governance

**Decision:** Nullable reference types, treating warnings as errors, static analysis, and centrally managed dependency versions are enforced across every part of the solution.

**Why:** A long-running, multi-phase build is at high risk of accumulating small inconsistencies — nullability issues, analyzer warnings, and dependency version drift — if they are allowed to slide. Enforcing these gates from the start ensures issues are fixed immediately rather than compounding into technical debt.

## Thorough Automated Testing as a Non-Negotiable

**Decision:** Every feature area is covered by both unit and integration tests before being considered complete.

**Why:** Point-of-sale software directly touches a store's money and inventory records; defects have a direct and immediate business cost. A comprehensive test suite was treated as a required part of delivering each feature, not an optional follow-up.

## A Backend-Agnostic Update Mechanism

**Decision:** The self-updating installer can pull updates from a plain file directory, a network share, or a standard web server.

**Why:** This preserves the product's "no cloud dependency required" principle while still giving store owners (or the resellers supporting them) a smooth update experience, without requiring any dedicated backend service to be stood up and maintained.

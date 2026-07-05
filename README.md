<div align="center">

# MartPOS

### Offline-First Point-of-Sale & Inventory Platform for Retail Stores

**A production-grade Windows desktop POS system, showcased through its architecture, engineering decisions, and documentation.**

</div>

---

> **About this repository**
> This is a **showcase repository**. It does not contain the production source code, which is maintained privately by the engineering team. What you'll find here is a complete overview of MartPOS as a piece of engineering: its architecture, technical decisions, feature set, and supporting documentation — written for engineers, recruiters, and collaborators who want to understand how the system is designed and why.

---

## 1. Overview

**MartPOS** is an offline-first, single-terminal Point-of-Sale and inventory management system built for small and mid-size retail stores — kiryana stores, mini-marts, and independent supermarkets, with an initial focus on the Pakistani retail market.

It runs entirely on one Windows PC, against a single local database, with no internet connection, no cloud dependency, and no recurring subscription required. The system covers the full store-operations loop: barcode-driven checkout, inventory and category management, supplier and purchasing workflows, cash-drawer reconciliation, expense tracking, PDF business reporting, and supervisor-gated administrative controls.

MartPOS was built to the standard of production retail software — with a layered architecture, an automated test suite, an append-only audit trail, and a self-updating installer pipeline — not as a prototype or a class project.

---

## 2. Problem Statement

Small and mid-size retail stores commonly rely on manual cash registers, paper ledgers, or informal spreadsheets to run their business. This creates a set of recurring, compounding problems:

- **No reliable record of sales or inventory** — stock counts and pricing quietly drift from reality, and shrinkage or theft is nearly impossible to detect.
- **Manual, error-prone cash reconciliation** — there is no dependable way to confirm that the cash in the drawer actually matches what was sold during a shift.
- **Poor fit for existing POS software** — most commercial POS platforms assume constant internet connectivity or a monthly subscription, which is a bad match for stores with unreliable connectivity or owners unwilling to pay recurring SaaS fees.
- **No audit trail** — without systematic logging, disputes over price changes, voided sales, or missing stock can never be resolved with confidence.
- **Hardware friction** — affordable POS setups often handle common local hardware poorly: generic barcode scanners that emulate keyboards, ESC/POS thermal printers, drawer-kick pulses over serial, and scale-based (weighed) items common in grocery retail.

---

## 3. Solution

MartPOS addresses these problems directly by being **fully offline, single-database, and hardware-aware by design**:

- A local SQLite database is the single source of truth — no network dependency, no external service required to operate.
- Every sale, refund, stock change, price change, and cash session is recorded permanently in an append-only audit trail.
- Cash session reconciliation is built into the core workflow, not bolted on — the system computes expected vs. actual cash automatically at the end of every shift.
- Real POS hardware — barcode scanners, ESC/POS thermal printers, and cash drawers — is treated as a first-class integration concern, including a custom scan-timing filter to eliminate scanner double-entry issues.
- The system ships as a self-contained, self-updating Windows installer, so store owners get a smooth update experience without any backend infrastructure.

---

## 4. Key Features

**Point of Sale / Billing**
- Multi-tab billing so operators can serve multiple customers without losing an in-progress cart
- Barcode scanning and manual product search
- Line-item and whole-bill discounts with a supervisor-gated minimum price floor
- Weighed-item checkout flow for scale-based products
- Split cash/card payments with automatic change calculation
- Instant thermal receipt printing and cash drawer control
- No-Sale drawer-open action, fully audit-logged
- Sales history with reprint, plus a full returns/refunds workflow

**Inventory & Catalog**
- Full product catalog: cost price, sale price, minimum sale price, stock levels, multiple barcodes per product
- Category management with safe soft-delete
- CSV bulk import for fast catalog setup
- Historical price tracking — past sales are never retroactively affected by price changes
- Expiry-date tracking with dashboard alerts and a dedicated Near-Expiry report
- Internal EAN-13 barcode generation and thermal label printing

**Purchasing**
- Supplier directory with contact, address, and tax registration details
- Stock receipt workflow that atomically updates stock levels and cost prices

**Cash Sessions & Reconciliation**
- Sessions gate billing — an opening float must be declared before any sale
- Automated Expected vs. Actual cash reconciliation with Over/Short reporting
- Automatic Z-Report generation on session close

**Reporting**
- Daily sales summary, sales by category, hourly distribution, dead stock, low stock, and near-expiry reports
- Every report exportable as a formatted PDF

**Security & Administration**
- Supervisor PIN protection for settings, restore, and audit access
- Append-only, tamper-evident audit log
- Safe backup, restore, and factory-reset routines
- Configurable module toggles (Purchasing, Expiry, Weighed Items, Barcode Labels) that update the UI live

**Hardware & Diagnostics**
- Timing-based scan assembler to eliminate barcode scanner double-entry
- ESC/POS printer and cash drawer control over serial/COM
- Dedicated hardware diagnostics page

**Deployment**
- Self-updating installer with silent background update checks and delta updates

---

## 5. Tech Stack

| Category | Technology |
|---|---|
| Runtime | .NET 10 LTS |
| Language | C# 12 |
| UI Framework | WPF |
| UI Component Library | WPF-UI (Fluent Design) |
| MVVM Toolkit | CommunityToolkit.Mvvm |
| ORM | Entity Framework Core |
| Database | SQLite (WAL mode) |
| DI / Hosting | Microsoft.Extensions.Hosting |
| Logging | Serilog |
| PDF Reporting | QuestPDF |
| Charting | LiveChartsCore (SkiaSharp) |
| Thermal Printing | ESCPOS_NET |
| CSV Processing | CsvHelper |
| Auto-Update / Installer | Velopack |
| Testing | xUnit, Moq, AwesomeAssertions |
| Build Governance | Central Package Management |

---

## 6. Architecture Overview

MartPOS follows **Clean Architecture**, layered so that dependencies only ever point inward toward the Domain — enforced structurally, not just by convention.

```
┌───────────────────────────────────────────────┐
│  Presentation                                  │
│  WPF UI, MVVM ViewModels, DI composition root   │
└───────────────────────┬─────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────┐
│  Infrastructure                                  │
│  EF Core + SQLite, repositories, hardware         │
│  drivers (printer/scanner), PDF report generation │
└───────────────────────┬─────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────┐
│  Application                                     │
│  Business rules, service interfaces, DTOs         │
└───────────────────────┬─────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────┐
│  Domain                                          │
│  Entities, enums, domain exceptions, money math    │
└───────────────────────────────────────────────────┘
```

- **Domain** is pure C# with zero external package references — entities, enums, domain exceptions, and a single centralized money-rounding helper.
- **Application** defines and implements business rules, repository/service contracts, and DTOs, independent of both the database and the UI framework.
- **Infrastructure** implements persistence (EF Core + SQLite), hardware integration (printers, scanners, cash drawers), PDF reporting, backups, and auto-updates.
- **Presentation** is the WPF MVVM shell — Views, ViewModels, dialogs, and the dependency-injection composition root that wires every layer together.

This separation keeps business logic fully unit-testable without mocking the UI framework or the database, and allows infrastructure components (e.g., a different printer SDK) to be swapped without touching business rules.

---

## 7. Engineering Highlights

- **Exact decimal money handling.** All monetary values are stored as fixed-point scaled integers and rounded through a single centralized helper, eliminating floating-point drift across the billing engine, reports, and cash reconciliation.
- **Custom barcode scan assembler.** Generic USB/PS2 barcode scanners emulate keyboard input indistinguishably from human typing. A timing-based assembler reliably reconstructs full scans and eliminates double-entry/leakage bugs common to keyboard-wedge hardware.
- **Safe backup, restore, and factory reset.** Database file operations are coordinated with explicit SQLite connection-pool management to avoid file-lock corruption — a subtlety many desktop apps get wrong.
- **Non-destructive financial history.** Sales are never hard-deleted, only voided; refunds reference the original sale line; every price change is snapshotted rather than overwritten — preserving a permanently accurate, tamper-evident ledger.
- **Automated cash reconciliation.** Expected cash is computed as opening float plus cash sales minus refunds minus expenses, then reconciled against a physical count, producing an auditable Over/Short figure every shift.
- **Append-only audit trail.** Every create, update, delete, void, backup/restore, and drawer-open action is automatically logged via a database save-changes interceptor — not by scattered manual logging calls.
- **Scales from hundreds to thousands of SKUs** on a single desktop PC through an in-memory barcode cache, targeted indexing, and UI-level pagination/virtualization.
- **Backend-agnostic auto-updates.** The self-updating installer supports plain directories, network shares, or HTTP servers as update sources, so it can run without any dedicated backend service.
- **Strict build governance.** Nullable reference types, warnings-as-errors, and static analysis are enforced across the entire solution, with every dependency version pinned once via Central Package Management.
- **Verified by an automated test suite** covering business rules, database schema and migrations, and end-to-end workflows.

---

## 8. Folder Structure (Showcase Repository)

This repository is documentation-only. It mirrors the shape of the real project without exposing implementation:

```
MartPOS-showcase/
├── README.md                      # this file
└── docs/
    ├── PROJECT-DOCUMENTATION.md   # full architecture, features & design-decision write-up
    ├── PROJECT-REPORT.md          # phase-by-phase build history
    ├── HANDOFF.md                 # engineering/environment reference
    └── PHASE-*.md                 # individual phase briefs and plans
```

The private, production repository additionally contains the full four-layer .NET solution, database migrations, hardware drivers, the automated test suite, and the release/packaging pipeline.

---

## 9. Documentation Links

- [Project Documentation](docs/PROJECT-DOCUMENTATION.md) — full architecture, features, challenges, and design decisions
- [Project Report](docs/PROJECT-REPORT.md) — phase-by-phase development history
- [Engineering Handoff Notes](docs/HANDOFF.md) — architecture and engineering reference
- [Phase Briefs & Plans](docs/) — individual phase planning documents

---

## 10. Future Roadmap

- Multi-terminal / multi-register support beyond the current single-PC model
- Optional encrypted cloud backup, while preserving offline-first operation as the default
- Role-based access control beyond a single supervisor PIN
- Customer accounts and loyalty programs
- Optional tax/e-filing integrations for jurisdictions that require them
- A read-only mobile companion app for remote sales/reporting visibility
- Expanded automated UI-level regression testing
- Multi-language and multi-currency support
- Predictive reordering and low-stock forecasting based on sales velocity
- A more pluggable hardware driver model for printers and scanners

---

## 11. Contributors

MartPOS was collaboratively designed and built by:

- **Saadullah Asif**
- **Saad Hassan Faisal**

---

## 12. License

This showcase repository is provided for informational and portfolio purposes. The production MartPOS source code is proprietary and maintained privately; it is not distributed as part of this repository.

---

## 13. Contact

For questions about MartPOS, collaboration inquiries, or licensing discussions, please reach out to the contributors directly.

<div align="center">

_MartPOS — built for stores that need software that just works, offline, every day._

</div>

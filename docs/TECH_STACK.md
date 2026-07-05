# Tech Stack

This document lists the technologies MartPOS is built on and the role each plays in the system. For how these technologies are organized architecturally, see [`ARCHITECTURE.md`](ARCHITECTURE.md).

## Platform & Language

| Technology | Role |
|---|---|
| .NET (LTS release) | Core runtime and framework for the entire application |
| C# | Primary programming language across all layers |
| WPF (Windows Presentation Foundation) | Desktop UI framework for the Windows client |

## User Interface

| Technology | Role |
|---|---|
| Fluent-design WPF component library | Modern, consistent visual styling and UI controls |
| MVVM toolkit | View-model infrastructure — observable state, commanding, and cross-view messaging |
| Charting library (SkiaSharp-based) | Dashboard and analytics visualizations |

## Data & Persistence

| Technology | Role |
|---|---|
| Entity Framework Core | Object-relational mapping and data access layer |
| SQLite (WAL mode) | Embedded, file-based database — the system's single source of truth, requiring no separate database server |

## Application Infrastructure

| Technology | Role |
|---|---|
| Generic Host / dependency injection | Application composition, lifetime management, and service wiring |
| Structured logging framework | Diagnostic and operational logging |

## Reporting & Documents

| Technology | Role |
|---|---|
| PDF generation library | Business report and shift-summary document generation |
| CSV processing library | Bulk catalog import and structured data exchange |

## Hardware Integration

| Technology | Role |
|---|---|
| ESC/POS printing library | Thermal receipt printer and cash drawer communication |
| Imaging library | Barcode label rendering |

## Deployment & Updates

| Technology | Role |
|---|---|
| Self-updating installer framework | Packaging, installation, and background update delivery |

## Testing

| Technology | Role |
|---|---|
| xUnit | Test framework for unit and integration tests |
| Mocking library | Isolating business logic from external dependencies in unit tests |
| Fluent assertion library | Readable, expressive test assertions |

## Build & Dependency Governance

| Practice | Purpose |
|---|---|
| Central package version management | A single, authoritative version for every third-party dependency across all projects, eliminating version drift |
| Solution-wide nullable reference types | Reduces null-reference defects at compile time |
| Warnings treated as errors | Prevents code quality issues from silently accumulating |
| Static analysis on every build | Continuous enforcement of code quality standards |

## Why This Stack

The stack was chosen to support the product's core constraints: a fully offline desktop application that must be reliable, maintainable over a long lifetime, and inexpensive to deploy to many independent store locations. An embedded database removes any need for server infrastructure; a mature, long-term-supported runtime and UI framework minimize platform risk; and strict build governance keeps a multi-layered codebase consistent as it grows. See [`DESIGN_DECISIONS.md`](DESIGN_DECISIONS.md) for the reasoning behind specific choices.

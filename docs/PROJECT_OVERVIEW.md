# Project Overview

## What is MartPOS?

**MartPOS** is an offline-first Point-of-Sale and inventory management system built for small and mid-size retail stores — kiryana stores, mini-marts, and independent supermarkets, with an initial focus on the Pakistani retail market.

It is a single-terminal Windows desktop application that runs entirely on one PC, against a single local database, with no internet connection, no cloud dependency, and no recurring subscription required. MartPOS covers the complete store-operations loop: point-of-sale checkout, inventory and category management, supplier and purchasing workflows, cash-drawer reconciliation, expense tracking, business reporting, and supervisor-gated administrative controls.

## Who It's For

MartPOS is designed for store owners and operators who need dependable, everyday retail software without the overhead that comes with most commercial POS platforms:

- Independent grocery and convenience stores
- Mini-marts and small supermarkets
- Kiryana stores transitioning from paper registers or spreadsheets
- Any single-location retailer that wants accurate records without a subscription or an internet dependency

## What Problem It Solves

Most small retail stores still run on manual cash registers, paper ledgers, or informal spreadsheets. This leads to inventory that drifts from reality, cash drawers that can't be reliably reconciled at the end of a shift, and no audit trail to resolve disputes over pricing, voided sales, or missing stock. Existing commercial POS software often assumes constant connectivity or charges an ongoing subscription — a poor fit for many small retailers.

MartPOS was built to close that gap: a serious, dependable point-of-sale system that works entirely offline, keeps a permanent and tamper-evident record of everything that happens in the store, and is owned outright rather than rented.

## Project Status

MartPOS has completed its full planned feature set across multiple development phases, including point-of-sale billing, inventory and purchasing, cash session reconciliation, PDF reporting, hardware integration, security and administration, and a self-updating installer pipeline. The system is backed by an extensive automated test suite covering business rules, data integrity, and end-to-end workflows.

## About This Repository

This repository is a **public showcase** of MartPOS. It contains documentation, architectural overviews, and engineering write-ups describing how the system is designed and why — it does not contain the production source code, which is maintained privately. The goal of this repository is to give engineers, collaborators, and interested readers an honest, detailed look at the system's design without exposing proprietary implementation.

## Where to Go Next

- [`ARCHITECTURE.md`](ARCHITECTURE.md) — how the system is structured
- [`FEATURES.md`](FEATURES.md) — what the system does
- [`TECH_STACK.md`](TECH_STACK.md) — what it's built with
- [`DESIGN_DECISIONS.md`](DESIGN_DECISIONS.md) — why it's built the way it is
- [`CHALLENGES_SOLVED.md`](CHALLENGES_SOLVED.md) — notable engineering problems and how they were addressed
- [`FUTURE_IMPROVEMENTS.md`](FUTURE_IMPROVEMENTS.md) — where the project is headed

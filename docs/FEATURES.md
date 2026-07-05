# Features

MartPOS covers the complete operational loop of a small-to-mid-size retail store. This document describes what the system does from a functional perspective; see [`ARCHITECTURE.md`](ARCHITECTURE.md) for how it is built and [`TECH_STACK.md`](TECH_STACK.md) for what it is built with.

## Point of Sale & Billing

- Multi-tab billing, allowing an operator to hold several open carts at once — useful when a customer needs to step away mid-transaction without blocking service to the next customer.
- Barcode scanning and manual product search for adding items to a cart.
- Line-item and whole-bill discounts, with a supervisor-gated floor price to prevent underselling below a configured minimum.
- A dedicated checkout flow for weighed items (produce, bulk grains, meat), prompting for a measured weight and calculating the line total accordingly.
- Split payments across cash and card, with automatic change calculation.
- A "No-Sale" action for opening the cash drawer without a transaction, fully logged for accountability.
- Sales history with reprint capability, and a complete returns/refunds workflow tied back to the original sale.

## Inventory & Catalog Management

- A full product catalog covering cost price, sale price, minimum sale price, stock levels, and low-stock thresholds.
- Support for multiple barcodes per product (e.g., different pack sizes or repackaged goods).
- Category management with safe removal rules to prevent orphaned product records.
- Bulk catalog import to speed up initial setup or large inventory updates.
- Historical price tracking, ensuring that past sales are never affected by later price changes.
- Expiry-date tracking for perishable goods, including dashboard alerts and a dedicated near-expiry report.
- Built-in barcode generation and label printing for products that arrive without a manufacturer barcode.

## Purchasing & Supplier Management

- A supplier directory capturing contact details, address, and tax registration information.
- A stock-receipt workflow for recording incoming inventory against a supplier invoice.
- Automatic synchronization of stock levels and cost pricing when new stock is received, keeping margin reporting accurate.

## Cash Session Management

- Billing operations are gated behind an active cash session, requiring an opening float to be declared before the first sale of a shift.
- Running totals of cash and card sales, and of logged expenses, throughout the session.
- An end-of-shift reconciliation flow that compares expected cash against a physical count and reports any discrepancy.
- Automatic generation of a shift-closing report summarizing sales, refunds, expenses, and reconciliation results.

## Expense Tracking

- Categorized logging of operational expenses (utilities, rent, wages, repairs, and similar costs).
- Expenses are reflected immediately in the active cash session's running totals, keeping shift-level cash tracking accurate throughout the day.

## Reporting

- A set of standard business reports: daily sales summary, sales by category, hourly sales distribution, underperforming (dead stock) inventory, low-stock warnings, and near-expiry warnings.
- Every report can be exported as a formatted, print-ready PDF document.
- Dashboard-level visual summaries for at-a-glance visibility into store performance.

## Security & Administration

- Supervisor PIN protection for sensitive areas: system settings, database restore, and audit log access.
- A first-run prompt to set a supervisor PIN, with a persistent reminder if it is skipped.
- An append-only audit log recording every meaningful change — sales, voids, stock adjustments, price changes, backups, restores, and drawer-open events — with timestamp and operator context. The audit log cannot be edited or cleared from within the application.
- Manual and scheduled database backups, with a safe restore process.
- A factory-reset option to wipe all data and start fresh, implemented to avoid file-level corruption during the reset.
- Configurable module toggles (Purchasing, Expiry Tracking, Weighed Items, Barcode Labels) that let a store enable only the functionality it needs, with the interface adapting instantly.

## Hardware Integration

- Barcode scanner support with input handling designed to prevent duplicate or malformed scans from generic scanner hardware.
- Thermal receipt printer and cash drawer control, with configurable connection settings.
- A dedicated diagnostics screen for testing scanner and printer connectivity.

## Deployment & Updates

- Packaged as a self-contained Windows installer.
- Background update checks with user notification, plus a manual update option, so stores stay current without needing IT support.

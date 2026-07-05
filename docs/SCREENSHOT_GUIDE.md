# Screenshot Guide

This document is a capture plan, not a set of screenshots. It lists every screen that should be photographed after running the live application, in the exact order they should appear in the repository [`README.md`](../README.md), along with what each one needs to demonstrate and why it matters to someone evaluating the project.

No images are included in this repository yet — screenshots should be captured directly from a running instance of the application and placed under `images/`, then linked from the README in the order below.

---

## 1. Dashboard

**Purpose:** The hero image for the README — the first visual impression of the product.

**What should be visible:**
- Summary cards (sales total, transaction count, low-stock count, near-expiry count)
- The sales chart/visualization
- The navigation sidebar with all module entries visible

**Why it is useful for recruiters:** It's a single-glance demonstration that the system is a real, finished product with a polished UI and live data visualization — not a bare-bones CRUD exercise. It sets the tone before a recruiter reads a single line of documentation.

---

## 2. Billing Screen — Active Sale

**Purpose:** Show the core, most frequently used screen in the entire application.

**What should be visible:**
- Multiple open bill tabs
- A cart with several line items, quantities, and a running total
- The product search/scan input
- Discount controls and the checkout button

**Why it is useful for recruiters:** This is the heart of the product. It demonstrates a non-trivial, stateful UI (multiple concurrent carts) and immediately communicates "this is a working point-of-sale system," which is the whole premise of the project.

---

## 3. Payment Dialog

**Purpose:** Demonstrate the checkout completion flow.

**What should be visible:**
- Cash and card amount fields
- The computed change due
- The final total being settled

**Why it is useful for recruiters:** Shows attention to a detail that matters in real retail software — accurate, real-time payment and change calculation — and demonstrates a modal workflow pattern.

---

## 4. Weighed Item Prompt

**Purpose:** Highlight a distinctive, domain-specific feature.

**What should be visible:**
- The weight-entry modal triggered by scanning a "sold by weight" product
- The default suggested weight and the input field
- The resulting line total once weight is entered

**Why it is useful for recruiters:** This is a feature most generic POS demos don't have. It signals that the system was built with real domain knowledge of grocery retail, not a copy-paste tutorial checkout flow.

---

## 5. Returns / Refund Window

**Purpose:** Show that the system supports a full transaction lifecycle, not just one-way sales.

**What should be visible:**
- The original sale being referenced
- Selected line items being returned with quantities
- The computed refund amount

**Why it is useful for recruiters:** Returns/refunds logic (with partial quantities and links back to the original sale) is a meaningfully harder engineering problem than checkout alone — it's a good signal of depth.

---

## 6. Sales History (with Reprint)

**Purpose:** Demonstrate historical record-keeping and traceability.

**What should be visible:**
- A list of past bills with bill numbers, dates, and totals
- The reprint action for a selected sale

**Why it is useful for recruiters:** Shows that the system treats every transaction as a permanent, retrievable record — a detail that matters a great deal in financial software and is easy to overlook in a portfolio project.

---

## 7. Products Grid

**Purpose:** Show the inventory management surface.

**What should be visible:**
- A populated product list with search and category filtering
- Low-stock badges/highlighting
- Column data: name, price, stock, category

**Why it is useful for recruiters:** Demonstrates data-table UX at a glance — search, filter, and visual status indicators — which is a common but important pattern to show competence in.

---

## 8. Product Editor

**Purpose:** Show the depth of the product data model.

**What should be visible:**
- Cost price, sale price, and minimum sale price fields
- Stock level and minimum stock threshold fields
- The "sold by weight" toggle and the expiry date picker
- The multiple-barcode entry area

**Why it is useful for recruiters:** A single screen that visually proves the product model goes well beyond "name and price" — margin protection, weighed goods, expiry tracking, and multi-barcode support are all visible in one form.

---

## 9. CSV Import Dialog

**Purpose:** Demonstrate bulk data handling.

**What should be visible:**
- The file selection step
- The import preview/results, including any validation feedback per row

**Why it is useful for recruiters:** Bulk import with validation feedback is a practical, "real business need" feature that shows the system was designed for actual store onboarding, not just single-record demos.

---

## 10. Purchasing — Receive Stock

**Purpose:** Show the supply-chain side of the system.

**What should be visible:**
- Supplier selection and invoice number entry
- A line-item grid for received quantity and unit cost per product
- The submit/confirm action

**Why it is useful for recruiters:** Extends the story beyond "point of sale" into full inventory lifecycle management, which broadens the perceived scope and completeness of the system.

---

## 11. Supplier Directory

**Purpose:** Show supporting master-data management.

**What should be visible:**
- A list of suppliers with contact and status information
- The add/edit supplier form

**Why it is useful for recruiters:** A small but clean example of standard master-data CRUD, useful as a quick visual complement to the more complex screens.

---

## 12. Cash Session — Close Session / Reconciliation

**Purpose:** Demonstrate the system's signature reconciliation workflow.

**What should be visible:**
- Expected cash breakdown (opening float, cash sales, refunds, expenses)
- The actual cash entry field
- The computed over/short difference

**Why it is useful for recruiters:** This is one of the most business-relevant features in the entire system. Showing the calculation and reconciliation clearly communicates real-world financial software design, not just a shopping-cart demo.

---

## 13. Z-Report Preview / PDF

**Purpose:** Show the output artifact of a closed shift.

**What should be visible:**
- The generated end-of-shift report layout
- Sales, refunds, expense breakdown, and reconciliation figures
- Store branding/header and timestamp

**Why it is useful for recruiters:** Demonstrates polished, print-ready document generation — a concrete, tangible deliverable rather than just an in-app screen.

---

## 14. Expenses Screen

**Purpose:** Show day-to-day operational cost tracking.

**What should be visible:**
- A list of logged expenses with category and amount
- The expense entry form
- The category management option

**Why it is useful for recruiters:** Rounds out the "complete shift" story — sales, purchasing, and expenses together show a full operational picture, not just a checkout screen.

---

## 15. Reports Page

**Purpose:** Show the business intelligence surface of the system.

**What should be visible:**
- The report type selector (daily sales, category breakdown, dead stock, low stock, near-expiry, hourly distribution)
- A generated report preview
- The PDF export action

**Why it is useful for recruiters:** Reporting is often what separates a "toy" project from something a real business could actually use to make decisions — this screen makes that case visually.

---

## 16. Settings Page — Module Toggles & Security

**Purpose:** Show configurability and administrative control.

**What should be visible:**
- The module toggle switches (Purchasing, Expiry, Weighed Items, Barcode Labels)
- The supervisor PIN / security section
- Backup and restore controls

**Why it is useful for recruiters:** Demonstrates thoughtful product design — the same system can be configured differently per store — as well as a security-conscious approach to sensitive operations.

---

## 17. Hardware Diagnostics Page

**Purpose:** Show real hardware integration, not just a software simulation.

**What should be visible:**
- The scanner binding/test area
- The printer test action and connection settings (COM port/baud rate)
- The software update status card

**Why it is useful for recruiters:** This is strong evidence that the system integrates with real physical hardware (scanners, thermal printers, cash drawers) — a differentiator from most web-based portfolio projects.

---

## 18. First-Run Supervisor PIN Setup

**Purpose:** Show the security onboarding experience.

**What should be visible:**
- The first-launch prompt asking the operator to set a supervisor PIN
- The PIN entry/confirmation fields

**Why it is useful for recruiters:** A small but telling detail — it shows the team thought about security from the very first moment a store uses the software, not as an afterthought.

---

## Capture Notes

- Use realistic-looking sample data (products, prices, and store name) rather than obviously placeholder values like "Test123" — this materially affects how professional the screenshots look.
- Keep window sizing and theme consistent across all screenshots for a cohesive gallery.
- Redact or avoid any real store, supplier, or personal data if captures are taken from a live/production database.
- Once captured, screenshots should be placed in `images/` using descriptive file names (e.g., `01-dashboard.png`, `02-billing-active-sale.png`) that mirror the numbering above, then embedded in the README in this same order.

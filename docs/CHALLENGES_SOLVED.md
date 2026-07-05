# Challenges Solved

Building a piece of software that directly handles a store's money and inventory surfaces engineering problems that are easy to underestimate. This document describes the most significant challenges encountered while building MartPOS and how they were approached, at a conceptual level, without exposing implementation details.

## Exact Monetary Calculations

**The problem:** Financial software cannot tolerate floating-point rounding drift. Even tiny inconsistencies in how money is rounded across different parts of a system compound over time and erode trust in reported figures.

**The approach:** All monetary values flow through a single, centralized rounding strategy applied consistently everywhere money is calculated, stored, or displayed — the billing engine, reporting, and cash reconciliation all agree by construction, because they all rely on the same underlying rule rather than reimplementing it independently.

## Barcode Scanner Reliability

**The problem:** Low-cost barcode scanners commonly used in small retail stores emulate a keyboard, sending characters indistinguishable from human typing at the protocol level. Naively treating scanner input like any other keyboard input leads to duplicate entries, partial scans, or dropped characters.

**The approach:** A dedicated input-handling mechanism was built to distinguish genuine scans from manual typing based on the timing characteristics of the incoming keystrokes, reliably reconstructing complete barcode values and eliminating the double-entry issues that affect naive implementations.

## Safe Database Backup, Restore, and Reset

**The problem:** An embedded, file-based database being backed up, restored, or wiped while the application still holds active connections to it is a well-known source of file locking issues and potential data corruption.

**The approach:** Backup, restore, and factory-reset operations were designed to explicitly release the database's active connections before touching the underlying file, followed by a clean application restart — avoiding the corruption risk that a naive "just overwrite the file" approach would carry.

## Trustworthy Cash Reconciliation

**The problem:** Reconciling a physical cash drawer against a computer's records requires accounting correctly for every source of cash movement in a shift — opening float, cash sales, refunds paid out, and expenses paid from the drawer — and doing so in a way an operator can trust.

**The approach:** The system computes an expected cash figure by combining all of these sources in a single, consistent calculation at the end of every shift, then compares it against a physically counted amount to produce a clear, auditable discrepancy figure — turning end-of-day reconciliation from a manual, error-prone process into a repeatable one.

## Preserving Historical Accuracy Under Changing Prices

**The problem:** Product prices change over time, but historical sales records must remain exactly as they were at the moment of sale — a later price change must never retroactively alter what a past receipt says, or what past reports calculate.

**The approach:** Prices are captured at the moment of each sale rather than being looked up live from current product data, and price changes are independently tracked as their own historical record, keeping past transactions immutable while still maintaining a full price-change history.

## Maintaining Non-Destructive Financial Records

**The problem:** Retail and audit standards require that financial and inventory records never simply disappear, even when a sale is cancelled or a mistake is corrected.

**The approach:** Rather than deleting records, the system uses status changes — voiding a sale, soft-deleting a product, linking a return to its original transaction — so that a complete, tamper-evident history is always reconstructable.

## Performing Well Across a Wide Range of Catalog Sizes

**The problem:** A single design needs to serve stores with a few hundred products and stores with well over ten thousand, without the interface slowing down or scanning lookups becoming a bottleneck at the larger end.

**The approach:** Frequently accessed lookup data is kept in a fast in-memory structure for immediate scan resolution, while the interface loads and displays large catalogs incrementally rather than all at once, keeping the experience consistent regardless of catalog size.

## Delivering Updates Without a Backend Service

**The problem:** Many small retail deployments have no dedicated IT infrastructure, but store owners still need a safe, low-friction way to receive software updates.

**The approach:** The update mechanism was built to work against several simple update sources — a shared folder, a network location, or a basic web server — so that updates can be delivered without standing up or maintaining a dedicated backend system.

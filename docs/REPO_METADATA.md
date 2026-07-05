# Repository Metadata

This document defines the GitHub repository metadata for the MartPOS
showcase repository — the name, description, topics, badges, release
tagging convention, and label set. Everything here is chosen to maximize
discoverability and recruiter visibility when the repository is browsed,
searched, or shared as a portfolio piece.

---

## Repository Name

```
martpos-showcase
```

**Rationale:** Lowercase, hyphenated, and matches GitHub naming
conventions. The `-showcase` suffix immediately signals — before a
visitor even opens the repository — that this is a documentation and
architecture showcase rather than the private production codebase,
which avoids any confusion or false expectation of buildable source
code.

---

## Repository Description (GitHub "About" field, ≤160 characters)

```
Offline-first POS & inventory system for retail stores. Showcase repo: architecture, engineering decisions & docs. C# · .NET · WPF · Clean Architecture
```

(159 characters)

**Rationale:** Leads with the product and its value (offline-first POS),
immediately clarifies this is a showcase repo, and closes with the core
tech keywords a recruiter or hiring manager is likely to scan for.

---

## Repository Tagline

*(A short, one-line hook — suitable for the top of the README, a
LinkedIn/portfolio link, or a resume project entry.)*

```
A production-grade, offline-first Point-of-Sale platform — engineered
with Clean Architecture, real hardware integration, and a 230-test
safety net.
```

Alternative, shorter version for space-constrained placements (e.g. a
GitHub profile pinned-repo caption):

```
Offline-first POS software, built like production software.
```

---

## GitHub Topics

*(Add under repository Settings → Topics. GitHub allows up to 20;
the list below is prioritized so the most recruiter-relevant and
most-searched terms come first.)*

```
point-of-sale
pos-system
inventory-management
retail-software
csharp
dotnet
dotnet10
wpf
mvvm
clean-architecture
entity-framework-core
sqlite
desktop-application
windows-desktop-app
software-architecture
system-design
portfolio-project
offline-first
pdf-generation
hardware-integration
```

**Rationale:** Mixes three categories deliberately:
- **Domain topics** (`point-of-sale`, `pos-system`, `inventory-management`, `retail-software`) — what the product *is*, for anyone browsing by industry/use case.
- **Technology topics** (`csharp`, `dotnet`, `wpf`, `mvvm`, `entity-framework-core`, `sqlite`, `clean-architecture`) — what recruiters and engineers filter by when searching GitHub for stack-specific work.
- **Signal topics** (`portfolio-project`, `system-design`, `software-architecture`) — topics recruiters and technical reviewers commonly browse when evaluating candidates' repositories directly.

---

## Suggested Badges

*(Markdown badges for the top of `README.md`, using shields.io style.
Replace `OWNER/REPO` with the actual GitHub path once published.)*

```markdown
![Status](https://img.shields.io/badge/status-showcase--repository-blue)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6)
![Built with](https://img.shields.io/badge/built%20with-.NET%2010-512BD4)
![UI](https://img.shields.io/badge/UI-WPF-6A1B9A)
![Architecture](https://img.shields.io/badge/architecture-Clean%20Architecture-2E7D32)
![Tests](https://img.shields.io/badge/tests-230%20passing-brightgreen)
![License](https://img.shields.io/badge/license-View%20LICENSE-lightgrey)
![Maintenance](https://img.shields.io/badge/maintained-actively-success)
```

**Rationale:** Each badge answers a question a recruiter or engineer
would otherwise have to read paragraphs to find: what platform, what
stack, what architecture style, whether it's tested, and whether it's a
live/maintained project — all skimmable in under two seconds at the top
of the page.

---

## Suggested Release Tags

*(This repository documents releases of the showcase content itself —
new docs, diagrams, or structural updates — not the private product's
version history. Use semantic versioning with a consistent tag/message
convention.)*

| Tag | Intended For |
|---|---|
| `v1.0.0` | Initial publication of the showcase repository (README, docs set, diagrams, governance files) |
| `v1.1.0` | Addition of screenshots and visual assets |
| `v1.2.0` | Addition of demo video/GIF walkthrough |
| `v1.x.0` | Any new documentation section, diagram, or structural addition |
| `v1.x.1` | Wording fixes, corrections, or small clarity improvements |
| `v2.0.0` | A significant overhaul of the showcase's structure or presentation |

**Tag message convention:**

```
v1.1.0 — Add product screenshots and dashboard preview

- Added images/ gallery per SCREENSHOT_GUIDE.md
- Linked screenshots into README feature sections
```

**Rationale:** Recruiters and technical reviewers occasionally check a
repository's release history as a proxy for whether a project is
actively maintained. A clean, semantically versioned tag history — even
for a documentation-only repository — signals discipline and ongoing
care.

---

## Suggested Repository Labels

*(For use on Issues/Discussions. Kept small and purposeful, since this
repository does not run a full development-issue workflow.)*

| Label | Color | Purpose |
|---|---|---|
| `documentation` | `#0075ca` | Requests or reports related to the docs content |
| `diagram` | `#5319e7` | Feedback or requests related to the Mermaid diagrams |
| `question` | `#d876e3` | General questions about the project or its architecture |
| `good first read` | `#0e8a16` | Highlights beginner-friendly entry points into the documentation |
| `clarification` | `#fbca04` | Something in the docs is ambiguous or needs rewording |
| `outdated` | `#e4e669` | Content that no longer matches the current state of the project |
| `enhancement` | `#a2eeef` | Suggestions for new showcase content (diagrams, screenshots, sections) |
| `discussion` | `#c5def5` | Open-ended conversation not tied to a specific fix |
| `wontfix` | `#ffffff` | Acknowledged but intentionally not actioned |
| `maintainer-only` | `#b60205` | Reserved for maintainer-tracked internal follow-ups |

**Rationale:** A small, clean label set signals an organized,
professionally run repository at a glance, without implying an active
open-source development backlog that doesn't actually exist here.

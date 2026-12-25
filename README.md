# CaptainFlos OS™

**Reference Implementation v1.0** — *Powered by STCC Loop™ (Lotmini STCC™)*

The public release, changelog, and roadmap hub for **CaptainFlos OS™**, the workspace operating system that separates deterministic telemetry from agentic compute and gates every write behind a mandatory human-in-the-loop safety boundary.

| | |
|---|---|
| **Product** | CaptainFlos OS™ · Reference Implementation v1.0 |
| **Imprint** | **Lotmini Research** (`HKG`) — Unincorporated independent systems research lab; **no corporate suffix** (no Ltd., Inc., or LLC) |
| **Author / owner** | James Lokman (*Lokman S. L. Man*) — [ORCID 0009-0006-9131-6546](https://orcid.org/0009-0006-9131-6546) |
| **Core operating cycle** | **J. Lokman's STCC Loop™** — See → Think → Care → Commit |
| **Release status** | **Active pre-release `v0.1`** |
| **Commercial launch target** | **January 2027** (`v1.0` General Availability — see you in January 2027) |
| **This repository** | Public release & announcement surface only — see [Scope Notice](#4-scope-notice) |

---

## 1. What CaptainFlos OS™ is

CaptainFlos OS™ is a dual-engine workspace operating system for operators who run real commercial portfolios inside a structured database workspace — pillars, projects, deals, stakeholders, cash, and tasks — and who cannot afford silent schema corruption when conversational reasoning turns into a write.

Most AI-assisted workspace systems are a single engine: one language model is asked to both compute state and mutate records. Under sustained load that architecture burns tokens continuously, drifts arithmetically across multi-table lookups, floods the operator with uncalibrated alerts, and goes completely blind the moment the model is offline.

CaptainFlos OS™ refuses that trade. It runs **two peer-coupled engines** behind one interface.

### Engine 1 — Deterministic Flow Pulse telemetry (zero-token)

An always-on nervous system that computes live workstate inside native relational formula physics, not inside a model.

- Every core database carries a unified first column — **`Flow Pulse`** — a bounded two-channel composition string: row handle + primary risk/status badge + a conditional cue. It is **read-only by construction** and costs **zero AI tokens**.
- **Closed-loop CRM telemetry.** A forward execution vector (**`PPP`** — Pulse → Pillar → People) runs alongside a temporal decay overlay (**`Thermal-PPP`** / `T-PPP` — Thermal → Pulse → People → Pillar). Together they track a five-band thermal decay clock, opening balance, lifetime value, and committed VIP tier — so lead temperature is *computed*, never hand-tagged.
- **Engine 1 never calls a model.** It survives a total AI outage, and it cannot hallucinate.

### Engine 2 — Scope-locked STCC Loop™ governance (on demand)

An agentic runtime that may only act through **J. Lokman's STCC Loop™**, piloted by the sheltered in-product Chief-of-Staff avatar **Captain Flora** (nickname: **Flora**, carried with zero ™).

| Beat | What happens |
|---|---|
| **👀 See** | Read before write. Three surgical questions — goal, constraint, pillar — plus the context already on the table. |
| **🧠 Think** | Cut noise to one bottleneck or one bet. Run the anti-goal check. No menus. |
| **🛡️ Care** | Reflective sandbox *before* any mutation: schema blast radius, rollback plan, explicit human sign-off on multi-row or destructive writes. |
| **✅ Commit** | Formula-safe serialization, then read-back verification of the written state. |

There is **no transition from Think directly into Commit.** Every write path must traverse Care. That is the structural guarantee, not a prompting convention.

### The coupling

Engine 1 telemetry triggers severity-gated Engine 2 interventions. Every Engine 2 commit instantly recalculates Engine 1 thermal velocity, priority, and value — with no manual re-tagging. The loop reinforces itself in both directions.

---

## 2. Canonical references

The architecture is specified **product-agnostically** in the Lotmini Research Systems Monograph Series, each volume deposited on Zenodo with a permanent DOI. This product is its Reference Implementation v1.0. Monograph **#05** (Version 1.4) was released in the monograph repository on 2026-12-26 and deposited on Zenodo at [10.5281/zenodo.25639588](https://doi.org/10.5281/zenodo.25639588) (concept DOI 10.5281/zenodo.25639587).

📚 **Monograph repository:** [github.com/Lotmini/lotmini-research-monographs](https://github.com/Lotmini/lotmini-research-monographs)

| # | Monograph | Version | DOI |
|---|---|---|---|
| **01** | J. Lokman's STCC Loop™ — Trademark & Provenance Monograph | 5.0 | [10.5281/zenodo.25137986](https://doi.org/10.5281/zenodo.25137986) |
| **02** | The True Dual-Engine Autonomous Project Management Model | 5.0 | [10.5281/zenodo.25138177](https://doi.org/10.5281/zenodo.25138177) |
| **03** | Self-Reinforcing Dual-Engine CRM Architecture | 4.0 | [10.5281/zenodo.25138283](https://doi.org/10.5281/zenodo.25138283) |
| **05** | The 7 North Star Documents & Dual-Dimension MoP Kernel | 1.4 | [10.5281/zenodo.25639588](https://doi.org/10.5281/zenodo.25639588) · [PDF](https://github.com/Lotmini/lotmini-research-monographs/blob/main/monographs/05-7-north-star-documents-dual-dimension-mop-kernel-v1.4.pdf) |

> **Reading order.** #01 defines the core state machine and its trademark provenance. #02 extends it into the two-engine workspace architecture. #03 closes the loop with the self-reinforcing CRM substrate. #05 specifies the sheltered 7 North Star Documents relational documentary architecture and the Dual-Dimension MoP Kernel (Mixture of Philosophers × Mixture of Perspectives) that powers it.

If a single citation entry point is required, cite the author's ORCID record: [0009-0006-9131-6546](https://orcid.org/0009-0006-9131-6546).

---

## 3. Release status & roadmap

| Track | Version | Status | Window |
|---|---|---|---|
| Public reservation | `v0.1.0-pre` | **Live** — this repository, Monograph Series #01–#03 · #05 parity | December 2026 |
| Pre-release hardening | `v0.1.x` | In progress — gate hardening, license gate, observability | 2026 → 2027 |
| **Commercial release** | **`v1.0`** | **Target: January 2027** — General Availability | 2027-01 |

Version history lives in [`CHANGELOG.md`](CHANGELOG.md). Roadmap items are announced here first and shipped publicly on the date above; nothing in this repository is a delivery guarantee beyond the version currently tagged.

---

## 4. Scope Notice

**This repository is a publication surface only.**

It exists to announce releases, publish the changelog and roadmap, and point to canonical research. It intentionally contains **no** product source code, **no** workspace schemas or database definitions, **no** runtime prompts or internal operating specifications, and **no** customer data.

| In scope here | Out of scope here |
|---|---|
| Release notes and version announcements | Commercial product codebase |
| Public changelog and roadmap | Workspace schemas and database templates |
| Pointers to canonical monographs and DOIs | Internal runtime specifications and prompts |
| Brand, trademark, and attribution policy | Customer and partner data |

The commercial codebase and workspace schemas remain private. If you are looking for implementation access, licensing, or a partnership conversation, open an issue on this repository and we will route it.

---

## 5. Marks, copyright, and attribution

| Layer | Mark | Status |
|---|---|---|
| Core operating cycle | **STCC Loop™** · **J. Lokman's STCC Loop™** · **Lotmini STCC™** | Portable, product-agnostic, collision-safe compound marks |
| Generation 1 product shell | **CaptainFlos OS™** | Reference Implementation v1.0 |
| Sheltered in-product avatar | **Captain Flora** (nickname: Flora) | Sheltered inside CaptainFlos OS™; zero ™ |

The core marks are filed as compound marks and are never abbreviated to a bare four-letter acronym. The avatar is not a standalone mark and is never presented outside **CaptainFlos OS™**.

Copyright © 2026 James Lokman / Lotmini Research. **All rights reserved.** There is no open-source license on this repository; the full copyright and trademark carve-out is recorded in [`NOTICE`](NOTICE). The monograph PDFs themselves are separately published under CC BY 4.0 at their Zenodo deposits.

Suggested attribution:

> Lokman, J. (2026). *CaptainFlos OS™ — Reference Implementation v1.0* (Powered by STCC Loop™). Lotmini Research. https://github.com/Lotmini/CaptainFlos-OS

---

**Author** · James Lokman (Lokman S. L. Man) · [ORCID 0009-0006-9131-6546](https://orcid.org/0009-0006-9131-6546)
**Imprint** · Lotmini Research (HKG)

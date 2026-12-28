# ITIL Service Transition, Release Readiness & Multi-Vendor Cutover Governance

## 1. Executive Summary & Business Context
Transitioning new IT services from project delivery into live operations (**Business As Usual — BAU**) is one of the highest-risk phases in the ITIL lifecycle. Without strict operational readiness gates, multi-vendor cutovers lead to Day-1 outages, unclear support ownership, and breached SLAs.

This project demonstrates a structured **ITIL Service Transition & Release Management framework** for launching an enterprise cross-border portal, integrating **MS Project-style WBS planning**, an **automated Python Go/No-Go Release Gate**, **multi-vendor RACI governance**, and **Hypercare (Early Life Support)** exit criteria.

---

## 2. Service Transition & Release Lifecycle

![Service Transition Lifecycle](diagrams/01-service-transition-lifecycle.drawio.png)

```mermaid
flowchart LR
    A["1. Project Build &<br/>Runbook Handover"] --> B["2. Operational Readiness<br/>Review (ORR) & Vendor SLAs"]
    B --> C{"3. CAB & Go/No-Go<br/>Release Gate"}
    C -- "Critical Blocker" --> B
    C -- "GO Approved" --> D["4. Weekend Cutover<br/>(Ticket-Backed JIT Access)"]
    D --> E["5. 14-Day Hypercare<br/>(Early Life Support)"]
    E --> F["6. Formal Handover<br/>to BAU"]
```

---

## 3. Technical & Governance Artifacts

| File / Folder | Purpose & ITIL Alignment |
| :--- | :--- |
| `scripts/transition_gate_analyzer.py` | Automates the **Release Readiness Review (Go/No-Go Gate)** by auditing Critical Path tasks, blocking cutover when a blocker exists (`WBS 3.2`), re-validating upon resolution, and generating `data/Service_Transition_Master_Plan.xlsx` (WBS + Weekend Cutover Runbook). |
| `transition-docs/raci-vendor-governance-matrix.md` | Defines clear accountability (**RACI**) across the IT Service Coordinator, Service Delivery Manager, Internal L1/L2 Ops, and external Cloud/Network vendors. |
| `transition-docs/hypercare-raid-and-bau-handover.md` | Tracks transition risks/issues (**RAID Log**) and enforces measurable exit criteria before moving from Early Life Support into BAU. |

---

## 4. Automated Go/No-Go Gate Execution Proof
The screenshot below shows the release gate blocking production cutover due to an incomplete rollback dry-run (`WBS 3.2`), followed by vendor escalation, resolution, and `GO FOR PRODUCTION` clearance:

![Release Gate Terminal Output](diagrams/00-release-gate-terminal-output.png)

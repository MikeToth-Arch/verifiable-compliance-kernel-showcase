# Verifiable Shadow-Mode Compliance & Drift Auditing Engine

A deterministic, zero-trust auditing kernel that converts tabular records into formal Boolean logic constraints (`CNF`), generates tamper-proof mathematical refutations (**add-only DRAT proofs**) for policy violations, and detects synthetic data manipulation through longitudinal behavioral drift scoring.

---

## The Problem
Traditional compliance systems and AI classifiers rely on opaque heuristics or basic `if/else` rules:
* **No Formal Proof of Violation:** When a record fails a rule check, standard systems only log an error message rather than a mathematically verifiable proof of *why* the policy was violated.
* **Vulnerability to Synthetic Compliance:** Bad actors frequently manufacture clean-looking filings that pass static rule checks on paper while exhibiting unnatural statistical anomalies over time.

---

## How It Works
Operating in non-blocking **shadow mode** alongside existing data pipelines, the engine evaluates each entity across two independent verification layers:

1. **Formal Constraint & Proof Verification (SAT / Add-Only DRAT)**
   * Translates entity attributes and regulatory rules into Conjunctive Normal Form (`CNF`) formulas.
   * **Compliant records (`SAT`):** Verified against a complete satisfying variable assignment (witness).
   * **Non-compliant records (`UNSAT`):** Automatically emits a strict, **add-only DRAT certificate**—a step-by-step logical proof demonstrating the exact policy contradiction without allowing clause deletions or post-hoc edits.

2. **Longitudinal Drift & Anomaly Scoring**
   * Evaluates entity telemetry across multi-period historical windows to measure behavioral continuity, cross-source consistency, and perturbation stability.
   * Applies weighted penalties for synthetic residue and unexplained variance, isolating records that pass static rules on paper but fail longitudinal integrity checks.

3. **Cryptographic Audit Integrity**
   * Enforces strict entity-level provenance binding on every audit packet, append-only key governance, and SHA-256 build manifest verification.

---

## Benchmark Demonstration: UK SME R&D Tax Relief Compliance

To demonstrate dual-layer verification, a 3-entity test dataset modeling UK SME R&D tax relief criteria (revenue thresholds, claim eligibility, and large-enterprise subcontracting rules) was evaluated in shadow mode:

| Entity ID | Static Rule Gate (SAT/DRAT) | Longitudinal Integrity Gate | Audit Diagnosis |
| :--- | :--- | :--- | :--- |
| **Midlands Precision Engineering Ltd** | `PASS` (`SAT`) | `PASS` (Consistent Trajectory) | Meets all statutory SME R&D criteria with high multi-year data consistency. |
| **Meridian Global Holdings UK** | `FAIL` (`UNSAT`) | `BLOCKED` (Failed Static Gate) | Exceeds SME revenue threshold (£91M > £50M) and violates subcontracting restrictions. Emits verified DRAT proof. |
| **Vortex Digital Arbitrage Ltd** | `PASS` (`SAT`) | `FLAGGED` (High Synthetic Drift) | Satisfies static statutory rules on paper, but flagged for elevated synthetic residue and low historical consistency. |

---

## System Pipeline

```text
[Tabular Records (CSV)] + [Policy Schema]
                 │
                 ▼
   ┌───────────────────────────┐
   │  Entity Provenance Binder │ ──► Enforces strict target-entity isolation
   └───────────────────────────┘
                 │
        ┌────────┴────────┐
        ▼                 ▼
┌───────────────┐ ┌───────────────┐
│  SAT / DRAT   │ │ Longitudinal  │
│  Rule Prover  │ │ Drift Scorer  │
└───────────────┘ └───────────────┘
        │                 │
        └────────┬────────┘
                 ▼
  [Structured Audit Telemetry] + [Add-Only DRAT Proof]
```

---

## Repository Contents & Access
* **Current Release:** `v5.9.8` (Core engine held in private repository)
* **Public Artifacts:** Sample input records (`examples/`) and verified audit outputs (`outputs/`).
* **Contact & Collaboration:** Open to technical evaluations, compliance benchmarking pilots, and engineering feedback via GitHub Issues.
* 

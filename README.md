# Coherence-Gated Alignment

**A Stability-Horizon Governor for Recursive Self-Modification**

![Coherence-Gated Alignment](assets/banner.svg)

[White Paper](PAPER.md) · [Athanor](https://github.com/jacksonjp0311-gif/Athanor)

---

## What this is

A measurement instrument for recursive agents. Before a candidate self-modification is admitted, the system measures residual drift along its own telemetry, converts that drift to local coherence, and checks whether the resulting stability horizon meets a pre-registered threshold.

The agent may optimize for any fitness it chooses. The gate does not care about fitness. It cares whether the trajectory remained coherent.

## Core definitions

- **ΔΦ** — residual drift between consecutive telemetry observations
- **C = 1 / (1 + |ΔΦ|)** — local coherence
- **H₇** — fraction of a window of steps on which coherence meets threshold τ
- **Verdict** — APPROVE, REFINE, or REJECT, written to a hash-chained ledger

## Claim

**Observed.** Under fixed seed and configuration, gating admission on H₇ ≥ τ produces a measurably narrower subsequent drift distribution than an ungated control that admits on fitness alone.

The claim is scoped to the systems currently exercised by Athanor. It is not a claim about large language models or general agents.

## Status

| Component | Label | Status |
|-----------|-------|--------|
| Drift, coherence, horizon, verdict | Exact | Implemented |
| Hash-chained ledger and replay | Exact | Verified |
| Monotone gating | Exact | By construction |
| Primary ablation | Observed | Protocol frozen, execution pending |

## Structure

```
.
├── README.md
├── PAPER.md
├── assets/
│   └── banner.svg
└── docs/
```

## Relation to Athanor

This paper formalizes the alignment claim of the Athanor governor. The code, the H₇ manuscript, and the ledger already exist. This repository states the claim, the measurement, and the controls in one place.

---

*Exact where measured. Observed where recorded. Open where not yet tested.*

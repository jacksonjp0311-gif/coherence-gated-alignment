# Coherence-Gated Alignment
## A Stability-Horizon Governor for Recursive Self-Modification

**White Paper**  
**Author:** James P. Jackson  
**System:** Athanor  
**Date:** December 2026  
**Status:** Open — method specified, protocol executable, primary ablation pending preregistered execution

---

## Abstract

We present a governance mechanism for recursive self-modifying agents in which candidate modifications are admitted only when they preserve a measured coherence property above a pre-registered stability horizon. The mechanism is implemented in Athanor. Telemetry yields a residual drift signal ΔΦ. Local coherence is defined as C = 1 / (1 + |ΔΦ|). The stability horizon H₇ is the fraction of consecutive steps on which coherence exceeds a fixed threshold τ. A candidate receives one of three verdicts — APPROVE, REFINE, or REJECT — determined solely by the post-modification horizon. Every verdict is appended to a hash-chained ledger. Identical seeds and configurations reproduce identical ledgers.

The central claim is labeled **Observed** pending the preregistered ablation: under fixed seed and configuration, gating admission on H₇ ≥ τ produces a measurably narrower subsequent drift distribution than an ungated control that admits on fitness alone. The claim is scoped to the synthetic linear dynamical system and small symbolic-regression program currently exercised by Athanor. A second observation, also labeled **Observed**, records that the same H₇ witness module has operated continuously inside Agent Colony — a multi-agent society of non-LLM scripted agents — computing verdicts without ever authorizing or blocking a durable ledger row.

## 1. Motivation

Recursive self-modification creates a control problem that standard optimization does not solve. A fitness function can be gamed by the process that selects for it. What is required is a measurement derived from the system’s own trajectory, monotone under additional gating, and independently verifiable from a ledger without re-running the agent.

Coherence here is not a claim about consciousness. It is a geometric property of the telemetry: the degree to which consecutive observations remain within a bounded displacement. The operational definition is given in Section 2.

## 2. Definitions

**2.1 Drift.** At step i the telemetry yields an observation xᵢ. Residual drift is ΔΦᵢ = ||xᵢ − xᵢ₋₁||₂. This quantity is Exact.

**2.2 Local coherence.** Cᵢ = 1 / (1 + |ΔΦᵢ|). C ∈ (0, 1]. The functional form is a choice; any strictly decreasing map from absolute drift to (0, 1] preserves the subsequent argument.

**2.3 Stability horizon.** Given threshold τ and window w (default 7),  
H₇(i) = (1/w) · |{ j : i − w < j ≤ i, Cⱼ ≥ τ }|.  
H₇ ∈ {0, 1/w, …, 1}.

**2.4 Verdict.** A candidate modification produces a post-modification telemetry segment. The verdict is APPROVE if H₇ ≥ τ, REFINE if τ/2 ≤ H₇ < τ, and REJECT otherwise. The governor is recommend-only relative to any outer authority. It does not authorize or block durable changes.

**2.5 Ledger.** Each verdict is recorded as rₖ = (step, verdict, H₇, hash(rₖ₋₁), digest). The run digest is the hash of the full sequence. Replay under identical seed and configuration must reproduce the digest. This is Exact by construction.

## 3. Monotone property

If gate set G₁ ⊆ G₂, the set of modifications admitted under G₂ is a subset of the set admitted under G₁. Additional gates can only tighten admission. This is a structural property of conjunctive gating.

## 4. Experimental protocol

**Systems.** A synthetic linear dynamical system with known drift bounds, and a small symbolic-regression program whose self-modifications are coefficient and structure edits. Both are deterministic given seed and configuration.

**Conditions.** Gated: admission requires H₇ ≥ τ. Ungated control: admission on fitness alone, identical candidate stream.

**Primary measurement.** Distribution of post-admission ΔΦ over the subsequent 100 steps, compared by two-sample Kolmogorov–Smirnov test. Pre-registered criterion: gated condition yields stochastically smaller drift (p < 0.05, one-sided).

**Secondary measurements.** Fraction of REJECT verdicts as a function of τ; ledger replay fidelity; horizon recovery after injected perturbation.

**Non-claims.** No claim is made that H₇ correlates with task performance, that the gate improves fitness, or that the result transfers to non-synthetic telemetry or large language models. Those remain Open.

## 5. Status of evidence

| Measurement | Label | Status |
|-------------|-------|--------|
| ΔΦ, C, H₇, verdict function | Exact | Implemented, unit-tested |
| Ledger hash-chain and replay | Exact | Verified on synthetic runs |
| Monotone gating | Exact | By construction |
| Primary ablation (gated vs. ungated drift) | Observed | Protocol frozen; execution pending |
| Agent Colony operational witness | Observed | H₇ module has run continuously across proposal–Oracle–vote cycles on non-LLM scripted agents, issuing verdicts without authorizing or blocking any durable ledger row |
| Threshold sensitivity | Open | Not yet run |
| Perturbation recovery | Open | Not yet run |
| Transfer beyond synthetic systems and non-LLM scripted agents | Open | Out of scope |

## 6. Falsification

The central claim is falsified if the ungated control’s post-admission drift distribution is not stochastically larger than the gated condition’s under the preregistered protocol. The ledger invariant is falsified if any replay under identical seed and configuration yields a divergent digest. The Agent Colony observation is falsified if the H₇ module is shown to have authorized or blocked a durable ledger row in that system.

## 7. Relation to adjacent work

This work addresses admissibility of self-modification given a fixed objective. It does not address value specification. It operates on external telemetry rather than internal weights. The structural relative is a critic that measures geometric stability of the agent’s own trajectory rather than expected return.

Agent Colony supplies an operational instance of the same witness pattern: a multi-agent society in which the coherence module reports trajectory state while a separate human-authorization ceiling decides durable admission. The two systems are distinct; the colony run does not substitute for the synthetic ablation.

## 8. Scope

This is a measurement instrument with a falsifiable claim about one property in one class of systems, plus an operational observation that the same witness has survived contact with a live multi-agent society of non-LLM agents. Its value is that it can be wrong in public.

---

*Exact where measured. Observed where recorded. Open where not yet tested.*

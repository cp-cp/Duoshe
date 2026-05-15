# Idea Patterns

Use these patterns to expand literature analysis into testable research ideas. Select only the patterns that fit the user's topic and evidence.

## Method Extensions

- Replace a brittle hand-designed component with a learned, adaptive, or uncertainty-aware component.
- Make an offline method work online, streaming, interactive, or under memory limits.
- Reduce supervision requirements through weak supervision, self-supervision, synthetic data, active learning, or transfer.
- Add calibration, uncertainty estimation, abstention, or failure prediction.
- Improve robustness under distribution shift, occlusion, noise, adversarial examples, rare cases, or long-tail categories.
- Simplify a complex pipeline while preserving performance, interpretability, or controllability.
- Combine two method families only when their failure modes are complementary and measurable.

## Data Extensions

- Build or relabel a dataset for an ignored setting, population, language, sensor, domain, or interaction mode.
- Add richer annotations that expose causality, temporality, uncertainty, explanations, or human preferences.
- Reuse existing datasets with a more realistic split, harder negatives, cross-domain tests, or stress tests.
- Study data efficiency by varying label quantity, quality, noise, or domain coverage.

## Evaluation Extensions

- Test on newer, harder, or more realistic benchmarks.
- Add deployment constraints such as latency, memory, cost, privacy, energy, or human correction effort.
- Compare against stronger recent baselines and include ablations that isolate the proposed mechanism.
- Evaluate robustness, fairness, calibration, generalization, reproducibility, and failure cases.
- Replace proxy metrics with task-level or user-centered metrics when the proxy is weak.

## Analysis Extensions

- Characterize when a method fails and which assumptions break.
- Derive a simpler formulation, bound, diagnostic, or taxonomy that explains existing results.
- Run controlled ablations to separate architecture, data, objective, and training effects.
- Identify hidden confounders in commonly reported improvements.

## System Extensions

- Turn a standalone model into a tool-using, human-in-the-loop, or multi-stage system.
- Add retrieval, memory, planning, verification, or feedback loops when these address a specific limitation.
- Study error propagation across modules and design recovery mechanisms.
- Make the system controllable, inspectable, debuggable, or easier to adapt.

## Proposal Filter

Prefer ideas that satisfy most of:

- The hypothesis can be falsified with one small first experiment.
- The target limitation appears in more than one source or is strongly implied by the method.
- The required data and baselines are obtainable.
- The expected contribution is specific enough to name in one sentence.
- A negative result would still teach something useful.

Avoid ideas that:

- Depend on unverified novelty claims.
- Require large-scale resources before any signal can be tested.
- Only rename existing work without a measurable mechanism change.
- Add complexity without a clear failure mode to fix.

# MedTech Risk Dashboard: ML edition

Phase 2 — Classical machine learning

## Project brief
**Problem:** Rank fictional equipment for maintenance review using simulated future event labels.

**Architecture:** synthetic history → leakage-safe feature pipeline → baseline/models → calibrated or clearly labeled uncalibrated scores → read-only dashboard.

**Requirements:** two model families, grouped/time split, fixed seed, comparison report, threshold controls and limitations.

**Acceptance:** reproducible metrics; no training on held-out groups; model compared against baseline; disclose if it fails to beat baseline. Report precision/recall rather than asserting a universal target.

**Deliverables:** trained pipeline artifact (trusted local use only), evaluation notebook, model card, dashboard and tests. Never use this to prioritize actual patient equipment without institutional validation.

**Career checkpoint:** Junior ML/AI project candidate; optional AWS AI Practitioner prep after Phase 2 or 4.

## Completion checklist
- [ ] Implement working solution
- [ ] Write tests and evaluate outcomes
- [ ] Verify acceptance and safety criteria
- [ ] Document architecture and limitations
- [ ] Publish repository or demo link (only authorized data)

## Evidence
- Repository:
- Demo:
- Metrics:
- Known limitations:
- Rubric score / 100:

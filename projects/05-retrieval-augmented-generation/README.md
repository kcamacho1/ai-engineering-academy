# Service Manual Knowledge Assistant

Phase 5 — Retrieval-augmented generation

## Project brief
**Problem:** Locate supporting passages in authorized/public or synthetic equipment reference material.

**Architecture:** parser → chunks + metadata → local vector store → retrieval → local LLM → source validation → UI.

**Requirements:** document-level metadata, citation viewer, retrieval comparison, refuse missing evidence, read-only answers, no live clinical instructions or device-control tools.

**Acceptance:** ≥30 benchmark questions; target Recall@5 ≥0.80 and ≥0.80 supported answers as aspirational targets; disclose measured outcomes; verify cited source IDs exist and no secrets are indexed.

**Deliverables:** ingestion CLI, index rebuild instructions, labeled test set, evaluation report, architecture diagram and demo. Reuse retrieval components in Vulnerability Triage.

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

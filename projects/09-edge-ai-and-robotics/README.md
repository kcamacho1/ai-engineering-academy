# Petoi Local AI Companion

Phase 9 — Edge AI and robotics

## Project brief
**Problem:** Explore a constrained offline robot assistant without giving a language model unrestricted physical control.

**Architecture:** camera/sensor input → local perception → LLM high-level suggestion → deterministic policy → human confirmation → Petoi approved motion interface.

**Requirements:** explicit stop, rate and step limits, disconnect fail-safe, no camera upload, approved motion allowlist, supervised operation away from pets/people/edges and obstructions. Hardware is optional; no extra hardware purchase required.

**Acceptance:** 20+ simulated test cases; safe rejection for malformed/unauthorized inputs; measure end-to-end latency; document hardware configuration and limits. Hardware results only if actually tested.

**Deliverables:** simulator, safe control interface, policy tests, architecture, short demo video or GIF, evaluation report and threat model.

**Stretch topics:** ROS 2 nodes/topics/services, ONNX export, more sophisticated perception and TinyML, after learning basics. No credential necessary for this phase.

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

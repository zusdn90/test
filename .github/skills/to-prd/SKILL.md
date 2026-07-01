---
name: to-prd
description: Turn an aligned request into a PRD/feature spec.
---

# Process

1. Read `AGENTS.md` and `CONTEXT.md`.
2. Synthesize what is already known. Do not invent missing policy; mark it `NEEDS CLARIFICATION`.
3. Write the PRD to `docs/prd/<feature-slug>.md` with these sections:
   - Problem
   - Approach and value
   - Scope — in / out
   - Scenarios — actor, why it matters, how to test independently, Given/When/Then acceptance criteria
   - Requirements — FR-00x (verifiable behavior), NFR-00x (perf/security/observability)
   - Completion — P1 scenario works, acceptance criteria are tested, `bash gate.sh` passes, PR notes decisions and rollback
   - Open questions — `[NEEDS CLARIFICATION: ...]`
4. Where a diagram is clearer than prose — request flow, state machine, actor interaction, data model — embed a `mermaid` block in the relevant section. Add one only when it removes ambiguity.

The PRD must be understandable without the original chat.


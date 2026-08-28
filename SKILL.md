---
name: hermes-skill-llm-wiki
description: Build and query an interlinked Markdown knowledge base with explicit sources. Use when a user asks for this workflow or a closely related task.
---

# LLM Wiki

Build and query an interlinked Markdown knowledge base. Prefer small durable notes, stable entity names, explicit relationships, and source trails.

## Workflow

1. Identify entities, concepts, decisions, claims, and unresolved questions.
2. Create one canonical note per durable entity or topic.
3. Link related notes using stable relative paths and consistent names.
4. Record provenance, dates, confidence, and contradictions.
5. Keep summaries separate from verbatim source material.
6. When querying, cite the notes used and distinguish direct evidence from synthesis.

Do not silently overwrite conflicting facts; preserve the conflict and request resolution when needed.

<!-- JIT-HARNESS:START -->
## Harness contract

For runtime adaptation or benchmarking, read [docs/JIT-HARNESS.md](docs/JIT-HARNESS.md) and validate [harness/manifest.json](harness/manifest.json). Treat the manifest as a planning and verification contract, not as authority to invoke tools. Preserve the skill's existing approval boundaries, stop on permission ambiguity, and do not claim successful execution without re-reading the resulting artifact or state.
<!-- JIT-HARNESS:END -->

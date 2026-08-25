# How Llm Wiki Works

The visuals on this page are static SVGs, so they render directly on GitHub on phones and desktop browsers. Each one is generated from a model specific to this skill.

## System architecture

![Detailed system map for Llm Wiki](../assets/system-map.svg)

### Components

- **1. Source notes:** participates in ingest source-backed notes.
- **2. Markdown pages:** participates in create focused interlinked pages.
- **3. Entity linker:** participates in extract entities and explicit relations.
- **4. Backlink graph:** participates in build backlinks and topic clusters.
- **5. Query interface:** participates in answer through linked evidence paths.

## Actor and data sequence

![Actor and data sequence for Llm Wiki](../assets/operation-sequence.svg)

### 1. Ingest source-backed notes

**Primary surface:** `Source notes`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 2. Create focused interlinked pages

**Primary surface:** `Markdown pages`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 3. Extract entities and explicit relations

**Primary surface:** `Entity linker`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 4. Build backlinks and topic clusters

**Primary surface:** `Backlink graph`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 5. Answer through linked evidence paths

**Primary surface:** `Query interface`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 6. Expose source gaps and contradictions

**Primary surface:** `Source notes`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.

## Example output shape

![Illustrative output for Llm Wiki](../assets/example-output.svg)

The example is a visual contract: a real run may look different, but it should expose comparable state, provenance, and verification information. It is not presented as evidence of a live external action.

## Decision and stop conditions

![Decision guide for Llm Wiki](../assets/decision-guide.svg)

The workflow stops when the target is ambiguous, the relevant surface is unavailable or unauthorized, or the final artifact cannot be checked. A logged-in session or successful tool call is not by itself proof that the requested outcome is complete.

## Verification checklist

- Confirm every component shown in the system map exists in the target environment.
- Trace the actor sequence using actual tool output or artifact state.
- Compare the result with the example-output information contract.
- Re-read or reopen the final artifact instead of trusting an attempt message.
- Report omitted stages, unsupported capabilities, and remaining human decisions.

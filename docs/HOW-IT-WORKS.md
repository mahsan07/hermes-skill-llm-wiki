# How Llm Wiki Works

Build and query an interlinked Markdown knowledge base with explicit sources.

![Detailed systems blueprint for Llm Wiki](../assets/system-blueprint.png)

## Stages

### 1. Ingest source-backed notes

**Primary surface:** `Source notes`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.
### 2. Create focused interlinked pages

**Primary surface:** `Markdown pages`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.
### 3. Extract entities and explicit relations

**Primary surface:** `Entity linker`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.
### 4. Build backlinks and topic clusters

**Primary surface:** `Backlink graph`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.
### 5. Answer through linked evidence paths

**Primary surface:** `Query interface`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.
### 6. Expose source gaps and contradictions

**Primary surface:** `Query interface`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.

## Failure handling

- **Authorization failure:** do not probe credentials or broaden access; report the missing authority.
- **Target ambiguity:** stop before mutation and request the minimum identifying information.
- **Tool or service failure:** retain error evidence, retry only safe transient failures, and cap retries.
- **Verification failure:** classify the run as incomplete even when the preceding operation returned success.

## Completion evidence

The handoff should contain the original request, inspection state, preview or plan, exact execution result, direct verification, and a final receipt naming limitations and withheld actions.

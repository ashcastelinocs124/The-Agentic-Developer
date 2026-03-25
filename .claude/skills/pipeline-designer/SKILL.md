---
name: pipeline-designer
description: Designs multi-step agent pipelines with mermaid diagrams, stage definitions, error handling, and orchestration code for Chapter 11 mini-projects.
---

# Pipeline Designer

Design and generate multi-step agent pipelines that chain skills, sub-agents, and tools into end-to-end workflows. This skill is the core of Chapter 11 (Building Agent Pipelines), where readers learn to compose individual agentic capabilities into production-grade automated workflows. It produces a visual mermaid diagram, detailed stage specifications, error/retry logic, and runnable orchestration code.

## Trigger Conditions

Activate this skill when:
- The user says "design a pipeline", "create a workflow", or "chain these steps"
- The user is working on Chapter 11 exercises or the ch11-agent-pipeline example project
- The user describes a multi-step process like "spec then implement then review then test"
- The user asks "how do I chain skills together?" or "how do I automate this workflow?"
- The user provides a flow description with arrows: "A -> B -> C"

## Required Inputs

| Input | Required | Type | Default | Description |
|-------|----------|------|---------|-------------|
| `workflow_description` | Yes | string | -- | Natural language description of the pipeline (e.g., "feature spec -> implementation -> review -> test -> deploy") |
| `pipeline_name` | No | string | derived from description | Kebab-case name for the pipeline |
| `error_strategy` | No | string | `retry-then-escalate` | How to handle failures: `retry-then-escalate`, `fail-fast`, `skip-and-continue`, `manual-review` |
| `max_retries` | No | number | `2` | Maximum retry attempts per stage |
| `output_format` | No | string | `typescript` | Orchestration code language: `typescript`, `bash`, `python` |
| `include_diagram` | No | boolean | `true` | Whether to generate a mermaid diagram |

## Pre-Conditions

Before generating, verify:
- [ ] The workflow description contains at least 2 stages
- [ ] Each stage can be mapped to a concrete action (skill, tool, or sub-agent)
- [ ] The user has confirmed the pipeline scope and boundaries

## Process

### Phase 1: Parse the Workflow

1. **Decompose the workflow description** into discrete stages. For each stage, identify:

   ```
   Stage {
     name: string            — Human-readable name (e.g., "Code Review")
     id: string              — Kebab-case identifier (e.g., "code-review")
     type: string            — "skill" | "sub-agent" | "tool" | "human-gate"
     executor: string        — Which skill/agent/tool runs this stage
     description: string     — What this stage accomplishes
     inputs: string[]        — What data this stage needs (from previous stages or external)
     outputs: string[]       — What data this stage produces (for downstream stages)
     success_criteria: string — How to determine if this stage succeeded
     estimated_duration: string — Rough time estimate
   }
   ```

2. **Identify the data flow** between stages: what each stage passes to the next. Map the input/output contracts so no stage receives undefined data.

3. **Identify decision points** where the pipeline branches:
   - Conditional paths (if review passes, continue; if it fails, loop back)
   - Parallel paths (run tests and lint simultaneously)
   - Human gates (require approval before continuing)

### Phase 2: Generate the Mermaid Diagram

4. **Generate a mermaid flowchart** that visualizes the pipeline:

   ```mermaid
   flowchart TD
       START([Start]) --> STAGE_1

       %% --- Stage definitions ---
       STAGE_1[Stage 1: Feature Spec]
       STAGE_2[Stage 2: Implementation]
       STAGE_3[Stage 3: Code Review]
       STAGE_4{Review Passed?}
       STAGE_5[Stage 4: Testing]
       STAGE_6{Tests Passed?}
       STAGE_7[Stage 5: Deploy]
       DONE([Complete])
       FAILED([Failed])

       %% --- Happy path ---
       STAGE_1 -->|spec document| STAGE_2
       STAGE_2 -->|source code| STAGE_3
       STAGE_3 --> STAGE_4
       STAGE_4 -->|Yes| STAGE_5
       STAGE_5 --> STAGE_6
       STAGE_6 -->|Yes| STAGE_7
       STAGE_7 --> DONE

       %% --- Failure paths ---
       STAGE_4 -->|No: revision needed| STAGE_2
       STAGE_6 -->|No: bugs found| STAGE_2

       %% --- Error handling ---
       STAGE_2 -.->|max retries exceeded| FAILED
       STAGE_7 -.->|deploy failed| FAILED

       %% --- Styling ---
       classDef gate fill:#ffd700,stroke:#333,color:#000
       classDef error fill:#ff6b6b,stroke:#333,color:#fff
       class STAGE_4,STAGE_6 gate
       class FAILED error
   ```

   Diagram conventions:
   - Rectangles `[]` for stages
   - Diamonds `{}` for decision points
   - Rounded `([])` for start/end
   - Solid arrows for the happy path with data labels
   - Dashed arrows for error/failure paths
   - Gold color for decision gates
   - Red color for failure states

### Phase 3: Define Stage Specifications

5. **Generate a detailed specification for each stage** in a structured format:

   ```markdown
   ## Stage: {{stage_name}}

   **ID:** `{{stage_id}}`
   **Type:** {{skill | sub-agent | tool | human-gate}}
   **Executor:** `{{skill_name or agent or tool}}`

   ### Purpose
   {{What this stage accomplishes and why it exists in the pipeline.}}

   ### Inputs
   | Name | Source | Type | Description |
   |------|--------|------|-------------|
   | `{{input_name}}` | Stage `{{source_stage_id}}` or `external` | `{{type}}` | {{description}} |

   ### Process
   1. {{Step-by-step instructions for this stage}}
   2. {{Include specific prompts or parameters for the skill/agent}}
   3. {{Describe any transformations applied to input data}}

   ### Outputs
   | Name | Type | Description | Passed To |
   |------|------|-------------|-----------|
   | `{{output_name}}` | `{{type}}` | {{description}} | Stage `{{target_stage_id}}` |

   ### Success Criteria
   - [ ] {{Criterion 1 — measurable condition}}
   - [ ] {{Criterion 2 — measurable condition}}

   ### Failure Modes
   | Failure | Detection | Recovery |
   |---------|-----------|----------|
   | {{failure_mode}} | {{how to detect it}} | {{what to do: retry, escalate, skip}} |

   ### Timeout
   {{max_duration}} — if exceeded, treat as failure and apply error strategy.
   ```

### Phase 4: Design Error and Retry Logic

6. **Generate the error handling strategy** based on the selected `error_strategy`:

   **`retry-then-escalate` (default):**
   ```
   On stage failure:
     1. Log the error with full context (stage, input, error message)
     2. If retry_count < max_retries:
        a. Wait (exponential backoff: 2^retry_count seconds)
        b. Re-run the stage with the same inputs
        c. Increment retry_count
     3. If retry_count >= max_retries:
        a. Mark the pipeline as "needs human review"
        b. Save the pipeline state for resumption
        c. Notify the user with a summary of what failed and why
   ```

   **`fail-fast`:**
   ```
   On stage failure:
     1. Log the error with full context
     2. Immediately halt the entire pipeline
     3. Report which stage failed, what the inputs were, and the error
     4. Save pipeline state for post-mortem analysis
   ```

   **`skip-and-continue`:**
   ```
   On stage failure:
     1. Log the error with full context
     2. Mark the stage output as "skipped" with the error reason
     3. Pass a sentinel value to downstream stages
     4. Downstream stages must handle "skipped" inputs gracefully
     5. At pipeline completion, report all skipped stages
   ```

   **`manual-review`:**
   ```
   On stage failure:
     1. Log the error with full context
     2. Pause the pipeline
     3. Present the failure to the user with:
        - What failed and why
        - The inputs that caused the failure
        - Options: retry, skip, modify inputs, abort
     4. Wait for user decision before proceeding
   ```

### Phase 5: Generate Orchestration Code

7. **Generate the pipeline orchestrator** in the requested output format.

   **TypeScript orchestrator:**

   ```typescript
   // =============================================================================
   // PIPELINE: {{pipeline_name}}
   // =============================================================================
   //
   // EDUCATIONAL NOTE — Pipeline Orchestration
   // A pipeline orchestrator is the "conductor" that manages the flow of data
   // through a sequence of stages. It is responsible for:
   //   1. Running stages in the correct order
   //   2. Passing outputs from one stage as inputs to the next
   //   3. Handling failures, retries, and recovery
   //   4. Tracking the overall pipeline state
   //
   // This orchestrator uses a simple state machine pattern. Each stage is
   // a function that takes inputs and returns outputs. The orchestrator
   // calls them in sequence, checks success criteria, and handles errors
   // according to the configured strategy.
   // =============================================================================

   interface StageResult {
     success: boolean;
     outputs: Record<string, unknown>;
     error?: string;
     duration_ms: number;
   }

   interface PipelineState {
     pipeline_name: string;
     current_stage: string;
     status: "running" | "completed" | "failed" | "paused";
     stages: Record<string, StageResult>;
     started_at: string;
     completed_at?: string;
   }

   // EDUCATIONAL NOTE — Stage Contract
   // Every stage implements this interface. The `execute` function receives
   // the accumulated outputs from all previous stages and returns its own
   // outputs. This keeps stages decoupled — a stage does not need to know
   // which specific stage produced its inputs, only what shape the data has.
   interface PipelineStage {
     id: string;
     name: string;
     execute: (inputs: Record<string, unknown>) => Promise<StageResult>;
     successCriteria: (result: StageResult) => boolean;
     retryable: boolean;
   }

   // EDUCATIONAL NOTE — Error Strategy
   // The error strategy determines what happens when a stage fails.
   // This is configured once for the entire pipeline but can be
   // overridden per stage if needed.
   type ErrorStrategy = "retry-then-escalate" | "fail-fast" | "skip-and-continue" | "manual-review";

   const PIPELINE_CONFIG = {
     name: "{{pipeline_name}}",
     errorStrategy: "{{error_strategy}}" as ErrorStrategy,
     maxRetries: {{max_retries}},
   };

   // --- Stage Definitions ---
   // EDUCATIONAL NOTE: Each stage is defined as a standalone object.
   // This makes it easy to test stages individually, reorder them,
   // or swap one implementation for another.

   {{#each stages}}
   const {{stage_id}}: PipelineStage = {
     id: "{{stage_id}}",
     name: "{{stage_name}}",
     retryable: {{retryable}},

     async execute(inputs: Record<string, unknown>): Promise<StageResult> {
       const startTime = Date.now();
       try {
         // TODO: Implement {{stage_name}} logic
         // Available inputs: {{input_names}}
         // Expected outputs: {{output_names}}

         console.log(`[{{stage_id}}] Starting: {{stage_name}}`);

         const outputs: Record<string, unknown> = {
           // {{output_name}}: result,
         };

         return {
           success: true,
           outputs,
           duration_ms: Date.now() - startTime,
         };
       } catch (error) {
         return {
           success: false,
           outputs: {},
           error: error instanceof Error ? error.message : String(error),
           duration_ms: Date.now() - startTime,
         };
       }
     },

     successCriteria(result: StageResult): boolean {
       // {{success_criteria_description}}
       return result.success;
     },
   };
   {{/each}}

   // --- Pipeline Orchestrator ---

   async function runPipeline(): Promise<PipelineState> {
     const stages: PipelineStage[] = [
       {{#each stages}}
       {{stage_id}},
       {{/each}}
     ];

     const state: PipelineState = {
       pipeline_name: PIPELINE_CONFIG.name,
       current_stage: stages[0].id,
       status: "running",
       stages: {},
       started_at: new Date().toISOString(),
     };

     // EDUCATIONAL NOTE — The Orchestration Loop
     // This is the heart of the pipeline. It iterates through stages,
     // accumulates outputs, and applies the error strategy on failure.
     // The accumulated_outputs object grows as each stage adds its outputs,
     // giving downstream stages access to everything produced upstream.
     const accumulated_outputs: Record<string, unknown> = {};

     for (const stage of stages) {
       state.current_stage = stage.id;
       console.log(`\n=== Pipeline Stage: ${stage.name} ===`);

       let result: StageResult | null = null;
       let retries = 0;

       // Retry loop
       while (retries <= PIPELINE_CONFIG.maxRetries) {
         result = await stage.execute(accumulated_outputs);

         if (stage.successCriteria(result)) {
           // Stage succeeded — merge outputs and continue
           Object.assign(accumulated_outputs, result.outputs);
           state.stages[stage.id] = result;
           console.log(`[${stage.id}] Completed in ${result.duration_ms}ms`);
           break;
         }

         // Stage failed
         retries++;
         console.error(`[${stage.id}] Failed (attempt ${retries}): ${result.error}`);

         if (!stage.retryable || PIPELINE_CONFIG.errorStrategy === "fail-fast") {
           break;
         }

         if (retries <= PIPELINE_CONFIG.maxRetries) {
           // EDUCATIONAL NOTE — Exponential Backoff
           // Waiting longer between each retry avoids hammering a failing
           // service and gives transient issues time to resolve.
           const backoff = Math.pow(2, retries) * 1000;
           console.log(`[${stage.id}] Retrying in ${backoff}ms...`);
           await new Promise((resolve) => setTimeout(resolve, backoff));
         }
       }

       // Handle final failure
       if (result && !stage.successCriteria(result)) {
         state.stages[stage.id] = result;

         switch (PIPELINE_CONFIG.errorStrategy) {
           case "fail-fast":
           case "retry-then-escalate":
             state.status = "failed";
             state.completed_at = new Date().toISOString();
             console.error(`\nPipeline FAILED at stage: ${stage.name}`);
             return state;

           case "skip-and-continue":
             console.warn(`[${stage.id}] Skipped due to failure, continuing...`);
             accumulated_outputs[`${stage.id}_skipped`] = true;
             accumulated_outputs[`${stage.id}_error`] = result.error;
             continue;

           case "manual-review":
             state.status = "paused";
             console.log(`\nPipeline PAUSED at stage: ${stage.name}`);
             console.log("Awaiting manual review. Resume with updated inputs.");
             return state;
         }
       }
     }

     state.status = "completed";
     state.completed_at = new Date().toISOString();
     console.log(`\nPipeline COMPLETED successfully.`);
     return state;
   }

   // --- Entry Point ---
   runPipeline()
     .then((state) => {
       console.log("\nFinal Pipeline State:", JSON.stringify(state, null, 2));
       process.exit(state.status === "completed" ? 0 : 1);
     })
     .catch((error) => {
       console.error("Orchestrator error:", error);
       process.exit(1);
     });
   ```

   **Bash orchestrator** (for simpler pipelines):

   ```bash
   #!/usr/bin/env bash
   # Pipeline: {{pipeline_name}}
   # Error strategy: {{error_strategy}}

   set -euo pipefail

   MAX_RETRIES={{max_retries}}
   PIPELINE_DIR="$(mktemp -d)/pipeline-{{pipeline_name}}"
   mkdir -p "$PIPELINE_DIR"

   log() { echo "[$(date -u +%H:%M:%S)] $*"; }
   err() { echo "[$(date -u +%H:%M:%S)] ERROR: $*" >&2; }

   run_stage() {
     local stage_name="$1"
     local stage_cmd="$2"
     local retries=0

     log "=== Stage: $stage_name ==="

     while [ $retries -le $MAX_RETRIES ]; do
       if eval "$stage_cmd"; then
         log "$stage_name completed successfully"
         return 0
       fi

       retries=$((retries + 1))
       err "$stage_name failed (attempt $retries/$MAX_RETRIES)"

       if [ $retries -le $MAX_RETRIES ]; then
         local backoff=$((2 ** retries))
         log "Retrying in ${backoff}s..."
         sleep $backoff
       fi
     done

     err "$stage_name failed after $MAX_RETRIES retries"
     return 1
   }

   # --- Pipeline Stages ---
   {{#each stages}}
   run_stage "{{stage_name}}" "{{stage_command}}" || exit 1
   {{/each}}

   log "Pipeline completed successfully"
   ```

### Phase 6: Generate Supporting Artifacts

8. **Generate a pipeline specification document** (`pipeline-spec.md`) with:
   - Overview and purpose
   - The mermaid diagram
   - All stage specifications
   - Error handling strategy documentation
   - Data flow description
   - Prerequisites and environment setup

9. **Generate a stage template** that readers can use to add new stages:

   ```typescript
   // Template: New Pipeline Stage
   // Copy this file and implement the execute() function.

   const newStage: PipelineStage = {
     id: "new-stage",
     name: "New Stage",
     retryable: true,

     async execute(inputs) {
       // 1. Read your inputs from the accumulated outputs
       // 2. Do your work
       // 3. Return your outputs
       return { success: true, outputs: {}, duration_ms: 0 };
     },

     successCriteria(result) {
       return result.success;
     },
   };
   ```

10. **Generate a test file** that runs the pipeline with mock stage implementations to verify the orchestration logic works correctly (stages run in order, error handling triggers properly, outputs accumulate).

### Phase 7: Verification

11. Verify the mermaid diagram renders correctly (valid syntax).
12. Verify all stage input/output contracts are consistent (no stage expects data that no upstream stage produces).
13. Verify the orchestration code compiles/parses without errors.
14. Present the complete pipeline summary.

## Output Specification

### Files Created

| File | Purpose |
|------|---------|
| `pipeline-spec.md` | Full pipeline specification with diagram and stage details |
| `pipeline.ts` (or `.sh`/`.py`) | Runnable orchestration code |
| `stages/{{stage_id}}.ts` | Individual stage implementations (one per stage) |
| `stages/stage-template.ts` | Blank template for adding new stages |
| `test/pipeline.test.ts` | Orchestration logic tests with mock stages |
| `mermaid-diagram.md` | Standalone mermaid diagram for embedding in docs |

### Success Criteria

- [ ] Mermaid diagram is syntactically valid and renders correctly
- [ ] Every stage has defined inputs, outputs, and success criteria
- [ ] No stage expects data that no upstream stage produces (contract consistency)
- [ ] Error handling covers all failure modes for every stage
- [ ] Orchestration code compiles and runs with mock stages
- [ ] At least one complete example pipeline is demonstrated

## Error Handling

| Error Condition | Response |
|----------------|----------|
| Fewer than 2 stages in workflow | Ask user to provide a more detailed workflow description |
| Circular dependency detected | Highlight the cycle in the diagram, ask user to break it |
| Ambiguous stage purpose | Ask user to clarify what the stage should do |
| Input/output contract mismatch | List the mismatches and suggest fixes |
| Unsupported output format | Default to TypeScript, inform the user |

## Examples

### Example 1: Feature Development Pipeline

**User says:** "Design a pipeline: feature spec -> implementation -> code review -> testing -> deploy"

**Pipeline produces:**

**Mermaid diagram:**
```mermaid
flowchart TD
    START([Start]) --> SPEC
    SPEC[Feature Spec] -->|requirements doc| IMPL
    IMPL[Implementation] -->|source code| REVIEW
    REVIEW[Code Review] --> REVIEW_GATE{Approved?}
    REVIEW_GATE -->|Yes| TEST
    REVIEW_GATE -->|No: feedback| IMPL
    TEST[Testing] --> TEST_GATE{All Pass?}
    TEST_GATE -->|Yes| DEPLOY
    TEST_GATE -->|No: failures| IMPL
    DEPLOY[Deploy] --> DONE([Complete])
    IMPL -.->|max retries| FAILED([Failed])
    DEPLOY -.->|deploy error| FAILED

    classDef gate fill:#ffd700,stroke:#333,color:#000
    classDef error fill:#ff6b6b,stroke:#333,color:#fff
    class REVIEW_GATE,TEST_GATE gate
    class FAILED error
```

**Stages:**
- **Feature Spec** (skill: `spec-writer`) -- Takes a feature request, produces a requirements document
- **Implementation** (skill: `code-implementation`) -- Takes requirements, produces source code
- **Code Review** (sub-agent: `code-reviewer`) -- Reviews code, produces approval or feedback
- **Testing** (tool: `bash` running test suite) -- Runs tests, produces pass/fail report
- **Deploy** (skill: `deploy`) -- Deploys to staging/production

### Example 2: Content Publishing Pipeline

**User says:** "Create a pipeline for blog posts: draft -> edit -> SEO check -> publish -> share on social"

**Pipeline produces:**
- 5-stage pipeline with a human gate after editing
- Parallel stage: SEO check runs alongside image optimization
- Conditional: if SEO score < 80, loop back to edit

### Example 3: Bug Fix Pipeline

**User says:** "Pipeline for bug fixes: reproduce -> root cause analysis -> fix -> test -> review -> merge"

**Pipeline produces:**
- 6-stage pipeline with the `bug-fix` skill at the core
- Decision point after root cause analysis (is it a code bug, config issue, or external dependency?)
- Parallel: unit tests and integration tests run simultaneously
- Human gate before merge

### Example 4: Data Processing Pipeline

**User says:** "ETL pipeline: extract from API -> validate schema -> transform -> load to database -> verify"

**Pipeline produces:**
- 5-stage pipeline with skip-and-continue error strategy (bad records skipped, not fatal)
- Batch processing support (stage runs per-record or per-batch)
- Checkpoint/resume capability (save state between stages)

## Pipeline Design Principles

Embed these principles into every generated pipeline:

1. **Single Responsibility per Stage.** Each stage does one thing well. If a stage description contains "and", split it into two stages.

2. **Explicit Data Contracts.** Every stage declares exactly what it consumes and produces. No implicit dependencies.

3. **Idempotent Stages.** Running a stage twice with the same inputs should produce the same outputs. This makes retries safe.

4. **Observable Execution.** Every stage logs its start, completion, duration, and any errors. The orchestrator tracks the full pipeline state.

5. **Graceful Degradation.** A failing stage should not corrupt the pipeline state. Errors are contained, logged, and handled according to the error strategy.

6. **Testable in Isolation.** Each stage can be tested independently with mock inputs. The orchestrator can be tested with mock stages.

7. **Progressive Complexity.** Start with a linear pipeline (A -> B -> C). Add decision points only when needed. Add parallelism only after the linear version works.

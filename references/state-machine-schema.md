# State Machine Schema

Defines the JSON structures for the workflow state machine.

## 1. `references/state-machine.json` — State Machine Definition

The core configuration file for the workflow skill, defining all phases and transition rules.

```json
{
  "name": "string — workflow name for identification",
  "phases": {
    "<phase_id>": {
      "description": "string — what this phase does",
      "skill_ref": "string — path to file under references/phases/",
      "external_skills": ["string — names of external skills that can be referenced"],
      "distill": "boolean — whether to trigger distillation after this phase completes, default false",
      "transitions": {
        "<outcome>": "<next_phase_id> — which phase to transition to for this outcome"
      },
      "type": "enum: normal | terminal | terminal_blocking — default normal"
    }
  },
  "entry": "string — ID of the initial phase",
  "feedback_mode": "enum: auto | confirm | delta",
  "completion_criteria": "string — natural language description of termination condition",
  "max_iterations": "number | null — maximum iteration count, null means unlimited"
}
```

### Field Descriptions

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | yes | Workflow name, used for log and state file association |
| `phases` | object | yes | All phase definitions, keyed by phase ID |
| `phases.<id>.description` | string | yes | Brief description of the phase |
| `phases.<id>.skill_ref` | string | yes | Path to the phase's detailed content file under references/phases/ |
| `phases.<id>.external_skills` | string[] | no | External skills this phase can reference (e.g., kernel, kreview) |
| `phases.<id>.distill` | boolean | no | Whether to trigger distillation after this phase (experience refinement + workflow self-improvement), default false |
| `phases.<id>.transitions` | object | yes | outcome → next_phase_id mapping |
| `phases.<id>.type` | enum | no | `normal` (default), `terminal` (endpoint), `terminal_blocking` (blocks for human intervention) |
| `entry` | string | yes | Initial phase ID, must be defined in phases |
| `feedback_mode` | enum | no | Feedback mode, default `confirm` |
| `completion_criteria` | string | no | Natural language termination condition |
| `max_iterations` | number/null | no | Maximum iteration count |

### Phase Type Descriptions

- **normal** — regular phase with transitions; transitions based on results after execution
- **terminal** — endpoint phase; reaching it means iteration is complete
- **terminal_blocking** — blocks waiting for human intervention; can only continue after human input

### Transition Rules

- key is the outcome name (user-defined semantics), e.g., `success`, `failure`, `all_pass`, `target_met`
- value is the next phase ID
- Every non-terminal phase must have at least one transition
- Terminal phases do not need transitions (execution stops upon reaching them)
- Terminal_blocking phase transitions define where to go after human intervention

### Example

```json
{
  "name": "kernel-driver-iteration",
  "phases": {
    "coding": {
      "description": "Code based on spec and context",
      "skill_ref": "references/phases/coding.md",
      "external_skills": ["kernel", "kreview"],
      "transitions": {
        "done": "building",
        "blocked": "review"
      }
    },
    "building": {
      "description": "Compile and build",
      "skill_ref": "references/phases/building.md",
      "transitions": {
        "success": "testing",
        "failure": "coding"
      }
    },
    "testing": {
      "description": "Deploy tests and collect results",
      "skill_ref": "references/phases/testing.md",
      "distill": true,
      "transitions": {
        "all_pass": "analyzing",
        "some_fail": "coding",
        "all_fail": "coding",
        "infra_error": "review"
      }
    },
    "analyzing": {
      "description": "Analyze test data",
      "skill_ref": "references/phases/analyzing.md",
      "distill": true,
      "transitions": {
        "target_met": "complete",
        "target_not_met": "coding",
        "needs_review": "review"
      }
    },
    "review": {
      "description": "Wait for human review",
      "type": "terminal_blocking",
      "transitions": {
        "approved": "coding",
        "aborted": "complete"
      }
    },
    "complete": {
      "description": "Iteration complete",
      "type": "terminal"
    }
  },
  "entry": "coding",
  "feedback_mode": "confirm",
  "completion_criteria": "All tests pass and performance targets met",
  "max_iterations": null
}
```

---

## 2. `.workflow-state.json` — Runtime State

This file is located in the project root (not inside the skill), recording current iteration state.

```json
{
  "workflow": "string — corresponds to state-machine.json name",
  "current_phase": "string — current phase ID",
  "iteration": "number — current iteration count (starting from 1)",
  "started_at": "ISO 8601 timestamp — workflow start time",
  "last_update": "ISO 8601 timestamp — last state change time",
  "history": [
    {
      "phase": "string — phase ID",
      "iteration": "number — which iteration this belongs to",
      "entered_at": "ISO 8601 timestamp",
      "exited_at": "ISO 8601 timestamp | null",
      "outcome": "string | null — determined result",
      "summary": "string | null — one-sentence summary of what was done"
    }
  ],
  "context_carry": {
    "<key>": "<value> — context data carried across phases"
  }
}
```

### Field Descriptions

| Field | Type | Description |
|-------|------|-------------|
| `workflow` | string | Associated state machine name |
| `current_phase` | string | Phase currently being executed |
| `iteration` | number | Iteration counter; each entry→terminal cycle counts as one iteration |
| `started_at` | string | Workflow first start time |
| `last_update` | string | Most recent state change time |
| `history` | array | All phase execution records (append-only) |
| `context_carry` | object | Data carried across phases; previous phase output becomes next phase input |

### context_carry Usage

This is the core mechanism for passing data between phases:
- After coding phase: `"files_changed": ["driver/main.c", "driver/io.c"]`
- After building phase: `"build_output": "/path/to/module.ko"`
- After testing phase: `"test_results": "3/5 passed"`
- After analyzing phase: `"optimization_notes": "buffer management needs optimization"`
- This data is available in subsequent phases, preventing information loss

### History Record Rules

- Each time the agent enters a phase, append a record with `exited_at` and `outcome` as null
- Each time the agent leaves a phase, update that record's `exited_at`, `outcome`, `summary`
- History is an audit log; never delete old records

---

## 3. `.workflow-experience.jsonl` — Experience Log

This file is located in the project root, recording raw experience from each phase execution.

```jsonl
{"iteration": 1, "phase": "coding", "action": "Modified cipher.c to use scatterlist", "result": "Compiled but test segfault", "lesson": "scatterlist requires sg_mark_end to be set correctly", "timestamp": "2026-04-21T10:30:00Z"}
{"iteration": 2, "phase": "coding", "action": "Fixed scatterlist end marker", "result": "Tests pass but 5% performance drop", "lesson": "Extra sg operations introduce overhead, consider batch processing", "timestamp": "2026-04-21T10:45:00Z"}
```

### Field Descriptions

| Field | Type | Description |
|-------|------|-------------|
| `iteration` | number | Iteration number |
| `phase` | string | Which phase |
| `action` | string | What was done (one sentence) |
| `result` | string | What the result was |
| `lesson` | string | **Key field** — extracted lesson/experience |
| `timestamp` | string | ISO 8601 timestamp |

### Pruning Rules

- Keep the most recent 100 records
- Archive older records to `.workflow-experience-archive.jsonl` (append-only)
- **Not loaded into context at runtime** — only consumed by the distillation step

---

## 4. `references/experience/` — Categorized Refined Experience

This directory is inside the workflow skill's `references/`, with one file per phase.

```
references/experience/
├── coding.md               ← loaded only during coding phase
├── building.md
├── testing.md
├── analyzing.md
└── failed-approaches.md    ← shared across all phases
```

### File Format

Each file follows the same format:

```markdown
# {Phase} Experience

- [iter 1] scatterlist must have sg_mark_end set, otherwise segfault
- [iter 2] Per-sg operations have poor performance, use batch processing
- [iter 3] Batch scatterlist works well, 12% improvement
```

### Read/Write Rules

- **Runtime read**: before phase execution, only read `references/experience/{current_phase}.md` + `failed-approaches.md`
- **Distillation write**: written by the distillation step after extracting from jsonl, with deduplication
- **Initialization**: create empty files for each phase ID when building the workflow

### failed-approaches.md

A special shared file recording approaches that were tried but failed across all phases:

```markdown
# Failed Approaches

- [iter 1][coding] Direct iov usage → compile failure (kernel doesn't support userspace iov)
- [iter 2][testing] Single perf sample → excessive variance, need at least 3 for averaging
```

---

## 5. State Machine Completeness Constraints

The orchestrator must validate these after generating state-machine.json:

1. **Entry reachable** — entry phase exists in phases
2. **All phases reachable** — from entry, following transitions can reach every phase
3. **Non-terminal phases have transitions** — every phase with type != terminal has at least one transition
4. **Transition targets exist** — all transition targets are defined phase IDs
5. **Terminal phases don't need transitions** — phases with type terminal can have no transitions
6. **No orphaned phases** — no phase is unreachable from entry

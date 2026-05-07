# Feedback Mechanisms

Feedback is handled as a special kind of phase transition — not a separate system.

When a phase (typically "analyzing") produces findings that should modify earlier phases' behavior or content, this happens through the state machine's transition mechanism.

## Feedback as Transition

Instead of a separate feedback system, feedback is built into the state machine:

```json
{
  "analyzing": {
    "transitions": {
      "target_met": "complete",
      "target_not_met": "coding",
      "needs_review": "manual_review"
    }
  }
}
```

When analyzing determines `target_not_met`, the transition takes the agent back to `coding` with the analysis results in `context_carry`. The coding phase reads `context_carry.optimization_notes` and adjusts its approach.

## Feedback Modes

Three modes control HOW analysis results affect the next iteration:

### Mode 1: Automatic Update

When transitioning back to an earlier phase, the agent:
1. Writes analysis findings directly into `context_carry`
2. The receiving phase uses these findings as direct input
3. If the findings suggest modifying a phase content file (e.g., adding a known issue to the build procedure), the agent modifies it directly
4. All modifications are logged to `<project-path>/.workflow-feedback.jsonl`

**Best for**: Stable, well-tested workflows.

### Mode 2: Human Confirmation (Default)

When transitioning back, the agent:
1. Presents analysis findings to the user
2. For each suggested action: "[Finding] suggests updating [target]. Apply? (y/n/edit)"
3. Only approved actions are applied
4. All suggestions (approved or not) logged to `.workflow-feedback.jsonl`

**Best for**: Most situations, especially early iterations.

### Mode 3: Delta Patch

When transitioning back, the agent:
1. Generates `.patch` files in `<project-path>/workflow-patches/`
2. Naming: `YYYY-MM-DD-HHMMSS-<description>.patch`
3. Agent does NOT apply patches — user applies manually
4. `context_carry` still carries analysis data for the next phase

**Best for**: Version-controlled projects, multi-person review.

## Feedback Log

Regardless of mode, all feedback is logged to `.workflow-feedback.jsonl`:

```json
{"timestamp": "...", "iteration": 3, "source": "analyzing", "target": "coding", "finding": "...", "action_taken": "...", "mode": "confirm"}
```

## Context Carry for Feedback

The key mechanism: `context_carry` in `.workflow-state.json` carries feedback data.

Example after analysis phase:
```json
{
  "context_carry": {
    "performance_delta": "+5%",
    "target_delta": "10%",
    "target_met": false,
    "optimization_notes": "Buffer copy in cipher path consuming 40% of time. Consider using scatterlist.",
    "test_pass_rate": "100%",
    "suggested_files": ["crypto/cipher.c", "include/crypto/buffer.h"]
  }
}
```

When the agent transitions back to coding, it reads these notes and focuses on the identified optimization targets.

## Integration with State Machine

Feedback does NOT bypass the state machine. It flows through transitions:

```
analyzing ──(target_not_met)──→ coding
   │                              │
   │  context_carry = {           │  reads context_carry
   │    optimization_notes,       │  focuses on those areas
   │    suggested_files           │
   │  }                           │
   └──────────────────────────────┘
```

This keeps the state machine as the single source of truth for flow control.

## Distillation-Driven Phase Improvement

A special feedback path where distillation improves the workflow's own instructions.

When a phase has `distill: true`, the distillation protocol (read `references/distillation-protocol.md`) may detect that the phase content file has gaps:

```
testing phase executes
       │
       ▼
distillation runs
       │
       ├─→ experience distillation → references/experience/testing.md
       │
       └─→ self-improvement analysis → found testing.md missing tcrypt load step
                         │
                         ▼
              feedback_mode determines handling
              ├── auto   → directly update testing.md
              ├── confirm → present suggestion, update after user confirms
              └── delta  → generate patch file
```

This creates a self-improving workflow: as the agent iterates, it not only learns from experience but also improves its own instructions.

### Interaction with Context Carry

Distillation-driven improvements are **separate from** the context_carry feedback mechanism:
- **context_carry**: carries data between phases within a single iteration
- **distillation improvement**: modifies phase instructions for ALL future iterations

Both mechanisms can coexist. An iteration might use context_carry to pass test results from testing→analyzing, while distillation updates testing.md for future iterations.

### Log

All distillation-driven improvements are logged to `.workflow-feedback.jsonl` with an additional field:

```json
{"timestamp": "...", "iteration": 3, "source": "distillation", "target_phase": "testing", "finding": "missing tcrypt module load step", "action_taken": "inserted step 2 in testing.md", "mode": "confirm"}
```

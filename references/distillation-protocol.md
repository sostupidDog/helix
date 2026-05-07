# Distillation Protocol

Distillation triggers after a phase with `distill: true` completes. It does two things:
1. Refines raw experience into categorized files
2. Analyzes and improves phase content files (optional)

## Stage 1: Experience Distillation

Extract high-quality experience from raw logs and write to per-phase refined files.

### Input

- `.workflow-experience.jsonl` — read recent records for the current phase (last 20 entries)
- `references/experience/{current_phase}.md` — existing refined experience

### Processing

1. Filter jsonl records for the current phase
2. Analyze each record's `lesson` field:
   - Does it contain actionable experience?
   - Is it a duplicate of existing refined experience?
   - Does it represent a failed approach?
3. Write to categories:
   - Actionable experience → `references/experience/{current_phase}.md`
   - Failed approaches → `references/experience/failed-approaches.md`

### Deduplication Rules

- When a new lesson expresses the same meaning as an existing entry, **merge** rather than append
- Merge strategy: keep the more detailed expression, update iteration markers
- Example:
  - Existing: `[iter 2] Per-sg operations have poor performance`
  - New: `[iter 3] Batch scatterlist works well`
  - Merged: `[iter 2-3] Per-sg operations are slow; batch processing improves significantly`

### Output

Updated `references/experience/{current_phase}.md`, format:

```markdown
# {Phase} Experience

- [iter N] experience description
- [iter M] experience description
```

### Entry Limit

Each experience file retains the most recent 15 entries. When exceeded, remove the oldest entries (mark as `[archived]`).

## Stage 2: Workflow Self-Improvement

Analyze difficulties during phase execution and determine if they were caused by gaps in the phase content file.

### Input

- Execution records from the current phase (problems encountered during execution)
- `references/phases/{current_phase}.md` — current phase instructions

### Detection Logic

Check if any of the following occurred:

1. **Execution deviation**: agent deviated from phase instructions because they were insufficiently clear
2. **Missing steps**: a necessary step was discovered during execution but not recorded in the phase instructions
3. **Environment dependency**: execution required a prerequisite condition not mentioned in the phase instructions
4. **Missing error handling**: a common error was encountered but the phase instructions lack corresponding troubleshooting guidance

If any of the above occurred, the phase content file needs improvement.

### Improvement Suggestion Format

```markdown
## Phase Content Improvement Suggestion

**Target file**: references/phases/testing.md

**Problem found**: Testing requires loading the tcrypt module first, but testing.md does not mention this step

**Suggested change**:
Before step 2 in the "Test Steps" section, insert:
> Ensure tcrypt module is loaded: `sudo modprobe tcrypt`

**Reason**: In iter 3, tests failed because tcrypt was not loaded, wasting an iteration cycle
```

### Handling by feedback_mode

| feedback_mode | Handling |
|---------------|----------|
| `auto` | Directly update the phase content file, log to `.workflow-feedback.jsonl` |
| `confirm` | Present suggestion to user, ask "Apply? (y/n/edit)", update after confirmation |
| `delta` | Generate patch file to `workflow-patches/`, do not auto-apply |

## Reporting

After distillation completes, report to user:

```
## Distillation Complete
- Refined experience: X new / Y merged
- Failed approaches: Z new
- Workflow improvements: [if any] N suggestions to update {phase}.md
- Improvement handling: [auto/confirm/delta result]
```

## Notes

- Distillation is **incremental** — only processes new experience since the last distillation
- Distillation does NOT modify `experience.jsonl` (it is an immutable audit log)
- If Stage 1 has no new experience (no new records for the current phase in jsonl), skip Stage 1
- Stage 2 can be skipped when there are no improvement suggestions
- Distillation overhead should be minimal — avoid prolonged LLM thinking

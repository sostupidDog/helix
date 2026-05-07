# Runtime Protocol

The complete protocol for the agent runtime state machine execution.

## Core Loop

```
┌───────────────┐
│ Read State    │ ← .workflow-state.json
└───────┬───────┘
        ▼
┌───────────────┐
│ Read Exp.     │ ← experience/{phase}.md + failed-approaches.md
└───────┬───────┘
        ▼
┌───────────────┐
│ Load Phase    │ ← state-machine.json → phases[id].skill_ref
└───────┬───────┘
        ▼
┌───────────────┐
│ Execute Phase │ ← with experience context + context_carry
└───────┬───────┘
        ▼
┌───────────────┐
│ Determine     │ ← pick outcome based on execution results
│ Outcome       │
└───────┬───────┘
        ▼
┌───────────────┐
│ Write Exp.    │ ← experience.jsonl (write-only audit log)
└───────┬───────┘
        ▼
┌───────────────┐
│ Distill       │ ← if distill:true → refine exp. + self-improve
└───────┬───────┘
        ▼
┌───────────────┐
│ Lookup Trans. │ ← transitions[current_phase][outcome] → next
└───────┬───────┘
        ▼
┌───────────────┐
│ Update State  │ ← write .workflow-state.json
└───────┬───────┘
        ▼
┌───────────────┐
│ Check Term.   │ ← next_phase is terminal? → done/wait
└───────┬───────┘
        ▼ no
      continue loop
```

## Detailed Steps

### Step 1: Read State

Read `.workflow-state.json` from the project directory.

**If file does not exist** (first run):
```json
{
  "workflow": "<name from state-machine.json>",
  "current_phase": "<entry from state-machine.json>",
  "iteration": 1,
  "started_at": "<current time ISO 8601>",
  "last_update": "<current time ISO 8601>",
  "history": [],
  "context_carry": {}
}
```

**If file exists**:
- Parse `current_phase` — this is the phase to execute
- Parse `context_carry` — context passed from the previous phase
- Parse `iteration` — current iteration number

**Report current state**:
```
## Workflow State
- Current Phase: {current_phase}
- Iteration: {iteration}
- Last Context: {key info from context_carry}
- Starting execution...
```

### Step 2: Read Experience Memory

Before executing the current phase, read its refined experience.

**Read exactly two files**:

1. **`references/experience/{current_phase}.md`** — category-specific experience for this phase
2. **`references/experience/failed-approaches.md`** — shared failed approaches across all phases

**Note**: `experience.jsonl` is a write-only audit log. Do NOT load it into context at runtime.

Report to user:

```
## Experience Memory
- Relevant experience: X entries
- Failed approaches: Y entries
- Key lessons: [most recent 2-3]
```

**If no experience** (first run):
- Skip experience report
- Proceed with phase execution normally

### Step 3: Load Phase Content

1. Read `references/state-machine.json`
2. Find `phases[current_phase]`
3. Read the file referenced by `skill_ref` (e.g., `references/phases/coding.md`)
4. If the phase has `external_skills`, note them as available (do not load proactively, reference only when needed)

### Step 4: Execute Phase

Follow the instructions in the phase content file.

**Relationship with superpowers**:

This workflow only handles state tracking and phase transitions. It does **not** dictate how to execute specific work.

When executing phase content, leverage superpowers and other existing skills:
- Coding phase → use `test-driven-development` for code quality
- Encountering bugs → use `systematic-debugging` for systematic investigation
- Before completion → use `verification-before-completion` to verify results
- Multi-step tasks → use `writing-plans` + `executing-plans` to break down and execute

**Do not let the workflow skill replace these existing skills' responsibilities**. The workflow skill is the scheduling layer; superpowers is the execution layer.

**Key constraints**:
- Use `context_carry` data as input during execution
- Reference relevant experience memory lessons to avoid repeating mistakes
- Phase content files define "what to do" and "success/failure criteria"
- After completion, you will have a clear result (success, failure, partial pass, etc.)

**Record during execution**:
- What operations were performed
- Results of operations
- Problems encountered
- Key information produced

### Step 5: Determine Outcome

Based on execution results, select an outcome.

**Outcome must exactly match** a key in `transitions[current_phase]` in state-machine.json.

Determination criteria:
- Success/failure criteria defined in the phase content file
- Actual execution results
- If results are ambiguous, choose the most conservative outcome

**Example**:
```
Phase: building
Transitions: { "success": "testing", "failure": "coding" }

If compilation succeeds (exit code 0) → outcome = "success"
If compilation fails (exit code != 0) → outcome = "failure"
```

**If unable to determine**:
- Report execution results to user
- Ask user to confirm which outcome to select
- Do not fabricate or guess

### Step 6: Write Experience

After phase execution completes, write the raw experience to the audit log.

**Write to `.workflow-experience.jsonl`** (in project directory, write-only):

Append a JSON record:

```json
{"iteration": 3, "phase": "coding", "action": "Modified cipher.c to use scatterlist", "result": "Compiled but test segfault", "lesson": "scatterlist requires sg_mark_end to be set correctly", "timestamp": "2026-04-21T10:30:00Z"}
```

Field descriptions:
- `iteration` — current iteration number
- `phase` — phase just completed
- `action` — one-sentence description of what was done
- `result` — outcome
- `lesson` — **key field** — extracted lesson/experience
- `timestamp` — ISO 8601 timestamp

**Note**: This file is a write-only audit log. Do NOT read it into context at runtime. It is only consumed by the distillation step.

**Experience pruning**:

If `.workflow-experience.jsonl` exceeds 100 records:
- Archive oldest records to `.workflow-experience-archive.jsonl` (append-only)
- Keep the most recent 100

### Step 7: Distill

Check if the current phase has `distill: true` configured in state-machine.json.

**If `distill: true`**, read `references/distillation-protocol.md` and execute distillation.

Distillation has two stages:

**Stage 1: Experience Distillation** (always runs):
- Read recent records for the current phase from `.workflow-experience.jsonl`
- Extract key lessons, deduplicate and merge
- Write to `references/experience/{current_phase}.md`
- Write failed approaches to `references/experience/failed-approaches.md`

**Stage 2: Workflow Self-Improvement** (controlled by feedback_mode):
- Analyze difficulties encountered during this execution
- Determine if they were caused by gaps in the phase content file (e.g., testing.md)
- If so, handle improvement suggestions per feedback_mode:
  - `auto` → directly update the phase content file
  - `confirm` → present to user, update after confirmation
  - `delta` → generate patch files to `workflow-patches/`

**If `distill` is not configured or false**:
- Skip this step, proceed directly to Step 8

### Step 8: Query Transition

Look up the next phase from state-machine.json:

```
next_phase = phases[current_phase].transitions[outcome]
```

If `next_phase` does not exist (undefined outcome), this is an error:
- Report to user: "{outcome} is not defined in transitions for {current_phase}"
- Wait for user instruction

### Step 9: Update State

Update `.workflow-state.json`:

1. Update `current_phase` to `next_phase`
2. Update `last_update` to current time
3. Update `exited_at`, `outcome`, `summary` in the current history record
4. Append a new history record for `next_phase` (with `exited_at` and `outcome` as null)
5. Update `context_carry` — write key outputs from the current phase

**History pruning**: If `history` exceeds 20 records, keep the most recent 10 and archive older records to `.workflow-history-archive.jsonl` (one per line, append-only). This prevents the state file from growing unbounded and consuming context.

**If returning to the entry phase** (completed one full cycle):
- Increment `iteration` by 1

**context_carry update example**:
```json
{
  "context_carry": {
    "files_changed": ["driver/main.c"],
    "build_status": "success",
    "build_artifacts": "/path/to/module.ko",
    "test_results": "5/5 passed",
    "performance_delta": "+12%",
    "optimization_target_met": false
  }
}
```

### Step 10: Check Termination

Check the type of `next_phase`:

**`type: terminal`**:
- Workflow complete
- Report final results to user
- Report format:
  ```
  ## Workflow Complete
  - Total iterations: {iteration}
  - Completion time: {timestamp}
  - Final state: {context_carry summary}
  - Full history: see .workflow-state.json
  ```

**`type: terminal_blocking`**:
- Pause execution
- Present current state and analysis results to user
- Wait for user to reply `approved` (continue) or `aborted` (terminate)
- User may provide additional instructions (e.g., "modify the test case then run again"), write these into context_carry

**`type: normal`** (or no type):
- Continue the loop, starting from Step 2 to execute the next phase

## Session Recovery

When the agent's session is interrupted and restarted:

1. Check if `.workflow-state.json` exists
2. If it exists, check the last `history` record:
   - If `exited_at` is null → the previous session was interrupted during this phase
   - Report: "Previous session was interrupted during {phase}. Resume from this phase?"
3. After user confirms, start execution from that phase
4. If user wants to start from a different position, modify `current_phase` and continue

## Error Handling

| Error Scenario | Handling |
|----------------|----------|
| state-machine.json missing or corrupted | Report error, ask user to fix |
| .workflow-state.json corrupted | Report corrupted content, suggest re-initialization or manual fix |
| Phase content file missing | Report error, list missing files |
| Outcome not defined in transitions | Report undefined outcome, wait for user instruction |
| Reached undefined phase | Report error, state-machine.json is missing that phase definition |
| Iteration count exceeds max_iterations | Stop, report that maximum iterations reached |
| context_carry data missing | Report what data is missing, try to infer from history and project files |

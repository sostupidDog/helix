# Helix — State-Machine-Driven Workflow Orchestrator

A Claude Code skill that generates self-contained, project-level iterative development workflows. Users define their own phases and transitions; Helix wires them into a state machine and outputs a standalone workflow skill.

## Core Idea

**Agent-driven iteration needs structure.** Without it, long-running development loops spiral — the agent forgets what it tried, repeats mistakes, and has no clear sense of progress.

Helix solves this with a **state machine**:

- Each phase (coding, review, build, test, analysis, etc.) is a state
- Outcomes (success, failure, etc.) drive transitions between states
- State persists to disk, surviving session interruptions
- Experience memory lets the agent learn across iterations

**Key principle: Helix builds the workflow, then gets out of the way.** The generated workflow skill is project-level and fully self-contained. At runtime, only the generated skill is loaded — not Helix itself.

## Architecture

```
Helix (builder, user-level skill)
  │
  │  Interview → Define phases → Configure transitions → Generate
  │
  ▼
Generated Workflow Skill (project-level, standalone)
  ├── SKILL.md              ← Lightweight dispatcher (~114 lines)
  ├── references/
  │   ├── state-machine.json     ← Phase definitions + transition rules
  │   ├── runtime-protocol.md    ← Full protocol (loaded only on errors/recovery)
  │   ├── distillation-protocol.md  ← Loaded only when distill:true phase completes
  │   ├── runtime-guide.md       ← Experience memory docs + common mistakes
  │   ├── feedback-mechanisms.md  ← Feedback mode documentation
  │   ├── phases/                ← Per-phase instructions
  │   └── experience/            ← Per-phase refined experience
  ├── .workflow-state.json        ← Runtime state (project directory)
  └── .workflow-experience.jsonl  ← Raw experience audit log (project directory)
```

## Usage

### Install

Copy the `helix/` directory into `~/.claude/skills/helix/`.

### Build a Workflow

In Claude Code, working in your project directory:

> "I want to set up an iterative workflow: coding → review → build → test → analysis"

Helix guides you through:
1. Defining phases (name, description, content source)
2. Defining transitions (what happens on success/failure/etc.)
3. Configuring distillation (which phases trigger experience refinement)
4. Choosing feedback mode (auto/confirm/delta)
5. Setting completion criteria and iteration limits

Output: a project-level workflow skill at `<project>/.claude/skills/<name>/`.

### Run Iterations

Load the generated workflow skill and say:

> "start iteration"

The agent follows the state machine autonomously. To resume after interruption:

> "resume iteration"

### Modify a Workflow

> "I want to add a review phase before testing"

Helix reloads and modifies the existing workflow.

## Example Workflow

```json
{
  "name": "kernel-driver-iteration",
  "phases": {
    "coding": {
      "description": "Implement code changes",
      "skill_ref": "references/phases/coding.md",
      "transitions": { "done": "review" }
    },
    "review": {
      "description": "Review code quality",
      "skill_ref": "references/phases/review.md",
      "distill": true,
      "transitions": {
        "approved": "build",
        "issues_found": "coding"
      }
    },
    "build": {
      "description": "Compile and build",
      "skill_ref": "references/phases/build.md",
      "transitions": {
        "success": "test",
        "failure": "coding"
      }
    },
    "test": {
      "description": "Run tests",
      "skill_ref": "references/phases/test.md",
      "distill": true,
      "transitions": {
        "all_pass": "analysis",
        "shallow_fail": "coding",
        "deep_fail": "analysis"
      }
    },
    "analysis": {
      "description": "Analyze results",
      "skill_ref": "references/phases/analysis.md",
      "distill": true,
      "transitions": {
        "target_met": "complete",
        "target_not_met": "coding"
      }
    },
    "complete": {
      "description": "Done",
      "type": "terminal"
    }
  },
  "entry": "coding"
}
```

```
coding ──(done)──→ review ──(approved)──→ build ──(success)──→ test ──(all_pass)──→ analysis ──(target_met)──→ complete
  ↑                  │                       │                     │                       │
  │            (issues_found)           (failure)          (shallow_fail)          (target_not_met)
  └──────────────────┴───────────────────────┴─────────────────────┘                       │
  ↑                                                                                       │
  └─────────────────────────────────────────────────────────────────────────────────────────┘
                                     test ──(deep_fail)──→ analysis
```

## Key Concepts

### State Machine

Phases are states. Outcomes are transitions. The agent follows the graph deterministically — no skipping phases, no improvising outcomes.

### Distillation

Configurable per-phase experience refinement. When `distill: true`:
1. **Experience distillation** — raw logs → categorized refined files
2. **Workflow self-improvement** — detects gaps in phase instructions and proposes updates (controlled by feedback_mode)

### Experience Memory

Two-layer system:
- `.workflow-experience.jsonl` — write-only audit log (raw, not loaded at runtime)
- `references/experience/{phase}.md` — per-phase refined lessons (loaded selectively)

### Separation from Superpowers

Helix and generated workflows are the **scheduling layer** (what phase am I in, where do I go next). Superpowers skills (TDD, debugging, verification) are the **execution layer** (how to do the work well). They complement, not compete.

### Lazy-Load Design

The generated SKILL.md (~114 lines) embeds the full 10-step runtime loop inline. Reference files (runtime-protocol.md, distillation-protocol.md) are only loaded when needed — errors, session recovery, or distillation. Normal iterations consume only the SKILL.md footprint.

---

## Version History

### V1 — Initial Design

**What**: State-machine orchestrator + three sub-meta-skills (dev/eva/analysis) + skill factory approach.

- Orchestrator interviewed the user, then delegated to sub-meta-skills to generate phase-specific skills
- Each sub-meta-skill (dev, eva, analysis) was responsible for generating one type of phase skill
- Output was multiple skills per project

**Problems**:
- Too many moving parts — three sub-meta-skills added complexity without proportional value
- The "skill factory" pattern was over-engineered for what users actually needed
- Users don't think in "generate a skill for each phase" — they think in "wire these phases together"

### V2 — State Machine + Experience Memory

**What changed**: Eliminated sub-meta-skills. Helix became a pure state machine builder with built-in iteration memory.

Key changes:
- **Eliminated sub-meta-skills** — Helix directly generates one workflow skill per project, not multiple phase skills
- **Added iteration memory** — `experience.jsonl` (raw log) + `lessons-learned.md` (refined) to prevent repeating mistakes across 50+ iterations
- **Added context_carry** — structured cross-phase data passing
- **Added history trimming** — archive to prevent state file bloat

**Why**: Users needed long-running iteration (50+ rounds) where the agent remembers what it tried. The sub-meta-skill architecture couldn't support this.

### V2.1 — Distillation + Context Optimization

**What changed**: Made experience configurable, reduced context footprint, separated builder from runtime.

Key changes:
- **Per-category experience files** — replaced monolithic `lessons-learned.md` with `experience/{phase}.md` files. Each phase only loads its own experience, not all categories.
- **Write-only audit log** — `experience.jsonl` no longer loaded into context at runtime. Only consumed by distillation.
- **Configurable distillation** — `distill: true` flag per phase, replacing the hardcoded "update at end of iteration" step. Distillation now includes workflow self-improvement (updating phase instructions based on execution gaps).
- **Builder/runtime split** — Helix is build-only. Generated workflow skills are fully self-contained project-level skills with no dependency on Helix.
- **Lazy-load references** — generated SKILL.md embeds the 10-step runtime loop inline. Reference files (309-line runtime-protocol, 113-line distillation-protocol) are only loaded when needed (errors, distillation, session recovery).
- **Outcome criteria prompts** — build protocol now asks users to define how non-trivial outcomes (like `shallow_fail` vs `deep_fail`) should be distinguished.
- **max_iterations safety net** — build protocol suggests a default cap for initial runs.

**Why**: V2's single `lessons-learned.md` wasted context (loading all categories when only one was needed). Distillation was hardcoded at end-of-iteration instead of per-phase. Generated skills depended on Helix at runtime. The 136-line SKILL.md + 309-line runtime-protocol loaded every iteration even though most content was irrelevant.

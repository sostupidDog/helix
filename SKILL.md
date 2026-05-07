---
name: helix
description: "Use when the user wants to CREATE or MODIFY a state-machine-driven iterative workflow for a project. Triggers on requests to define a development state machine, set up phase transitions, build a workflow skill, or change an existing workflow's phases or transitions. Does NOT trigger for running iterations — that is handled by the generated project-level workflow skill."
---

# Helix — Workflow Skill Builder

A state machine builder that generates self-contained, project-level workflow skills for iterative development. Users bring their own phase content (documents, scripts, existing skills). Helix wires them together with transition rules and outputs a standalone workflow skill.

**After generation, the workflow skill runs independently — helix is not needed at runtime.**

## When to Use This Skill

- User wants to **create** a new iterative workflow ("set up a coding→build→test→analyze cycle")
- User wants to **modify** an existing workflow ("add a review phase before testing")
- User wants to **inspect** their current workflow setup

## How to Use

Read `references/build-protocol.md` and follow the steps: gather requirements → auto-discover project → define phases and transitions → configure distillation → generate workflow skill → validate → deliver.

The generated workflow skill is placed in `<project-path>/.claude/skills/<workflow-name>/` and is fully self-contained. To run iterations, the user loads the generated skill (not helix) and says "start iteration".

## Common Mistakes

- Do NOT prescribe phases — the user defines them
- Do NOT skip the transition definition step — this is the core value of the builder
- Do NOT forget to validate the state machine after generation
- Do NOT generate phase content without user input — ask what each phase should do
- Do NOT include helix itself in the generated workflow skill — it must be standalone

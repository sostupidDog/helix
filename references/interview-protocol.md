# Interview Protocol

## Philosophy

The interview is CONVERSATIONAL and ADAPTIVE. The orchestrator's job is to extract from the user:
1. What phases exist and what each one does
2. How phases connect (transitions)
3. When the iteration stops

Listen first, then fill gaps. Do not impose structure — let the user describe their workflow naturally.

## Stage A: Free-Form Description

Start with: **"Tell me about your project and what kind of iterative workflow you want."**

Let the user speak freely. Take notes on:
- What phases they mention (explicitly or implicitly)
- What order they describe them in
- What success/failure conditions they mention
- What existing tools/skills they reference
- What they want to automate vs keep manual

After the user finishes, summarize:
**"So I hear: [summary]. Here are the phases I identified: [list]. Is that right?"**

## Stage B: Phase Detail Extraction

For each phase identified in Stage A, ask about content source:

**"For the {phase} phase, what should the agent actually do? Do you have:"**
- A document or spec that defines the work?
- A script or command to run?
- An existing skill to invoke?
- Or should I help define the content?

One phase at a time. Record the content source for each.

## Stage C: Transition Definition

This is the core interview. For each phase, define transitions.

**For each phase, ask:**

1. **"When {phase} succeeds, what should happen next?"**
   - If the user names a next phase → record transition
   - If the user says "continue" → ask "continue to which phase?"

2. **"When {phase} fails, what should happen?"**
   - Common answers: go back to an earlier phase, stop for review, retry
   - If "go back" → which phase?

3. **"Are there any other possible outcomes? (partial success, timeout, infrastructure error...)"**
   - Only ask if the phase might have nuanced outcomes
   - Don't force this question for simple phases

**Draw the transition graph incrementally** as the user describes it. Show after each phase:

```
coding ──(done)──→ building
  ↑                  │
  └──(failure)────────┘
```

## Stage D: Terminal Conditions

Ask: **"When should the iteration stop? What does 'done' look like?"**

Common patterns:
- "All tests pass and performance target is met"
- "After N iterations regardless of result"
- "When the analysis phase says targets are met"
- "Never stops automatically, always needs my review"

Record as natural language in `completion_criteria`.

Ask: **"Do you want any manual review checkpoints? Phases where the agent should pause and wait for you?"**
- If yes → mark those phases as `terminal_blocking`

## Stage E: Feedback Mode

If the user's workflow includes an analysis/feedback phase that loops back to earlier phases:

**"How should analysis results update earlier phases?"**
1. Automatically — agent updates phase content directly
2. With confirmation — agent proposes, user approves
3. As patches — agent generates diff files, user applies manually

If no analysis/feedback phase exists, skip this.

## Gap-Filling Rules

- Use auto-discovery results to fill gaps WITHOUT asking
- Only ask about information that auto-discovery could NOT find
- One question at a time
- Follow up based on the user's answer
- If the user says "I don't know", offer suggestions based on project type
- Stop when there are no more gaps

## Example Interaction

```
Orchestrator: "Tell me about your project and what iterative workflow you want."

User: "I'm working on a kernel crypto driver. I want to code, compile, test, and
       analyze performance. If tests fail, go back to coding. If performance isn't
       good enough, also go back. I have a spec doc and existing kernel skills."

Orchestrator: "So I hear: kernel crypto driver, 4-phase cycle (code→build→test→analyze),
       failures loop back to coding. You have specs and kernel skills.
       Phases I identified: coding, building, testing, analyzing.
       Is that right?"

User: "Yes, but also add code review after building."

Orchestrator: "Got it. Updated phases: coding → building → review → testing → analyzing.
       Let me go through transitions for each:
       ...
       [transition interview per phase]
       ...
       When should the iteration stop?"

User: "When all tests pass and crypto throughput improves by at least 10%."

Orchestrator: "Completion criteria noted. Do you want any manual review checkpoints?"

User: "Yes, pause after analysis so I can review the performance report."

Orchestrator: "Done. Here's the full state machine:
       [ASCII transition graph]
       Generating workflow skill..."
```

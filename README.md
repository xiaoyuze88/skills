# my-skills

Five Claude Code workflow skills.

## Installation

In Claude Code:

```text
/plugin marketplace add xiaoyuze88/skills
/plugin install my-skills@my-skills
```

## Skills

### User-invoked

- `my-skills:are-you-sure` — Ask the agent to name its least-certain claim and your biggest blind spot in the current situation. Use it before committing to a plan.
- `my-skills:handoff-supervise` — Supplement `/handoff` with the supervisor collaboration contract: who the implementer should ask, the two approval gates, delivery fallback, and the supervisor's review duties. Use it after `/handoff`.
- `my-skills:second-opinion` — Send this session's plan/document/change to a review session you have already opened and named (a stronger model), then drive the review → verify → fix-confirm loop until a final verdict or the round cap. Use it when the main model needs a deeper independent reviewer.
- `my-skills:explain-to-me` — Explain an existing problem following the project's presentation contract (six-section skeleton, problem before solution, visuals when the trigger list requires them). Reads the `presentation:` key from the project's `.claude/workflow.md`.

### Model-invoked

- `my-skills:session-close-check` — Inventory the volatile information produced during a session before it is closed, check where each item is already recorded, and return an A/B/C checklist for the user to decide on. Use it before ending a session.

## Usage

```text
# Before ending a session
/my-skills:session-close-check

# Before handing work to another session
/handoff
/my-skills:handoff-supervise

# Before committing to a plan
/my-skills:are-you-sure

# Ask a stronger review session for a second opinion
/my-skills:second-opinion review abc

# Explain an existing problem
/my-skills:explain-to-me <problem>
```

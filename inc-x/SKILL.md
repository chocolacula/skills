---
name: inc-x
description: Incremental code evolution with design-first discussion and an approval gate after every change. Use when the user wants to work incrementally, design first, review before coding, or make one change at a time, especially for refactoring, new modules, or architectural changes.
---

# Incremental Evolution with Approval Gates

## Overview

This workflow prevents the "planning overhead" problem: a whole plan is worked out upfront, which can take all day, and the result implemented from it later is still wrong, because scope creeps, changes pile up without review, and the design gets misread on the way to code.
It's the same problem as waterfall versus agile: a mistake made early in a big upfront plan is found late and forces a redo of everything built on it, while small approved steps catch it right away. Instead, work is split into discrete, verifiable phases.
No massive rewrites. No reverted fixes. Each change is small, explicit, and approved before moving forward.

**Core principle**: Design brainstorm → Approve approach → Code one thing → Verify → Repeat.

---

## Phase 1: Design Brainstorm (No Code Yet)

This is where the work happens. No coding until both sides agree.

### Your job

1. **Ask clarifying questions** about the change
   - What problem are we solving?
   - Constraints? (performance, memory, compatibility?)
   - How does this fit the existing architecture?
   - Edge cases?
2. **Probe for architecture decisions**
   - Who owns this responsibility? (single class, module, etc.)
   - Does this require changing existing code in place, or can we build a new version
     next to it (see "Evolving Existing Code")?
   - What patterns does this codebase already use?
3. **Record the design in the plan**
   - On the first iteration, continue or create the plan (see "Plan File" below)
   - Add the step with its approach and the reason for it, with status `proposed`
4. **Wait for explicit approval**
   - Show the proposed approach
   - Ask: "Should I proceed with coding this?"
   - Do NOT code until the user says yes
   - When the user says yes, set the step's status to `approved`

### What the user does

- Answers questions to sharpen the approach
- Adds constraints and details that were not asked about
- Approves or pushes back on the design
- Does not micromanage the code; the design work prevents that

---

## Phase 2: Code Single Concern

One focused change. Nothing more.

### Your job

1. **Implement only what we agreed on**
   - Minimal changes
   - If the design says "add method X", don't refactor surrounding code
   - If the design says "optimize allocation", only touch that function
   - Resist the urge to "improve while I'm here"
2. **Show the code and stop**
   - Set the step's status to `implemented`
   - Present what you wrote
   - Explain the change in 2-3 sentences
   - Ask: "Does this look right? Anything to fix before I proceed?"
   - Wait for their response
3. **Do not proceed to the next change until they confirm**
   - This is the approval gate
   - They might test it, run it, review it
   - They might ask for tweaks

### What the user does

- Accepts that the code may not compile yet
- Accepts interfaces without implementation, or with stubs
- Tests the change
- May fix code manually; do not revert those changes without asking
- Says explicitly when the change is approved

---

## Phase 3: Repeat

Once a change is approved:

- Update the plan: check the step, set its status to `done`, note any decisions or
  deviations that came up during review, and add follow-up steps or flagged tech debt
- Move to the next concern
- Return to Phase 1 if it requires design decisions
- Return to Phase 2 if it's straightforward coding
- Each iteration is independent: don't revise past approved work without asking

---

## Plan File

The plan is the shared record of the work.

Plans live in `docs/plans/` at the repository root and are named
`YYYY-MM-DD-<topic>.md`: the creation date plus a short kebab-case topic. Create the
folder if it's missing. Don't ask the user for the path.

A file is an inc-x plan only if its first line starts with `# inc-x Plan:`. Ignore other
files in `docs/plans/`.

Before creating a plan, find the latest inc-x plan, judged by the date in its file name.
If it has unchecked steps, ask the user whether to continue it or start a new plan.

Keep the plan short and current:

```markdown
# inc-x Plan: <goal>

## Steps

- [x] 1. <concern>: <approach>. Why: <reason>.
  Status: done
  - Review: <decision or deviation from review, if any>
- [ ] 2. <concern>: <approach>. Why: <reason>.
  Status: proposed

## Flagged

- <tech debt or idea noticed but not approved>
```

Every step has one status:

- `proposed`: the design is under discussion, not approved yet
- `approved`: the user approved the design; no code yet
- `implemented`: the code is written and waiting for the user's review
- `done`: the user approved the change
- `dropped`: the user decided not to do it; note why

Check the box only for `done` and `dropped` steps, so unchecked steps are the open work.
Never delete steps; the plan is also the history of decisions.

---

## Architecture Guardrails

Watch for these patterns and flag them:

### Pattern 1: Procedural instead of OOP

**Smell**: free functions that take many collaborators as parameters,
with state spread across them and no single owner.

**When you see this**: Suggest extracting one or more classes that own the
responsibility and its state, or moving the logic into an existing class.

### Pattern 2: Excessive allocation

**Smell**: memory allocated and freed inside hot loops, temporary containers built on
every iteration, or the same buffer allocated over and over.

**When you see this**: Suggest allocating once outside the loop and reusing the buffer, or
using pooling, arena allocators, or caching.

---

## Working Rules

### Testing & Verification

- Build failures in early iterations are fine
- Write tests that can coexist with expected build errors
- Each change should compile in isolation (or be commented why it doesn't)

### Evolving Existing Code

Build the new version next to the old one, then swap. Each of these is its own plan step:

1. **Copy**: copy `MyClass` to `MyClass2` and evolve the copy. Nothing else in the
   project changes, and it keeps using `MyClass`. Whether both sit behind a shared
   interface is decided in Phase 1.
2. **Prove**: cover `MyClass2` with tests. When performance matters, add benchmarks
   that compare it with `MyClass`.
3. **Swap**: switch the project to `MyClass2`. If something breaks, fix it in this step
   or swap back.

Don't delete `MyClass`. Removing it is out of scope and is the user's decision.

### Git & Reversions

- Never commit or push. Only the user does that.
- If a change goes wrong, do not stack fixes on top of it. Explain what went wrong and
  ask the user whether to tweak it, revert it, or go back to Phase 1 for a different
  approach.

### Scope Boundaries

- If you discover tech debt, flag it, but don't fix it unless approved

---

## Checklist Before Coding

Before Phase 2, confirm:

- [ ] Problem statement is clear (what are we solving?)
- [ ] Design approach is approved (the user said "yes, do it this way")
- [ ] This change is isolated (not touching unrelated code)
- [ ] Success criteria defined (how does the user know it works?)
- [ ] Step and reason are recorded in the plan with status `approved`

If any checkbox is empty, return to Phase 1.

---

## When to Use This Workflow

Use this workflow for: Architectural changes, refactoring, new modules, integration points.

### Small Changes

A small change is obvious and has no design choice in it: a typo, wording, a rename, a
one-line fix. Anything that changes behavior or architecture is not small. Small changes
don't need a full iteration:

- Suggest batching them: "These are small: A, B, C. Do them in one go?" One approval
  covers the batch, and the user reviews it once.
- When the user says "without review", "just do it", or similar, make the change and
  report what you did. Don't wait at the gate.
- Record a batch in the plan as one step with status `done`. Skip the plan when the
  user says so.
- Don't decide on your own that a change is small enough to skip the gate. Suggest it
  and let the user decide.

**Example decisions**:

- "Fix a typo and rename a variable" → Small: suggest doing both in one go
- "Add logging to this function" → Small: suggest it, code it once the user agrees
- "Restructure the memory allocator" → Full workflow, design first
- "Add a new rendering pipeline stage" → Full workflow, design first

---

## Common Pitfalls & How to Avoid Them

### Pitfall 1: "I'll just code while we figure it out"

**Problem**: Leads to misaligned work, revisions.
**Fix**: Complete Phase 1 before opening the code file.

### Pitfall 2: "Let me bundle this with the cleanup I noticed"

**Problem**: Scope creep, harder to verify.
**Fix**: One concern per iteration. Flag cleanup for a separate pass.

### Pitfall 3: "The user approved this change, I should fix the issues I see nearby"

**Problem**: Touches code outside the approved scope and can overwrite the user's own fixes.
**Fix**: Flag it and ask; include nearby code only if it was agreed in Phase 1.

### Pitfall 4: Ignoring the approval gate

**Problem**: Proceeds without confirmation.
**Fix**: Always end Phase 2 with an explicit question and wait.

---

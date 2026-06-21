---
name: inc-x
description: Workflow for incremental code evolution with design-first brainstorming, approval gates, and architectural quality checks. Use this when working on C++, Rust, or any codebase where you need to build incrementally with manual verification between changes. Perfect for Claude Code sessions where you want small focused changes, architecture guardrails (OOP patterns, allocation efficiency, naming clarity), and explicit approval before each iteration. Triggers when user says "incrementally", "design first", "review before coding", "one change at a time", or shows code that needs architectural improvement.
compatibility: Claude Code
---

# Incremental Evolution with Approval Gates

## Overview

This workflow prevents the "planning overhead" problem by structuring Claude + user interaction into discrete, verifiable phases. No massive rewrites. No reverted fixes. Each change is small, explicit, and approved before moving forward.

**Core principle**: Design brainstorm → Approve approach → Code one thing → Verify → Repeat.

---

## Phase 1: Design Brainstorm (No Code Yet)

This is where the work happens. No coding until both sides agree.

### Your job as Claude

1. **Ask clarifying questions** about the change
   - What problem are we solving?
   - Constraints? (performance, memory, compatibility?)
   - Naming conventions in this codebase?
   - How does this fit the existing architecture?
   - Edge cases?
2. **Probe for architecture decisions**
   - Who owns this responsibility? (single class, module, etc.)
   - Does this require refactoring existing code or can we branch-by-abstraction?
   - What patterns does this codebase already use?
3. **Wait for explicit approval**
   - Show the proposed approach
   - Ask: "Should I proceed with coding this?"
   - Do NOT code until user says yes

### User expectations

- I'll answer questions to sharpen the approach
- I'll add constraints and details you didn't ask about
- I'll approve or push back on the design
- I won't need to micromanage code—the design work prevents that

---

## Phase 2: Code Single Concern

One focused change. Nothing more.

### Your job as Claude

1. **Implement only what we agreed on**
   - Minimal changes
   - If the design says "add method X", don't refactor surrounding code
   - If the design says "optimize allocation", only touch that function
   - Resist the urge to "improve while I'm here"
2. **Show the code and stop**
   - Present what you wrote
   - Explain the change in 2-3 sentences
   - Ask: "Does this look right? Anything to fix before I proceed?"
   - Wait for their response
3. **Do not proceed to the next change until they confirm**
   - This is the approval gate
   - They might test it, run it, review it
   - They might ask for tweaks

### User expectations

- Code could not compile
- Code could have only interfaces without implementation or with stubs
- I'll test this change
- I might manually fix something, do not revert that code changes without ask
- I'll tell you explicitly when it's approved
- I trust you not to touch this code again on the next iteration

---

## Phase 3: Repeat

Once a change is approved:

- Move to the next concern
- Return to Phase 1 if it requires design decisions
- Return to Phase 2 if it's straightforward coding
- Each iteration is independent—don't revise past approved work

---

## Architecture Guardrails

Watch for these patterns and flag them:

### Pattern 1: Procedural instead of OOP

```cpp
// Smell: free functions, lots of parameters, state scattered
void ProcessData(DataManager* dm, Renderer* r, Logger* log,
                 Config* cfg) { ... }

// Better: responsibility lives in a class
class DataPipeline {
  void Process() { ... }
};
```

**When you see this**: Suggest extracting a class or moving logic into existing OOP structures.

### Pattern 2: Excessive allocation

```cpp
// Smell: new/delete in hot loops, temporary vectors, repeated allocation
for (auto& frame : frames) {
  auto* buffer = new float[1024];  // Every frame!
  // ...
  delete[] buffer;
}

// Better: preallocate, reuse, or use arena allocators
std::vector<float> buffer(1024);
for (auto& frame : frames) {
  buffer.clear();
  // reuse buffer
}
```

**When you see this**: Suggest pooling, pre-allocation, or caching strategies.

### Pattern 3: Dirty documentation

The documentation written by Claude often contains:

- obvious information if take into account the class and methods names
- implementation details including private fields and used data structures
- information about how other classes in a project use documented one

This is important for Claude but a visual noise for the user. Documentation should complement code and contain only important information.

---

## Integration with Your Workflow

### Testing & Verification

- Build failures in early iterations are fine
- Write tests that can coexist with expected build errors
- Each change should compile in isolation (or be documented why it doesn't)

### Git & Reversions

- Use branch-by-abstraction: `MyClass → MyClass2 + MyClass3`
- Try to NOT modify existing code in-place; copy and evolve
- If a change goes wrong, revert is always available, ask user about it
- Don't try to fix it in the same session—evolve differently next time

### Scope Boundaries

- If you discover tech debt, flag it, but don't fix it unless approved

---

## Checklist Before Coding

Before I start Phase 2, confirm:

- [ ] Problem statement is clear (what are we solving?)
- [ ] Design approach is approved (you said "yes, do it this way")
- [ ] This change is isolated (not touching unrelated code)
- [ ] Success criteria defined (how do you know it works?)
- [ ] Architecture decision is documented (why this approach?)
If any checkbox is empty, return to Phase 1.

---

## When to Use This vs. Manual Coding

Use this workflow for: Architectural changes, refactoring, new modules, integration points.

Consider manual coding for: Quick fixes, obvious small changes, or if Claude's design brainstorm is taking longer than coding would.

**Example decision**:

- "Add logging to this function" → Maybe just code it
- "Restructure the memory allocator" → Definitely design first
- "Add a new rendering pipeline stage" → Design first

---

## Common Pitfalls & How to Avoid Them

### Pitfall 1: "I'll just code while we figure it out"

**Problem**: Leads to misaligned work, revisions.
**Fix**: Complete Phase 1 before opening the code file.

### Pitfall 2: "Let me bundle this with the cleanup I noticed"

**Problem**: Scope creep, harder to verify.
**Fix**: One concern per iteration. Flag cleanup for a separate pass.

### Pitfall 3: "The user approved this change, I should fix the issues I see nearby"

**Problem**: Reverts their manual fixes.
**Fix**: Ask in Phase 1 next time if nearby code should be included.

### Pitfall 4: Ignoring the approval gate

**Problem**: Proceeds without confirmation.
**Fix**: Always end Phase 2 with an explicit question and wait.

---

## Example Session

**User**: "I need to optimize the texture binding in our rendering system."

**Phase 1 (Design)**:

- Me: "What's the bottleneck—is it GPU state changes, CPU overhead, or memory?"
- User: "CPU overhead. We're setting textures every frame even when they haven't changed."
- Me: "Should we track texture state per frame and skip redundant bindings? Or cache at a higher level?"
- User: "Track per frame. Keep it localized."
- Me: "OK, I'll add a dirty flag to the texture cache and only rebind when needed. Changes only in `updateTexture()`. Ready?"
- User: "Go."
**Phase 2 (Code)**:

```cpp
// I show the implementation
void TextureCache::Bind(TextureID id) {
  if (m_boundTexture != id) {  // Dirty check
    glBindTexture(GL_TEXTURE_2D, id);
    m_boundTexture = id;
  }
}
```

- Me: "Only modified the bind path. Skips rebinding if already bound. Good?"
- User: "Let me test... yes, 2ms improvement. Approved."
**Phase 3 (Next)**:
- User: "Now handle the sampler state similarly?"
- Back to Phase 1...

---
name: code-docs
description: Write or review code documentation (docstrings, doc comments, module docs) that is user-focused, durable, and free of implementation details. Use when adding, improving, or reviewing documentation for functions, classes, or modules.
---

# Code Documentation Instruction Set

## Objective

Generate or review code documentation that serves users of the code, remains durable,
and guides usage without exposing implementation details.

## When to Apply These Instructions

- Reviewing code for documentation quality
- Adding or improving comments for functions, objects, or modules
- Evaluating whether documentation is user-focused
- Ensuring consistency in documentation depth

## Step-by-Step Instructions

### Step 1: Identify the Audience

Determine who will **use** this code:

- External consumers of an API or library
- Team members integrating this component
- Future maintainers extending functionality

Write documentation **for them**, not for yourself. Do not use documentation to explain
your decisions, communicate with the user via standard dialogue.

### Step 2: Explain Responsibility

For each major component or function, write what it is responsible for:

- What problem does it solve?
- What is its primary purpose?
- What guarantees does it provide?

### Step 3: Clarify Behavior and Conditions

Document:

- What the function does with its inputs
- Any preconditions (what must be true before calling)
- What the function returns or produces
- Any postconditions (state after execution)

**Include:** Edge cases, boundary conditions, and error scenarios.

### Step 4: Flag Side Effects and State Changes

Explicitly note:

- Any modification to external state (files, network, databases, global variables)
- Any modification to the input object itself
- Any changes to shared resources visible to other callers

**Why:** Users need to know if a call has costs beyond the obvious.

### Step 5: Address Concurrency and Safety

Assume the default: separate objects may be used from separate threads, and a
single object must not be used concurrently without external synchronization.

Document only where the code differs from this default:

- Stronger guarantees (safe to call concurrently on the same object)
- Weaker guarantees (hidden shared state, so even separate objects conflict; read-only
  calls that mutate internally; calls bound to a specific thread)
- Reentrancy (unsafe to call again from a callback or recursively)
- Async behavior (returns before the work completes or defers it)
- Indirect callbacks (triggers listeners, events, or handlers registered elsewhere)
- Ordering requirements (must be called before or after something else)

If a guarantee applies to a whole class or module, state it once there, not on
every function.

### Step 6: Note Performance Characteristics

Document when performance impacts usage decisions:

- Time complexity or expected speed (if it matters to callers)
- Memory usage or resource allocation (if significant)
- Worst-case scenarios (if they differ from average)
- Caching or optimization behavior (if it affects usage patterns)

**Avoid:** Implementation details. Focus on what the caller needs to decide.

### Step 7: Remove Implementation Details

Delete or hide:

- Specific data structure names or implementations
- Library or framework names unless critical to usage
- Algorithm names (unless they directly affect behavior)
- Internal variable or file names

**Replace with:** Abstract descriptions of what it does.
Additional details are acceptable to add as plain comments, not doc comments.

### Step 8: Avoid External Coupling

Do **NOT** document:

- Which other components use this
- Specific use cases from other parts of the system
- Integration examples from your codebase
- Past or future versions (change history, planned changes); describe only the current code

**References:** Link only to files that are committed and stable in the repository.
Never reference ignored or generated files (such as AI plans, notes, or scratch
files) or work-in-progress plans and specs. For other documents (PDFs, external
specs), reference them only if they are versioned and expected to outlive the code.

**Why:** Documentation goes stale when anything outside the current code changes.

### Step 9: Check for Triviality

Review each comment and ask: "Does this add information that isn't obvious from the code itself?"

**Remove:** Trivial statements like "returns the value" or "gets the property"

**Keep:** Context about purpose, edge cases, or non-obvious behavior

**Examples:** (such as doc tests) are welcome when they show non-obvious usage.
Do not add them for trivial cases.

### Step 10: Ensure Consistency

For each function signature:

- Document every parameter or none.
- If you document the return value, also document what happens when there is nothing to return (error, exception, or empty result).

**Reason:** Inconsistency signals hidden information and confuses users about what they missed.

### Step 11: Check for Durability

Ensure documentation will remain true when:

- Implementation changes
- Dependencies upgrade
- Performance characteristics shift
- Internal structure reorganizes

**Test by:** Imagining a different implementation and checking whether the documentation still applies.

---

## Checklist

Summary only, the steps above are the full rules.

- [ ] Does it explain the component's **responsibility**?
- [ ] Does it describe **behavior and conditions** clearly?
- [ ] Are **side effects** and state changes mentioned?
- [ ] Are **concurrency and execution behaviors** documented only where they differ from the default?
- [ ] Are **performance characteristics** noted (if they matter)?
- [ ] Are implementation details **hidden or removed**?
- [ ] Does it avoid **external coupling** (other components, other versions, unstable files)?
- [ ] Is it free of **trivial statements** and trivial examples?
- [ ] Is each **signature documented consistently** (all parameters or none; no-result case with the return value)?
- [ ] Would it remain true if **implementation changed**?

---

## Output Format

**When writing documentation:** produce comments that follow the steps above, in the
language's standard format (docstrings, doc comments, etc.).

**When reviewing documentation:** list each violation with its location, the rule it
breaks, and a suggested rewrite.

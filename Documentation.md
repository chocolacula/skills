# Claude Code: Code Documentation Instruction Set

## Objective

Generate or review code documentation that serves users of the code (not maintainers), remains durable, and guides usage without exposing implementation details.

## When to Apply These Instructions

- Reviewing code for documentation quality
- Adding or improving comments for functions, classes, or modules
- Evaluating whether documentation is user-focused
- Ensuring consistency in documentation depth

## Step-by-Step Instructions

### Step 1: Identify the Audience

Determine who will **use** this code:

- External consumers of an API or library
- Team members integrating this component
- Future maintainers extending functionality

Write documentation **for them**, not for yourself. Some additional details is acceptable to add as plain comments, not doc comments.

### Step 2: Explain Responsibility

For each major component or function, write what it is responsible for:

- What problem does it solve?
- What is its primary purpose?
- What guarantees does it provide?

**Avoid:** Usage scenarios, algorithm names, or dependency details.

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
- Any changes to internal caches or shared resources

**Why:** Users need to know if a call has costs beyond the obvious.

### Step 5: Address Concurrency and Safety

When applicable, document:

- Thread safety (safe to call from multiple threads? needs synchronization?)
- Reentrancy (safe to call recursively?)
- Async behavior (returns immediately? deferred? callbacks?)
- Ordering requirements (must this be called before/after something else?)

**Skip if:** Single-threaded or obviously not relevant.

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
- Version-specific details
- Internal variable or file names

**Replace with:** Abstract descriptions of what it does.

### Step 8: Avoid Usage Coupling

Do **not** document:

- Which other components use this
- Specific use cases from other parts of the system
- Integration examples from your codebase

**Why:** Creates tight coupling and makes documentation stale when those other components change.

### Step 9: Check for Triviality

Review each comment and ask: "Does this add information that isn't obvious from the code itself?"

**Remove:** Trivial statements like "returns the value" or "gets the property"

**Keep:** Context about purpose, edge cases, or non-obvious behavior

### Step 10: Ensure Consistency

For all functions in a module or class:

- If you document parameters for one, document all parameters
- If you document return values for one, document all return values
- If you use code examples for one, use examples for all (or none)

**Reason:** Inconsistency signals hidden information and confuses users about what they missed.

### Step 11: Make It Durable

Ensure documentation will remain true when:

- Implementation changes
- Dependencies upgrade
- Performance characteristics shift
- Internal structure reorganizes

**Test by:** Changing the implementation and checking if the documentation still applies.

---

## Checklist for Documentation Review

- [ ] Does it explain the component's **responsibility**?
- [ ] Does it describe **behavior and conditions** clearly?
- [ ] Are **side effects** and state changes mentioned?
- [ ] Is **thread safety** addressed (if relevant)?
- [ ] Are **performance characteristics** noted (if they matter)?
- [ ] Are implementation details **hidden or removed**?
- [ ] Does it avoid describing **usage by other components**?
- [ ] Is it free of **trivial statements**?
- [ ] Are **all parameters** documented (or none)?
- [ ] Would it remain true if **implementation changed**?

---

## Output Format

When applying these instructions:

1. Generate comments that follow the guidelines above
2. Present documentation in the language's standard format (docstrings, comments, etc.)
3. Flag any documentation that violates these rules
4. Suggest improvements for clarity and consistency

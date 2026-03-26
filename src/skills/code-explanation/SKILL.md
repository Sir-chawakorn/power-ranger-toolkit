---
name: code-explanation
description: "Explain complex code at multiple levels of detail — high-level summary, step-by-step walkthrough, or line-by-line annotation — with visual aids and real-world analogies. Use when encountering unfamiliar or complex code, onboarding onto a new codebase, reviewing code written by others, documenting legacy systems, or teaching team members how a module works."
---

# Code Explanation

Produces structured explanations at three levels of detail, with visual aids (flowcharts, data-flow diagrams) and real-world analogies to make complex logic accessible.

## Explanation Levels

### Level 1: High-Level Overview

One or two sentences describing what the code does and why it exists:

> "This async function fetches user data from the API and caches it locally so subsequent calls return instantly without a network round-trip."

### Level 2: Step-by-Step Walkthrough

Numbered steps describing the logic flow:

1. Accept `userId` as input parameter
2. Check the local cache for existing data
3. If cached → return immediately (fast path)
4. If not cached → fetch from the API
5. Store the result in cache for next time
6. Return the data

### Level 3: Line-by-Line Annotation

```javascript
async function getUser(userId: string) {
  const cached = cache.get(userId);     // Check cache first (O(1) lookup)
  if (cached) return cached;            // Fast path: skip network call

  const user = await api.fetchUser(userId); // Slow path: API round-trip
  cache.set(userId, user);              // Populate cache for next call

  return user;
}
```

## Explanation Workflow

1. **Identify scope** — determine what code to explain (function, module, or system)
2. **Choose level** — pick the appropriate depth for the audience
3. **Trace data flow** — follow inputs through transformations to outputs
4. **Note side effects** — API calls, state mutations, file writes
5. **Add visual aids** — flowcharts or data-flow diagrams for complex paths
6. **Verify accuracy** — confirm the explanation matches actual behavior

## Explanation Template

```markdown
### Summary
{What the code does in 1-2 sentences}

### Purpose
{Why this code exists, what problem it solves}

### How It Works
1. {Step 1}
2. {Step 2}
3. {Step 3}

### Key Concepts
- **{Concept 1}**: {Explanation}
- **{Concept 2}**: {Explanation}

### Input / Output
- **Input**: {What it receives}
- **Output**: {What it returns}

### Side Effects
- {API calls, state changes, file writes}
```

## Quality Checklist

- [ ] Uses plain language appropriate for the audience
- [ ] Includes a real-world analogy where helpful
- [ ] Provides visual aids for complex control flow
- [ ] Explains **why**, not just **what**
- [ ] Includes input/output examples
- [ ] Covers edge cases and error paths

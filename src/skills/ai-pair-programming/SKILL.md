---
name: ai-pair-programming
description: "Real-time AI pair programming with driver-navigator, ping-pong, and AI-first collaboration modes. Use when building complex features collaboratively, seeking a second opinion on implementation, learning a new technology hands-on, debugging difficult issues interactively, or conducting real-time code review sessions."
---

# AI Pair Programming

## Pair Programming Modes

### Driver-Navigator Mode

Human writes code (driver), AI reviews and suggests improvements (navigator):

1. Human writes code
2. AI reviews each change in real time
3. AI suggests improvements and catches errors
4. Human decides to accept or modify

### Ping-Pong Mode

Alternate between writing tests and implementation:

1. Human writes a failing test
2. AI writes code to pass the test
3. Human refactors
4. AI suggests further improvements

### AI-First Mode

AI writes code (driver), human reviews and directs (navigator):

1. Human describes the requirement
2. AI writes implementation
3. Human reviews and provides feedback
4. AI refines based on feedback

## Session Workflow

1. **Define goal** — agree on what to build and acceptance criteria
2. **Discuss approach** — choose architecture, patterns, and pair mode
3. **Implement iteratively** — write code in small increments with continuous feedback
4. **Review together** — check for bugs, edge cases, and code quality
5. **Refine** — improve based on review findings
6. **Validate** — run tests and confirm the goal is met

## Best Practices

### Communication

| Do | Don't |
|----|-------|
| Be specific about goals and constraints | Give vague instructions |
| Ask for alternative approaches | Accept the first solution blindly |
| Provide context about the codebase | Assume AI knows project-specific details |
| Give explicit feedback on suggestions | Silently reject without explanation |

### Code Quality

| Practice | Why |
|----------|-----|
| Review all AI-generated code | Catch subtle logic errors and style mismatches |
| Test every suggestion before committing | Verify correctness in the actual environment |
| Ask for explanations of unfamiliar patterns | Build understanding, not just working code |
| Prefer simple solutions | Avoid over-engineering from AI suggestions |

## Session Checklist

- [ ] Goal and scope clearly defined
- [ ] Pair programming mode chosen
- [ ] Implementation approach agreed
- [ ] Code reviewed for correctness and style
- [ ] Tests written and passing
- [ ] Documentation updated if needed

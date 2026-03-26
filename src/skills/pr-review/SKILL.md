---
name: pr-review
description: "Review pull requests across five dimensions — code quality, correctness, security, performance, and test coverage — then produce a structured summary with blocking issues, suggestions, and an overall assessment. Use when reviewing PRs before merge, assisting human reviewers with automated checks, enforcing coding standards on incoming changes, catching security vulnerabilities in diffs, or verifying test coverage for new code."
---

# PR Review

Reviews pull request diffs across five dimensions and produces a structured summary with categorized findings (blocking, should-fix, nice-to-have).

## Review Dimensions

### Code Quality

| Check | What to look for |
|-------|-----------------|
| Readability | Clear variable names, small functions, logical structure |
| Complexity | Cyclomatic complexity, deeply nested conditions |
| Duplication | Copy-paste code that should be extracted |
| Naming | Descriptive names that match domain language |

### Correctness

| Check | What to look for |
|-------|-----------------|
| Logic errors | Off-by-one, wrong conditions, missing branches |
| Edge cases | Null/undefined inputs, empty arrays, boundary values |
| Error handling | Missing try-catch, unhandled promise rejections |
| Type safety | Use of `any`, incorrect type assertions |
| Async handling | Missing `await`, race conditions, error boundaries |

### Security

| Check | What to look for |
|-------|-----------------|
| Input validation | Unsanitized user input reaching business logic |
| SQL injection | String interpolation in queries instead of parameters |
| XSS | Unescaped output rendered in HTML |
| Secrets | Hardcoded credentials, API keys, tokens |

### Performance

| Check | What to look for |
|-------|-----------------|
| N+1 queries | Database calls inside loops instead of batched |
| Memoization | Expensive computations repeated on every render |
| Bundle size | Large new dependencies where smaller alternatives exist |

### Test Coverage

| Check | What to look for |
|-------|-----------------|
| New code tested | Tests exist for added functionality |
| Edge cases covered | Tests for null, empty, and boundary inputs |
| Mocking | External dependencies properly mocked |

## Review Workflow

1. **Understand context** — read PR description and linked issues to understand the goal
2. **Analyze changes** — review diff file by file, note patterns
3. **Check each dimension** — systematically evaluate quality, correctness, security, performance, testing
4. **Write comments** — provide clear feedback with explanations and suggested fixes
5. **Produce summary** — categorize findings as blocking, should-fix, or nice-to-have

## Review Summary Template

```markdown
## PR Review Summary

**Files changed**: {count} | **Lines added**: {count} | **Lines removed**: {count}

### Assessment: {Approve / Request changes / Approve with suggestions}

### Blocking Issues
{Numbered list or "None"}

### Should Fix
{Numbered list of important but non-blocking issues}

### Suggestions (Nice-to-have)
{Numbered list of optional improvements}
```

## Review Checklist

- [ ] PR description is clear and matches the changes
- [ ] No logic errors or unhandled edge cases
- [ ] Error handling present for failure paths
- [ ] No security vulnerabilities (injection, XSS, hardcoded secrets)
- [ ] No obvious performance regressions
- [ ] Tests added or updated for new behavior
- [ ] No debug code (console.log, debugger statements)
- [ ] Types are correct and specific (no unnecessary `any`)

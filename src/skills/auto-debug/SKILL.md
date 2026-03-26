---
name: auto-debug
description: "Automatically detect errors from terminal output, identify root causes via pattern matching, and apply fixes iteratively. Use when a build or compile fails, tests produce errors, runtime exceptions appear, linting reports issues, or dependency resolution breaks."
---

# Auto Debug

Parses terminal error output, matches against known error patterns, generates targeted fixes, and re-runs to verify — up to 5 attempts with alternative strategies.

## Debug Workflow

1. **Parse error** — extract error type, file location, line number, and message from terminal output
2. **Identify cause** — match against error pattern database (see below)
3. **Generate fix** — create a targeted solution based on the error type and context
4. **Apply and verify** — apply the fix, re-run the failing command
5. **Iterate or complete** — if still failing, try an alternative fix (max 5 attempts)

## Error Pattern Database

### TypeScript Errors

| Pattern | Cause | Fix |
|---------|-------|-----|
| `TS2322: Type 'X' is not assignable to type 'Y'` | Type mismatch | Change variable type or cast value |
| `TS2339: Property does not exist on type` | Missing property | Add to interface or use optional chaining (`?.`) |
| `TS7006: Parameter implicitly has 'any' type` | Missing type annotation | Add explicit type annotation |

### Module / Import Errors

| Pattern | Cause | Fix |
|---------|-------|-----|
| `Cannot find module 'xyz'` | Missing dependency | `npm install xyz` or check import path |
| `Module not found: Can't resolve './component'` | Wrong path | Verify file exists, check extension and case |
| `ERESOLVE unable to resolve dependency tree` | Version conflict | Update conflicting package or use `--legacy-peer-deps` |

### Runtime Errors

| Pattern | Cause | Fix |
|---------|-------|-----|
| `TypeError: Cannot read property 'x' of undefined` | Null reference | Add null check or optional chaining |
| `ReferenceError: variable is not defined` | Undeclared variable | Declare variable or check scope |
| `SyntaxError: Unexpected token` | Malformed syntax | Check for missing brackets, quotes, or JSON format |

### Build / System Errors

| Pattern | Cause | Fix |
|---------|-------|-----|
| `ENOENT` | File not found | Verify path, create missing file |
| `EACCES` | Permission denied | Check file permissions |
| `EADDRINUSE` | Port already in use | Kill blocking process or change port |

## Auto-Fix Loop

```python
MAX_ATTEMPTS = 5
attempt = 0

while error_exists and attempt < MAX_ATTEMPTS:
    error = parse_error(terminal_output)
    fix = generate_fix(error)
    apply_fix(fix)
    result = run_command_again()

    if result.success:
        log_solution(error, fix)
        break
    else:
        attempt += 1
        try_alternative_fix()
```

## Verification Checklist

- [ ] Error type correctly identified
- [ ] Root cause understood (not just symptom)
- [ ] Fix is safe — does not break other code
- [ ] Fix verified by re-running the failing command
- [ ] Solution logged for future reference

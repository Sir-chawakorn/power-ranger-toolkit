---
name: commit-message
description: "Generate Conventional Commits messages by analyzing staged diffs — detect change type, infer scope from file paths, and write imperative descriptions under 72 characters. Use when staging changes and ready to commit, enforcing consistent commit style across a team, auto-generating changelogs from git history, or writing commit messages for complex multi-file changes."
---

# Commit Message

Analyzes `git diff --staged` output to produce Conventional Commits messages with correct type, scope, description, body, and footer.

## Format

```
<type>(<scope>): <description>   ← subject line, max 72 chars, imperative mood

[optional body]                   ← explain WHY, not what

[optional footer(s)]              ← BREAKING CHANGE, Closes #issue
```

## Commit Types

| Type | When to use | Example |
|------|-------------|---------|
| `feat` | New feature or capability | `feat(auth): add OAuth2 login` |
| `fix` | Bug fix | `fix(api): handle null response in user fetch` |
| `docs` | Documentation only | `docs(readme): add installation guide` |
| `style` | Formatting, no logic change | `style: format code with prettier` |
| `refactor` | Code restructuring, no behavior change | `refactor(hooks): extract useAuth from AuthContext` |
| `perf` | Performance improvement | `perf(db): add index on users.email` |
| `test` | Adding or updating tests | `test(user): add signup integration tests` |
| `build` | Build system or dependencies | `build: update webpack config` |
| `ci` | CI/CD configuration | `ci: add GitHub Actions workflow` |
| `chore` | Maintenance, no production code | `chore: update dev dependencies` |

## Generation Workflow

1. **Analyze diff** — run `git diff --staged`, identify changed files and change patterns
2. **Detect type** — new files → `feat`; bug-fix patterns → `fix`; test files → `test`; config → `build`/`ci`
3. **Infer scope** — derive from folder name (`auth`, `api`, `ui`) or feature area
4. **Write description** — imperative mood ("add", not "added"), clear and under 72 characters
5. **Add body if needed** — explain *why* the change was made, reference issues, note breaking changes

## Examples

**New feature with body:**
```
feat(user): add user profile component

- Display user avatar, name, and bio
- Add skeleton loading state
- Implement responsive layout
```

**Bug fix with issue reference:**
```
fix(api): handle null response in user fetch

The API was crashing when user data was null.
Added null check with fallback value.

Closes #123
```

**Breaking change:**
```
feat(api)!: change login API response format

BREAKING CHANGE: The login response now returns
{ user, token } instead of { data: { user, token } }
```

## Commit Message Checklist

- [ ] Type correctly reflects the change
- [ ] Scope is relevant (if used)
- [ ] Description is clear and imperative
- [ ] Subject line under 72 characters
- [ ] Body explains WHY (for complex changes)
- [ ] Issue references included (if applicable)
- [ ] Breaking changes noted with `!` and `BREAKING CHANGE:` footer

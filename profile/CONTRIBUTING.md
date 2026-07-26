# VOMLabs Contributing Guide

This guide defines how development and collaboration works across all VOMLabs repositories.

---

## Development Philosophy

We prioritize:

- Maintainable, readable code
- Performance and reliability
- Clear, documented APIs
- Long-term stability
- Modern tooling and best practices

Contributions should improve the project without adding unnecessary complexity.

---

## Before You Start

1. Read the following documents:
   - [STYLEGUIDE.md](./STYLEGUIDE.md)
   - [LICENSE.md](./LICENSE.md)
   - [README.md](./README.md)

2. Familiarize yourself with:
   - The project's tech stack
   - Existing code structure and conventions
   - Relevant framework or platform documentation

---

## Branch Workflow

### Branch Naming

| Type     | Format             | Example                  |
|----------|--------------------|--------------------------|
| Feature  | `feature/<name>`   | `feature/user-auth`      |
| Fix      | `fix/<name>`       | `fix/npe-on-null-input`  |
| Refactor | `refactor/<name>`  | `refactor/api-routes`    |
| Docs     | `docs/<name>`      | `docs/contributing-guide`|
| Hotfix   | `hotfix/<name>`    | `hotfix/critical-sec`    |

---

## Commit Guidelines

Use clear and descriptive commit messages.

### Recommended Format

```
type(scope): short description
```

### Types

| Type | When to Use |
|------|-------------|
| `feat` | New feature or capability |
| `fix` | Bug fix or correction |
| `refactor` | Code restructuring without behavior change |
| `docs` | Documentation only |
| `test` | Adding or updating tests |
| `chore` | Build, CI, tooling, or dependency changes |
| `perf` | Performance improvement |

### Examples

```
feat(api): add user authentication endpoint
fix(db): prevent connection leak on timeout
refactor(router): simplify middleware pipeline
docs(readme): update installation instructions
test(auth): add unit tests for token refresh
```

---

## Pull Request Process

### Creating a PR

1. Fork the repository or create a feature branch from `main`
2. Implement your changes following the style guide
3. Run the project's build and test commands
4. Push your branch and open a Pull Request

### PR Title

Use the same `type(scope): description` format as commits. The PR title should summarize the change at a glance.

### PR Description

Include in your PR description:

- **What** changed and **why**
- Any relevant issue numbers (e.g., `Closes #42`)
- Screenshots or recordings for UI changes
- Migration steps if the change breaks existing APIs

### Draft PRs

Use draft PRs to signal work-in-progress. This is useful for:

- Getting early feedback on an approach
- Showing progress on a large feature
- Collaborating across time zones

Mark your PR as **Ready for Review** when it's complete and passing checks.

---

## Pull Request Requirements

Your PR must:

- Follow the [Style Guide](./STYLEGUIDE.md)
- Build and pass all checks successfully
- Not introduce warnings, errors, or regressions
- Keep code readable and well-structured
- Avoid unnecessary dependencies
- Include tests for new functionality where applicable

---

## Checklist Before Opening a PR

- [ ] Project builds and tests pass
- [ ] No hardcoded or magic values (use configs / constants)
- [ ] New features include appropriate documentation
- [ ] All edge cases are considered and handled
- [ ] Imports follow the project's import ordering rules
- [ ] No debug code, console.logs, or commented-out blocks left behind

---

## Code Review

### What Reviewers Look For

- Correctness — Does the code do what it claims?
- Readability — Is the intent clear without reading every line?
- Performance — Any unnecessary allocations, queries, or re-renders?
- Security — No injection risks, leaked secrets, or unsafe operations?
- Tests — Adequate coverage for new behavior?

### Review Expectations

- Reviews are collaborative and constructive — focus on the code, not the person
- Respond to all review comments, even if just to acknowledge
- Request re-review after addressing feedback
- Maintainers may request refactoring, performance improvements, API adjustments, or documentation updates

---

## Issues

### Creating Issues

- Use a clear, descriptive title
- Include steps to reproduce for bugs
- Label appropriately (`bug`, `enhancement`, `docs`, `question`)
- Reference related PRs or issues where relevant

### Assigning Yourself

If you want to work on an issue, assign yourself to signal intent. Check with other assignees before starting work on an issue someone else is already handling.

---

## What NOT To Do

- Do not commit compiled binaries, generated files, or credentials
- Do not bypass established architecture or patterns
- Do not introduce deprecated APIs when modern alternatives exist
- Do not open PRs with unrelated changes — keep PRs focused

---

## Questions

If you are unsure about an implementation, open a Discussion, draft PR, or reach out on our internal channels.

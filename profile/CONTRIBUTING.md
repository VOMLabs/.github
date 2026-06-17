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

### Examples

```
feat(api): add user authentication endpoint
fix(db): prevent connection leak on timeout
refactor(router): simplify middleware pipeline
docs(readme): update installation instructions
```

---

## Pull Request Process

1. Fork the repository or create a feature branch
2. Implement your changes following the style guide
3. Run the project's build and test commands
4. Verify against the PR checklist
5. Open a Pull Request

---

## Pull Request Requirements

Your PR must:

- Follow the [Style Guide](./STYLEGUIDE.md)
- Build and pass all checks successfully
- Not introduce warnings, errors, or regressions
- Keep code readable and well-structured
- Avoid unnecessary dependencies

---

## Checklist Before Opening a PR

- [ ] Project builds and tests pass
- [ ] No hardcoded or magic values (use configs / constants)
- [ ] New features include appropriate documentation
- [ ] All edge cases are considered and handled

---

## Code Review

Maintainers may request:

- Refactoring
- Performance improvements
- API adjustments
- Documentation updates

Reviews are collaborative and constructive — focus on the code, not the person.

---

## What NOT To Do

- Do not commit compiled binaries, generated files, or credentials
- Do not bypass established architecture or patterns
- Do not introduce deprecated APIs when modern alternatives exist

---

## Questions

If you are unsure about an implementation, open a Discussion, draft PR, or reach out on our internal channels.

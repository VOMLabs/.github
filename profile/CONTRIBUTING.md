# VOMLabs Contributing Guide

This guide defines how development and collaboration works across all VOMLabs repositories.

---

## Development Philosophy

We prioritize:

- Maintainable code
- Performance on modern PaperMC servers
- Clear APIs
- Long-term stability
- Simple, modern configs

Contributions should improve the project without increasing unnecessary complexity.

---

## Before You Start

1. Read the following documents:

- STYLEGUIDE.md
- LICENSE.md
- README.md

2. Make sure you understand:
- PaperMC development practices
- Adventure API usage
- Project structure conventions

---

## Branch Workflow

### Branch Naming

| Type     | Format            |
|----------|-------------------|
| Feature  | `feature/<name>`  |
| Fix      | `fix/<name>`      |
| Refactor | `refactor/<name>` |
| Docs     | `docs/<name>`     |
| Hotfix   | `hotfix/<name>`   |

Example:
```markdown
feature/party-invites
```

---

## Commit Guidelines

Use clear and descriptive commit messages.

### Recommended Format

```markdown
type(scope): short description
```

Examples:

```markdown
feat(party): add invite expiration system
fix(command): prevent null sender crash
refactor(service): simplify party lookup logic
```

---

## Pull Request Process

1. Fork or create a feature branch
2. Implement changes
3. Run:

```bash
.\gradlew clean build
```

4. Verify checklist
5. Open Pull Request

---

## Pull Request Requirements

Your PR must:

- Follow the Style Guide
- Compile successfully
- Not introduce warnings or errors
- Keep code readable and documented
- Avoid unnecessary dependencies

---

## Checklist Before Opening PR

- [ ] Project builds successfully
- [ ] No hardcoded player messages
- [ ] Messages added to `messages.yml`
- [ ] New features documented
- [ ] TODO.md updated if needed

---

## Code Review

Maintainers may request:

- Refactoring
- Performance improvements
- API adjustments
- Documentation updates

Reviews are collaborative, not personal.

---

## What NOT To Do

- Do not commit compiled files
- Do not bypass architecture rules
- Do not introduce legacy Bukkit APIs when modern alternatives exist
- Do not use legacy color codes

---

## Questions

If unsure about an implementation, open a Discussion, Draft PR or just ask on our Discord first.
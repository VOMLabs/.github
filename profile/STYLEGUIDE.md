# VOMLabs Code Style Guide

This guide defines code conventions across all VOMLabs projects. Project-specific overrides may be documented in their own READMEs.

---

## General Principles

1. **Readability first** — Write code for humans. Favor clarity over cleverness.
2. **Consistency** — Follow existing patterns in the project you're contributing to.
3. **Modern APIs** — Prefer modern, maintained APIs over legacy alternatives.
4. **Configurable** — Avoid hardcoded values. Use configuration files, environment variables, or constants.
5. **Immutability** — Prefer immutable data structures where practical.

---

## Naming Conventions

| Type              | Convention       | Example                |
|-------------------|------------------|------------------------|
| Classes           | PascalCase       | `UserAuthService`      |
| Methods/Functions | camelCase        | `getUserById`          |
| Variables         | camelCase        | `userList`             |
| Constants         | UPPER_SNAKE_CASE | `MAX_LOGIN_ATTEMPTS`   |
| Files/Directories | kebab-case       | `user-auth-service.ts` |
| Interfaces/Types  | PascalCase       | `UserResponse`         |

---

## Project Structure

### General Layout

```
src/
├── api/          — Public API / endpoints
├── core/         — Business logic, services
├── models/       — Data models, types, schemas
├── config/       — Configuration files
├── utils/        — Utility functions
└── __tests__/    — Tests (mirrors src structure)
```

### Minecraft Plugin Layout

```
src/main/java/de/vomlabs/<project>/
├── api/          — Public API interfaces
├── command/      — Command executors
├── event/        — Custom events
├── model/        — Data models
├── service/      — Business logic
├── util/         — Utilities
└── placeholder/  — PlaceholderAPI expansions
```

---

## Language-Specific Standards

### Java

- Use `final` for fields that should not change
- Prefer constructor injection for dependencies
- Use `@NotNull` / `@Nullable` annotations
- Use records for simple data carriers
- Log meaningful messages at appropriate levels

### TypeScript

- Use strict mode (`strict: true` in tsconfig)
- Prefer `type` over `interface` for unions/utility types
- Use `const` over `let` where possible
- Use async/await over raw promises
- Use `unknown` instead of `any`

---

## Checklist Before Commit

- [ ] Project builds without errors
- [ ] No hardcoded strings or values (use configs / constants)
- [ ] New APIs or features are documented
- [ ] Code follows existing project conventions

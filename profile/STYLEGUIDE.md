# VOMLabs Code Style Guide

This guide defines code conventions across all VOMLabs projects. Project-specific overrides may be documented in their own READMEs.

---

## General Principles

1. **Performance over Readability** — Optimize for speed and efficiency. Write code that runs fast first, then make it understandable.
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
| Enums             | PascalCase       | `SortDirection`        |
| Boolean vars     | is/has/can prefix | `isLoading`, `hasAccess` |

---

## Import Order

### Java

Imports should be grouped and ordered as follows, with a blank line between groups:

```java
// 1. java.* / javax.*
import java.util.List;
import java.util.Map;

// 2. Third-party (org.*, com.*, net.*)
import com.google.common.collect.ImmutableMap;

// 3. Project imports
import de.vomlabs.project.util.Helpers;
```

### TypeScript

Imports should be grouped and ordered as follows, with a blank line between groups:

```typescript
// 1. Node/built-in
import { readFile } from "node:fs/promises";

// 2. External packages
import { useQuery } from "@tanstack/react-query";

// 3. Internal modules (relative paths)
import { Button } from "../components/Button";
import { API_BASE } from "../config";
```

Use absolute imports from project root where the framework supports it. Avoid deep relative chains (`../../`).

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
- Use `@NotNull` / `@Nullable` annotations from `org.jetbrains.annotations`
- Use records for simple data carriers — prefer over classes when only carrying data
- Use sealed classes and pattern matching for restricted type hierarchies
- Use `switch` expressions over `switch` statements where possible
- Log meaningful messages at appropriate levels; never log sensitive data
- Use `Stream.toList()` instead of `collect(Collectors.toList())` on Java 16+

### TypeScript

- Use strict mode (`"strict": true` in tsconfig)
- Prefer `type` over `interface` for unions/utility types
- Use `const` over `let` where possible; never use `var`
- Use async/await over raw promises
- Use `unknown` instead of `any` — no exceptions
- Use `satisfies` operator for type validation without widening (TS 4.9+)
- Prefer named exports over default exports
- Use `node:` prefix for built-in modules (`node:fs`, `node:path`)

### React (TypeScript)

- Use functional components only — no class components
- Colocate related files (component, styles, tests, types) in the same directory
- Extract complex logic into custom hooks
- Prefer `React.memo` sparingly — optimize only when profiling shows a need

---

## Checklist Before Commit

- [ ] Project builds without errors
- [ ] No hardcoded strings or values (use configs / constants)
- [ ] New APIs or features are documented
- [ ] Code follows existing project conventions
- [ ] Imports are ordered according to the import order rules

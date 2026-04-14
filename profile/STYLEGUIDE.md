# VOMLabs Code Style Guide

This organization follows modern Java and PaperMC development best practices.

## Project Structure

- **Base Package**: `de.vomlabs.partysystem`
- **Sub-packages**:
  - `.api` - Public API interfaces
  - `.command` - Command executors (CommandAPI)
  - `.event` - Custom Bukkit events
  - `.model` - Data models (Party, PartyMember, PartyInvite)
  - `.service` - Business logic (PartyService, InviteManager)
  - `.util` - Utilities (MessageConfig)
  - `.placeholder` - PlaceholderAPI expansion

## General Principles

1. **PaperMC First**: Build for PaperMC 1.21+. Use `Bukkit.getScheduler()` for simple tasks.
   1.1 **FoliaMC Second**: Some of our plugins are also built to support Folia, a fork of PaperMC, by PaperMC, for multi-threaded Minecraft, it is mostly used on big, public, servers with a good CPU
2. **Adventure API**: Use `Component` for all player-facing text. Never use legacy color codes (`§a`). Use MiniMessage in config.
3. **Configurable Messages**: All player messages go in `messages.yml`. Use `MessageConfig` to retrieve them.
4. **Immutability**: Use immutable data models where possible.

## Naming Conventions

| Type              | Convention        | Example            |
| ----------------- | ----------------- | ------------------ |
| Classes           | PascalCase        | `PartyService`     |
| Methods/Variables | camelCase         | `createParty`      |
| Constants         | UPPER_SNAKE_CASE  | `DEFAULT_MAX_SIZE` |
| Commands          | `*Command` suffix | `InviteCommand`    |
| Events            | `*Event` suffix   | `PartyJoinEvent`   |

## Code Standards

### Commands

- Use **CommandAPI** (dev.jorel:commandapi-bukkit-shade)
- Register programmatically via `CommandExecutor` classes
- Provide tab completion for all arguments

### Events

- Fire custom events for: Create, Join, Leave, Start
- Events should be synchronous for data consistency

### Models

- Use records where appropriate
- Prefer immutable designs with copy methods
- Include nullability annotations (`@NotNull`, `@Nullable`)

### Configuration

- Settings go in `config.yml`
- Messages go in `messages.yml`
- Provide fallbacks in `MessageConfig` for missing keys

## Best Practices

- Always use `final` for fields that shouldn't change
- Constructor injection for dependencies
- Null-check with `@Nullable` annotations
- Log meaningful messages for debugging

## Checklist Before Commit

- [ ] Plugin builds with `./gradlew clean build`
- [ ] No hardcoded strings in Java files
- [ ] New messages added to `messages.yml`
- [ ] TODO.md updated for major changes

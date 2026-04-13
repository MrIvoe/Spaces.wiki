# Spaces Developer Wiki

This wiki is the developer entry point for Spaces.

## Start Here

1. [Build and Test](Build-and-Test.md)
2. [Architecture](Architecture.md)
3. [Settings and Persistence](Settings-and-Persistence.md)
4. [Plugins and Themes](Plugins-and-Themes.md)
5. [Release Workflow](Release-Workflow.md)

## Purpose

Spaces has two audiences:

- Consumers who need a stable desktop organizer.
- Developers who need clear extension and maintenance workflows.

The README stays consumer-first. This wiki holds engineering detail.

## Engineering Principles

- Prefer safe defaults.
- Preserve backward compatibility for settings keys when possible.
- Keep plugin/theme integration isolated behind host contracts.
- Favor recoverable behavior over destructive behavior.

## Related Documentation

- [../overview.md](../overview.md)
- [../architecture.md](../architecture.md)
- [../plugin-system.md](../plugin-system.md)
- [../themes.md](../themes.md)
- [../settings-system.md](../settings-system.md)

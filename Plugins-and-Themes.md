# Plugins and Themes

## Ecosystem Repositories

- Spaces host app: https://github.com/MrIvoe/Spaces
- Plugins: https://github.com/MrIvoe/Spaces-Plugins
- Themes: https://github.com/MrIvoe/Themes

## Plugin Model

Plugins contribute behavior through host contracts:

- commands
- settings pages
- menu/tray contributions
- content provider integrations

Reference docs:

- [../plugin-system.md](../plugin-system.md)
- [../PLUGIN_MARKETPLACE_ARCHITECTURE.md](../PLUGIN_MARKETPLACE_ARCHITECTURE.md)

## Theme Model

Themes are token-driven with Win32-compatible application in host runtime.

Reference docs:

- [../themes.md](../themes.md)
- [../THEME_SYSTEM_DESIGN.md](../THEME_SYSTEM_DESIGN.md)
- [../THEME_CONTRACT.md](../THEME_CONTRACT.md)
- [../PUBLIC_THEME_AUTHORING.md](../PUBLIC_THEME_AUTHORING.md)

## Integration Guidelines

- Keep plugin defaults conservative.
- Validate external package inputs before apply.
- Use fallback paths for token/theme resolution.
- Gate risky actions behind explicit user action.

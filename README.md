# Claude Plugins

A collection of plugins for [Claude Code](https://claude.com/claude-code), published by **Electric Shepherds** as a plugin marketplace.

## Installation

Add this repository as a plugin marketplace from inside Claude Code:

```
/plugin marketplace add electric-shepherds/claude-plugins
```

Then browse and install plugins:

```
/plugin
```

Or install one directly:

```
/plugin install <plugin-name>@electric-shepherds
```

## Available plugins

_No plugins yet. Plugins will be listed here as they are added._

| Plugin | Description |
| ------ | ----------- |
|        |             |

## Repository layout

```
.claude-plugin/
  marketplace.json        # Marketplace manifest listing every plugin
plugins/
  <plugin-name>/
    .claude-plugin/
      plugin.json         # Plugin manifest (name, version, description)
    commands/             # Slash commands (Markdown)
    agents/               # Subagents (Markdown)
    skills/               # Skills (one folder per skill with SKILL.md)
    hooks/                # Hook configuration
    README.md             # Plugin-specific docs
```

A plugin only needs the parts it uses.

## Adding a plugin

1. Create `plugins/<plugin-name>/` with a `.claude-plugin/plugin.json` manifest.
2. Add the plugin's commands, agents, skills or hooks.
3. Register it in `.claude-plugin/marketplace.json`.
4. Test it locally:
   ```
   /plugin marketplace add ./path/to/claude-plugins
   /plugin install <plugin-name>@electric-shepherds
   ```
5. Add it to the **Available plugins** table above.

## License

[MIT](LICENSE) © 2026 Vladyslav Boridko

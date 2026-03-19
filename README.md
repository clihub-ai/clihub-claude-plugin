# clihub — Claude Code Plugin

A Claude Code plugin that gives your agent access to **100+ CLI tools** via [CliHub](https://clihub.net).

## What it does

Adds the `/clihub` slash command to Claude Code. Your agent can:

- **Discover** the right CLI tool for any task (`/clihub resize images`)
- **Install** tools by name (`/clihub jq`)
- **Browse** the full catalog of 100+ tools across 17 categories

## Install

Add this plugin to your Claude Code settings:

```json
{
  "plugins": ["https://github.com/clihub-ai/clihub-claude-plugin"]
}
```

Or clone locally:

```bash
git clone https://github.com/clihub-ai/clihub-claude-plugin.git ~/.claude/plugins/clihub
```

## Usage

```
/clihub jq                    # Install jq
/clihub resize images         # Find and install the right tool
/clihub                       # Browse available categories
```

The plugin auto-installs `clihub` via pip if not already present.

## How it works

1. Agent reads the CliHub catalog (104 tools with descriptions + agent hints)
2. Agent picks the best tool for the task
3. Agent installs it via `clihub install --json`
4. Tool is ready to use immediately

Two calls. Zero configuration.

## License

MIT

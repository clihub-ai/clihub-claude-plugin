---
name: clihub
description: "Discover, install, and manage CLI tools. Use when the user needs a CLI tool that isn't installed, wants to find the right tool for a task, or needs to check what tools are available. Automatically installs clihub if not present."
user-invocable: true
allowed-tools: Bash(clihub *, pip install clihub-ai, which clihub)
argument-hint: "[task or tool name]"
---

# CliHub — CLI Tool Discovery & Installation for Agents

You have access to **clihub**, a CLI tool registry with 100+ tools. Use it to find and install the right CLI tool for any task.

## Setup

First, check if clihub is installed. If not, install it:

```bash
which clihub || pip install clihub-ai
```

## How to Use

**Your workflow is always 2 steps:**

### Step 1: Find the right tool

If the user asked for a specific tool by name, skip to Step 2.

If the user described a task (e.g. "resize images", "process JSON"), get the full catalog and pick the best tool:

```bash
clihub list --json
```

Read the `description` and `agent_hints.when_to_use` fields to pick the right tool for the task. Do NOT use `clihub search` — you are smarter than fuzzy search. Read the catalog and decide.

### Step 2: Install it

```bash
clihub install <tool-name> --json
```

If already installed, it will say so. If not, it installs via the best available package manager (brew, pip, npm, cargo).

## Other Useful Commands

```bash
# Get detailed info about a tool (metadata + help text)
clihub info <tool-name> --json

# Check what's already installed
clihub list --installed --json

# Filter by category
clihub list --category data --json

# Check available package managers
clihub doctor --json
```

## Rules

- **Always use `--json`** for structured output you can parse
- Errors go to stderr as `{"status": "error", "message": "..."}`
- Exit codes: `0` = success, `1` = error, `2` = not found
- If the user passes arguments (`$ARGUMENTS`), treat them as either a tool name or a task description
- After installing a tool, show the user a quick example of how to use it (from `agent_hints.example_usage`)

## Handle Arguments

If `$ARGUMENTS` is provided:
1. If it looks like a tool name (single word, no spaces): `clihub install $ARGUMENTS --json`
2. If it looks like a task description: `clihub list --json`, then pick the best match and install it
3. If empty: show available categories with `clihub list --json | jq '[.[].categories[]] | unique'`

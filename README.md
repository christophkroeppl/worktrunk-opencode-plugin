# Worktrunk OpenCode Plugin

This plugin provides seamless integration between **OpenCode** (or **Kilo Code**) and [Worktrunk](https://worktrunk.dev/), the ultimate Git worktree manager for AI agents.

## Features

- **Status Markers**: Reflects AI activity in `wt list` with markers like `🤖` (active) and `💬` (idle).
- **Context Injection**: Injects current worktree path and branch into the agent's prompt.
- **Autonomous Management**: Provides the agent with tools like `wt_create`, `wt_switch`, and `wt_merge`.

## Installation

### Local Install
Clone this repository into your plugins directory:
```bash
git clone https://github.com/nkia-christoph/worktrunk-opencode-plugin ~/.config/opencode/plugins/worktrunk
```

## Configuration

The plugin uses the `wt` CLI. Ensure it is installed and available in your `PATH`.

```bash
curl -fsSL https://worktrunk.dev/install.sh | sh
```

## Development

Powered by **Bun**.
```bash
bun install
```

# pi-claude-bridge

[![npm version](https://img.shields.io/npm/v/pi-claude-bridge)](https://www.npmjs.com/package/pi-claude-bridge)

Pi extension that integrates Claude Code via the [Agent SDK](https://github.com/anthropics/claude-agent-sdk-typescript).

> Built on [claude-agent-sdk-pi](https://github.com/prateekmedia/claude-agent-sdk-pi) by Prateek Sunal — the provider skeleton, tool name mapping, and settings loading originate from that project. The upstream [elidickinson/pi-claude-bridge](https://github.com/elidickinson/pi-claude-bridge) adds streaming, MCP tool bridging, custom pi tool bridging, session resume/persistence, context sync, thinking support, skills forwarding, and the AskClaude tool.
>
> **This fork ([Lennix/pi-claude-bridge](https://github.com/Lennix/pi-claude-bridge))** layers on: a custom `systemPromptFile` option for slim base prompts, a 200K context cap that matches what Max/Pro subscriptions actually serve, and exposure of CC built-in tools (WebFetch, WebSearch, LSP, Skill) inside bridge sessions. See [What this fork adds](#what-this-fork-adds).

1. **Provider** — Use Opus/Sonnet/Haiku as models in pi, with all tool calls flowing through pi's TUI
2. **AskClaude tool** — Delegate tasks or questions to Claude Code when using another provider

Uses your Claude Max/Pro subscription. I believe this is compliant with Anthropic's terms because only the real Claude Code is touching the API and it's to enable [local development](https://x.com/trq212/status/2024212380142752025) not to steal API calls for some other commerical purpose. That said, obviously this extension is not endorsed or supported by Anthropic.
<p>
<a href="assets/claude-bridge1.png"><img src="assets/claude-bridge1.png" width="49%"></a>&nbsp;
<a href="assets/claude-bridge2.png"><img src="assets/claude-bridge2.png" width="49%"></a>
</p>

## Install

This fork isn't published to npm. Install from source:

```sh
git clone https://github.com/Lennix/pi-claude-bridge.git
cd pi-claude-bridge
npm install
pi install path:.
```

The upstream package is also available via `pi install npm:pi-claude-bridge`, but it won't include the fork additions below.

## What this fork adds

Four changes on top of upstream `0.4.0`:

1. **`provider.systemPromptFile`** — point at a Markdown file used as the *base* system prompt instead of Claude Code's ~6k preset. AGENTS.md and skills still layer on top when `appendSystemPrompt: true` (default). Falls back to the preset with a warning if the file is missing. On simple tasks the prompt-side baseline drops from ~17.7k → ~6.3k cacheWrite tokens. See [Using a custom system prompt](#using-a-custom-system-prompt).
2. **200K context cap** — `contextWindow` is clamped to 200K because Max/Pro subscriptions don't get the 1M API tier. Keeps pi's footer + compaction thresholds honest.
3. **CC built-in tools available** — the inner claude can now invoke `WebFetch`, `WebSearch`, `LSP`, and `Skill` (file/bash ops still route through pi's MCP versions). Useful for grounded answers and code intelligence inside bridge sessions.
4. **`bench.sh` / `edit-test.sh`** — benchmark harness for measuring the prompt-token win from `systemPromptFile`. See [Benchmarking](#benchmarking).

### Using a custom system prompt

Drop `lean-prompt.md` (or any prompt file you prefer) somewhere on disk, then point at it via project or global config:

```json
{
  "provider": {
    "systemPromptFile": "./prompts/lean.md",
    "appendSystemPrompt": true
  }
}
```

- Relative paths resolve against pi's current working directory at startup.
- `appendSystemPrompt: true` (default) still appends pi's AGENTS.md + skills on top of your custom base. Set to `false` for a pure custom prompt with no automatic additions.
- A bundled `lean-prompt.md` ships in the repo as a reasonable starting point — caveman-style output rules + minimum read-before-edit / parallel-tool-calls guidance.

### Benchmarking

`./bench.sh "your task"` runs the same task in two cwds — a baseline (CC preset) and a configured one (`.pi/claude-bridge.json` → `lean-prompt.md`) — and prints token usage extracted from the bridge log:

```sh
CLAUDE_BRIDGE_DEBUG=1 ./bench.sh "Summarize README.md in one sentence."
```

`./edit-test.sh` stress-tests the lean prompt on an edit task (file with known typos), verifying the slimmer prompt still respects read-before-write.

## Provider

Use `/model` to select `claude-bridge/claude-opus-4-7`, `claude-bridge/claude-opus-4-6`, `claude-bridge/claude-sonnet-4-6`, or `claude-bridge/claude-haiku-4-5`.

Behind the scenes, pi's tools are bridged to Claude Code but it should all work like normal in pi. Bash commands get a 120-second default timeout (matching Claude Code's default) since pi's bash has no timeout by default. Skills in pi are copied over to Claude Code's system prompt so should work as they would with any other pi provider.

## AskClaude Tool

Available when using any non-claude-bridge provider. Pi's LLM can delegate tasks to Claude Code and wait for it to answer a question or perform a task. Examples of how to use:

- "Ask Claude to plan a fix"
- "If you get stuck, ask claude for help"
- "Ask claude to review the plan in @foo.md, implement it, then ask an isolated=true claude to review the implementation"
- "Ask claude to poke holes in this theory"
- "Find all the places in the codebase that handle auth"

You could also create skills or add something to AGENTS.md to e.g. "Always call Ask Claude to review complicated feature implementations before considering the task complete."

### Parameters

- **`prompt`** — the question or task for Claude Code
- **`mode`** — `read` (default, read files and search/fetch on web), `none`, or `full` (read+write+bash, disable this mode with `allowFullMode: false` in config)
- **`model`** — `opus` (default), `sonnet`, `haiku`, or a full model ID
- **`thinking`** — effort level: `off`, `minimal`, `low`, `medium`, `high`, `xhigh`
- **`isolated`** — when `true`, Claude gets a clean session with no conversation history (default: `false`)

## Configuration

Config: `~/.pi/agent/claude-bridge.json` (global) or `.pi/claude-bridge.json` (project; merged over global).

```json
{
  "askClaude": {
    "enabled": true,
    "allowFullMode": true,
    "defaultIsolated": false,
    "description": "Custom tool description override"
  },
  "provider": {
    "strictMcpConfig": true,
    "pathToClaudeCodeExecutable": "/home/you/.nix-profile/bin/claude"
  }
}
```

`askClaude`:
- `enabled` — register the AskClaude tool (default `true`)
- `name`, `label`, `description` — overrides for the tool's pi-side name, TUI label, and description
- `defaultMode` — `"read"` (default), `"none"`, or `"full"`
- `defaultIsolated` — start each call in a fresh session (default `false`)
- `allowFullMode` — allow `mode: "full"`; set `false` to lock it out
- `appendSkills` — forward pi's skills block into the system prompt (default `true`)

`provider` (low-level SDK plumbing, most users can ignore):
- `appendSystemPrompt` — append pi's AGENTS.md and skills (default `true`)
- `systemPromptFile` *(fork)* — path to a Markdown file used as the base system prompt instead of CC's preset. See [Using a custom system prompt](#using-a-custom-system-prompt).
- `settingSources` — CC filesystem settings to load; only applied when `appendSystemPrompt: false`
- `strictMcpConfig` — block MCP servers from `~/.claude.json` / `.mcp.json` (default `true`). Cloud MCP (Gmail/Drive via claude.ai OAuth) is always blocked.
- `pathToClaudeCodeExecutable` — path to the `claude` binary. Required on **NixOS** (and other non-FHS systems) where the SDK's bundled musl/glibc binaries can't run. Set to your Nix-installed binary, e.g. `"/home/you/.nix-profile/bin/claude"`.

## Tests

`npm run test:unit` for offline tests (`tests/unit-*.mjs`: queue, import, skills). 

`npm test` for the full suite, which adds integration tests that hit APIs (`tests/int-*.{sh,mjs}`: smoke, multi-turn, cache, session-resume, session-rebuild, tool-message). Set `CLAUDE_BRIDGE_TESTING_ALT_MODEL` in `.env.test` for the alt-provider smoke test (e.g. `openrouter/z-ai/glm-4.7-flash`).

## Debugging

Set `CLAUDE_BRIDGE_DEBUG=1` to enable debug output:

- **Bridge log** at `~/.pi/agent/claude-bridge.log` — every provider call, session sync decision, tool result delivery, and CC's stderr. Override location with `CLAUDE_BRIDGE_DEBUG_PATH`.
- **Per-query Claude Code CLI logs** at `~/.pi/agent/cc-cli-logs/<timestamp>-<tag>-<seq>.log` — the CC subprocess's own debug stream, one file per `query()` call. Tags are `provider` (main turn), `continuation` (steer replay), or `askclaude` (sub-delegation). Useful when a resume fails or CC misbehaves internally — shows the CLI's own view of session loading, API requests, and tool calls.

When filing a bug about a session-resume failure (e.g. "No conversation found"), the most useful attachments are the `syncResult:` lines from the bridge log plus the matching `cc-cli-logs/` file for the failing query.

## Maintenance

After a Claude Code release, review `MODE_DISALLOWED_TOOLS` in `src/index.ts` — it gates which CC tools the AskClaude subagent may invoke per mode (`read` / `full` / `none`). Add new agentic tools (PlanMode, Task spawning, etc.) to the appropriate mode lists if they shouldn't be available to subagents.

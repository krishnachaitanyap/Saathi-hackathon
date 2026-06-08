# 03 · Agents & chat modes

The "agents" used to build Saathi, what each is for, and when to reach for it.

## Copilot surfaces (modes)
| Surface | What it is | Use it for |
|---|---|---|
| **Inline completions** | Ghost-text suggestions as you type | Small local edits, boilerplate |
| **Ask** | Q&A chat, no edits | Explaining code, planning |
| **Edit** | Multi-file edits you review hunk-by-hunk | Targeted refactors, contained features |
| **Agent** | Autonomous in-IDE: edits files, runs commands, uses MCP tools | "Build this feature end-to-end" |
| **Coding agent (cloud)** | Works a GitHub issue in its own runner → opens a PR | Well-scoped, hand-off-able tasks |
| **Copilot CLI** | Terminal agent (reads `AGENTS.md` / instructions) | Quick local automation |

## Custom chat mode
**`Saathi Builder`** (`.github/chatmodes/saathi-builder.chatmode.md`) — the default for feature work.
Encodes: build-over-ask, India-commerce context, keyless-first, server-authoritative + persisted,
trilingual, verify-don't-assert, and the Plan→model→API→UI→i18n→verify→log loop. It pre-selects the
tool set (codebase/search/editFiles/runCommands/runTests/fetch/githubRepo) and a model.

> Add more modes as needed, e.g. a read-only **"Reviewer"** mode (no `editFiles`) for code review, or a
> **"Docs"** mode for the knowledge base. Keep each mode's tool list minimal.

## Prompt files (task recipes)
| Prompt | Mode | Purpose |
|---|---|---|
| `/add-feature` | agent | Add a feature end-to-end with the house workflow |
| `/fix-voice-command` | agent | Diagnose & fix a misparsed command + regression matrix |
| `/log-copilot-session` | ask | Generate a session-log entry from the chat |

## How they compose
1. **Chat mode** sets persona + tools + model.
2. **Instruction files** inject the always-on rules (repo-wide + path-scoped).
3. **Prompt file** supplies the step-by-step recipe for the specific task.
4. **MCP tools** (see [04](04-tools-and-mcp.md)) give the agent real capabilities (repo, browser, fetch).

## Choosing the right one
- Tiny tweak → inline / Edit.
- Cross-cutting feature with verification → **Agent + `/add-feature` + Saathi Builder**.
- Parser bug → **Agent + `/fix-voice-command`**.
- Independent, well-specified chunk you can review later → **cloud coding agent** (assign an issue).

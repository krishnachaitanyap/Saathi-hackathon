# Saathi — Hackathon Build Log & Copilot Workspace

> **Saathi** (साथी / సాథి — "companion") is a **voice-first commerce platform for Indian kirana (corner) shops**.
> A shopkeeper speaks for ~60 seconds in **Hindi, Telugu or English** and gets a live online storefront —
> WhatsApp ordering, UPI + Cash-on-Delivery + card payments, credit ledger (khata), inventory,
> a manage-by-voice dashboard, structured delivery addresses, and a serviceable-area geo-fence.

This directory is the **GitHub Copilot operating manual + build journal** for the project. It exists so that:

1. **Copilot can iteratively develop Saathi** with the right context, guardrails, tools and prompts.
2. **We can log every Copilot session** (prompts, agents, models, tools, outcomes) for the hackathon submission.
3. **Judges can see *how* the tool was built** — the practices, environment, agents and workflow — not just the result.

---

## How this folder is organised

```
Saathi-hackathon/
├── README.md                      ← you are here
├── AGENTS.md                      ← agent instructions (read by Copilot coding agent & others)
├── .github/
│   ├── copilot-instructions.md    ← repo-wide custom instructions (read on every Copilot request)
│   ├── instructions/              ← path-scoped instructions (applyTo globs)
│   ├── prompts/                   ← reusable /slash prompt files
│   ├── chatmodes/                 ← custom Copilot chat modes (personas + tool sets)
│   └── workflows/
│       └── copilot-setup-steps.yml ← preinstalls deps for the Copilot coding agent runner
├── .vscode/
│   └── mcp.json                   ← MCP servers exposed to Copilot in the IDE
├── docs/                          ← project + Copilot knowledge base
│   ├── 00-project-overview.md
│   ├── 01-copilot-environment-setup.md
│   ├── 02-copilot-practices.md
│   ├── 03-agents-and-chatmodes.md
│   ├── 04-tools-and-mcp.md
│   ├── 05-architecture.md
│   └── 06-backlog.md              ← prioritised, Copilot-ready work items
└── session-logs/
    ├── _TEMPLATE.md               ← copy this for every new Copilot session
    └── NN-*.md                    ← one file per build phase / session
```

> **Where does the actual app live?** The Next.js application is in `../maata_src/maata/`.
> When wiring these files into the real repo, copy `.github/`, `.vscode/` and `AGENTS.md` to the
> **repository root** so Copilot picks them up automatically.

---

## Quick start for a Copilot session

1. Open the repo in **VS Code** with the **GitHub Copilot** + **Copilot Chat** extensions (see [docs/01](docs/01-copilot-environment-setup.md)).
2. Pick a **chat mode** (e.g. `Saathi Builder`) — it loads the right persona, tools and model.
3. Run a **prompt file** (e.g. `/add-feature`, `/fix-voice-command`) or describe the task in Agent mode.
4. When done, run **`/log-copilot-session`** (or copy `session-logs/_TEMPLATE.md`) and fill in what happened.
5. Commit the session log alongside the code change.

## Hackathon checklist

- [x] Repo-wide Copilot instructions (`.github/copilot-instructions.md`)
- [x] Path-scoped instructions for Next.js, i18n and the voice parser
- [x] Reusable prompt files for the most common tasks
- [x] A custom chat mode (`Saathi Builder`)
- [x] Coding-agent environment setup (`copilot-setup-steps.yml`)
- [x] MCP tool configuration (`.vscode/mcp.json`)
- [x] Architecture + practices knowledge base (`docs/`)
- [x] Session-log template + backfilled build history (`session-logs/`)
- [ ] One session log per *future* Copilot session (fill as you go)

See [docs/00-project-overview.md](docs/00-project-overview.md) for the pitch and [docs/06-backlog.md](docs/06-backlog.md) for what to build next.

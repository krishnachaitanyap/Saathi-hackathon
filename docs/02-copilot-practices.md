# 02 · Copilot practices

The working agreement for building Saathi with Copilot. These are the habits that kept the build fast
*and* trustworthy.

## Layered context (so Copilot always knows the rules)
1. **`.github/copilot-instructions.md`** — repo-wide rules, read on every request.
2. **`.github/instructions/*.instructions.md`** — auto-applied by file glob (Next.js, i18n, parser).
3. **`AGENTS.md`** — for the autonomous coding agent / CLI.
4. **Prompt files** — task recipes invoked as `/add-feature`, `/fix-voice-command`, `/log-copilot-session`.
5. **Chat mode** — `Saathi Builder` sets the persona, tool set and model.

Keep each layer short and non-duplicative. Stable rules go high (instructions); task steps go in prompts.

## The build loop we follow every time
**Plan → data/model → API (server-validated) → UI → i18n → verify → log.**
Show the diff at each step; keep diffs small; prefer editing existing files.

## Prompting that worked
- **State the trade-off, make the call.** Ask Copilot to pick an opinionated default and explain the
  trade-off rather than asking you a question — reserve questions for real forks (e.g. provider choice).
- **Name the file and the pattern.** "Follow the provider-ladder pattern in `lib/payments/razorpay.ts`"
  beats a vague description.
- **Demand verification.** Always end with "run `tsc` and `curl` the endpoint; report what's verified."
- **Regression-gate the parser.** Any `command.ts` change must re-run the en/hi/te command matrix.
- **One concern per session.** Smaller scopes = cleaner diffs = better logs.

## Verification discipline (non-negotiable)
- `npx tsc --noEmit` is the gate. Stale `.next/types/* 2.ts` iCloud copies? delete and re-run.
- Exercise APIs with `curl`; drive the UI (or Playwright MCP) and **screenshot**.
- Distinguish **verified** vs **assumed** in every summary. Never claim untested success.

## Honesty & guardrails
- Flag **demo-grade** shortcuts (file persistence, in-memory secrets, demo auth) and the production
  upgrade path — in code comments *and* the session log.
- Keyless-first: the demo must run with zero keys.
- No secret ever in chat, code or logs.

## Logging every session (for the hackathon)
After each session run `/log-copilot-session` (or copy `session-logs/_TEMPLATE.md`) and capture:
mode/model/tools, prompts, files changed, verification results, decisions, and an honest
"what worked / what didn't with Copilot." Commit the log with the code.

## When to use which Copilot surface
- **Inline completions** — small, local edits.
- **Edit mode** — multi-file change you want to review hunk-by-hunk.
- **Agent mode** — "build this feature" across files with tool use + commands.
- **Coding agent (cloud)** — well-scoped issues you can hand off and review as a PR.

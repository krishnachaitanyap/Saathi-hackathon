# 01 · Copilot environment setup

How to set up a machine to develop Saathi with GitHub Copilot, end to end.

## 1. Prerequisites
- **Node.js 20+** and npm.
- **VS Code** (latest).
- A **GitHub Copilot** subscription with **Copilot Chat** enabled (Agent mode requires a recent build).
- Git, and access to the Saathi repository.

## 2. VS Code extensions
- `GitHub.copilot` — inline completions.
- `GitHub.copilot-chat` — Chat, Edit, Agent modes, prompt files, chat modes, MCP.

## 3. Wire up the Copilot config files
Copy these to the **repository root** (Copilot discovers them there automatically):
- `AGENTS.md`
- `.github/copilot-instructions.md`
- `.github/instructions/*.instructions.md`
- `.github/prompts/*.prompt.md`
- `.github/chatmodes/*.chatmode.md`
- `.github/workflows/copilot-setup-steps.yml`
- `.vscode/mcp.json`

> They currently live under `Saathi-hackathon/` for review. In VS Code, enable
> `chat.promptFiles` and (if needed) point `chat.instructionsFilesLocations` / `chat.modeFilesLocations`
> at the right folders, or just place the files at the repo root.

## 4. Enable the pieces in VS Code settings
```jsonc
{
  "chat.promptFiles": true,
  "github.copilot.chat.codeGeneration.useInstructionFiles": true,
  "chat.agent.enabled": true,
  "chat.mcp.discovery.enabled": true
}
```

## 5. Run the app
```bash
cd maata_src/maata
npm install
npm run dev          # http://localhost:3000
npx tsc --noEmit     # the typecheck gate — keep green
```

## 6. Optional API keys (keyless-first — all optional)
Create `maata_src/maata/.env` only if you want the real providers; the demo runs without them.
```dotenv
# Voice (Sarvam AI) — STT/TTS in en-IN/hi-IN/te-IN
SARVAM_API_KEY=

# Per-merchant payments (Razorpay) — links + webhook reconciliation
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
RAZORPAY_WEBHOOK_SECRET=

# Address autocomplete (Mappls / MapmyIndia) — else keyless OpenStreetMap fallback
MAPPLS_CLIENT_ID=
MAPPLS_CLIENT_SECRET=

# LLM command parsing (optional) — else heuristic-only parser
# GITHUB_TOKEN= / OPENAI_API_KEY=
```
**Never** paste secrets into chat or commit `.env`. Add them to the file and tell Copilot "done".

## 7. Copilot coding agent (cloud, autonomous)
- `.github/workflows/copilot-setup-steps.yml` pre-installs deps + typechecks in the agent's runner.
- Configure MCP for the cloud agent in **repo Settings → Copilot → Coding agent** (GitHub + Playwright
  are available by default). Assign the agent an issue and review its PR.

## 8. Verify the setup
- Open Copilot Chat → switch to the **Saathi Builder** chat mode.
- Run `/add-feature` with a tiny task; confirm it edits files and runs `tsc`.
- Confirm MCP servers show as connected in the Chat tools picker.

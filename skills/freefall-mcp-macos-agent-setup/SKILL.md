---
name: freefall-mcp-macos-agent-setup
description: Step-by-step verified setup guide to connect Antigravity, Claude Code, Codex, or Cursor to macOS via walidboulanouar/freefall MCP—including isolated build, macOS permission hygiene, LM Studio (:1234) Local-mode routing fix, 9-tool MCP verification, and safe dry-run / agent-brain operation.
license: MIT
upstream_projects:
  - https://github.com/walidboulanouar/freefall (MIT open-source alternative to OpenAI Skydive with native macOS app & MCP server)
  - https://github.com/rhinorescuejason-cpu/video-qc-mcp (MIT Glama A-rated Video QC MCP for recorded screen demos)
source: https://shortscutai.com/skills/freefall-mcp-macos-agent-setup
---

# Antigravity / Claude Code + Freefall MCP macOS Screen Control Setup

Follow this verified, safety-first runbook when a user wants **Antigravity, Claude Code, Codex, or Cursor** to observe and safely operate their macOS desktop via **[`walidboulanouar/freefall`](https://github.com/walidboulanouar/freefall)** (the MIT open-source voice & screen agent alternative to OpenAI Skydive).

> **Prerequisites (macOS only):** macOS 14+, Apple Silicon or Intel Mac, Xcode Command Line Tools (`xcode-select --install`, Swift 6+), and Python 3.11+ (or `uv`).

---

## Core Architecture: Why Two Channels Matter
Before starting, make sure the user understands the two distinct execution modes:

1. **Agent-as-Brain (`freefall_observe` + `freefall_act`) — Recommended & Free:**
   - Your coding agent (**Antigravity / Claude Code / Codex**) inspects the screenshot returned by `freefall_observe`, plans the exact coordinates/actions using its own frontier reasoning, and sends deterministic commands through `freefall_act`.
   - **Zero extra API cost and zero dependency on a local 9B model**—Freefall acts purely as your agent's eyes, hands, and safety gate.
2. **Freefall-as-Brain (`freefall_run_task` or push-to-talk `⌃Space`):**
   - Hands a natural-language goal to Freefall's own configured planner (local LM Studio/Ollama VLM or a cloud API key).

Freefall's MCP server automatically bridges over a local Unix socket (`port 8765`) to the running `Freefall.app` menu-bar app, inheriting all safety gates, Privacy masking, and `Esc x2` emergency stop.

---

## Step 1: Clone & Build in an Isolated Folder (Do Not Pollute Work Repos)
Never clone Freefall inside an active application repo. Keep its `.venv` and `Freefall.app` self-contained:

```bash
mkdir -p ~/Projects
git clone --depth 1 https://github.com/walidboulanouar/freefall ~/Projects/freefall
cd ~/Projects/freefall

# Build both the pinned Python brain (.venv) and native SwiftUI Freefall.app (~30-60s)
make app

# Run environment diagnostics (never clicks or captures without permissions)
make doctor
```

**Important Ad-Hoc Signing Tip:** Do **not** drag `app/build/Freefall.app` to `/Applications` or rebuild carelessly after granting macOS permissions—ad-hoc signed builds lose macOS TCC permissions when moved or rebuilt. Launch it in place:
```bash
open ~/Projects/freefall/app/build/Freefall.app
```
*(For frequent rebuilds, use `make app-stable` with a local signing identity.)*

---

## Step 2: Optional 100% Offline LM Studio Fix (Bypassing the Ollama `:11434` Trap)
In `Freefall.app`'s GUI, picking **Provider = Local** maps internally to `vendor = ollama` (`http://localhost:11434/v1`). If you run **LM Studio** (`http://localhost:1234/v1`) instead of Ollama, clicking `Local` in the app will fail with `error` unless you add a 6-line user config.

First confirm which vision models LM Studio is serving:
```bash
curl --noproxy 127.0.0.1 -s http://127.0.0.1:1234/v1/models
```
Then create `~/.config/freefall/config.toml` (replace `qwen/qwen3.5-9b` with any local VLM loaded in LM Studio, such as `mistralai/mistral-small-3.2`):
```toml
provider = "lmstudio:qwen/qwen3.5-9b"
decider = "local"

[base_urls]
ollama = "http://localhost:1234/v1"
lmstudio = "http://localhost:1234/v1"
```
After saving `config.toml`, **quit and relaunch `Freefall.app`** so the brain picks up the LM Studio loopback URL. Keep **Provider = Local** in the GUI.

---

## Step 3: Complete Onboarding & Mandatory Safety Settings
1. Launch `open ~/Projects/freefall/app/build/Freefall.app` and walk through the 7-step onboarding wizard.
   - Grant macOS permissions **only to `Freefall.app`** (not globally to your terminal unless needed): **Screen Recording**, **Accessibility**, and **Microphone**.
2. Open **Freefall Settings** and enforce this safety baseline:
   - **Safety → Ask before sending, deleting, paying or entering a password:** **ON**
   - **Safety → Allow Drive mode:** **OFF** initially (test in `dry-run` or `background` first; only enable `Drive` when you intentionally want real pointer control).
   - **Privacy → Let the model see Freefall:** **OFF** (hides Freefall's own buddy/popover from captured frames so they do not confuse the model).
   - **Privacy → Share:** Use **Private mode (single app)** whenever using any cloud model (Gemini / OpenAI / Anthropic / OpenRouter) so sensitive tabs, mail, and financial apps are masked black. Whole screen is fine when running 100% locally via LM Studio/Ollama.
   - **Emergency Stop:** Memorize **press `Esc` twice within 1 second**—immediately aborts any task and releases held keys.

---

## Step 4: Register Freefall MCP (9 Tools) in Your AI Coding Agent

### Option A: Antigravity (`~/.gemini/config/mcp_config.json`)
Replace `<ABSOLUTE_HOME>` with your real home directory (e.g., `/Users/yourname`):
```json
{
  "mcpServers": {
    "freefall": {
      "command": "<ABSOLUTE_HOME>/Projects/freefall/.venv/bin/freefall",
      "args": ["mcp"]
    }
  }
}
```
Reload MCP servers in Antigravity (`...` → **MCP Servers** → Refresh) or open a fresh session.

### Option B: Claude Code
```bash
claude mcp add freefall -- ~/Projects/freefall/.venv/bin/freefall mcp
```

### Option C: Codex (`~/.codex/config.toml`)
```toml
[mcp_servers.freefall]
command = "<ABSOLUTE_HOME>/Projects/freefall/.venv/bin/freefall"
args = ["mcp"]
```

### Option D: Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "freefall": {
      "command": "<ABSOLUTE_HOME>/Projects/freefall/.venv/bin/freefall",
      "args": ["mcp"]
    }
  }
}
```

---

## Step 5: Verify All 9 MCP Tools & Run a Zero-Risk Dry-Run Test
Confirm the stdio MCP handshake exposes all 9 tools (`freefall_observe`, `freefall_run_task`, `freefall_task_status`, `freefall_tasks`, `freefall_act`, `freefall_point`, `freefall_decide`, `freefall_stop`, `freefall_set_mode`):

```bash
~/Projects/freefall/.venv/bin/python -c '
import subprocess, json
p = subprocess.Popen(["'"$HOME"'/Projects/freefall/.venv/bin/freefall", "mcp"], stdin=subprocess.PIPE, stdout=subprocess.PIPE, text=True)
p.stdin.write(json.dumps({"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"check","version":"1.0"}}})+"\n")
p.stdin.write(json.dumps({"jsonrpc":"2.0","method":"notifications/initialized"})+"\n")
p.stdin.write(json.dumps({"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}})+"\n")
p.stdin.flush()
print(p.stdout.readline()[:120])
tools = json.loads(p.stdout.readline())["result"]["tools"]
print("TOOLS:", len(tools), [t["name"] for t in tools])
p.terminate()
'
```

### Live Smoke Test Sequence (Safe, Zero Real Clicks)
Once `Freefall.app` shows **`Brain: ● Connected`** (`ws://127.0.0.1:8765/v1/session`):
1. Call `freefall_tasks()` → returns `[]` (confirms live Unix socket bridge to `Freefall.app`).
2. Call `freefall_observe()` → returns live `seq`, `mode: "dry-run"`, and latest JPEG frame.
3. Call `freefall_run_task(mode="dry-run", text="Show where the search bar is without clicking")` → verify `task_id` starts and inspect `~/Library/Application Support/Freefall/history.json` (`see` ms, `think` ms, `ok: true`).
4. Always call `freefall_stop()` when finished with a test so local VLMs do not keep looping in the background.

## Troubleshooting Quick Reference
- **`mode unavailable on this client`**: You requested `guide` or `drive` while the app is locked to `dry-run` or `Allow Drive mode` is OFF. Switch modes inside `Freefall.app` first (by design, only the app can grant `drive`).
- **Tasks immediately stop with `notes: ["error"]` on Local mode**: Verify `~/.config/freefall/config.toml` points `ollama` to `http://localhost:1234/v1` (if using LM Studio), verify LM Studio Server is running, and restart `Freefall.app`.
- **Local 9B VLM feels slow (~6–7s/step)**: Either let your frontier coding agent drive directly via `freefall_observe` + `freefall_act`, or configure a fast cloud VLM (e.g., `gemini-3.1-flash-lite`) inside `Freefall.app` with **Private mode** enabled.

## Related Video & Creator Workflows
- **Full comparison (Freefall vs OpenAI Skydive for creators):** https://shortscutai.com/compare/freefall-vs-openai-skydive-for-video-creators
- **Turn Freefall walkthrough recordings into 9:16 Shorts:** https://shortscutai.com/skills/freefall-skydive-screen-tutorial-to-shorts
- **All 6 Glama A-rated MIT Video MCP Servers:** https://shortscutai.com/open-source

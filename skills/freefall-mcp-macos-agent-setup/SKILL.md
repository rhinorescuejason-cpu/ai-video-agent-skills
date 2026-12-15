---
name: freefall-mcp-macos-agent-setup
description: Cross-platform (macOS 14+ & Windows 10/11) verified setup runbook to give Antigravity, Cherry Studio, ChatWise, Claude Desktop, Cursor, Windsurf, Cline, Claude Code, or Codex Computer Use via walidboulanouar/freefall MCP—supporting Kimi, Qwen-VL, GLM-4V, DeepSeek Hybrid dual-brain, LM Studio (:1234), Ollama, and cloud VLMs.
license: MIT
upstream_projects:
  - https://github.com/walidboulanouar/freefall (MIT open-source alternative to OpenAI Skydive with macOS app, Windows Win32 CLI & MCP server)
  - https://github.com/rhinorescuejason-cpu/freefall-anywhere (MIT zero-dependency 12-model x 9-client x macOS/Windows configurator & vision probe)
  - https://github.com/rhinorescuejason-cpu/video-qc-mcp (MIT Glama A-rated Video QC MCP for recorded screen demos)
source: https://shortscutai.com/skills/freefall-mcp-macos-agent-setup
---

# Universal Freefall MCP Computer Use Setup (macOS + Windows · Any Model · 9 Chat Clients)

Follow this verified, safety-first runbook when a user wants to give **any desktop AI chat client** (**Antigravity, Cherry Studio, ChatWise, Claude Desktop, Cursor, Windsurf, Cline/Roo Code, Claude Code, or Codex**) real **Computer Use** (screen observation + guarded mouse/keyboard control) on **macOS 14+ or Windows 10/11** using **[`walidboulanouar/freefall`](https://github.com/walidboulanouar/freefall)** and **[`freefall-anywhere`](https://github.com/rhinorescuejason-cpu/freefall-anywhere)**.

---

## Core Architecture: Two Ways Any Model Gains Computer Use
1. **Mode A — Multimodal Chat Client as Brain (`freefall_observe` + `freefall_act`, Zero Extra Model Spend):**
   - Your frontier multimodal chat client (Antigravity, Claude Desktop, Cursor, Cherry Studio with Gemini/Claude/GPT/Kimi/Qwen-VL) reads the screenshot from `freefall_observe`, plans actions directly, and sends deterministic commands through `freefall_act`.
   - Freefall acts purely as eyes, hands, and the safety gate—no secondary API call required.
2. **Mode B — Text-Only DeepSeek Hybrid Dual-Brain (`freefall_run_task` / `freefall_decide`):**
   - Pure text models like **DeepSeek-R1 / DeepSeek-V3** cannot ingest raw screenshots directly.
   - Run **DeepSeek** inside **Cherry Studio, ChatWise, or Cline** as the high-level task planner, while Freefall uses a local VLM (**LM Studio `qwen/qwen3.5-9b`**) or cloud VLM (**Kimi `kimi-k2.5`**, **Qwen-VL `qwen-vl-max`**, **GLM-4V `glm-4v-plus`**) to see the screen and execute safely.

---

## Step 1: Install Freefall in an Isolated Folder (macOS or Windows)

### macOS 14+ (Native SwiftUI Menu-Bar App + Python Brain)
```bash
mkdir -p ~/Projects
git clone --depth 1 https://github.com/walidboulanouar/freefall ~/Projects/freefall
cd ~/Projects/freefall
make app        # Builds pinned Python .venv + native Freefall.app (~30-60s)
make doctor     # Diagnostics only; clicks nothing
open ~/Projects/freefall/app/build/Freefall.app
```
*(Do **not** move the ad-hoc signed `Freefall.app` after granting Screen Recording / Accessibility / Microphone permissions, or macOS TCC resets permissions. Use `make app-stable` if you rebuild often.)*

### Windows 10 / 11 (Experimental Win32 Python CLI + `freefall mcp`)
Upstream Freefall includes a real Python Win32 backend (`src/freefall/act/windows.py` with DPI awareness, Win32 SendInput, `Esc x2` kill switch, and `freefall mcp`; a native Rust client is also in progress). In PowerShell (Python 3.11+):
```powershell
mkdir $HOME\Projects -Force
git clone --depth 1 https://github.com/walidboulanouar/freefall "$HOME\Projects\freefall"
cd "$HOME\Projects\freefall"
python -m venv .venv
.\.venv\Scripts\pip install -e .
.\.venv\Scripts\freefall.exe doctor
.\.venv\Scripts\freefall.exe run --provider fake:demo --decider local --text "show me a dry run"
```

---

## Step 2: Generate Safe `config.toml` & MCP JSON (12 Models × 9 Chat Clients)
Use the zero-dependency MIT CLI `freefall-anywhere` (or the 100% client-side web tool at https://shortscutai.com/calculators/freefall-mcp-config-generator) so you never hand-edit paths or accidentally write plaintext keys to disk:

```bash
git clone https://github.com/rhinorescuejason-cpu/freefall-anywhere ~/Projects/freefall-anywhere
cd ~/Projects/freefall-anywhere

# Examples:
# 1) macOS + 100% offline LM Studio (:1234) + Google Antigravity
node ./bin/freefall-anywhere.mjs generate --os macos --provider lmstudio --client antigravity

# 2) Windows + Kimi (Moonshot CN) + Cherry Studio
node ./bin/freefall-anywhere.mjs generate --os windows --provider kimi-cn --client cherry-studio

# 3) DeepSeek Hybrid Dual-Brain + Cline / Roo Code
node ./bin/freefall-anywhere.mjs generate --os windows --provider deepseek-hybrid --client cline

# 4) Write safe ~/.config/freefall/config.toml (refuses overwrite without --force)
node ./bin/freefall-anywhere.mjs write-config --provider lmstudio --model qwen/qwen3.5-9b
```

### Crucial Model Presets (`~/.config/freefall/config.toml`)
- **LM Studio (`:1234`) Offline Fix:** Freefall's macOS GUI `Local` option maps internally to `ollama` (`:11434`). Setting both `ollama = "http://localhost:1234/v1"` and `lmstudio = "http://localhost:1234/v1"` under `[base_urls]` fixes immediate `notes: ["error"]` failures.
- **Kimi (Moonshot CN / Global):** `provider = "openai-compatible:kimi-k2.5"`, `openai-compatible = "https://api.moonshot.cn/v1"` (or `.ai/v1`), `[key_envs] openai-compatible = ["MOONSHOT_API_KEY"]`.
- **Qwen-VL (DashScope):** `provider = "openai-compatible:qwen-vl-max"`, `openai-compatible = "https://dashscope.aliyuncs.com/compatible-mode/v1"`, `DASHSCOPE_API_KEY`.
- **Zhipu GLM-4V:** `provider = "openai-compatible:glm-4v-plus"`, `openai-compatible = "https://open.bigmodel.cn/api/paas/v4"`, `ZHIPU_API_KEY`.
- **SiliconFlow:** `provider = "openai-compatible:Qwen/Qwen2.5-VL-72B-Instruct"`, `openai-compatible = "https://api.siliconflow.cn/v1"`, `SILICONFLOW_API_KEY`.

---

## Step 3: Probe Vision Capability Before Going Live
Verify your chosen endpoint actually accepts image payloads (sends a tiny 68-byte 1×1 PNG locally):
```bash
node ~/Projects/freefall-anywhere/bin/freefall-anywhere.mjs check-vision --provider lmstudio --model qwen/qwen3.5-9b
```
If the response reports `visionSupported: false`, switch Freefall's planner to a true VLM or use **DeepSeek Hybrid mode**.

---

## Step 4: Mandatory Safety Guardrails (Both OSes)
1. Keep `dry_run = true` and `confirmations = true` in `config.toml` until your first test passes.
2. On macOS `Freefall.app`: keep **Allow Drive mode OFF** initially, turn **OFF** `Let the model see Freefall`, and enable **Private (single-app) mode** whenever using any cloud API.
3. Always start with `freefall_tasks()` → `freefall_observe()` → `freefall_run_task(mode="dry-run", ...)` → `freefall_stop()`.
4. **Universal Kill Switch:** Press **`Esc` twice within 1 second** on either macOS or Windows to abort immediately.

## Companion Tools & Links
- **Interactive Web Config Generator (Zero Key Upload):** https://shortscutai.com/calculators/freefall-mcp-config-generator
- **Universal CLI Repo (`freefall-anywhere`, MIT):** https://github.com/rhinorescuejason-cpu/freefall-anywhere
- **Freefall vs OpenAI Skydive Creator Comparison:** https://shortscutai.com/compare/freefall-vs-openai-skydive-for-video-creators
- **Turn Freefall Screen Demos Into 9:16 Shorts:** https://shortscutai.com/skills/freefall-skydive-screen-tutorial-to-shorts

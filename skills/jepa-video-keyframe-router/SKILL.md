---
name: jepa-video-keyframe-router
description: CPU JEPA latent-surprise keyframe extraction & VLM token-budget optimization runbook for long tutorials, podcasts, and screen recordings — cutting VLM image tokens by 80-95% with 0% nuisance false positives and exporting CMX 3600 .edl & YouTube chapters.
license: MIT
upstream_projects:
  - https://github.com/rhinorescuejason-cpu/jepa-video-keyframe-mcp (MIT zero-dependency CPU JEPA Video Keyframe MCP & CLI)
  - https://github.com/rhinorescuejason-cpu/freefall-jepa (MIT Freefall reliability upgrades & Goal-Conditioned JEPA Vision Router)
  - https://github.com/rhinorescuejason-cpu/video-edl-nle-mcp (MIT Glama A-rated CMX 3600 .edl & FCPXML v1.10 exporter)
source: https://shortscutai.com/skills/jepa-video-keyframe-router
---

# JEPA Video Keyframe Router & VLM Token-Budget Optimizer

Use this skill whenever an AI agent needs to inspect, summarize, chapterize, or rough-cut a long video (10–90 minutes) without burning hundreds of thousands of VLM image tokens on static slides, blinking timecodes, audio VU meters, or subtle talking-head motion.

## Core Rule: Latent Surprise Over Uniform 1fps Sampling
Uniform 1fps sampling on a 30-minute tutorial sends **1,800 frames (~1.39M Gemini tokens)** to your VLM, even though only ~80 moments actually change slides, UI screens, or camera angles.

Our zero-dependency **12×20 patch JEPA latent surprise router** runs at **`0.19 ms/frame` on CPU** and suppresses chronic background nuisance patches automatically:
- **Synthetic 60s benchmark (blinking clock + live audio VU meter + 5 cuts):** `5/5 (100%)` transition recall, **`0/54 (0%)` nuisance false positives** (vs `54/54 = 100%` on naive pixel-diff), **`-90%` VLM tokens**.
- **30-min tutorial budget (Gemini 3.5 Flash):** `1,800 frames` → **`82 keyframes` (`-95.4%` tokens, `21.9×` fewer images)**.

## Step 1: Install & Verify `jepa-video-keyframe-mcp` (0 npm dependencies)
```bash
git clone https://github.com/rhinorescuejason-cpu/jepa-video-keyframe-mcp ~/Projects/jepa-video-keyframe-mcp
cd ~/Projects/jepa-video-keyframe-mcp
npm test

# Verify instant CPU JEPA benchmark (no FFmpeg required)
node ./bin/jepa-video-keyframe-mcp.mjs benchmark --duration 60
```

## Step 2: Estimate Token & Cost Savings Before Running Any VLM
```bash
node ./bin/jepa-video-keyframe-mcp.mjs budget --duration 1800 --type tutorial --model gemini-3.5-flash
```
Supported models: `gemini-3.5-flash`, `kimi-k2.7`, `gpt-4o`, `claude-sonnet`. Supported content types: `tutorial`, `podcast`, `lecture`, `screencast`, `vlog`.

## Step 3: Extract Semantic Keyframes + CMX 3600 EDL & YouTube Chapters
Requires `ffmpeg` on PATH (`brew install ffmpeg` / `apt install ffmpeg`):
```bash
node ./bin/jepa-video-keyframe-mcp.mjs extract \
  --video ./recording.mp4 \
  --fps 1 \
  --sensitivity balanced \
  --out ./keyframes \
  --edl
```
- Send **only** the extracted `./keyframes/*.jpg` files (plus their timestamps and `roiNorm` bounding boxes) to your VLM for chapter titling, highlight selection, or bug analysis.
- Drop the generated **CMX 3600 `.edl`** straight into Adobe Premiere Pro, DaVinci Resolve, or Final Cut Pro, or paste the `youtubeChapters` block into your YouTube description.

## Step 4: Wire as an MCP Server (Claude Code / Cursor / Antigravity / Cline)
```json
{
  "mcpServers": {
    "jepa-video-keyframe": {
      "command": "node",
      "args": ["/path/to/jepa-video-keyframe-mcp/bin/jepa-video-keyframe-mcp.mjs", "--mcp"]
    }
  }
}
```

## Companion Links
- **MCP Server & CLI (MIT):** https://github.com/rhinorescuejason-cpu/jepa-video-keyframe-mcp
- **Freefall-JEPA M4 Max Benchmarks:** https://shortscutai.com/compare/freefall-jepa-vs-gemini-kimi-qwen-vl-macos-benchmarks

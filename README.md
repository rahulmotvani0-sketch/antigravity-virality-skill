# Antigravity Virality Skill

A **Google Antigravity** adaptation of [`ootto-ai/claude-virality-skill`](https://github.com/ootto-ai/claude-virality-skill) — a data-backed skill for planning, scripting, and auditing high-retention **Instagram Reels, YouTube Shorts, and TikToks**.

Built on real short-form performance data from `@jayantcreates.ai` (262 posts, 3.5M+ views, 124K+ comments), adapted natively for **Google Antigravity** workflows (including local `.mp4` frame-by-frame hook audits via `read_file`, creator + movie-mode storytelling support, and clean workspace deliverables).

## What's Inside

- `virality/SKILL.md` — Complete Antigravity skill featuring:
  - The **8-Point First-3-Second Hook Checklist**
  - Winning vs. flopping Frame `0.0s → 3.0s` patterns
  - Viewer-first framing, active-motion visual rules, comment/CTA triggers, and angle rotation
  - **Local video audit workflow** (inspecting `0.0s`, `0.5s`, `1.0s`, `2.0s`, `3.0s` directly from MP4 files)
  - Support for both **Creator/Tool Reels** and **Movie-Mode / Storytelling Shorts**

## Install in Google Antigravity

Copy the `virality` folder into your global Antigravity skills directory:

### Windows (PowerShell)
```powershell
git clone https://github.com/rahulmotvani0-sketch/antigravity-virality-skill.git
Copy-Item -Recurse "antigravity-virality-skill\virality" "$HOME\.gemini\config\skills\virality"
```

### macOS / Linux
```bash
git clone https://github.com/rahulmotvani0-sketch/antigravity-virality-skill.git
cp -r antigravity-virality-skill/virality ~/.gemini/config/skills/virality
```

## Example Prompts

- *"Use the virality skill to write 3 hooks and a 40s script for a YouTube Short about Bal Hanuman."*
- *"Audit `exports/my_reel.mp4` using the virality skill — why did viewers drop off in the first 3 seconds?"*
- *"Plan a Reel about our new desktop app with a comment keyword CTA."*

## Credit & License

MIT License — adapted for Google Antigravity from [`ootto-ai/claude-virality-skill`](https://github.com/ootto-ai/claude-virality-skill) (Copyright © 2026 Ootto).

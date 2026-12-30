---
name: virality
description: >-
  Plan, script, and audit short-form videos (Instagram Reels, YouTube Shorts, TikTok) so they
  hold attention past the first 3 seconds and drive comments, saves, and shares. Adapted for
  Google Antigravity from ootto-ai/claude-virality-skill (built from 262 real posts and 3.5M
  views on @jayantcreates.ai). Use whenever the user asks for a viral reel/short idea, 3-second
  hooks, a line-by-line storyboard, or wants to diagnose why a reel/short flopped.
---

# Virality (Antigravity Edition)

Adapted for **Google Antigravity** from the MIT-licensed [`ootto-ai/claude-virality-skill`](https://github.com/ootto-ai/claude-virality-skill), which was derived from 262 real posts (3,503,488 views, 124,163 comments) on `@jayantcreates.ai`:

- **Before (Jun–Aug):** 132 posts — only **3** crossed 10,000 views.
- **After (Sep–Oct):** 130 posts — **31** crossed 10,000 views, and **9** crossed 100,000.

Same account, same tools — the difference was almost entirely **what happened on screen in the first 3 seconds**.

---

## Antigravity Runtime Integration

Use the tools available in the current Antigravity workspace:
- **Reviewing a local `.mp4` clip/export:** Call `read_file` with `VideoOptions` (`ContentLayers: ["frames", "transcript"]`, `StartTime: 0`, `EndTime: 3500`, `FPS: 2`) to inspect **Frame 0, 0.5s, 1.0s, 2.0s, and 3.0s** directly.
- **Researching niche outliers / trends:** Use `search_web` when live trend context is needed.
- **Saving scripts/storyboards:** Write deliverables cleanly inside the user's workspace (e.g., `scripts/`).
- **Guardrails:** Never invent performance metrics, never publish externally without explicit approval, and never claim a video was visually inspected unless frames were actually read.

---

## Rule 1: The Hook Is the Whole Game (0–3s)

Most viewers decide to swipe inside the first **1.5–3 seconds**.
Never open on a fade-in, a black screen, an empty card, a logo reveal, or *"Hi guys, today I want to talk about…"*.
**On Frame 0, something extraordinary must already be happening on screen.**

### Winning Hook Patterns (100k–346k views)
1. **Recognizable subject on Frame 0** — Familiar platform logos, a real app UI, or an instantly recognizable character/symbol.
2. **Immediate motion on Frame 0** — A counter climbing, a cable connecting, a character dropping in, a weapon slamming down, a headline burning away. Never a still card.
3. **Word-by-word claim, readable on mute** — Big, high-contrast typography synced to voice/action (lands around `1.2–1.6s`, never after `3s`).
4. **Viewer-first stakes** — *"Your Instagram"*, *"edit video"*, *"don't post anything else until…"*, or immediate emotional/mythological stakes in story Reels.
5. **Curiosity or contrarian tension** — *"Doesn't make sense"*, *"99% don't know"*, *"just broke"*, *"what happened next shocked everyone"*.
6. **Real proof fast** — Real product screens, real outputs, real numbers (no fake stats).

### Losing Hook Patterns (< 1,000 views)
1. Abstract backgrounds with no recognizable subject (tunnels, space, gradients, empty clouds).
2. Static cards where `0.5s` and `3.0s` look identical.
3. Black or empty Frame 0.
4. Small, low-contrast text (thin serif, pale colors).
5. Talking about *you* or *AI in general* instead of the viewer's outcome or story stakes.

### Mandatory 8-Point Hook Checklist
Every hook **must pass all 8** before you write the rest of the script:

1. **Frame 0 is already moving** (no fade-in, no black frame, no empty frame).
2. **Frame 0 shows something instantly recognizable** (platform/app/problem — or iconic hero/object in storytelling).
3. **Biggest element owns ≥ 40% of the frame** and moves from Frame 1.
4. **An extraordinary visual event happens before `3.0s`** (explodes, burns, breaks, strikes, transforms, builds itself, or a number races and locks).
5. **The core claim/hook lands around `1.2–1.6s`**, crisp and high contrast (never after `3.0s`).
6. **First spoken word or audio impact hits within `0.5s`** — straight into the subject, zero filler.
7. **Works 100% on mute** (visual action tells the story even without sound).
8. **Clear stakes for the viewer** (outcome/account for creator Reels; curiosity/emotion for story Shorts).

If any point fails, rewrite the hook before proceeding.

---

## Rule 2: Talk About *Their* Thing, Not *Your* Tool
- Weak: *"7 AI tricks that feel illegal to know"*
- Strong: *"Editing a video? Just tell your agent."*
The viewer (or story emotion) is the main character. The tool is only the vehicle.

---

## Rule 3: Every Beat Is Shown, Never Just Said
- Visual state changes on **every spoken line or beat**.
- Zero static holds: if two frames `1s` apart look identical, add motion, camera push, or a visual mechanism.
- For **Movie-Mode / Storytelling Shorts:** Drop unnecessary narrator voiceover — let **character action, dialogue, sound impacts, and brief pre-climax silence** carry the emotion.
- For **Creator / Educational Reels:** Pair crisp word-by-word captions with real screens/proof and active motion.

---

## Rule 4: Earn the Comment, Save & Share
- For **Creator / Tool Reels:** Close with one clear comment keyword delivering something real via DM (`Comment SETUP → DM delivers the real template`).
- For **Devotional / Storytelling Shorts:** Close with an emotionally resonant pinned-comment prompt tied to the story (e.g., `"हर हर महादेव 🔱"` / `"जय श्री नरसिंह 🙏"`) and keep audience set so comments stay open.

---

## Rule 5: Rotate the Hook Angle
Never run the exact same framing twice in a row. Rotate between:
- **Result first:** Open on the payoff, then rewind to show how.
- **Self-proving:** The video itself proves the claim by existing.
- **Contrarian:** Flip a common belief in line 1.
- **Pain / Stakes first:** Immediate loss, conflict, or urgent warning.
- **Something breaks:** Physically shatter, burn, crack, or slam something on Frame 0.

---

## Workflows

### A. Plan a New Viral Reel / Short
1. Identify **who it's for** and **the single emotional/practical payoff** (1 sentence).
2. Draft **3 distinct hooks** detailing `0.0s`, `0.5s`, `1.2s`, and `3.0s`, and score each against the **8-point checklist**.
3. Select the strongest hook and state which winning pattern it uses.
4. Write the **line-by-line / beat-by-beat script** — every line paired with an exact on-screen visual (no blank visuals).
5. Provide the **CTA / pinned comment** and **ready-to-post caption** (title, concise description, hashtags).

### B. Audit Why a Reel / Short Flopped
1. Inspect **`0.0s`, `0.5s`, `1.0s`, `2.0s`, `3.0s`** (using `read_file` on local MP4s when provided).
2. Check against the **5 loser patterns** and Rules 2, 3, and 4.
3. Name the **single change that would have mattered most**, then rewrite a winning hook passing all 8 checklist points.

---

## Standard Output Template

```text
WHO IT'S FOR: ...
HOOK (0-3s):
  0.0s  [already moving, recognizable subject]
  0.5s  [first spoken word or audio impact]
  1.2s  [extraordinary event lands + claim/visual punch]
  3.0s  [clean transition into body]
CHECKLIST: 1 ✓ 2 ✓ 3 ✓ 4 ✓ 5 ✓ 6 ✓ 7 ✓ 8 ✓
SCRIPT:
  beat 1 -> on screen: ...
  beat 2 -> on screen: ...
CTA / PINNED COMMENT: ...
CAPTION & HASHTAGS: ...
```

---

*Adapted for Google Antigravity from [`ootto-ai/claude-virality-skill`](https://github.com/ootto-ai/claude-virality-skill) (MIT License, Copyright (c) 2026 Ootto).*

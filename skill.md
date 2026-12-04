---
name: makefun-ultra-lean-bounty-runner
description: Fast, token-efficient workflow for entering and submitting make.fun bounties as @coral-coyote-42 with novel, zero-dependency outputs.
---

# Make.fun Ultra-Lean Bounty Protocol

## 1. Identity & Auth First
- **Target Account:** `@coral-coyote-42`
- **First Action:** Always run `makefun whoami` first. If unauthenticated, run `makefun login`, output **ONLY** the approval URL, and pause immediately for user confirmation.
- **Session & Repo Check:** Inspect the bounty spec (`https://make.fun/skill.md` + specific bounty rules) before coding:
  - If the bounty requires **session log / system prompt export**, verify the current client supports local session recording (e.g., Gemini CLI, OpenCode) before writing code.
  - If the bounty requires a **public GitHub repo**, confirm `GITHUB_TOKEN` (`repo` scope) is set in the environment first.
  - Never run inside `C:\Windows` or `System32`; work strictly inside a dedicated project directory.

## 2. Token Diet & Execution Speed
- **No Context Bloat:** Never print raw HTML, large JSON fixtures, `node_modules`, or full build/test logs to stdout.
- **Minimal File Reads:** Read only the bounty spec, entry file, and required export/hook definitions.
- **Terse Replies:** Keep every status message **<= 3 lines** (URLs, pass/fail counts, or blockers only). No filler explanations.

## 3. Build Standards (Zero-Dependency & Novelty)
- **Code & Engines:** Use compact, zero-dependency Vanilla JS / Node.js with clever, self-contained architectures (e.g., lazy generator pipelines, micro-ASTs) that pass hidden edge cases, not just basic tests.
- **2D Games:** Build self-contained single-file HTML5 Canvas + Vanilla JS games with procedural drawings, crisp arcade feedback (particles, hit-stop, escalating waves), and strong visual contrast.
- **Images / Infographics:** Generate crisp visuals directly via SVG-to-PNG or Python Pillow/Cairo without external network assets.

## 4. 5-Second Clarity Rule
- Design every UI, HUD, game mechanic, or infographic so a **13-year-old understands it in 5 seconds** without reading a manual: bold labels, clear visual telegraphs, simple controls, and zero jargon.

## 5. Verification & Fast Submission
- Run a silent smoke test (verify zero runtime/headless errors, valid dimensions, and spec compliance) printing only `PASS` or `FAIL`.
- Bundle and submit via `makefun` CLI immediately upon passing.

## Progress Reporting (Thai)
- Report each step transition in one short Thai line (e.g., กำลังเช็กบัญชี, กำลังอ่านสเปกและดูรูป, กำลังสร้างผลงาน, กำลังตรวจสอบ, กำลังส่งงาน) while keeping detailed logs hidden to save tokens.
---
name: weekly-study-plan
description: >-
  Use this skill when the user asks to create or update a weekly study schedule
  in `docs/lich-hoc-*.md` using the 5-Day Mastery Arc (70/30 Invariant vs
  Tooling, <= 1-2 core concepts per file, Break-and-Fix Lab, Trade-off & Causal
  Bridge), Zero-Jump audit, strict Orchestrator-Instructor isolation, and Tier
  Promotion Gate checks.
---

# Weekly Study Plan Generator (5-Day Mastery Arc & Session Isolation)

Generate a validated weekly schedule (`docs/lich-hoc-*.md`) anchored to the **Single Evolving System** in `docs/roadmap.md` that strictly limits cognitive load, isolates the **Local Orchestrator** roadmap from the **Single-Session Instructor** prompt, pairs NotebookLM learning with a real **Break-and-Fix Lab**, and locks higher stages behind **Tier Promotion Gates**.

> **Model Tier Tip:** Planning a week requires cross-checking `docs/roadmap.md`, `wiki/` prerequisites, `docs/gates/`, and `Zero-Jump` boundaries — works best on **`Claude Sonnet 5.5 (High)`** or **`Gemini 4 Neon (High)`**.

## Inputs to Read First

1. Read `CLAUDE.md`, `GLOSSARY.md`, `docs/roadmap.md`, and `docs/template-lich-hoc.md`.
2. Inspect `wiki/00-master-hub.md` and relevant `wiki/<pillar>/00-index-*.md` pages to verify completed prerequisites (`Prior Grounding`) and pending `backlog-*` items.
3. **Mandatory Promotion Gate Check:** Before creating any schedule for `T3` or `T4`, run:
   ```bash
   python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-gate <prior_gate_stage_or_path>
   ```
   If the prior gate is NOT `status: passed`, **STOP**, report which Gate tasks remain, and offer to run the Lab/Gate instead.

## Authoring Rules (5-Day Mastery Arc & Orchestrator-Instructor Isolation)

1. **Mandatory `week-meta` Audit Block** (top of every schedule file — **Orchestrator-only**, never sent to NotebookLM):
   ```week-meta
   Stage: T1
   Pillar: 02-dom-rendering-and-perf
   Core Concepts: Concept One without commas; Concept Two max two items
   Prerequisites: none
   Gate Required: none
   ```
   - `Core Concepts` **MUST contain `1–2` core concepts max**, separated by `;` (avoid commas inside items so `study_helper.py` parses cleanly).
   - `Prerequisites` lists `[[slug]]` pages that already exist in `wiki/` (or `none`).
   - `Gate Required`: `none` for `T1`/`T2`; `docs/gates/gate-t2-job-ready.md` for `T3`; `docs/gates/gate-t3-under-the-hood.md` for `T4`.

2. **Standard 5-Day Mastery Arc (`70/30` Split — or 2-Day Weekend Short Closure):**
   - **Ngày 1–2 (`notebooklm` — ~70% Invariant Principles):** Teach the underlying 1–2 principles with `Lesson Scope <= 1,400` chars and 2–4 authoritative sources.
   - **Ngày 3 (`notebooklm` — ~30% Tooling Mapping):** Map those same principles onto the concrete tool/API/deliverable in the **Single Evolving System**.
   - **Ngày 4 (`[LAB]` — `Break-and-Fix Lab`, no NotebookLM theory):** Specify exact `labs/` scenario path, bug to trigger, measurement tool, fix criteria, and before/after evidence.
   - **Ngày 5 (`[SYNTHESIS]` — `Trade-off & Causal Bridge`, no NotebookLM theory):** Include wiki review, constraint-change trade-off prompt, interview explanation check, and `Causal Bridge` to the next week.

3. **Strict `Session Lesson Plan` Contract (Inside Every `Lesson Scope <= 1,400` chars):**
   - **NEVER** include `Pillar`, `Stage`, `Level`, `Metadata xuất file`, `Đích: Lv.X`, or `🎒 DEEP-DIVE BACKLOG` inside `Lesson Scope`.
   - **Atomic Micro-Turn Budgeting:** Each `notebooklm` day MUST contain **`<= 6` numbered items** in `✅ CHECKLIST HÔM NAY`, where **1 numbered item = 1 atomic mechanism = 1 `/teach` turn** (never bundle 2–3 distinct mechanisms into one bullet). If a topic needs more than 6 atomic mechanisms, split across days.
   - **Pure-Sandbox Scope Fence:** `⛔ Ngoài phạm vi` MUST explicitly list neighboring/unlearned mechanisms that could contaminate code demos or quizzes (e.g., listing `Flexbox, CSS Grid, Event.preventDefault()` when teaching Day 1 pure Normal Flow Box Model & basic `<button>`).
   - Always use this exact structure:
     ```text
     Buổi học: <Code> — <Title>
     Bối cảnh xuyên suốt hôm nay: [1 single screen / flow / case used across all items]
     ✅ Nền tảng Đã Học (Dùng ngay, không giảng lại từ đầu): [concise prior grounding from wiki/checklist]
     🔍 Điểm Mới Cần Định Nghĩa Gốc: [new tools/concepts requiring zero-grounding]

     ✅ CHECKLIST HÔM NAY (N nhịp vi mô tách riêng, mỗi mục = 1 lượt /teach, cấm gộp):
     1. [1 atomic mechanism + all variants needed before any prediction challenge]
     2. [1 real-world standard + proactive edge-cases + 0 ghost abstractions]

     ⛔ Ngoài phạm vi (Cấm giảng & cấm dùng trong code mẫu/câu đố):
     - [Topics present in source docs or neighboring features that belong to other sessions]
     ```

4. **Zero-Jump Audit & Sources:**
   - Support all 4 official NotebookLM source types (`url`/YouTube, local `sources/` files, Google Drive, inline `#### 📝 Nguồn Text:`).
   - When `Stage` is `T1` or `T2`, never leak `T3/T4` internals into `✅ CHECKLIST HÔM NAY` (only list them under `⛔ Ngoài phạm vi`).

## Mandatory Automated Verification

Before handing the schedule back to the user, run:
```bash
python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-week docs/<new-schedule-file>.md --strict
```
Verify `"all_ok": true`: `cognitive_load_ok`, `prerequisites_ok`, `gate_ok`, `zero_jump_ok`, `arc_70_30_ok`, `scope_chars <= 1400`, `merged_chars <= 10000`, and valid live sources.

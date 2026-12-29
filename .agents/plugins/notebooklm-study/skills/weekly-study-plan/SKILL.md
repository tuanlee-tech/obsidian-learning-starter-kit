---
name: weekly-study-plan
description: >-
  Use this skill when the user asks to create or update a weekly study schedule
  in `docs/lich-hoc-*.md` using the 5-Day Mastery Arc (70/30 Invariant vs
  Tooling, <= 1-2 core concepts per week, Break-and-Fix Lab, Trade-off & Causal
  Bridge), Zero-Jump audit, and Tier Promotion Gate checks.
---

# Weekly Study Plan Generator (5-Day Mastery Arc & Zero-Jump)

Generate a complete, validated weekly schedule (`docs/lich-hoc-*.md`) anchored to the **Single Evolving System** in `docs/roadmap.md` that strictly limits cognitive load, enforces `70%` Invariant Principles / `30%` Tooling, pairs NotebookLM learning with a real **Break-and-Fix Lab**, and locks higher stages behind **Tier Promotion Gates**.

> **Model Tier Tip:** Planning a week requires cross-checking `docs/roadmap.md`, `wiki/` prerequisites, `docs/gates/`, and `Zero-Jump` boundaries — works best on **`Claude Sonnet 5.5 (High)`** or **`Gemini 4 Neon (High)`**.

## Inputs to Read First

1. Read `CLAUDE.md`, `GLOSSARY.md`, `docs/roadmap.md`, and `docs/template-lich-hoc.md`.
2. Inspect `wiki/00-master-hub.md` and relevant `wiki/<pillar>/00-index-*.md` pages to verify completed prerequisites and pending `backlog-*` items.
3. **Mandatory Promotion Gate Check:** Before creating any schedule for `T3` or `T4`, run:
   ```bash
   python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-gate <prior_gate_stage_or_path>
   ```
   If the prior gate is NOT `status: passed` (for example, `T2` `gate-t2-job-ready.md` is still `pending` when asked to schedule a new `T3` week), **STOP**, report which Gate tasks remain, and offer to run the Lab/Gate instead (exception: closing an already-in-progress legacy schedule via Short Closure `< 5` days).

## Authoring Rules (5-Day Mastery Arc & 4 Hard Laws)

1. **Mandatory `week-meta` Audit Block** (top of every new schedule file):
   ```week-meta
   Stage: T2
   Pillar: 03-react-and-state
   Core Concepts:
     1. Server State vs Client State Separation
     2. Request Race Conditions & Stale Response Cancellation
   Prerequisites: [[concept-realtime-communication-polling-sse-websockets]]
   Gate Required: none
   ```
   - `Core Concepts` **MUST contain `1–2` core concepts max** (cognitive load lock).
   - `Prerequisites` lists `[[slug]]` pages that already exist in `wiki/`.
   - `Gate Required`: `none` for `T1`/`T2`; `docs/gates/gate-t2-job-ready.md` for `T3`; `docs/gates/gate-t3-under-the-hood.md` for `T4`.

2. **Standard 5-Day Mastery Arc (70/30 Split):**
   - **Ngày 1–2 (`notebooklm` — ~70% Invariant Principles):** Teach the underlying 1–2 principles via the 4-step Pain-First sequence (*Pain on Living System → Analogy → Hand-Trace → Term/Trade-off*), with `Lesson Scope <= 1,400` chars and 2–4 authoritative sources.
   - **Ngày 3 (`notebooklm` — ~30% Tooling Mapping):** Map those exact same 1–2 principles onto the concrete tool/framework/API used in the **Single Evolving System** (`Lesson Scope <= 1,400` chars).
   - **Ngày 4 (`[LAB]` — `Break-and-Fix Lab`, no new NotebookLM theory):** Heading must include `[LAB]` or `Break-and-Fix`. Specify exact `labs/` scenario path, bug to reproduce/trigger, measurement tool, fix criteria, and before/after evidence. No `Lesson Scope` or external URL required.
   - **Ngày 5 (`[SYNTHESIS]` — `Trade-off & Causal Bridge`, no new NotebookLM theory):** Heading must include `[SYNTHESIS]` or `Cầu nối nhân quả`. Include wiki synthesis checklist, 1 constraint-change trade-off prompt on the **Single Evolving System**, and 1 **Causal Bridge** question leading to the next week/threshold.

3. **Zero-Jump Audit:**
   - When `Stage` is `T1` or `T2`, never leak `T3/T4` internals into active day checklists (defer them to `🎒 DEEP-DIVE BACKLOG` only).
   - **Short Closure Exception (`< 5` days):** Allowed only to finish an already-started module or Baseline-reduced gap cleanly without diluting theory.

4. **NotebookLM Source Rules (`notebooklm` days only):**
   - Support all 4 official source types (`url`/YouTube, local `sources/` files, Google Drive, inline `#### 📝 Nguồn Text:`).
   - Keep `Lesson Scope <= 1,400` chars so merged prompt stays under `10,000` chars.

## Mandatory Automated Verification

Before handing the schedule back to the user, run:
```bash
python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-week docs/<new-schedule-file>.md --strict
```
Verify `"all_ok": true`:
- `audit.cognitive_load_ok == true` (`1 <= core_concept_count <= 2`)
- `audit.prerequisites_ok == true`
- `audit.gate_ok == true`
- `audit.zero_jump_ok == true`
- `audit.arc_70_30_ok == true`
- Every `notebooklm` day has `scope_chars <= 1400`, `merged_chars <= 10000`, and valid live sources (`200 OK` / existing local files).

## Output to User

Show a concise table of the 5 days (`day_mode`, focus, source/lab target, `scope_chars`), report `audit` summary, link the new file, and invite the user to start with *"Tạo bài ..."*.

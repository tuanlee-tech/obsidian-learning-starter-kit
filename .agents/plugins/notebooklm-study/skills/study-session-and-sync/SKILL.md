---
name: study-session-and-sync
description: >-
  Use this skill when the user wants to study interactively inside Antigravity
  via NotebookLM MCP (/teach, answering What-if Mutation challenges, "tiếp",
  /flash-1, /flash-2, /export), finish a lesson with one command ("kết bài",
  "chốt bài"), or sync a completed NotebookLM lesson straight into `raw/` and
  run the full `CLAUDE.md` wiki pipeline (/pre-ingest -> /ingest -> /lint).
---

# Study Session Bridge & Auto-Sync to Spiral Wiki

Handles all interactive learning turns via NotebookLM MCP and one-command lesson completion / wiki ingestion into the flat **Spiral Pillar** structure.

## Step 0: Resolve Active Notebook

1. Check `.agents/plugins/notebooklm-study/.state/active-notebook.json`:
   ```bash
   python3 .agents/plugins/notebooklm-study/scripts/study_helper.py state-get
   ```
2. If MCP tools are unavailable or return an auth error, invoke **`notebooklm-connect`** first.
3. If the user explicitly names another day/notebook or URL, locate it via `notebook_list()`, parse its schedule entry via `study_helper.py parse-day`, and update state via `state-set`.
4. **Cross-device resume caveat:** If switching mid-lesson from Mobile/Web back to Antigravity, inspect `chat_get` if needed and include a 1-line summary of the last completed outline item if NotebookLM loses prior turn context.

---

## Mode A: Interactive Learning Turn (`/outline`, `/teach`, `What-if` Answer, `"tiếp"`, `/flash-1`, `/flash-2`, Questions)

1. Map shorthand cleanly (`teach` → `"/teach"`, `outline` → `"/outline"`, `flash-1` → `"/flash-1"`, `flash-2` → `"/flash-2"`, `export` → `"/export"`; forward quiz/`What-if Mutation` answers, `"tiếp"`, and questions verbatim).
2. Call `notebook_query_start(notebook_id=..., query=<message>, conversation_id=<cid or omit>)` and poll `notebook_query_status(query_id=...)` until `status == "completed"`.
3. Persist updated `conversation_id` if changed.
4. **Display NotebookLM's `result.answer` verbatim** — never summarize away explanations, `Hand-Trace` steps, diagrams, examples, or the end-of-turn `What-if Mutation` challenge.

---

## Mode B: One-Command Finish (`"kết bài"` / `"chốt bài"`)

> **Model & Context Tip (non-blocking):** Because Mode C runs `/pre-ingest`, 4-step Auto-Enrich, and 5-point `/ingest`, mention briefly if on a lightweight model that **`Claude Sonnet 5.5 (Medium / High)`** / **`Gemini 4 Argon (Medium / High)`** (and optional `/compact`) improves accuracy. Proceed directly unless user pauses.

1. Check `chat_get(notebook_id=...)` to avoid re-running already completed `/flash-1`, `/flash-2`, or `/export`.
2. Run any missing commands sequentially via `notebook_query_start` + `notebook_query_status`.
3. Proceed immediately to **Mode C**.

---

## Mode C: Sync & Full Wiki Pipeline (`"đồng bộ [ngày]"` or continuation from Mode B)

1. **Fetch `/export`** via `chat_get` (or trigger `"/export"` if absent).
2. **Clean wrapper fences & save to `raw/`** so the file starts directly with `---` (use `raw_file` from active state / `parse-day`).
3. **Run Full Automated `CLAUDE.md` Pipeline (No Pause Unless `BLOCKED`):**
   1. **`/pre-ingest`**: Normalize YAML/LaTeX/Mermaid/Markdown tables directly in `raw/`, verify factual claims against authoritative sources, run **4-Step Pain-First Audit & Auto-Enrich** (*Pain/Symptom → Analogy → Step-by-Step Hand-Trace → Term/Tool & First-Principle Trade-off* + `Zero-Tab Glossary` + `Causal Bridge`), enforce 2-way Flashcards ↔ Body sync, and add internal `[[wikilinks]]`. **STOP if `BLOCKED`.**
   2. **`/ingest` (5-Point Full Cascade Sync):**
      - Point 1: Finalize `raw/` body.
      - Point 2: Sync `## 🃏 BỘ FLASHCARDS TỔNG HỢP` in `raw/`.
      - Point 3: Create/update `source-*`, `concept-*`, `compare-*`, `backlog-*` inside flat **`wiki/<pillar>/`** with frontmatter `pillar` + `stage: T1 | T2 | T3 | T4` (create `wiki/<pillar>/00-index-<pillar>.md` lazily if this is the pillar's first learned lesson) and cross-link related pages.
      - Point 4: Update `wiki/<pillar>/00-index-<pillar>.md` (grouped by `T1 → T2 → T3 → T4`; **never add unlearned `⏳ Chưa mở` / `⏳ Chờ Ingest` placeholder rows**) and `wiki/00-master-hub.md`.
      - Point 5: Mark `## ✅ Ngày X — ... *(Đã hoàn thành & Ingest)*` in `docs/lich-hoc-*.md` and append entry to `wiki/log.md`.
   3. **`/lint`**: Verify zero broken wikilinks, valid frontmatter, escaped `\|` in tables, zero ASCII boxes, zero `Tuần/Ngày` labels inside `wiki/`, and zero unlearned placeholders.
4. **Final Report:** Output a concise 5-point sync summary with clickable links.

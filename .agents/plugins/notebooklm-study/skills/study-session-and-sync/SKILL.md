---
name: study-session-and-sync
description: >-
  Use this skill when the user wants to study interactively inside Antigravity
  via NotebookLM MCP (/outline, /teach, answering prediction challenges, "tiếp",
  /flash-1, /flash-2, /export), finish a lesson with one command ("kết bài",
  "chốt bài"), or sync a completed NotebookLM Session Export straight into
  `raw/` and run the full `CLAUDE.md` wiki pipeline (/pre-ingest -> /ingest ->
  /lint) plus real source upload & optional Studio Audio generation.
---

# Study Session Bridge & Auto-Sync to Spiral Wiki

Handles all interactive learning turns via NotebookLM MCP and one-command lesson completion / wiki ingestion into the flat **Spiral Pillar** structure — keeping **Local Orchestrator** responsibilities (YAML, `Causal Bridge`, `Backlog`, Source upload, Audio trigger) cleanly separated from **Single-Session Instructor** (NotebookLM).

## Step 0: Resolve Active Notebook

1. Check `.agents/plugins/notebooklm-study/.state/active-notebook.json`:
   ```bash
   python3 .agents/plugins/notebooklm-study/scripts/study_helper.py state-get
   ```
2. If MCP tools are unavailable or return an auth error, invoke **`notebooklm-connect`** first.
3. If the user explicitly names another day/notebook or URL, locate it via `notebook_list()`, parse its schedule entry via `study_helper.py parse-day`, and update state via `state-set`.
4. **Cross-device resume caveat:** If switching mid-lesson from Mobile/Web back to Antigravity, inspect `chat_get` if needed and include a 1-line summary of the last completed outline item if NotebookLM loses prior turn context.

---

## Mode A: Interactive Learning Turn (`/outline`, `/teach`, Answers, `"tiếp"`, `/flash-1`, `/flash-2`, Questions)

1. Map shorthand cleanly (`teach` → `"/teach"`, `outline` → `"/outline"`, `flash-1` → `"/flash-1"`, `flash-2` → `"/flash-2"`, `export` → `"/export"`; forward answers, `"tiếp"`, and questions verbatim).
2. Call `notebook_query_start(notebook_id=..., query=<message>, conversation_id=<cid or omit>)` and poll `notebook_query_status(query_id=...)` until `status == "completed"`.
3. Persist updated `conversation_id` if changed.
4. **Display NotebookLM's `result.answer` verbatim** — never summarize away hooks, explanations, diagrams, deliverable anchors, or prediction challenges.

---

## Mode B: One-Command Finish (`"kết bài"` / `"chốt bài"`)

> **Model & Context Tip (non-blocking):** Because Mode C runs `/pre-ingest`, 11-rule audit, YAML stamping, and 5-point `/ingest`, mention briefly if on a lightweight model that **`Claude Sonnet 5.5 (Medium / High)`** / **`Gemini 4 Argon (Medium / High)`** (and optional `/compact`) improves accuracy. Proceed directly unless user pauses.

1. Check `chat_get(notebook_id=...)` to avoid re-running already completed `/flash-1`, `/flash-2`, or `/export`.
2. Run any missing commands sequentially via `notebook_query_start` + `notebook_query_status`.
3. Proceed immediately to **Mode C**.

---

## Mode C: Sync, Orchestrator Post-Processing & Real Tooling (`"đồng bộ [ngày]"` or from Mode B)

1. **Fetch Pure Markdown `Session Export`** via `chat_get` (or trigger `"/export"` if absent). Strip wrapper fences or stray YAML if NotebookLM emitted any.
2. **Local Orchestrator Stamps Official Vault YAML & Saves `raw/<file>.md`:**
   - Pull `domain` from `CLAUDE.md`, `pillar`/`stage` from the active schedule's `week-meta`, `level` from the schedule header/roadmap, `exported` from system `date`, and `original_sources` from the session export.
3. **Run Automated `CLAUDE.md` Pipeline (No Pause Unless `BLOCKED`):**
   1. **`/pre-ingest` (11-Rule Invisible Pedagogy Audit & Auto-Enrich):**
      - Verify factual claims against authoritative domain sources (stop if `BLOCKED`).
      - Strip any leaked pedagogical scaffold labels (`Zero-Grounding`, `Zero-Tab Glossary`, `Hand-Trace`, `Root Engine`, `Golden Rule`, `2 Trục Căng thẳng`, `Code Anchor`, `What-if Mutation`, `Myth-Busting`, `Single-Scene`, `Zero-Ghost`, `Thực thể ma`, `Ghost Entity`, `Ghost Node`, `Atomic Micro-Turn`, `Experiential Contrast Flow`, `Teaser Outline`, `Pure-Sandbox`, `Prior Grounding`, `Scope Fence`, `Session Lesson Plan`, `Bước 1..4`, `Phần 1..4`, `70%/30%`, `Rule 1..11`).
      - Remove any `Ghost Abstractions` (empty DOM nodes, dummy classes/wrappers) and verify code blocks obey `Pure-Sandbox` semantics (no unlearned properties distorting parent-child context).
      - Ensure root domain mechanism depth, real-world standard + 2-axis trade-off + concrete deliverable anchor, `100%` Mermaid diagrams (zero ASCII boxes), Markdown tables (escaped `\|`), and 2-way Flashcards ↔ Body sync.
      - Fold any delayed `/flash-2` explanation of a main-lesson API/concept directly back into the main body section.
      - **Synthesize `## 🔗 CẦU NỐI NHÂN QUẢ (CAUSAL BRIDGE)`:** Connect NotebookLM's `## ⚠️ GIỚI HẠN ...` to the real next lesson/threshold in `docs/roadmap.md`.
      - **Triage `## 🅿️ HỘP ĐẬU CHỦ ĐỀ VƯỢT PHẠM VI (PARKING LOT)`:** Record deferred items into `backlog-*` pages if aligned with future roadmap steps.
   2. **`/ingest` (5-Point Full Cascade Sync):**
      - Point 1: Finalize `raw/` body.
      - Point 2: Sync `## 🃏 BỘ FLASHCARDS TỔNG HỢP` in `raw/`.
      - Point 3: Create/update `source-*`, `concept-*`, `compare-*`, `backlog-*` inside flat **`wiki/<pillar>/`** (creating `00-index-<pillar>.md` lazily if first lesson) and cross-link.
      - Point 4: Update `wiki/<pillar>/00-index-<pillar>.md` (grouped by `T1 → T2 → T3 → T4`; no placeholder rows) and `wiki/00-master-hub.md`.
      - Point 5: Mark `## ✅ Ngày X` in `docs/lich-hoc-*.md`, update `[x] 📖` in `docs/master-checklist.md` (if present and week theory is complete), and append to `wiki/log.md`.
   3. **`/lint`:** Verify zero broken wikilinks, valid frontmatter, escaped `\|` in tables, zero ASCII boxes, zero `Tuần/Ngày` labels inside `wiki/`, and zero unlearned placeholders.
4. **Real NotebookLM Source Upload & Optional Audio Trigger (Orchestrator Tooling):**
   - Upload the finalized `raw/<file>.md` back into the active notebook as a source:
     `source_add(notebook_id=<notebook_id>, source_type="file", file_path=<abs_raw_path>, wait=False)` (or CLI `nlm source add <notebook_id> --file <abs_raw_path>`).
   - Report the 5-point sync summary with clickable links, then end with exactly 1 question:
     *"Đã đồng bộ `wiki/` và nạp bản chuẩn hóa `raw/<file>.md` lên NotebookLM làm Nguồn. Bạn có muốn mình bấm tạo luôn Studio Audio ôn tập cho bài này không?"*
     If the user says yes, trigger Studio Audio creation via MCP/CLI (`nlm audio create <notebook_id> --confirm`).

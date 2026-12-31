---
name: study-day-init
description: >-
  Use this skill when the user asks to create or initialize a study day from a
  weekly schedule (e.g. "tạo bài W01-Core Ngày 1", "tạo bài Tuần 1 Ngày 1").
  Handles NotebookLM multi-source setup for `notebooklm` days and local
  Break-and-Fix / Trade-off Synthesis launch for `lab` and `synthesis` days.
---

# Daily Study Initializer (NotebookLM Days + Local Lab / Synthesis Days)

Start any day from `docs/lich-hoc-*.md` cleanly, respecting its `day_mode` (`notebooklm` | `lab` | `synthesis`).

## Step 0: Resolve Target Day & Detect `day_mode`

1. Identify the schedule file (`docs/lich-hoc-*.md`) and day number (`1..5`). If ambiguous, ask rather than guessing.
2. Run:
   ```bash
   python3 .agents/plugins/notebooklm-study/scripts/study_helper.py parse-day docs/<schedule>.md <day> --include-merged
   ```
3. Branch on `day_mode`:
   - **`day_mode == "lab"` (`Break-and-Fix Lab`):** Skip NotebookLM completely. Present the exact `labs/` path, reproduction steps, measurement target, and pass criteria, and offer to run/verify the test or inspect the broken scenario right inside Antigravity. **STOP here.**
   - **`day_mode == "synthesis"` (`Trade-off & Causal Bridge`):** Skip NotebookLM completely. Present the constraint-change Trade-off prompt and Causal Bridge question on the **Single Evolving System**, and wait for the user's reasoning before helping finalize the `wiki/` summary or Gate file. **STOP here.**
   - **`day_mode == "notebooklm"`:** Verify `counts.base_prompt_ok`, `counts.scope_ok`, `counts.merged_ok`, and non-empty `sources`, then continue to Step 1.

## Step 1: Validate All Sources (URL / File / Drive / Text)

```bash
python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-sources --file docs/<schedule>.md --day <day>
```
Verify `"all_ok": true` before creating any notebook. If any URL/file fails, stop and alert the user.

## Step 2: Ensure NotebookLM MCP & Auth Readiness

If NotebookLM MCP tools (`notebook_create`, `source_add`, `chat_configure`, `notebook_query_start`) are missing or return auth errors, run `python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-env --live` and invoke **`notebooklm-connect`**.

## Step 3: Create Notebook, Add All Sources & Configure Chat via MCP

Execute in strict order:
1. `notebook_create(title=<notebook_title>)` → record `notebook_id`.
2. Add all sources non-blockingly (`wait=False` ALWAYS):
   - URLs batched: `source_add(notebook_id=..., source_type="url", urls=[...], wait=False)`
   - Files: `source_add(notebook_id=..., source_type="file", file_path=<abs_file_path>, wait=False)`
   - Drive: `source_add(notebook_id=..., source_type="drive", document_id=<id>, doc_type=<type>, wait=False)`
   - Text: `source_add(notebook_id=..., source_type="text", title=<title>, text=<text>, wait=False)`
3. Poll `notebook_get(notebook_id=...)` until all expected sources appear indexed with no errors.
4. `chat_configure(notebook_id=<notebook_id>, goal="custom", custom_prompt=<merged_prompt>, response_length="longer")`.

## Step 4: Run `/outline` Immediately

1. `notebook_query_start(notebook_id=<notebook_id>, query="/outline")`.
2. Poll `notebook_query_status(query_id=<query_id>)` until `status == "completed"`.
3. Record `result.conversation_id` and `result.answer`.

## Step 5: Persist Active State & Present Result

1. Save active session metadata:
   ```bash
   python3 .agents/plugins/notebooklm-study/scripts/study_helper.py state-set \
     --notebook-id "<notebook_id>" \
     --title "<notebook_title>" \
     --conversation-id "<conversation_id>" \
     --schedule "docs/<schedule>.md" \
     --day <day> \
     --raw-file "<raw_file>"
   ```
2. Respond with:
   - Notebook URL: `https://notebook.google.com/notebook/<notebook_id>`
   - **Collection (`Bộ sưu tập`) reminder:** If `notebook_collections` is defined in `CLAUDE.md`, include a 1-line reminder telling the user which Collection (`Bộ sưu tập`) to add the new notebook into.
   - Source breakdown + merged `Configure Chat` char count (`X / 10,000`).
   - **Verbatim `/outline` (`result.answer`).**
   - Short hint to run `/teach` right here (or continue on Mobile/Web and return with `"đồng bộ"`).

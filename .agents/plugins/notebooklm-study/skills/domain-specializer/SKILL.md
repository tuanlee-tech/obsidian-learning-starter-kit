---
name: domain-specializer
description: >-
  Use this skill automatically right after `/init` Blueprint approval to
  compile the abstract multi-domain starter-kit into a domain-specific vault
  (`Mode A`), OR when the user asks to pull updates from the upstream
  `obsidian-learning-starter-kit` ("cập nhật starter-kit", "sync starter-kit",
  "/upgrade") without merge conflicts (`Mode B`).
---

# Domain Specializer & Conflict-Free Upstream Upgrade

Turns the abstract **Engine Layer + Template** into a sharp, domain-native learning vault and weaves future `upstream` improvements into a specialized vault with **zero Git merge conflicts**.

---

## Mode A: Post-`/init` Domain Compilation (Runs Automatically After `"Duyệt"`)

Once `study-init` receives user approval (`"Duyệt"`) on the Season 1 Blueprint, compile the vault from generic multi-domain wording into the learner's exact domain before generating Week 1:

1. **Record Upstream Baseline SHA** (if `git remote` / `HEAD` exists): note the current starter-kit commit SHA in `CLAUDE.md` §2 (`upstream_template_commit`).
2. **Compile `docs/notebooklm-system-prompt.md` (`<= 8,350` chars):**
   - Replace the generic *"Chuyên gia Đầu ngành & Master Mentor"* persona with the real domain role (e.g. *Senior Backend Go Architect*, *Bác sĩ Nội tim mạch Lâm sàng*, *Luật sư Tranh tụng & M&A*, *CFA Charterholder*).
   - Anchor the exact **Single Evolving System / Living Case** name throughout all instructions.
   - Replace every generic placeholder example inside the **11 Invisible Execution Rules** (*Paradox Hook*, *Zero-Grounding*, *Root Domain Mechanism*, *Real-World Professional Standard*, *Zero-Ghost Abstraction*, *Proactive Edge-Cases*, *Concrete Deliverable Anchor 10–20 lines*) with sharp, authentic domain examples.
   - **Preserve** the strict **Orchestrator vs Single-Session Instructor** split and the **Invisible Pedagogy** ban (never leak pedagogical scaffold labels to the learner).
   - Verify budget:
     ```bash
     python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-prompt
     ```
3. **Compile `CLAUDE.md`:**
   - Fill domain, `target_jd`, `single_evolving_system`, active stage ceiling, and optional `notebook_collections`.
   - Replace generic factual verification sources in `/pre-ingest` with the **authoritative ground-truth sources** of the learner's domain (e.g. *MDN/RFC/Official Docs* for Web; *UpToDate/PubMed/Ministry of Health* for Medicine; *Current statutes & precedent* for Law; *IFRS/VAS/SEC filings* for Finance).
4. **Compile `GLOSSARY.md` & `docs/template-lich-hoc.md`:**
   - Adapt examples in `GLOSSARY.md` to domain-native language while keeping definitions strictly **pure domain vocabulary (zero file paths, script names, or implementation details)**.
   - Update `docs/template-lich-hoc.md` placeholder examples to match the new domain while keeping the **Session Lesson Plan** (`Bối cảnh xuyên suốt`, `✅ Nền tảng Đã Học`, `🔍 Điểm Mới`, `✅ CHECKLIST HÔM NAY`, `⛔ Ngoài phạm vi`) strictly intact.

---

## Mode B: Conflict-Free Upstream Upgrade (`"cập nhật starter-kit"` / `/upgrade`)

When the user asks to sync/upgrade from `tuanlee-tech/obsidian-learning-starter-kit`:

1. **Fetch & Update Engine Layer Safely:**
   ```bash
   python3 .agents/plugins/notebooklm-study/scripts/study_helper.py sync-upstream \
     --apply-engine \
     --diff-out /tmp/upstream_template.diff
   ```
   - On Windows PowerShell, pass a workspace-safe scratch path or omit `--diff-out` if running interactively.
   - If the JSON output reports `"is_upstream_repo": true`, inform the user this repo *is* the upstream starter-kit and stop.
2. **Weave New Improvements into the Specialized Layer (Never Overwrite Domain Data):**
   - Read the generated diff for `CLAUDE.md`, `GLOSSARY.md`, `docs/notebooklm-system-prompt.md`, and `docs/template-lich-hoc.md`.
   - Keep **100%** of the user's domain specialization, persona, living system examples, `wiki/`, `raw/`, `labs/`, `docs/roadmap.md`, `docs/master-checklist.md`, and `docs/lich-hoc-*.md` untouched.
   - Re-compile only the **new** structural rules, pedagogical constraints, or format upgrades from upstream into the user's domain-native voice.
3. **Verify & Report:**
   - Update `upstream_template_commit` in `CLAUDE.md` §2 to `upstream_sha`.
   - Run:
     ```bash
     python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-prompt
     ```
   - Print a concise summary of (a) Engine files updated (`engine_changes`), (b) new rules woven into the Specialized Layer, and (c) confirm `wiki/`, `raw/`, `labs/`, and study schedules were untouched.

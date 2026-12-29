---
name: study-init
description: >-
  Use this skill when the user runs `/init`, asks to initialize a new learning
  vault/domain (Clean Slate), sets up a freshly cloned vault on a new machine,
  asks to run a health check on the NotebookLM MCP connection (`uv`/`uvx`, auth
  cookies, prompt budget — "khởi tạo", "kiểm tra kết nối", "health check",
  "cài mcp"), or asks to re-benchmark an existing roadmap against fresh JDs or
  exam blueprints ("cập nhật roadmap theo JD mới", "re-benchmark roadmap").
---

# Vault Init, NotebookLM MCP Health Check & Scope Circuit Breaker

Run a full cross-platform health check of the NotebookLM MCP stack (Windows / macOS / Linux / Android AGY), delegate missing setup cleanly via `notebooklm-connect`, and — if the vault is Clean Slate — execute the **Adaptive Discovery → 3-Lock Hard Scope Circuit Breaker (`Breadth × Depth <= 20 weeks`) → Single Evolving System & 4-Stage Spiral Blueprint Approval Gate → Lean Repo Scaffold** workflow. On already-initialized vaults, safely stop after Health Check unless the user explicitly asks to run a non-destructive Re-Benchmark (Phase 3).

---

## Phase 1: Full Environment & Live MCP Health Check (Always Run First)

1. Run the cross-platform helper (`python` on Windows/Android or `python3` on macOS/Linux):
   ```bash
   python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-env --live
   ```
   Inspect `uv`/`uvx` (or `android_status` on Android), `doctor.ok`, `prompt_check.ok` (`<= 8,350` chars from `# SYSTEM INSTRUCTION`), `sources_dir_exists`, and `clean_slate`.
2. If MCP tools are loaded, call `server_info()` and `notebook_list()`.
3. Present a concise Health Check table (`✅` / `❌`).
4. If anything is `❌`, invoke **`notebooklm-connect`** and re-run `check-env --live` until ready.
5. **Post-Health-Check Routing:**
   - If `clean_slate == false` and the user only asked `/init` or `"kiểm tra kết nối"` → report ready and **STOP**.
   - If `clean_slate == false` and the user explicitly requested a re-benchmark → jump to **Phase 3**.
   - If `clean_slate == true` → proceed to **Phase 2**.

---

## Phase 2: Clean-Slate Domain Onboarding (Single Evolving System + Scope Circuit Breaker)

> **Model Tier Tip (1 line, non-blocking):** Designing a realistic Season 1 roadmap works best on a **High / Deep Reasoning tier** (`Claude Sonnet 5.5 (High)` or `Gemini 4 Neon (High)`).

### Step 2A: Adaptive Discovery Interview (2–3 Short Rounds)

1. **Apply-Now Test & Ground-Truth Mode (Round 1):**
   - Ask the **Apply-Now 8–12 Week Test**: *"Nếu 8–12 tuần nữa phải đi phỏng vấn / ứng dụng thực chiến, bạn nhắm vào **đúng 1 vai trò / mục tiêu duy nhất** nào?"*
   - Ask for Ground-Truth Anchor Mode (`1` User-provided JD/Syllabus/Spec, `2` Agent Deep Search, `3` Hybrid *(Recommended for career)*, `4` Fast-Start Synthesis).
2. **Breadth, Baseline & Realistic Time Budget (Round 2):**
   - Clarify **role shape**: *1-domain Specialist* (can span `T1 → T4` inside 1 role) OR *Full-Stack Entry / Junior* (**single unified language stack, automatically locked to `T1 + T2` for Season 1**).
   - **Quỹ thời gian thực tế (`weekly_hours`):** Realistic hours per week.
   - **Baseline / Skip List:** Fundamentals the learner already masters (credited, not re-taught).
3. **Single Evolving System & Sources (Round 3):**
   - Propose **1 Single Evolving System / Living Anchor Case** (e.g., an evolving web app, clinical case series, financial model, or legal contract lifecycle) that naturally breaks across **4 Breaking Thresholds (`T1 → T2 → T3 → T4`)**.
   - Confirm study sources (`sources/`, Drive, URLs, or Agent-curated official docs).

### Step 2B: Run the 3-Lock Hard Scope Circuit Breaker (Mandatory)

Before presenting any Blueprint, run:
```bash
python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-scope \
  --hours <total_season1_hours> \
  --weekly-hours <weekly_hours> \
  --employable-weeks <week_to_t2_job_ready> \
  --roles <target_jd_count> \
  [--is-fullstack-entry] \
  --max-stage <T1|T2|T3|T4>
```
If `"circuit_breaker_triggered": true`:
- **Refuse to generate a Mega-Roadmap.** Print the exact reality check (weeks & months required) and show the violations:
  1. **Single-Role Rule:** Exactly `1` target JD per Active Season.
  2. **Horizon Cap (`Breadth × Depth <= 20 weeks`):** Never exceed `20` weeks in Season 1. For *Full-Stack Junior*, lock Season 1 ceiling to `T1 + T2` on 1 unified language stack (no distributed infra/internals).
  3. **Time-to-Employable Gate (`T2 <= 12 weeks`):** Reach the **`Job-Ready Checkpoint` (`T2`)** within 12 weeks.
- Park every excess track, specialty, or `T3–T4` horizon into **`.backup-horizons/`** (hidden from Obsidian UI, preserved in Git) and re-run `check-scope` until `"ok": true`.

### Step 2C: Mandatory Blueprint Approval Gate (STOP Before Writing Files)

Present a concise **Season 1 Spiral Blueprint** for user approval (`"Duyệt"`):
- **Target JD & Scope Check:** `check-scope` summary (`total_weeks`, `T2` week, `max_stage`).
- **Single Evolving System & 4 Breaking Thresholds (`T1..T4`).**
- **4–5 Flat Spiral Pillars** (showing only Season 1 active scope; excess items listed under **Parked Horizon → `.backup-horizons/`**).
- **Credited Baseline** (skipped or `< 5`-day Short Closure).
- **Week 1 Preview (`5-Day Mastery Arc`):** `1–2` Core Concepts, `70%` Invariant / `30%` Tooling + Day 4 `Break-and-Fix Lab` + Day 5 `Trade-off & Causal Bridge`.

### Step 2D: Lean Repo Scaffold (After `"Duyệt"`)

1. Write `docs/scope-benchmark.md` (when Ground-Truth Mode `1–3` was used).
2. Update `CLAUDE.md` §2 (`ĐÃ KHỞI TẠO`, domain, target JD, Single Evolving System, active Season 1 max stage).
3. Update `docs/notebooklm-system-prompt.md` with domain-adapted Mentor persona & examples; verify `study_helper.py check-prompt` (`<= 8,350` chars).
4. Write `docs/roadmap.md` around the **Single Evolving System**, **4 Breaking Thresholds**, **Spiral Pillar Matrix**, **Tier Promotion Gates**, and pointer to `.backup-horizons/` (if anything was parked).
5. Update `wiki/00-master-hub.md` **cleanly without empty `⏳ Chưa mở` pillar folders** — create each `wiki/<pillar>/00-index-<pillar>.md` lazily only when its first lesson is ingested.
6. Create `docs/gates/gate-t2-job-ready.md` (and `gate-t3-under-the-hood.md`, `gate-t4-senior-architecture.md` if Season 1 reaches `T3/T4`) from `docs/gates/template-gate.md`, and initialize `labs/` README/workspace if applicable.
7. Generate `docs/lich-hoc-tuan-1.md` following `weekly-study-plan` (**5-Day Mastery Arc**, `week-meta` header, `<= 2` core concepts) and verify with:
   ```bash
   python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-week docs/lich-hoc-tuan-1.md --strict
   ```
8. Hand off with *"Tạo bài W1D1"* (and remind the user they can switch to Fast tier for day-init + `/teach`).

---

## Phase 3: Non-Destructive Re-Benchmark (Already-Initialized Vaults Only)

Run ONLY when `clean_slate == false` and the user explicitly asks to re-benchmark/expand the roadmap:
1. Read `CLAUDE.md`, `GLOSSARY.md`, `docs/roadmap.md`, `wiki/00-master-hub.md`, and `docs/gates/`.
2. Evaluate any requested expansion through **`study_helper.py check-scope`** (do not silently inflate Season 1 past 20 weeks).
3. Present a **Non-Destructive Proposed Diff** (zero existing `wiki/` pages deleted; deferred items parked in `.backup-horizons/`).
4. Upon `"Duyệt"`, update `docs/scope-benchmark.md` (if used), `docs/roadmap.md`, and append an entry to `wiki/log.md`.

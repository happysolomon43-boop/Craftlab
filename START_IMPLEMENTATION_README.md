# Start Here — Implementation Workflow README

This repo holds the **workflow and blueprint** for building **CraftLab** (`CraftLab_Blueprint_v6.3.md`) across separate AI chats from a clean start (`P0` through `P8`).

## 1. Core Workflow Files

| File | Purpose |
| --- | --- |
| `START_IMPLEMENTATION_README.md` | This handoff guide — read first in every new chat. |
| `IMPLEMENTATION_PROGRESS.md` | Live progress tracker (`Resume Pointer`, phase status table, and **Major Implementation Log**). |
| `CraftLab_Blueprint_v6.3.md` | Complete self-contained build blueprint (`P0–P8`, `67` error codes, `37` schemas + `W1`, `21` CLI commands, `60` modules, `30` directing files). |
| `AGENTS.md` / `CLAUDE.md` | Identical operating instructions and Colab GPU rules for every coding agent session. |

## 2. Mandatory Progress-Tracking Rule (For Every AI Agent)

> **Update `IMPLEMENTATION_PROGRESS.md` after every major implementation — NOT only at the end of a phase.**

Whenever you finish a **major implementation** inside a phase, update `IMPLEMENTATION_PROGRESS.md` right away:
1. Add one concise row to **Major Implementation Log** (date UTC, phase ID, what was implemented, key files changed, exact verification command + pass/fail result, and any open issue).
2. Update the **Resume Pointer** (`Last Completed`, `Next Active`, `Active Sub-Step`, `Open Blockers`, `Last Updated`) so a brand-new chat can continue with zero guesswork.
3. Flip the phase/milestone status in the **Phase Status** table (`todo` → `in_progress` → `done` / `blocked`).

**What counts as a major implementation?**
- Landing a core module/schema/contract (`core/{io,clock,schemas,checks,store}.py`, `memory/journal.py`, `wire/protocol.lock`, etc.).
- Wiring a directing atelier/rubric batch or CLI command.
- Completing a paired positive/negative control test (`PC01–PC14` / `NC01–NC14`).
- Finishing a phase verification gate (`python3 -m unittest tests/test_p*_*.py -v`).

*(Do **not** spam the log for tiny typo fixes, single-line edits, or intermediate failed retries — log completed, verified milestones.)*

## 3. Build Sequence (`P0` → `P8`)

1. **`P0` — Spine:** `core/`, `memory/journal.py`, `production/{tokens,screenplay,animatic}.py`, `universe/patches.py`, `vocab/*.yaml`, `wire/protocol.lock` (`craftlab-wire/v6.3`).
2. **`P1` — Thin slice:** First end-to-end playable scene (`study`, `make`, `status`, `ep va-ingest`).
3. **`P2` — Transcription & calibration:** `M2` + `transcribe calibrate`.
4. **`P3` — Grouping, Fingerprint & Moment Library:** `intake remove`, `fingerprint review`, sealed sets.
5. **`P4` — Production, SFX Atelier & Rehearsal Drills (`M13`):** `ep sfx-ingest`, `sfx list`, `learn`, `playbook`.
6. **`P5` — Guard & Show Foundry:** `guard ledger-update`, `show new`.
7. **`P6` — Studio Bridge & Wire (`craftlab-wire/v6.3`):** `compile probe-studio`, `refs retire-source`, audition `recipe.json` → Show Lock.
8. **`P7` — Universe, Resume & Owner Loops:** `note`, `resume [--watch]`, `owner_verdict()` at Owner ②.
9. **`P8` — Range Proof:** `3` unrelated creators end-to-end with zero code/manual edits.

## 4. Standing Implementation Rules

- **Read before acting:** In every new chat, read `START_IMPLEMENTATION_README.md`, `IMPLEMENTATION_PROGRESS.md`, and the active phase section of `CraftLab_Blueprint_v6.3.md`.
- **Native, phase-free code (`§2.1`, #10):** Never put phase labels (`P0`–`P8`, `Phase 1`, `TODO: Phase 2`) inside production code, comments, docstrings, schemas, CLI output, or directing docs — phase labels live strictly in the blueprint plan, test filenames, and `IMPLEMENTATION_PROGRESS.md`.
- **No edit notes or inventing:** Follow `CraftLab_Blueprint_v6.3.md` 1:1 (exact schemas, exact `ERR_*` codes, exact math). Do not invent alternate wire contracts or silently weaken gates.
- **Keep working tests green:** Run the active phase’s unittest target before advancing; stop at phase boundaries and report pass/fail results honestly.
- **Cross-repo wire parity:** `wire/protocol.lock` (`craftlab-wire/v6.3`) and `W2–W12` schemas must stay byte-for-byte aligned with `CraftLab_Studio_Blueprint_v1.1.md` in `happysolomon43-boop/roblox-reference-studio`.

## 5. Copy-Paste Prompt for Any New Chat

> Read `START_IMPLEMENTATION_README.md`, `IMPLEMENTATION_PROGRESS.md`, and the active phase section of `CraftLab_Blueprint_v6.3.md`.
>
> Continue from the **Resume Pointer** in `IMPLEMENTATION_PROGRESS.md`. Update `IMPLEMENTATION_PROGRESS.md` after **every major implementation** (not just at phase exit). Keep production code native and phase-free, match every schema/CLI/`ERR_*` contract 1:1, run the phase’s verification command, and report honest pass/fail results before moving to the next phase.

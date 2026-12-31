# CraftLab — Blueprint

*Version 6.3*

CraftLab studies a creator’s videos until it understands how that creator thinks, writes, talks, acts, shoots, cuts, scores and designs. It then makes new episodes—with new characters, a new world and new stories—that carry the same creative fingerprint, writes each one as a filmmaker’s screenplay and renders it through `CraftLab Studio`. It gets better at the work by re-staging the creator’s own scenes and learning from the difference.

This is a **self-contained build specification**: architecture, unified Score timeline and its screenplay form, universal vocabularies, all 14 mechanisms, all 30 craft manuals, exact math and deterministic algorithms, error code registry, strict data and wire schemas, private store and Drive transport protocols, CLI contract, paired controls and phased verification plan (`P0`–`P8`). Numeric accuracy bars, distance thresholds and retrieval weights are calibrated starting defaults tuned on real footage during calibration (`P2` onward).

---

## 1. The target: a creative fingerprint

### 1.1 What is captured

| Layer | The question it answers | What that includes |
|---|---|---|
| **Instinct** | What do they find worth making, and how do they turn it? | Premise moves, worldview, what they treat as normal, what they take seriously |
| **Shape** | How do they spend time? | Openings, build, turns, endings, energy arcs across the runtime |
| **Page voice** | How do their people build sentences? | Turn length, restarts, fillers, register collisions, evasion, wordplay, what goes unsaid |
| **Air voice** | How does it come out of a mouth? | Tempo, melody, stress, voice quality (creak, breath, press), pauses, overlaps, throwaways |
| **Performance** | What do face, eyes, hands and body do? | Action units, gaze habits, reactions, listening, gesture phases, effort weight/time/space/flow, stillness |
| **Picture** | Where is the viewer put, and what does the frame look like? | Shot design, cutting, composition, colour, light, texture, graphics and caption style |
| **Sound world** | What is heard besides words? | Music entrances and exits, diegetic and comment effects, silence, room |
| **Coupling** | What happens together, and in what order? | A cut landing inside a syllable, a blink before a reply, music dying on a reveal |
| **Refusals** | What would others do here that they never do? | Skipped explanations, missing apologies, shots or beats they will not use |

Coupling and refusals hold much of a creator’s identity, and neither appears in averages taken one channel at a time.

### 1.2 Choice, circumstance and identity

Every observed trait carries an explicit field `disposition ∈ {"choice", "circumstance", "identity"}`:

| Disposition | Meaning | Mechanical fate |
|---|---|---|
| **`choice`** | Done on purpose or by reliable instinct | Replicated as faithfully as the target medium allows |
| **`circumstance`** | Forced by budget, equipment or place: webcam exposure, room echo, a locked tripod because nobody held the camera | Stripped automatically by `M7` (`foundry.py`) and `M11` (`pack.py`), unless the owner flips it to `choice` during review |
| **`identity`** | Their face, voice timbre, name, handles, catchphrases, characters, specific jokes and stories, logos, theme music | Quarantined to the private Identity Ledger (`M6`); scrubbed from writer packets; blocked in output |

The working rule is **replicate how they create, not what they created**.

---

## 2. System architecture and lifecycle

### 2.1 Design decisions

1. **Mechanics in code, judgment in models, authority with the owner.** Counting, alignment, splicing, solving, hashing, patching, caching, transport and hard boundaries are deterministic Python. Reading scenes, writing, improvising, directing and judging are model work guided by versioned craft manuals (§6).
2. **One Score from source to screen.** Source videos, new episodes, compiled Studio packages and round-trip render measurements all share one timeline format (§3). Nothing is summarised into a thinner format on the way.
3. **Moments teach, numbers steer, theory explains.** Real moments carry texture no statistic holds. Numbers keep proportions honest. Written theory explains why. Creative agents receive all three.
4. **Whoever creates has studied the source.** Writers read scrubbed creator moments; directors hear creator delivery and watch creator frames. Originality is enforced rigorously on what comes out (§8), not by blinding creative roles.
5. **Universal vocabularies, discovered content.** Faces use FACS action units, movement uses Laban effort, gestures use Kendon phases, speech uses Jefferson notation, film uses shot grammar. Habits, structures and mechanisms are discovered per corpus rather than picked from preset menus.
6. **Understanding is proven by prediction, skill by re-creation; style passes within their own variation.** A fingerprint earns trust by predicting sealed videos (§5.5), a change to the craft earns its place by re-staging the creator’s scenes more faithfully (§11.6), and an episode passes style checks when it sits no further from the creator than their own groups sit from one another (§11.2).
7. **Checks ride along.** Work streams while checks run. Only harm, missing rights, copying, broken canon/locks, sealed exposure, unbuildable output, Studio protocol drift or store integrity faults stop it (§12).
8. **One Score, readable as a page.** Source videos can be read as screenplays, new episodes are written as screenplays, and code keeps each page and its Score identical (§3.8).
9. **The creator is the answer key.** Self-improvement is measured against what the creator actually did, on scenes the change was not drawn from, and the owner checks the judge (§11.6).
10. **Native, phase-free implementation.** Source code, comments, docstrings, schemas, configs, CLI output, error messages, and craft manuals contain **zero** build-phase labels or scaffolding wording (never `"Phase 1"`, `"P2"`, `"added in..."`, `"migrated from..."`, or `"TODO: Phase 3"`). Every module integrates cleanly as if it were always part of one unified tool — zero bolted-on layers, zero leftover shims, zero bloat.

### 2.2 The flow and fourteen mechanisms

```text
SOURCE VIDEOS
   │  M1 Intake (rights, duplicate grouping, confounds, sealed sets)
   ▼
SCORES  ◄── M2 Transcription (instruments)  +  M3 Study (readers)  ──►  CREATOR PAGES
   ▼
FINGERPRINT (M5)  =  Instinct Book · Moment Library · Measures
   │                        ▲
   │                        └── Instinct Exam on sealed videos
   ▼
SHOW (M7, M8)     bible · cast · voices · look · sets · audition reel · canon
   ▼
EPISODE (M9)      pitch → break → improv → screenplay → voice → performance → camera → sound → table read
   │  M10 compile · M11 reference pack · M14 transport
   ▼
CRAFTLAB STUDIO (Blender)  ──►  previs → go → final film + stems + readback log
   │  M12 Dailies: technical checks + film measured back into a Score + blind viewing
   ▼
RELEASE (film + screenplay)  ──►  M13 Memory: journal, taste, audience retention
                                        │
M9 reads each Playbook  ◄──  M13 Learning: departments re-stage the creator’s scenes

M4 Orchestrator runs every agent in every stage.    M6 guards originality and safety.
```

Stages stream per video and per draft, waiting for the full set only for duplicate grouping, Fingerprint assembly, Instinct Exam and the tournament. Each artifact has one owning mechanism; repairs and edits emit new content-addressed versions rather than mutating prior outputs.

| # | Mechanism | Exclusive objects owned | Package |
|---|---|---|---|
| **M1** | Intake | Source rights records, duplicate groups, context/confound tags, sealed set assignments | `craftlab/intake/` |
| **M2** | Transcription | Measured Score tracks, kinetics, per-`(track, build, modality)` trust certificates | `craftlab/transcribe/` |
| **M3** | Study | `intent`/`audience` tracks, studies, premise moves, discovered codes, forecast refusals, couplings, arcs, dispositions | `craftlab/study/` |
| **M4** | Orchestrator | Agent packets, memos, run records (`shown_moment_ids[]`), model auditions, derivation cache, budgets | `craftlab/orchestrator/` |
| **M5** | Fingerprint | Instinct Book, Moment Library, Measures, Personas/Pairs/Signatures, Instinct Exam receipts | `craftlab/fingerprint/` |
| **M6** | Originality & Safety | Private Identity Ledger, writer moment scrubber, byte-bound originality & safety verdicts | `craftlab/guard/` |
| **M7** | Show | Show bible, circumstance filter, cast profiles, look/set kits, signature cooldowns, audition reel, Show Lock | `craftlab/show/` |
| **M8** | Universe | Story-time canon, arcs, scoped notes, freshness, pitch slate, locks, patches, alias breakouts | `craftlab/universe/` |
| **M9** | Production | Breaks, improv, screenplays, punch-up patches, voice scores/takes, solved Scores, animatics, table read | `craftlab/production/` |
| **M10** | Compiler | Verified Studio capability lock, dry-run feasibility, intent list, deterministic Studio packages | `craftlab/compile/` |
| **M11** | Reference pack | Animatic ref, aggregated motion dynamics, style frames, technique index, House graduations | `craftlab/refs/` |
| **M12** | Dailies | Technical checks, within-variation reports, readback/pixel/blind-viewing findings, fix routing | `craftlab/dailies/` |
| **M13** | Memory & Learning | Hash-linked journal, state projections, audience retention, drills, misses, Playbooks, change trials, variety watch, House taste | `craftlab/memory/` |
| **M14** | Transport & Compute | Atomic Drive packages, Studio runner bridge, GPU leases & reaper, 7-step return ingest | `craftlab/transport/` |

### 2.3 Episode hash chain, lifecycle and release rule

Every episode advances through an immutable chain of canonical SHA-256 digests:

`fingerprint → show_lock → episode_score → studio_package → render_receipt`

Changing one byte anywhere creates a new digest and invalidates downstream verdicts, packages and approvals.

```text
PITCHED (M8) ──► BRIEFED (Owner ①) ──► IN_PRODUCTION (M9 + M10 dry-run)
  ──► TABLE_READ_READY (M9 animatic + tournament) ──► TABLE_READ_APPROVED (Owner ②: locks pending canon)
  ──► COMPILED (M10 + M6 check) ──► SENT (M14 → Studio inbox)
  ──► PREVIS_IN (Studio) ──► PREVIS_OK (M12 → writes control go)
  ──► RENDER_IN (Studio) ──► DAILIES_CHECKED (M12 technical + variation + landing)
  ──► FINAL_APPROVED (Owner ③) ──► RELEASED (M8 assigns release #, commits canon, logs signature uses)
  ──► PUBLISHED (Owner records platform_id; M13/M14 ingests audience drop)
```

Any state prior to `RELEASED` may transition to `ABANDONED`, discarding pending canon facts. State is projected purely from `M13` journal events; illegal transitions raise `ERR_STATE_INVALID`.

```python
def releasable(ep) -> bool:
    c = ep.chain  # fingerprint, show_lock, episode_score, studio_package, render_receipt
    require(receipt(c.render_receipt).package_sha256 == c.studio_package
            and package_manifest(c.studio_package).episode_score_sha256 == c.episode_score
            and episode_score(c.episode_score).show_lock == c.show_lock,
            "ERR_CHAIN_MISMATCH")
    for target_digest in (c.episode_score, c.render_receipt):
        for check in ("originality", "safety"):
            v = verdict(check, target_digest, build=current_guard_build(check))
            require(v is not None, "ERR_VERDICT_MISSING")
            if v.result != "pass":
                raise CraftLabError(v.hits[0].code, target=target_digest)
    require(owner_approved(c.episode_score) and owner_approved(c.render_receipt), "ERR_UNAPPROVED")
    assert_dailies_technical_passed(c.render_receipt)   # raises specific §11.1 ERR_* on failure
    assert_canon_ok(ep)                                 # raises ERR_CANON_CONFLICT
    assert_locks_intact(ep)                             # raises ERR_LOCKED_EDIT / ERR_LOCKED_GAP_DRIFT
    assert_signature_cooldown_ok(ep)                    # raises ERR_SIGNATURE_COOLDOWN
    return True
```

`current_guard_build("originality")` hashes guard code + Vault Identity Ledger digest; `current_guard_build("safety")` hashes guard code + Safety Policy + `SAFETY_RUBRIC.md` digest. Updating either automatically re-screens unreleased work in the background.

#### Staleness and invalidation matrix

| Upstream change | Automatic mechanical consequence |
|---|---|
| Source video removed or rights revoked | Transitive `purge()` deletes derived Scores, moments and caches; dependent Fingerprints raise `ERR_STALE_FINGERPRINT` until rebuilt |
| `M2` detector code or weights changed | Scoped `build_digest` misses cache; track resets to `trust = "off"` until calibration passes for that modality |
| Identity Ledger or Safety Policy updated | `current_guard_build()` changes; unreleased verdicts void and re-screen; released episodes scan and flag hits |
| Craft manual edited by hand | New `derivation_key`; drills run old against new and a loss is a `Flag` for the owner; lessons are re-proved by removal (§11.6) |
| Model cast changed for a role | Role re-auditions before serving new waves; its department’s lessons are re-proved by removal |
| Studio capability or `wire/protocol.lock` changed | Capability lock invalidates (`ERR_PROTOCOL_DRIFT` / `ERR_CAPABILITY_MISMATCH`) until re-probed |
| Show kit or character rig changed | Increments Show Lock `lock_version`; in-flight episodes finish on their pinned lock |
| Canon fact appended at `story_time = t` | Unreleased episodes with `story_time >= t` re-verify `canon_ok()` before compile and release |
| Any Score byte edited | New `episode_score` digest; unchanged lines reuse cached stems; verdicts and approvals re-verify on the new digest |
| Playbook lesson adopted or retired | New `derivation_key`; applies to episodes briefed afterwards |
| `screenplay.py` changed | Stored pages re-render; the round trip must hold before any new episode (`ERR_PAGE_DRIFT`) |

### 2.4 Where the owner comes in

| When | Decision | Typical time |
|---|---|---|
| Once per creator | **Fingerprint review:** “Is this them?” (§5.6) | 15–30 min |
| Once per show | **Show approval:** audition reel and style frames (§7.1) | 10 min |
| Each episode ① | **Pitch:** pick one of five cards or type a one-line spark | 1 min |
| Each episode ② | **Table read:** read the page, watch the animatic; mark, lock or approve (at times one blind two-version scene) | 5–8 min |
| Each episode ③ | **Final cut:** approve the rendered film | 3 min |

Everything between decisions runs from `craftlab make <show>`. Every decision lands on one local review screen showing the deliverable, automatic fixes, flagged limitations and notes; re-approval after an edit leads with the diff.

### 2.5 Mechanical access boundaries

Four boundaries are enforced strictly in deterministic Python:

1. **Local-only egress guard (`intake/rights.py`, `core/store.py`):** Every media read passes through `open_media(video_id, dest)` (`dest ∈ {"local", "cloud"}`). Sending a `local_only` source to cloud storage, rented GPU compute or a hosted model API raises `ERR_LOCAL_ONLY_EGRESS`. Raw `local_only` media blobs live in `$CRAFTLAB_VAULT/local_objects/` and are never packed into Drive Vault sync archives.
2. **Sealed-set isolation (`core/store.py`):** Sources assigned `sealed ∈ {"exam", "final"}`—and any Scores derived from them during exam runs—cannot be read by `M3` study, `M5` Moment Library indexing, `M4` creative packets or `M9` production (`ERR_SEALED_ACCESS`). Only the `M5` Instinct Exam runner (running `M2` internally as needed) and `M6`’s 1-bit sealed n-gram checker may read sealed artifacts.
3. **Outbound Studio, git and writer-scrub boundaries (`guard/ledger.py`, `compile/`, `refs/`):**
   - Zero creator media, transcripts, names or Identity Ledger entries ever enter git or any `CraftLab Studio` package.
   - Before retrieved moments enter a writer packet, `guard/ledger.py` replaces all Identity Ledger names, handles and catchphrases with neutral placeholders (`[PERSON_1]`, `[PLACE_1]`, `[PHRASE_1]`), and `M4` logs `shown_moment_ids[]` on `craftlab.run/v1` so `M6`’s `Same idea` check always inspects every moment shown to that agent.
4. **Drill isolation (`memory/drills.py`):** A drilled group leaves retrieval for its drill, the erased part never enters the packet, and groups that judge a change never reach the Coach that drafted it (`ERR_DRILL_LEAK`). Drills read study groups only.

---

## 3. The Score and universal vocabularies

A **Score** (`craftlab.score/v1`) is a multi-track timeline of one stretch of film: every channel of performance, picture, sound, intent and audience state sits on its own stave on one exact clock.

### 3.1 Clock and exact rational timebase (`core/clock.py`)

All time is integer samples at **`SR = 48_000` Hz**. Source frame times derive strictly from container timestamps (`pts × exact Fraction(time_base)`), never from an assumed frame rate, keeping VFR uploads exact:

```python
from fractions import Fraction
import math

SR = 48_000
def ms(n: int) -> int: return n * (SR // 1000)

def vfr_frame_table(video_pts: list[int], video_tb: Fraction,
                    audio_start_pts: int, audio_tb: Fraction,
                    video_dur_pts: list[int]) -> list[tuple[int, int]]:
    origin_s = min(video_pts[0] * video_tb, audio_start_pts * audio_tb)
    table = []
    for i, pts in enumerate(video_pts):
        t0 = math.floor(((pts * video_tb) - origin_s) * SR)
        next_s = (video_pts[i + 1] * video_tb) if i + 1 < len(video_pts) else ((pts + video_dur_pts[i]) * video_tb)
        t1 = max(t0 + 1, math.floor((next_s - origin_s) * SR))
        table.append((t0, t1))
    return table

def frame_at(sample: int, fps_num: int, fps_den: int) -> int:
    return round(Fraction(sample * fps_num, SR * fps_den))

def frame_start_sample(frame: int, fps_num: int, fps_den: int) -> int:
    return math.floor(Fraction(frame * SR * fps_den, fps_num))

def episode_clock(raw_samples: int, fps_num: int, fps_den: int) -> tuple[int, int]:
    frames = math.ceil(Fraction(raw_samples * fps_num, SR * fps_den))
    samples = math.ceil(Fraction(frames * SR * fps_den, fps_num))
    return frames, samples
```

At `fps = [24000, 1001]`, every frame is `2,002` samples: `episode_clock(3_263_260, 24000, 1001) == (1630, 3_263_260)`, `frame_at(132_000, 24000, 1001) == 66`, `frame_at(1001, 24000, 1001) == 0` and `frame_at(3003, 24000, 1001) == 2`; at `[30000, 1001]`, `episode_clock(8009, 30000, 1001) == (6, 9610)` and `frame_start_sample(1, 30000, 1001) == 1601` (pinned identically in `wire/vectors/clock.json`). Every scene starts on an exact whole-frame boundary (`frame_start_sample(scene_start_frame, *fps)`) so revising an earlier scene leaves later scenes’ internal frame timing and render hashes invariant. Span events use half-open integer intervals `t: [t0, t1]` (`0 <= t0 < t1`); instantaneous point events (cuts, punch-ins) use a single non-negative integer `t: int`.

### 3.2 Structural levels

`video → sequence → scene → beat → turn`

A **beat** ends when something changes: what someone wants, the tactic they use, what is known, who holds status, or what the viewer expects. Time-occupying items carry permanent IDs: `L1, L2…` (spoken lines, with permanent word tokens `L1.w1, L1.w2…`), `V1…` (vocal noises), `A1…` (actions), `H1…` (holds) and `T1…` (timed text).

### 3.3 The fifteen tracks

In `craftlab.score/v1` (§13), the **`words`** track is serialized as the `line` and `vox` primitives inside `items[]` (alongside durational `action`, `hold` and `text` items); the remaining **14** layered staves live under `tracks{}`. Empty tracks stay `[]`; measured tracks carry `trust ∈ {"trusted", "approximate", "off"}`.

| Track | Holds | Vocabulary | Filled by |
|---|---|---|---|
| `words` | Every word and vocal noise (`items[]` `line`/`vox`) with permanent IDs | Verbatim text + delivery notation (§3.4) | Instruments |
| `prosody` | Pitch, loudness, rate, voice quality | Semitones/dB rel. speaker; ToBI accents/tones; jitter, shimmer, HNR, spectral tilt | Instruments + readers |
| `face` | Expression | FACS action units (`side`, `intensity` `0–1`, `onset/apex/release/offset`) | Instruments + readers |
| `gaze` | Eye target, blinks, shifts, shift lag | Partner, object, lens, away (dir); eye→head→torso lag | Instruments + readers |
| `head` | Nods, tilts, shakes, turns | Yaw/pitch/roll degrees and timing | Instruments |
| `body` | Posture and movement quality | Lean, openness, Laban effort vector (§3.5) | Readers + instruments |
| `gesture` | Hand and arm events | Gesture type and Kendon phases (§3.5) | Readers + instruments |
| `space` | Position, distance, orientation, business | Proxemic zone, facing, task | Readers |
| `camera` | Shot and movement | Size, angle, height, lens feel, composition, motion, easing | Instruments + readers |
| `edit` | Cuts, punch-ins and transitions | Type, offset to nearest stressed syllable, J/L overlap, zoom fixed centre | Instruments |
| `picture` | Colour, light, texture, design | OKLab palette, contrast ratio, key direction, grain, set/costume logic | Instruments + readers |
| `graphics` | Captions, cards, inserts, effects | Text, role (`caption`, `scene_text`, `insert`), style descriptor and animation | Instruments + readers |
| `sound` | Music, effects, silence, room | Typed audio events with dramatic function and stem scope | Instruments + readers |
| `intent` | Per person: what they are doing to whom | Objective, obstacle, transitive action verb, subtext, status | Readers |
| `audience` | The viewer’s state | Knows, expects, wants, feels; what this beat changed and why | Readers |

### 3.4 Delivery notation and deterministic tokenizer (`production/tokens.py`)

A compact subset of conversation-analysis (Jefferson) transcription shared by writers, instruments and the voice booth:

| Mark | Meaning | Token attachment |
|---|---|---|
| `[ ]` | Overlapping speech between turns | Emits paired span entry in `declared_overlaps[]` |
| `=` | Next turn latches with zero gap | Sets `gap_before_ms = 0` on latching turn |
| `-` | Cut off mid-word or mid-thought | Sets `cutoff: true` on preceding word token |
| `::` | Sound stretched | Sets `stretch: count("::")` on word token |
| `(0.6)` / `(.)` | Timed pause (s) / micro-pause (`150 ms`) | Sets `gap_after_ms` on preceding word or `gap_before_ms` at line start |
| `*word*` | Stressed operative word | Sets `stressed: true` |
| `WORD` | Louder (all-caps, len ≥ 2, excluding `keep_caps` acronyms) | Sets `dynamic: "loud"` |
| `°word°` | Quieter | Sets `dynamic: "quiet"` |
| `>words<` | Faster | Sets `tempo_tag: "fast"` on enclosed tokens |
| `<words>` | Slower | Sets `tempo_tag: "slow"` on enclosed tokens |
| `.hh` / `hh` | Audible in-breath / out-breath | Emits vocal token (`kind`: `"in_breath"` or `"out_breath"`) |
| `(h)` | Laugh inside a word | Sets `laughter_in_word: true` |
| `↑` / `↓` | Marked pitch jump up / down | Sets `pitch_jump` (`"up"` or `"down"`) on following word |
| `~word~` | Creaky voice | Sets `quality: "creak"` on enclosed tokens |

`parse_jefferson()` parses outer brackets and inline wraps without dropping `raw_text`, strips marks into structured token attributes, assigns sequential permanent IDs (`L{n}.w1…`), and raises `ERR_NOTATION_SYNTAX` on unclosed wraps, unmatched `[` overlaps or malformed pauses. Across `replace_words` patches (§7.2), Myers diff preserves existing `L{n}.w{k}` IDs for unchanged words and allocates fresh monotonically increasing IDs (`w{max+1}`) for insertions so anchors never drift.

### 3.5 Performance vocabularies (`vocab/*.yaml`)

1. **Face — `vocab/action_units.yaml` (FACS ↔ ARKit map):** Emotions are never stored as labels; action-unit combinations are.

| FACS AU | Name | Canonical ARKit Blendshapes |
|---|---|---|
| `AU1` | Inner brow raiser | `browInnerUp` |
| `AU2` | Outer brow raiser | `browOuterUpLeft`, `browOuterUpRight` |
| `AU4` | Brow lowerer | `browDownLeft`, `browDownRight` |
| `AU5` | Upper lid raiser | `eyeWideLeft`, `eyeWideRight` |
| `AU6` | Cheek raiser | `cheekSquintLeft`, `cheekSquintRight` |
| `AU7` | Lid tightener | `eyeSquintLeft`, `eyeSquintRight` |
| `AU9` | Nose wrinkler | `noseSneerLeft`, `noseSneerRight` |
| `AU10` | Upper lip raiser | `mouthUpperUpLeft`, `mouthUpperUpRight` |
| `AU12` | Lip corner puller | `mouthSmileLeft`, `mouthSmileRight` |
| `AU14` | Dimpler | `mouthDimpleLeft`, `mouthDimpleRight` |
| `AU15` | Lip corner depressor | `mouthFrownLeft`, `mouthFrownRight` |
| `AU17` | Chin raiser | `mouthShrugLower` |
| `AU18` | Lip pucker | `mouthPucker` |
| `AU20` | Lip stretcher | `mouthStretchLeft`, `mouthStretchRight` |
| `AU23` | Lip tightener | `mouthPressLeft`/`Right` + `mouthRollUpper`/`Lower` |
| `AU24` | Lip pressor | `mouthPressLeft`, `mouthPressRight` |
| `AU25` | Lips part | `jawOpen` (low) + `mouthClose` (0) |
| `AU26` | Jaw drop | `jawOpen` |
| `AU43` | Eyes closed | `eyeBlinkLeft`, `eyeBlinkRight` (sustained hold) |
| `AU45` | Blink | `eyeBlinkLeft`, `eyeBlinkRight` (pulse 120–180 ms) |

2. **Movement quality — `vocab/effort.yaml` (Laban Effort):** Four factors on `[-1.0, +1.0]`: **`weight`** (light → strong), **`time`** (sustained → sudden), **`space`** (indirect → direct), **`flow`** (free → bound). The first three give eight corners shared by voice, body and camera:

| Effort | Weight | Time | Space | Effort | Weight | Time | Space |
|---|---|---|---|---|---|---|---|
| **Punch** | `+1` strong | `+1` sudden | `+1` direct | **Press** | `+1` strong | `-1` sustained | `+1` direct |
| **Slash** | `+1` strong | `+1` sudden | `-1` indirect | **Wring** | `+1` strong | `-1` sustained | `-1` indirect |
| **Dab** | `-1` light | `+1` sudden | `+1` direct | **Glide** | `-1` light | `-1` sustained | `+1` direct |
| **Flick** | `-1` light | `+1` sudden | `-1` indirect | **Float** | `-1` light | `-1` sustained | `-1` indirect |

3. **Gesture & gaze — `vocab/gesture.yaml`:** Types `iconic`, `metaphoric`, `pointing`, `beat`, `emblem`, `adaptor`; Kendon phases `preparation → pre_hold → stroke → post_hold → retraction` (`stroke` anchored to stressed syllable); gaze targets `partner:<who>`, `object:<id>`, `lens`, `away:<dir>` with ordered shift lag `(eyes_ms, head_ms, torso_ms)`.
4. **Camera, prosody & seed codes — `vocab/camera.yaml`, `vocab/prosody.yaml`, `vocab/seed_codes.yaml`:** `size ∈ {ECU, CU, MCU, MS, MLS, WS, EWS, insert}`; `angle ∈ {eye, high, low, dutch, overhead}`; `height ∈ {eye, chest, waist, floor, high}`; `lens_feel ∈ {wide, normal, tele}`; `move ∈ {locked, pan, tilt, push, pull, track, handheld, whip, punch_in, punch_out}`; `easing ∈ {linear, ease_in, ease_out, ease_in_out, snap, overshoot}`; `edit_type ∈ {hard_cut, j_cut, l_cut, punch_in, punch_out, jump_cut, gradual, cutaway, insert_plate}`; ToBI accents (`H*`, `L*`, `L+H*`, `H+!H*`), contours (`rise`, `fall`, `scooped`, `level`, `fall_rise`), voice qualities (`clear`, `creak`, `breathy`, `pressed`, `whisper`, `falsetto`); minimal starter `seed_codes.yaml` extended equally by `M3` discovery.

### 3.6 Anchors: how coupling survives transfer

Every non-durational event stores both its resolved sample time (`t`) and its offset from its nearest **anchor** (`stressed_syllable`, `word`, `turn`, `item`, `action`, `cut`, `music_change`, `episode`):

```yaml
{id: fc1, who: p1, unit: AU4, side: both, intensity: 0.6, t: [42720, 74880],
 anchor: {kind: stressed_syllable, ref: "L1.w4", edge: start, ms: -110}}
```

“The brow drops 110 ms before the word that matters” transfers cleanly onto a new line of any length; an absolute timestamp cannot.

### 3.7 One moment, scored

A host of a home-repair channel removes the wrong part, stops, and carries on as if nothing happened:

```yaml
moment: m_0412
items:
  - {id: L1, kind: line, who: p1, raw_text: "and that just lifts right", t: [0, 62400]}
  - {id: L2, kind: line, who: p1, raw_text: "(1.4) .hh >so we’re not doing that<", t: [129600, 201600]}
tracks:
  sound:    [{t: [62400, 67200], kind: diegetic, what: "plastic snap"},
             {t: [62400, 129600], kind: silence, scope: ["music"], note: "workshop radio drops out"}]
  gesture:  [{who: p1, type: adaptor, what: "sets part down very gently",
              effort: {weight: -0.7, time: -0.8, space: 0.6, flow: 0.9}}]
  gaze:     [{who: p1, to: "object:part", t: [67200, 110400]},
             {who: p1, to: "lens", t: [110400, 129600]},
             {who: p1, to: "object:part", t: [129600, 201600]}]
  face:     [{who: p1, unit: AU45, intensity: 0.0, t: [110400, 129600], note: "no blinks during lens look"},
             {who: p1, unit: AU24, side: both, intensity: 0.4, t: [67200, 129600]}]
  camera:   [{size: MCU, move: locked}]
  edit:     [{note: "no cut across the silence"}]
  intent:   [{who: p1, objective: "look competent", obstacle: "just broke it",
              action: "to erase", subtext: "please nobody saw that", status: "defending high"}]
  audience: [{before: "expects a clean step", after: "knows it broke, knows the host knows",
              changed_by: "the host refusing to name it"}]
```

### 3.8 The page (`production/screenplay.py`)

A Score is exact, but nobody can feel a scene by reading it. The **page** is the same episode written as a screenplay: only what the camera sees and the microphone hears, in the order the viewer meets it. Writers think in pages, actors perform from them and the owner can judge one in a minute. It is plain-text Fountain, so it opens in screenwriting tools, with §3.4 marks inside speech and machine fields inside Fountain notes.

The page is a face of the Score, never a second source of truth. `parse_page()` reads writing into elements, `bind()` turns them into Score items with permanent IDs, and `render_page()` prints elements back out, whether they come from a new episode, an owner’s revision or a beat of a source video.

| Page element | Score |
|---|---|
| Heading `INT. NIGHT DESK - NIGHT` | `scenes[]`, its set from the Show Lock, time of day for light and room |
| `[[beat: b2; hero]]` | `beats[]` boundary and hero flag |
| Action paragraph | one `action` item `A#` carrying its sentence, blocked at Step 7 |
| `(0.9)` or `(.)` alone, or opening an action | authored `hold` |
| Speaker cue, `(V.O.)`, `(O.S.)`, `(PRE-LAP)` | `who`; off-screen placement; J-cut |
| `(to stall)` under a cue | that line’s action verb, for voice and body |
| Speech with §3.4 marks | `line` / `vox` items, `L#.w#` tokens, declared overlaps |
| `INSERT:` / `SUPER:` | `text` item plus plate or caption in `graphics` |
| `SOUND:` / `MUSIC:` | `sound` event anchored to the item before it |
| `SMASH CUT TO:` | `edit` event |

```fountain
INT. NIGHT DESK - NIGHT

[[beat: b1; set: desk_main; hero]]

Folders to the ceiling. INES squares the top one with both hands and does not look up.

ODED offers a bent clipboard across the counter.

INES
(to close the subject)
So that’s a *no*.

ODED
It’s not a- it’s a [not-yet.]

INES
[You’ve said] not-yet since *March*.

(0.9) Ines stops. She does not blink.

INSERT: a stamped sheet, "FORM 19-B: DENIED"

ODED
°It was a very early March.°

SMASH CUT TO:
```

```python
import re

HEADING    = re.compile(r"^(INT|EXT|INT\./EXT|I/E)\.?\s+\S")
TRANSITION = re.compile(r"^(>\s+\S.*|[A-Z ]+(TO|IN):|FADE OUT\.)$")
TAG        = re.compile(r"^\[\[(.+)\]\]$")
PAUSE      = re.compile(r"^\((\.|\d+(?:\.\d+)?)\)\s*(.*)$")
PAREN      = re.compile(r"\(([^()]*)\)")
CUE        = re.compile(r"^(@?)(.+?)(?:\s*\((V\.O\.|O\.S\.|PRE-LAP|CONT['’]D)\))?$")
MARKERS    = ("INSERT:", "SUPER:", "SOUND:", "MUSIC:")

def pause_ms(value: str) -> int:
    return 150 if value == "." else round(float(value) * 1000)

def is_caps_cue(name: str) -> bool:
    return name.isupper() and name[-1] not in ".:!?"

def speaker(line: str):
    forced, name, ext = CUE.match(line).groups()
    return (name, ext) if forced or is_caps_cue(name) else None

def speech(who: str, ext: str | None, lines: list[str]) -> list[dict]:
    out, said = [], []
    def flush():
        if said:
            out.append({"kind": "line", "who": who, "ext": ext, "raw_text": " ".join(said)})
            said.clear()
    for line in lines:
        require("[[" not in line, "ERR_PAGE_SYNTAX")
        paren = PAREN.fullmatch(line)
        if not paren:
            said.append(line)
            continue
        flush()
        if PAUSE.match(line):
            out.append({"kind": "hold", "ms": pause_ms(paren[1])})
        else:
            out.append({"kind": "play", "who": who, "text": paren[1]})
    flush()
    kinds = [e["kind"] for e in out if e["kind"] != "hold"]
    require(bool(kinds) and kinds[-1] == "line", "ERR_PAGE_SYNTAX")
    return out

def parse_page(page: str, cast_names: set[str] | None = None) -> list[dict]:
    out = []
    for block in re.split(r"\n[ \t]*\n", page.strip()):
        lines = [ln.strip() for ln in block.split("\n") if ln.strip()]
        while lines and (tag := TAG.match(lines[0])):
            out.append({"kind": "tag", "text": tag[1]})
            lines = lines[1:]
        if not lines:
            continue
        head = lines[0]
        if head.startswith("!"):
            text = " ".join(lines).removeprefix("!")
            out.append({"kind": "action", "text": text})
        elif HEADING.match(head):
            require(len(lines) == 1, "ERR_PAGE_SYNTAX")
            out.append({"kind": "scene", "text": head})
        elif head.startswith(MARKERS):
            marker, body = " ".join(lines).split(":", 1)
            out.append({"kind": marker.lower(), "text": body.strip()})
        elif len(lines) == 1 and TRANSITION.match(head):
            out.append({"kind": "transition", "text": head.removeprefix("> ")})
        elif len(lines) > 1 and (who := speaker(head)) and (cast_names is None or who[0] in cast_names):
            out.extend(speech(*who, lines[1:]))
        else:
            text = " ".join(lines)
            if pause := PAUSE.match(text):
                out.append({"kind": "hold", "ms": pause_ms(pause[1])})
                text = pause[2]
            if text:
                out.append({"kind": "action", "text": text})
    return out

def _needs_action_escape(text: str) -> bool:
    return bool(
        text.startswith("!") or HEADING.match(text) or text.startswith(MARKERS)
        or TRANSITION.match(text) or PAUSE.match(text) or speaker(text)
    )

def render_page(elements: list[dict]) -> str:
    blocks, pending = [], []          # parentheticals wait for their line
    for e in elements:
        kind = e["kind"]
        if kind == "play":
            pending.append(f"({e['text']})")
        elif kind == "hold" and pending:
            pending.append(f"({e['ms'] / 1000:g})")
        elif kind == "hold":
            blocks.append(f"({e['ms'] / 1000:g})")
        elif kind == "line":
            cue = e["who"] if is_caps_cue(e["who"]) else "@" + e["who"]
            if e["ext"]:
                cue += f" ({e['ext']})"
            blocks.append("\n".join([cue, *pending, e["raw_text"]]))
            pending = []
        elif kind == "tag":
            blocks.append(f"[[{e['text']}]]")
        elif kind == "scene":
            blocks.append(e["text"])
        elif kind == "action":
            blocks.append("!" + e["text"] if _needs_action_escape(e["text"]) else e["text"])
        elif kind == "transition":
            blocks.append(e["text"] if TRANSITION.match(e["text"]) else "> " + e["text"])
        else:
            blocks.append(f"{kind.upper()}: {e['text']}")
    return "\n\n".join(blocks) + "\n"
```

`parse_page(render_page(x)) == x` for every parsed page; a Score whose rendered page parses differently raises `ERR_PAGE_DRIFT`. `bind()` parses `[[key: value; ...]]` tag pairs, verifies unprefixed all-caps speaker cues against the show cast list (treating unknown two-line all-caps blocks such as `DOOR SLAMS` as action unless forced with `@`), and matches a revised page against the previous Score with the Myers diff that protects word IDs (§3.4), so unchanged IDs and anchors survive and only what changed is performed again. Cues in scripts without capital letters are written `@Name`. A wordless creator’s page is headings, action, holds, inserts and sound, with no special mode.

**One Score, three printings:** the **screenplay**, the **shooting script** (numbered scenes with camera and sound staves printed as notes) and **sides** (one performer’s scenes, for `human_va`). Every release files all three beside the film in `Lab/09_Views/<show>/<episode>/`. Face, gaze, gesture, camera and mix stay on their own staves, anchored to the page’s word and action IDs; `M10` compiles the Score, never the page.

---

## 4. Studying the creator

### 4.1 M1 Intake (`craftlab/intake/`)

**Rights broker (`rights.py`).** Every admitted video creates a `craftlab.source/v1` record (`sha256`, local path or Drive `file_id`/`revision` verified by MD5 with cycle-safe shortcut resolution, `basis ∈ {own_channel, creator_supplied, licensed}`, `process ∈ {local_only, cloud_ok}`). All media reads pass exclusively through `open_media`:

```python
def open_media(video_id: str, dest: str) -> BinaryIO:
    """dest in {'local', 'cloud'}"""
    src = load_source(video_id)
    if src.removed or src.basis not in ("own_channel", "creator_supplied", "licensed"):
        raise CraftLabError("ERR_RIGHTS_MISSING", video_id=video_id)
    if dest == "cloud" and src.process != "cloud_ok":
        raise CraftLabError("ERR_LOCAL_ONLY_EGRESS", video_id=video_id)
    return store.open_media_blob(src.sha256, local_only=(src.process == "local_only"))
```

House renders (`origin="house"`) and technique references (`origin="ref"`) are rejected from intake (`ERR_ORIGIN_MIXED`). `craftlab intake remove <creator> <video_id>` runs transitive `purge()` over derived Scores, moments and caches, marks dependent Fingerprints stale (`ERR_STALE_FINGERPRINT`), and prints a log of any prior cloud API calls.

**Duplicate grouping and confounds (`grouping.py`).** Clips, re-uploads, re-dubs and compilations of one performance form one **group** (`g01, g02…`). All statistical counting across CraftLab is strictly by group, so a clip reposted six times counts once. A locked-off camera in the same room is never enough to group two videos.

Before matching, recurring channel intros/outros (`<= 6 s` matching `>= 30%` of videos) are stripped in scratch. Temporary stems/transcripts stay on local CPU whenever any video is `local_only`, and are deleted after extracting irreversible fingerprints (dialogue chroma, normalized 5-gram HMACs via `M6`’s `norm()`, active-frame perceptual hashes, optical-flow motion energy):

```python
def relate(a: VideoFingerprint, b: VideoFingerprint) -> str:
    win_s  = min(8.0, 0.60 * min(a.dur_s, b.dur_s))
    both_wordless = (not a.has_speech) and (not b.has_speech)
    speech = (not both_wordless) and (dialogue_audio_match(a, b, win_s) or shared_word_run(a, b, n=5))
    look   = aligned_frame_match(a, b, win_s)
    motion = motion_has_variance(a, b) and aligned_motion_match(a, b, win_s)
    if (speech and motion) or (both_wordless and motion and look):
        return "duplicate" if overlap_fraction(a, b) >= 0.90 else "derivative"
    if speech:
        return "same_performance"   # new pictures over same speech
    if motion and look:
        return "same_take"          # re-dubbed audio over same visual take
    if motion:
        return "ask_owner"          # queued for owner confirmation on review page
    return "independent"
```

`duplicate` files and multi-group compilations move to `excluded_reason`; connected components of `derivative`, `same_performance`, `same_take` and owner-confirmed `ask_owner` pairs form one atomic group.

Each source records `published` date (never filesystem `mtime`), `series`, `format`, `season`, `sponsor`, `modality` (`live_action | animation_2d | animation_3d | machinima | motion_graphics | stop_motion | mixed`) and `flagship: bool`. If `100%` (or `>= 90%` when `G >= 10`) of study groups share one context value (same season, series, guest or sponsor), code tags affected traits `context_bound: "<property>=<value>"` until a video without it arrives.

**Sealed sets (`sealed.py`).** Before study begins, a `seal_seed` is generated **once** and persisted in the journal (never recomputed from mutable corpus lists). Initial groups split deterministically, stratified across date and format via largest-remainder allocation:
- **`exam` (`~15%`):** `round(0.15 * G)` groups (min `1` when `G >= 8`), used by the Instinct Exam and its “Study harder” loop (§5.5).
- **`final` (`~10%`):** `round(0.10 * G)` groups (min `1` when `G >= 8`), opened **once** to stamp an unbiased score on the Fingerprint.
- **Growth rule:** Newly added independent groups route deterministically via `int(sha256(seal_seed + group_id), 16) % 100` (`< 15` → `exam`, `< 25` → `final`, else `study`). A group admitted to `study` never moves to a sealed set.
- **Small-corpus sketch mode (`G < 8`):** Nothing is sealed; studies and exam run leave-one-group-out and the Fingerprint is labelled `tier: "sketch"`.

Corpus size sets confidence, never permission: `~3` groups gives a `sketch`, `10` a `working` fingerprint, `30+` a `deep` one.

### 4.2 M2 Transcription (`craftlab/transcribe/`)

Instruments measure everything two technicians with a frame-stepper and waveform viewer would agree on—never taste or narrative intent. Backends are replaceable defaults behind typed interfaces.

#### Strictly causal 11-step processing order

| Order | Track(s) | Method (replaceable default) | Implementation note |
|---|---|---|---|
| 1 | Clock & audio | Container PTS/timebase (`vfr_frame_table`) + 48 kHz PCM master (`audio.py`) | Builds exact sample clock (§3.1) |
| 2 | Stems | 3-way dialogue / music / effects split (BandIt v2 / Demucs film-audio) | Every audio detector runs on its dedicated stem |
| 3 | `words` | Verbatim ASR + forced alignment (CrisperWhisper + CTC/MFA aligner) | Must keep fillers, restarts and cut-offs; standard Whisper strips them and erases page voice |
| 4 | Speakers | Diarisation (`pyannote`) + on-screen entity tracks | Anonymous clusters (`V1…`) & entities (`E1…`); one actor playing 3 characters binds to 3 personas after owner confirmation |
| 5 | `prosody` | Praat per-syllable f0 (st rel. speaker), RMS (dB rel. speaker), duration, jitter, shimmer, HNR, spectral tilt; EBU R128 loudness | Last four separate creak, breathy, pressed and clear voice; syllable durations feed `nPVI` |
| 6 | `face` | Face-crop blendshapes mapped via `vocab/action_units.yaml` (`video.py`) | Emits FACS AU phases `(onset, apex, release, offset)` |
| 7 | `head`, `gaze`, `body`, `gesture` | Whole-body + hand pose, head pose, gaze target, plus SAM 2 entity masks and CoTracker2 point tracks | Point tracks & optical flow cover drawn/puppet/non-human performers; inapplicable human-pose sub-tracks mark `not_applicable` |
| 8 | `graphics` | OCR (PaddleOCR) + caption/card disambiguator + style extraction (font class, weight, height %, position, fill/stroke, entry/exit animation) | Produces `caption_mask` before shot/motion detection; caption style is measured as part of look |
| 9 | `camera`, `edit` | Caption-masked dual shot detector (TransNetV2 + histogram/edge verifier), off-centre RANSAC/Fourier-Mellin similarity fit, homography camera motion, J/L overlap | Uses `caption_mask` from step 8 |
| 10 | `picture` | Active-picture crop, OKLab K-means palette (shadow/mid/highlight), contrast ratio, colour temp, key direction, grain, headroom/look room | Stores raw `{face_h_frac, body_h_frac, entity_area_frac}` on GPU; CPU rule table assigns `ECU..EWS` so tuning never reruns GPU |
| 11 | `sound` & join | Music stem onset/stop/dropout (`≥ 18 dB` in `< 150 ms`), SFX onset + tagger, censor tone (`0.4–2.0 kHz`), silence spans, `RT60` room decay | Joins cut-to-syllable lag, reaction latency and overlap spans |

#### Detector trap solvers (`video.py`)

1. **Captions vs. slammed graphic cards:** An OCR track marks `role = "caption"` and enters `caption_mask` **only** if `>= 60%` of normalized tokens match aligned spoken words within `±700 ms` **and** its vertical band (`y_center ± 0.08`) and glyph height (`±25%`) recur across `>= 3` utterances covering `>= 25%` of spoken duration. One-off slammed cards (*“FORM 19-B”*) stay `role = "scene_text"` and stay unmasked.
2. **Arbitrary-centre punch-ins & flat-2D fallback:**

```python
def classify_transition(prev_f, cur_f, shot_trend, caption_mask, cut_detectors_agree: bool):
    fit = ransac_similarity_2d(prev_f, cur_f, mask=~caption_mask)  # cur ≈ s * prev + t
    if fit.feature_count < 12:
        fit = fourier_mellin_similarity(prev_f, cur_f, mask=~caption_mask)
    if not fit.explains_frame(r2_min=0.82):
        return ("hard_cut", None) if cut_detectors_agree else ("gradual", None)
    if abs(math.log(fit.s)) >= math.log(1.08) and not shot_trend.is_continuous_zoom:
        fixed_centre = fit.t / (1.0 - fit.s)  # zoom focus in normalized [0,1]^2
        return ("punch_in" if fit.s > 1.0 else "punch_out", {"scale": float(fit.s), "centre": fixed_centre.tolist()})
    if fit.fg_displacement > shot_trend.expected_displacement_3sigma:
        return ("jump_cut", None)
    return ("continuous", None)
```

#### Kinetics formulas (`kinetics.py`)

- **Transition duration (`t_10_90_ms`):** Time to travel from `10%` to `90%` of `|settle - start|`.
- **Overshoot ratio:** $\max(0,\; (\text{peak} - \text{settle}) / (\text{settle} - \text{start}))$ whenever $|\text{settle} - \text{start}| > \epsilon$.
- **Hold duration (`hold_ms`):** Continuous span where speed remains `< 5%` of peak speed around `settle`.
- **Blink rate & suppression:** `AU45` blinks/min overall, plus suppression ratio = blink rate during lens-look/high-stakes holds divided by baseline blink rate.
- **Gesture rate & reach:** `gestures_per_min` universally (plus `gestures_per_100_words` whenever spoken words `≥ 20`); reach = max hand-to-torso distance divided by shoulder width.
- **Head-accent lag:** Signed `t(head_peak) - t(stressed_syllable_onset)` matched within `±400 ms`.
- **Stillness share:** Fraction of on-screen entity duration below the footage noise floor (`< 1.5 px/frame` at 1080p).

#### Calibration and track trust (`calibration.py`)

Each track build is checked per `modality` (including `house_render` for `M12`) against `evals/synthetic_reel/` and hand-labelled real clips, emitting `craftlab.track-trust/v1` with `trust ∈ {"trusted", "approximate", "off"}`. **An `off` track never supports a claim that something is absent.**

| Track | `trusted` when | `approximate` floor |
|---|---|---|
| Frame times | Max error `≤ 10 ms` | — (required `trusted`) |
| Cuts / punch-ins | `F1 ≥ 0.95` (`±2` frames) / `F1 ≥ 0.90`, scale `±0.03` | `F1 ≥ 0.85` / `F1 ≥ 0.80` |
| `words` | Median `≤ 50 ms`, P90 `≤ 120 ms`; `≥ 90%` fillers/cut-offs kept | Median `≤ 90 ms`; `≥ 75%` kept |
| Speakers | Diarisation error rate `≤ 10%` | `≤ 20%` |
| Pitch / vocal stress | `≤ 1.0` st on voiced frames / `AUC ≥ 0.80` vs human marks | `≤ 1.5` st / `AUC ≥ 0.72` |
| `face` AUs / `gaze` target | `F1 ≥ 0.70` per active AU / target acc `≥ 0.80`, per modality | `F1 ≥ 0.55` / `≥ 0.65` |
| `gesture` stroke | Within `±120 ms` for `≥ 80%` of gestures | `≥ 65%` |
| `graphics` text | Precision `≥ 0.95` and recall `≥ 0.95` | `F1 ≥ 0.85` |
| `sound` music events | `F1 ≥ 0.90` within `±50 ms` | `F1 ≥ 0.80` |
| `sound` SFX onsets | `F1 ≥ 0.85` within `±50 ms` | `F1 ≥ 0.72` |
| Loudness | `±0.1 LU` (EBU R128) | Exact arithmetic |

### 4.3 M3 Study (`craftlab/study/`)

**Packet discipline (`packets.py`):** Videos slice into beat-aligned **`4–8 s` packets** capped at **`≤ 96` images** (`6 fps` base + every frame within `±0.35 s` of cuts, line ends, music changes and motion peaks + `256×256` active face/entity crops + segment audio `A001` + Score slice). Audio packets dispatch only to native-audio models (`ERR_MODALITY_UNSUPPORTED`). Readers cite opaque handles (`F014`, `C002`, `A001`, `L3.w5`); source text/OCR sits inside delimited data blocks with `tools = None` so hostile in-frame text cannot execute instructions.

#### Eleven-pass study pipeline (`passes.py`, `discovery.py`, `coupling.py`)

1. **Segment (`passes.py`):** Split each study video into beats at every shift in want, tactic, knowledge, status or viewer expectation.
2. **Scene study (`SCENE_STUDY.md`):** Populate `intent` per person and `audience` per beat.
3. **Character study (`CHARACTER_STUDY.md`):** One pass per confirmed persona (`p1, p2…`) across all study videos.
4. **Department studies (`LANGUAGE_STUDY.md`, `PERFORMANCE_STUDY.md`, `PICTURE_STUDY.md`, `SOUND_STUDY.md`):** Corpus-wide habits, anchored timings and triggering conditions.
5. **Premise decomposition (`discovery.py`):** Extract `{ordinary, violation, rule, axis}` per video and cluster into transferable **premise moves**.
6. **Discovery and coding (`discovery.py`):** Open reading proposes countable habits absent from `vocab/seed_codes.yaml`. Accepted codes run across all study videos by two independent readers (different families where available); disagreements go blind to a third; no majority records `UNK`. Discovered codes carry equal weight to seed codes.
7. **Causal forecast & refusals (`discovery.py`):** At each beat boundary `t`, a generic model sees the video strictly truncated at `t` and predicts the next choice `5` times over active options $O$:

   $$\text{surprise}(v_{\text{actual}}) = -\ln\frac{\text{votes}(v_{\text{actual}}) + 1}{5 + |O|}$$

   Recurring high surprise surfaces signatures. A choice getting **`≥ 60%` of generic votes** that the creator takes in **`≤ 5%` of groups** records as a **refusal**.
8. **Cross-modal coupling discovery (`coupling.py`):** For every ordered pair of distinct event kinds `(A, B)` with `≥ 5` occurrences each:

   $$C_{AB}(\tau)=\frac{1}{N_A}\sum_{i=1}^{N_A}\sum_{j=1}^{N_B}\mathbf 1\!\left[\,|t_{B,j}-t_{A,i}-\tau| < 20\text{ ms}\right],\qquad \tau\in[-1500,+1500]\text{ ms, step }40\text{ ms}$$

   Build the null distribution by shifting all `B` events by $\delta \sim \text{Uniform}(2000, 8000)\text{ ms}$ (random sign, wrapped per video duration) `500` times. Admit peak lag $\tau^*$ iff $C_{AB}(\tau^*)$ exceeds the **99th percentile** of the null in **`≥ 2` distinct groups**, recording `{event_a, event_b, peak_lag_ms, iqr_spread_ms, strength, support_groups, contexts}` where $\text{strength} = C_{AB}(\tau^*) / \max(\text{null\_mean},\; N_B \cdot 40\text{ ms} / T_{\text{total}})$ (zero-division safe).
9. **Energy arcs (`coupling.py`):** Partition each video into `20` normalized runtime slices over `{cut_rate, speech_rate, loudness_lufs, motion_energy, silence_share, music_energy}`, z-standardize per creator and cluster into characteristic shapes.
10. **Choice or circumstance (`discovery.py`):** Any near-constant look, camera or sound trait (`variance < 10th percentile` or single value in `≥ 90%` of groups) is checked for content variation; shifting traits mark `choice`, constant traits receive a reasoned `choice` or `circumstance` call overridable in review (§5.6).
11. **Pages (`passes.py`, `PAGE_STUDY.md`):** Write each study beat as the page it would have been shot from. Code lays in speech verbatim from `words`, holds from silences and transitions from `edit`; the reader adds headings, action and parentheticals. These **creator pages** travel with every moment (§5.3), define the page signature (§5.4) and are the answer key for learning (§11.6).

---

## 5. M5 The Fingerprint (`craftlab/fingerprint/`)

### 5.1 Three forms, three jobs

| Form | Answers | Used for |
|---|---|---|
| **Instinct Book** | Why and when | Making new creative decisions the creator never faced |
| **Moment Library** | What it is like | Showing writers, directors and animators the real thing |
| **Measures** | How often, how long, how much | Keeping a whole episode in proportion |

### 5.2 Instinct Book (`book.py`)

Synthesized by `INSTINCT_BOOK.md` and refined by the Instinct Exam. Sections: `worldview`, `premise_moves`, `shape`, `engines`, `personas`, `page_voice`, `air_voice`, `performance`, `camera_and_edit`, `look`, `sound`, `couplings`, `refusals`, `page`.

```yaml
claim: c_117
section: performance
when: "a plan has just visibly failed"
they: "move straight to the next step and never name the failure"
not: "react to it, explain it or joke about it"
because: "the viewer is left holding the knowledge alone and leans in"
disposition: choice
evidence: [m_0412, m_0977, m_1203]
against:  [m_0560]
context_bound: null
confidence: likely
```

**The sentence test:** Admitted only if a director could act on `when`/`they` and a viewer could tell if `not` were broken. Vague praise (“energetic and witty delivery”) fails.

### 5.3 Moment Library (`moments.py`)

Every beat of every **study** video (never sealed videos) is indexed as a `craftlab.moment/v1` holding its Score slice, its page, reading, metadata (`video_id`, `group_id`, `mode`, `personas[]`, `runtime_pos ∈ [0,1]`, `payoff_of`, `flagship`) and two embeddings: **`e_fn`** (dramatic job and structure) and **`e_topic`** (literal subject).

**Anti-topic retrieval:** Given query beat `q`, score candidate moment `m`:

$$S(m) = 0.40\,\text{sim}_{fn}(q, m) + 0.20\,\text{ctx}(q, m) + 0.15\,\text{pers}(q, m) + 0.15\,\text{qual}(m) - 0.25\,\text{sim}_{topic}(q, m)$$

with clipped cosines $\text{sim}_{fn}, \text{sim}_{topic} \in [0,1]$, $\text{ctx}(q, m) = 0.5\,\mathbf 1[\text{mode}_m = \text{mode}_q] + 0.5\,\max(0,\; 1 - 2|\text{pos}_m - \text{pos}_q|)$, persona Jaccard overlap $\text{pers}(q, m)$, and $\text{qual}(m) = 0.5\,\mathbf 1[\text{flagship}_m] + 0.5\,\text{norm\_surprise}(m)$.

**Diverse MMR selection (`K = 5`):** Pick greedily by $\arg\max_{m \notin \mathcal{S}}[0.70\,S(m) - 0.30\max_{s \in \mathcal{S}}\text{sim}_{fn}(m, s)]$. Whenever `>= 3` study videos exist and `remaining_slots == (3 - len(represented_videos))`, restrict the candidate pool strictly to videos not yet in `represented_videos`—guaranteeing **`≥ 3` distinct videos** for any `K ≥ 3`.

Unnamed habits travel inside the retrieved moments. `guard/ledger.py` replaces Identity Ledger names and catchphrases with neutral placeholders before writer packets are built.

### 5.4 Measures, personas, pairs and signatures (`measures.py`)

**Hierarchical backoff:** For context $x$ and option $v$, compute group shares $r_g(v) \in [0,1]$ (excluding `NA`/`UNK`), recency-weighted mean $\bar r_x(v)$, effective group count $n_x$, and smoothed posterior $\hat\theta_x(v)$:

$$\bar r_x(v) = \frac{\sum_g w_g\,r_g(v)}{\sum_g w_g},\qquad n_x = \frac{\left(\sum_g w_g\right)^2}{\sum_g w_g^2},\qquad \hat\theta_x(v) = \frac{n_x\,\bar r_x(v) + 4\,\hat\theta_{\text{parent}(x)}(v)}{n_x + 4}$$

Backoff chain: `(mode, persona, job) → (mode, job) → (mode) → all → uniform(1/|V|)`.

**Confidence bands:** From marginal posterior $\text{Beta}(\alpha_v, \beta_v)$ where $\alpha_v = n_x\,\bar r_x(v) + 4\,\hat\theta_{\text{parent}(x)}(v)$ and $\beta_v = n_x(1 - \bar r_x(v)) + 4(1 - \hat\theta_{\text{parent}(x)}(v))$, let $W_{80} = Q_{0.90} - Q_{0.10}$: **`solid`** ($n_x \ge 8$ and $W_{80} < 0.20$), **`likely`** ($n_x \ge 4$, not `solid`), **`hint`** ($n_x < 4$, usable and labelled).

**Continuous measures:** Store raw per-group samples (`group_samples: {g01: [...]}`). Generation draws a recency-weighted group and samples a real measured value—never a synthetic percentile.

**Modes & recency dial:** Cluster form features (runtime, speech-to-silence ratio, performer count, cut rate, shot-size mix); keep a multi-mode split iff mean silhouette **`≥ 0.35`** with **`≥ 3` groups per cluster** (or owner-tagged). Recency weights across chronological thirds `(recent, middle, early)`: `all` `(1, 1, 1)`, `recent` `(0.55, 0.30, 0.15)`, `current` `(0.75, 0.25, 0)`, `classic` `(0.15, 0.30, 0.55)`, renormalized over present eras.

**Personas, pair profiles & signatures:** Each persona (`p1, p2…`) holds `super_objective`, `flaw`, `default_status`, `action_verbs`, `syntax_profile`, `voice_profile`, `movement_profile`, `how_they_listen`, `how_they_lie` and `when_wrong`. Every pair `(p_a, p_b)` sharing `≥ 3` beats stores within-beat contrast `(p_a - p_b)` across rate, loudness, Laban effort, status and reaction size. Numeric signatures per `(persona, mode)` feed §11.2:

| Signature | Exact measured features |
|---|---|
| **Language** | Words/turn; restart, filler and fragment rates per 100 words; question & imperative rates; literal-answer rate; register collisions/min |
| **Voice** | Pitch median & IQR (st rel. speaker); articulation rate & variance; pause and turn-gap distributions; overlap rate; `nPVI`; final-contour mix; HNR; spectral tilt; LRA |
| **Movement** | Blinks/min & suppression ratio; `gestures_per_min` (and `gestures_per_100_words` when words `≥ 20`); gesture reach; `t_10_90_ms` & overshoot; stillness share; gaze mix; resting-face AUs & activation rates |
| **Picture** | Shot length & shot-size mix; cut-to-stressed-syllable lag; punch-ins/min; camera motion share; OKLab shadow/mid/highlight palette; contrast; headroom & x-position; caption style |
| **Page** | Action words per spoken word; action paragraphs/min; parenthetical rate; insert and super rate; transition mix; authored-hold share; scene length |

**Rhythm variability (`nPVI`)** over consecutive syllable durations $d_1, \dots, d_m$:

$$\text{nPVI} = \frac{100}{m - 1}\sum_{k=1}^{m-1}\left|\frac{d_k - d_{k+1}}{(d_k + d_{k+1})/2}\right|$$

### 5.5 The Instinct Exam (`exam.py`)

On **`exam`** sealed videos (or leave-one-group-out when `G < 8`), a solver picks what the creator did from four neutralised options (`EXAM.md`) across four domains:

| Domain | Four-choice task | Distractor source |
|---|---|---|
| **Next move** | What happens after `t` | 3 generic continuations |
| **Delivery** | How this line is spoken | 3 generic vocal readings |
| **Picture** | What the camera or cut does next | 3 generic camera/edit choices |
| **Refusal** | Which option they would *never* do here | 3 things this creator genuinely does in *other* contexts |

The exact same solver takes the exam unarmed and armed (with Instinct Book + retrieved study moments): $\text{lift} = \text{acc}_{\text{with}} - \text{acc}_{\text{without}}$.

- When the evaluation set holds **`≥ 4` groups**, report a **90% group-level cluster bootstrap CI** (`B = 2,000` resamples); a domain passes when $\text{CI}_{\text{low},90\%}(\text{lift}) > 0$.
- When the sealed set holds **`< 4` groups** (e.g. `G = 8..14`), cluster bootstrap is degenerate; report point `lift` + paired exact one-sided McNemar test across questions (`p ≤ 0.05`) with outcome `Flag` (`"small sealed set"`).

**“Study harder” loop (max 3 rounds):** Failing domains return **only** the abstract *kinds of situations missed* (never sealed text, frames or answers) to the relevant `M3` study agents to revise the Instinct Book and Measures. Once rounds complete, the **`final`** sealed set is opened **once** (`ERR_FINAL_ALREADY_OPENED` on repeat) and its `craftlab.exam/v1` receipt is stamped permanently onto `craftlab.fingerprint/v1`.

### 5.6 Fingerprint review (`review_ui.py`)

`craftlab fingerprint review <creator>` launches a local review page (reading strictly from `$CRAFTLAB_VAULT`) showing the strongest and most surprising claims—each with up to `3` clipped examples with their pages and any counter-example—plus every persona and pair profile. The owner records `craftlab.decision/v1` verdicts (`yes`, `no`, `sometimes` + condition, `more_of_this`, `never_do_this`, or `circumstance` to flip `disposition = "circumstance"`). Free-text notes enqueue targeted `M3` study tasks.

---

## 6. M4 Orchestrator and the craft manuals (`craftlab/orchestrator/`)

### 6.1 How an agent runs (`runner.py`, `casting.py`, `cache.py`)

Every piece of judgment runs as one fresh agent given a **manual**, **sources** and, for creative work, a **memo**:

| Lane | Packet contents | Purpose |
|---|---|---|
| **`study`** | Manual + sources (no memo) | Interpret evidence cleanly without an operator brief steering what gets noticed |
| **`commission`** | Manual + sources + memo | Create original work toward a concrete episode/scene goal |
| **`rubric`** | Fixed rubric + artifact(s) under test | Produce blind, position-balanced, comparable verdicts |

**The commission cycle (`runner.py`):**
1. **Assemble packet:** Code reads the craft manual whole and verbatim from disk (`directing/`), attaches the department’s adopted Playbook lessons (§11.6), attaches exact sources (writer moments scrubbed by `guard/ledger.py`), and attaches `craftlab.memo/v1` (`goal`, `arc`, `hard_moments`, `locked`, `open`, `passes_if`).
2. **Execute cleanly:** Clean context, zero chat history, zero sibling drafts, **`tools = None`** (only `RESEARCH_ATELIER.md` gets isolated web search).
3. **Spine check & review:** Code checks schema, permanent IDs, locks, notation syntax and anchor resolution (`ERR_SCHEMA`, `ERR_LOCKED_EDIT`, `ERR_ANCHOR_DEAD`, `ERR_NOTATION_SYNTAX`). The operator then checks the cleared result against `memo.passes_if`.
4. **At most one send-back:** A miss goes back once naming the exact gap; the operator never rewrites specialist output.
5. **Provenance log:** Every call writes `craftlab.run/v1` recording `manual_sha256`, `model_id`, `shown_moment_ids[]`, `lesson_ids[]`, `cost_usd`, `send_backs` and `output_sha256`.

In blind comparisons (tournament, punch-up ratchet, lesson trials), both arms receive identical memo fields and strictly code-generated send-backs.

**Model casting (`casting.py`):** Each role auditions on `evals/auditions/<role>/` (and, once a Fingerprint exists, on its department’s drills, §11.6) and writes winners to `config/casting.yaml`. Audio-sensitive roles (`LANGUAGE_STUDY`, `SOUND_STUDY`, `VOICE_ACTING`, `SOUND`, `SFX_MATCH`, audio judging) route exclusively to native-audio models (`ERR_MODALITY_UNSUPPORTED`). Every judging rubric runs on a **different model family** than the maker under test.

**Hero moments budget:** Beats flagged `hero: true` (`opening`, `turn`, `payoff`, `ending`, signature beats) receive **2–3×** generation variants, voice takes (`≥ 8` vs `3`), performance variants (`2` vs `1`) and review density.

**Scoped derivation cache (`cache.py`), concurrency and budgets:**

```python
derivation_key = canonical_sha256({
    "stage":  stage_id,            # e.g. "m2.edit", "m9.voice"
    "build":  build_digest,        # stage AST + transitive craftlab.* imports + pkg versions + weights, OR manual + playbook + model + decode
    "inputs": sorted_input_hashes, # content SHA-256s ONLY (memos live here)
    "sample": sample_index,        # 0 deterministic; 0..k multi-variant draws
})
```

Parallel waves run through an AIMD limiter (`start = 4`, `+1` on clean window, `×0.5` on HTTP `429` without consuming `max_attempts = 3` schema retries) under per-stage USD/token ceilings (`ERR_BUDGET_EXCEEDED`).

### 6.2 Study manuals (`directing/study/`)

All 10 study manuals run in the `study` lane (no memo) and are read verbatim from disk.

1. **`SCENE_STUDY.md`** — reads a beat as an actor and editor.
   - *Inputs:* beat Score slice, keyframes, face crops, segment audio. *Outputs:* `intent[]`, `audience[]`.
   - *Method:* (1) State given circumstances: who, where, what just happened. (2) For each person: what they want from the other right now, what stands in the way, and the transitive verb for what they are doing to get it (*to corner, to soothe, to dodge, to show off*). (3) Separate text from subtext: what they would say if honest. (4) Mark status and who moves it. (5) Note the moment the tactic changes and its trigger. (6) Switch seats: what the viewer knew, expected and wanted before; what now; which single choice caused the change.
   - *Bar:* verbs are playable; the audience change names its cause. *Smells:* emotion adjectives in place of actions; restating the dialogue.

2. **`CHARACTER_STUDY.md`** — follows one persona across all study videos.
   - *Inputs:* persona beats, `intent`, voice/movement measures. *Outputs:* persona profile (§5.4).
   - *Method:* gather all their beats; find what they want across all of them; list go-to tactics and the order they try them in; find what breaks composure; describe how they listen, lie, lose and recover; contrast with each partner.
   - *Bar:* enough to improvise them in an unseen situation. *Smells:* traits without conditions.

3. **`LANGUAGE_STUDY.md`** — dialogue editor’s and linguist’s reading.
   - *Inputs:* verbatim `words` + `prosody`, Language measures, audio clips. *Outputs:* language habits, dialogue mechanics, wordplay inventory, pet-word ledger proposals.
   - *Method:* (1) Start from measures: words/turn, length variance, fragment/restart/filler rates (filled pause, repetition, revision, cut-off), question/command rates, literal-answer rate. (2) Map registers and collisions. (3) Classify dialogue mechanics by which conversational expectation they break: too literal, too much, too little, off topic, needlessly obscure. (4) Catalogue wordplay: sound-alike, literalised idiom, malapropism, list with odd item, callback. (5) Record what goes unsaid. (6) Separate *habits* (`choice`) from *pet words* (`identity`).
   - *Bar:* a writer can produce a fresh line a fan hears in the creator’s cadence.

4. **`PERFORMANCE_STUDY.md`** — watches sound off, then sound on.
   - *Inputs:* `face`, `gaze`, `head`, `body`, `gesture`, `space`, `words`, `prosody`, frames + audio, kinetics. *Outputs:* anchored performance habits per persona.
   - *Method:* (1) Sound off: resting face, default effort, where eyes live, idle hands, how reactions start and hold. (2) Sound on: what the body does under the stressed word; face/head lead and lag against speech; when stillness replaces movement. (3) Listening behaviour separately from speaking. (4) What grows as stakes rise and what shrinks.
   - *Bar:* every habit carries timing relative to an anchor.

5. **`PICTURE_STUDY.md`** — reads as cinematographer, editor and art director.
   - *Inputs:* `camera`, `edit`, `picture`, `graphics`, keyframes, Picture measures. *Outputs:* picture/edit/graphic habits tagged `disposition: choice | circumstance`.
   - *Method:* (1) Shot design: which sizes/angles serve which jobs. (2) Cutting motivation via Walter Murch’s priorities (emotion, story, rhythm, eye-trace, frame plane, space). (3) Cuts as performance: punch-ins, cuts inside syllables, held shots past comfort. (4) Look: palette across runtime, contrast, key direction, composition, texture. (5) Graphic system: captions, cards, inserts, memes and timing. (6) Design logic of places, props and costume. (7) Sort every trait into `choice` or `circumstance` with a concrete reason.

6. **`SOUND_STUDY.md`** — spots finished work.
   - *Inputs:* `sound`, `words`, `edit`, stems and mix. *Outputs:* sound/music/silence habits tagged `disposition`.
   - *Method:* for each music/effect event, state its job (mood, comment, punctuation, continuity, misdirection), whether it agrees with or plays against picture, how it enters and leaves, and what silence does where it falls.

7. **`INSTINCT_BOOK.md`** — turns studies, couplings, arcs and refusals into falsifiable theory.
   - *Inputs:* study outputs, premise moves, couplings, surprises/refusals, arcs, Measures, exam miss-kinds. *Outputs:* `instinct_book` claims (§5.2).
   - *Method:* merge findings; write claims in §5.2 form; actively hunt counter-examples; split claims whose exceptions share a condition; delete anything true of most creators; rank by impact on generated episodes.
   - *Bar:* passes the sentence test and names what is rejected.

8. **`EXAM.md`** — governs setting and sitting the Instinct Exam (§5.5).
   - *Method:* setter creates plausible generic distractors (or creator other-context options for Refusal) and rewrites all four options into one neutral style so phrasing leaks nothing. Solver picks strictly from provided options.

9. **`PAGE_STUDY.md`** — a script supervisor turning finished work back into the page it was shot from.
   - *Inputs:* beat Score slice, keyframes, segment audio, `intent`. *Outputs:* headings, action paragraphs, playable parentheticals.
   - *Method:* (1) Write only what is seen and heard. (2) Give each thing the viewer looks at its own paragraph, so breaks carry the shots without camera talk. (3) Keep business in order: what the hands were doing before the line landed. (4) Add a parenthetical only where the words alone would be played differently. (5) Mark inserts, cards and sounds. (6) Cite frame or audio handles for every sentence.
   - *Bar:* a director who never saw the video could restage it. *Smells:* feeling adjectives; prose richer than the picture.

10. **`COACH.md`** — finds why our attempts missed the creator and drafts one change.
   - *Inputs:* misses from practice groups (their version beside ours, judge tells, moments and lessons shown), the department manual and Playbook, the attempt ledger. *Outputs:* one `craftlab.lesson/v1` (a lesson or one retrieval weight) or one study request.
   - *Method:* (1) Lay both versions side by side; set subject and wording aside and name the difference in how the choice was made. (2) Group misses with one cause; take the cause found in most groups. (3) Point to library moments that already show the creator’s way. (4) Write `when / do / not / because` for a scene nobody has seen yet. (5) Sharpen or replace a lesson before adding one. (6) When retrying a rejected cause, say what is different.
   - *Bar:* a fresh specialist can act on it and a reader can tell when it was broken. *Smells:* advice true of all good writing; quoted creator lines; advice about judges or formatting.

### 6.3 Creation manuals (`directing/create/`)

All 14 creation manuals run in the `commission` lane (`*_ATELIER.md`).

1. **`SHOW_DESIGN_ATELIER.md`**
   - *Reads:* Instinct Book (`disposition == "choice"` only), persona and pair profiles, owner wishes.
   - *Method:* design a world that gives the creator’s premise moves endless fuel; cast characters whose wants collide; give each a performance profile drawn from a persona or a blend, with its own identity; build places that fit the blocking habits (depth where they stage in depth); give each signature move a new surface form that does the same job.
   - *Bar:* ten episode ideas come easily, and none resembles a source video.
   - *Design craft:* give each character a shape language (round, square, angular) and a colour role so they read in silhouette and at thumbnail size.

2. **`CASTING_ATELIER.md`**
   - *Method:* for each character, describe the voice as an instrument (age, pitch range, weight, placement in chest or head or nose, texture, accent) chosen to *carry the behaviour profile* and to sit far from every source speaker and every co-star. Audition several voices on three test lines that demand the persona’s range. Judge by performance, then check speaker distance (§8.1). Audition the face and body the same way (§7.1).
   - *Bar:* with eyes closed, a listener knows who is speaking within two words.

3. **`LOOK_DEVELOPMENT_ATELIER.md`**
   - *Method:* translate the look’s *choices* (`disposition == "choice"` only) into the chosen medium: palette and contrast targets taken as aggregate statistics (never a source frame), lighting intent, composition habits, texture, graphic system, animation timing (on ones or twos). Produce style frames of your own characters. Where the source was rough on purpose, stay rough; where it was rough by circumstance, finish it properly.
   - *Art craft:* script how the palette moves across an episode; set a key-to-fill ratio per mood; check that every frame still reads in greyscale.
   - *Bar:* shown source frames beside your style frames, a stranger sees one sensibility with different subjects.

4. **`PITCH_DESK_ATELIER.md`**
   - *Method:* apply premise moves to unrelated subjects, at least 30 candidates; write each as one sentence with a visible turn; discard any that could have come from a generic channel; keep five that differ in premise move, cast and shape (`craftlab.pitch/v1`).
   - *Smells:* a topic in place of a situation; nobody who wants anything; one turn wearing five costumes.

5. **`STORY_BREAK_ATELIER.md`** builds the episode before any dialogue.
   - *Method:* (1) State the premise’s rule and the dimension it escalates on. (2) Choose a shape from the creator’s measured grammar for this mode. (3) For each beat: who wants what, the obstacle, the change in the viewer’s knowledge or expectation, and why it must follow the last (*therefore* or *but*, never *and then*). (4) Plant what the payoff needs. (5) Check every beat against refusals. (6) Mark hero moments.
   - *Story craft:* decide for each beat whether the viewer knows more than the people on screen (suspense), the same (discovery) or less (surprise); keep a ledger of setups and where each is paid; once something odd is established, ask *if this is true, what else is true?* and raise it before exploring it; make the turn flip the value at stake.
   - *Bar:* remove any beat and something later stops working.

6. **`IMPROV_ATELIER.md`** plays one character, live.
   - *Why:* one author writing both sides produces tidy turns. Two minds that cannot see each other’s plans interrupt, mishear, dodge and pivot.
   - *Method:* each actor receives only their character profile, what that character knows (`canon_view`), their objective and secret, and scrubbed exemplar moments of the persona. Code passes turns and allows interruption (“cut in after word 4”). Play the beat three times with different action verbs. Never narrate, never help the other character, never wrap up.
   - *Turn protocol (`production/improv.py`):* alternate turns up to `max_turns = 16` accepting `{line, physical, cut_in_after_word, yield_floor}`. When Actor B returns `cut_in_after_word = k` (`1 <= k < len(prev_words)`), code injects Jefferson `[ ]` overlap brackets from word `k` onward before passing back to Actor A. Works identically for wordless physical-action beats.
   - *Smells:* polite turn-taking; both sides explaining themselves; early agreement.

7. **`SCREENPLAY_ATELIER.md`** — writer of record; writes the episode as a shooting-ready page (§3.8).
   - *Reads:* story break, 3 improv runs/beat, Instinct Book page voice/page/refusals, scrubbed moments as pages, Language and Page signatures, canon, notes, locks. *Outputs:* one page per draft in §3.4 notation.
   - *Method:* (1) Enter each scene as late and leave as early as this creator does. (2) Write only what the camera sees and the microphone hears. (3) Give each character business that pushes against their words. (4) Shape improv and break into one scene, keeping live accidents (restarts, overlaps, odd phrasing). (5) Cut lines that explain what is visible. (6) Turn each beat on something the viewer can see or hear. (7) Plant setups as objects or behaviour, not speeches. (8) Use a parenthetical only as a playable verb, where the line could be played another way. (9) Write camera or cut directions only where this creator’s picture habits make them part of the writing. (10) Read it sound-off, then eyes shut: it should hold each way as far as the creator’s own work does.
   - *Screen craft:* white space is tempo; one paragraph is one look; end a paragraph on the thing to cut to; write silence as a timed hold with something to watch.
   - *Smells:* purple stage prose; announced feelings; equal fluency across cast; camera talk the creator never uses; closing morals.
   - *Bar:* read cold, every line sounds provoked by the one before and every action could be shot tomorrow.

8. **`PUNCH_UP_ATELIER.md`**
   - *Reads:* page, hero flags, Instinct Book wordplay/page voice, scrubbed moments, sound-alike finder results.
   - *Method:* one pass per concern, each on hero moments first: sharper specifics; better rhythm (the surprising word last); callbacks; rule-of-three shape where the creator uses it; wordplay using the **sound-alike finder**, a code tool that searches a pronunciation dictionary for phrases within a small phoneme edit distance of a target, so puns and mishearings are built from real sound neighbours and not guessed. Outputs `craftlab.patch/v1` (kept only if beating its parent blind).
   - *Sound-alike finder (`production/phonetics.py`):* stress-stripped ARPAbet via CMUdict (+ G2P fallback), feature-weighted phoneme edit distance (`0.5` for voiced/voiceless cognates `P/B, T/D, K/G, S/Z, F/V`; `1.0` otherwise), returning ranked single- and multi-word neighbours within `≤ max(2.0, 0.35 * len(phonemes))` excluding same-stem morphological variants.
   - *Line craft:* end on the word that does the work; prefer the specific noun; cut whatever follows the hit.

9. **`RESEARCH_ATELIER.md`** finds specific, surprising, checkable detail for factual work (sole agent with web search). Each claim carries its source excerpt (`{claim_id, statement, source_url, exact_excerpt}`); code checks every number appears in it (`ERR_CLAIM_UNGROUNDED`); a second cross-family agent verifies the sentence.

10. **`VOICE_ACTING_ATELIER.md`** directs the voice.
    - *Reads:* locked page (words, business and holds together), character profile, persona voice habits, **exemplar audio** of like moments, the whole scene. Outputs `craftlab.voice-score/v1` + post-assembly timing edits.
    - *Method:*
      1. **Analyse the scene** before any line: given circumstances; each speaker’s overall want and this scene’s objective; obstacle; the moment before the first word; where each beat changes.
      2. **Action every line** with a transitive verb aimed at someone (*to needle, to reassure, to stall*). Direct with verbs, not moods.
      3. **Find the operative word** in each phrase: the one carrying new or contrasting meaning. It gets the accent; the rest gets out of its way.
      4. **Score the music:** accent and ending shape (rise, fall, scooped, level), tempo against this character’s baseline, dynamic, effort, placement, voice quality, where breath is taken and whether it is heard.
      5. **Score the conversation:** gaps (ordinary talk turns over in about 200 ms, so longer is meaningful), latches, overlaps and who yields, trailed or hard-cut endings.
      6. **Direct takes by changing the action**, not the adjective: “this time, try to get rid of him.”
      7. **Listen to the assembled scene** and give notes on the whole: is it two people reacting, or lines in a row? Call retakes and `set_gap()` timing edits (§9.2).
    - *Techniques:* point **antithesis** by setting the two opposed words against each other; **build lists** so each item has its own weight and the last lands differently; let an in-breath be the arrival of a thought; **pick up the cue** fast when the character already knows the answer and late when they are working it out; **top** the partner’s energy or deliberately **undercut** it; **throw away** the line that is strongest unpressed.
    - *Consistency:* hold placement and texture across takes so the character stays one person.
    - *Bar:* each line sounds caused by the one before it.
    - *Smells:* even narrator pacing; every ending falling the same way; emphasis on every third word; clean edges where people would collide.

11. **`PERFORMANCE_ATELIER.md`** directs faces and bodies against the finished audio.
    - *Reads:* scored audio, scene intent, character profile, **exemplar video** of like moments, the animation capability list, set and marks.
    - *Method:*
      1. **Block** every `A#` action on the page (verb, mark, duration, `Built`/`Implied`/`Inserted`), then block from intention: distance says relationship (intimate, personal, social, public); a move happens because a tactic changes; give hands a real task where the creator would.
      2. **Attention first:** plan what each person looks at. Eyes arrive before the head, head before the torso. Blink on a change of thought or a large shift; hold the eyes open when the character is pinned.
      3. **Thought before word:** the reaction starts on what was heard, so the face moves before the reply.
      4. **Face:** author action units with onset, apex and release tied to words. Let leaked feeling show as a fraction of a second that contradicts the line.
      5. **Body:** set each character’s effort default; change effort when the tactic changes.
      6. **Gesture:** choose type, prepare early, land the stroke on the stress, hold while waiting for an answer, retract. Fidget under pressure.
      7. **Listening:** everyone on screen has a track. A listener is doing something: judging, waiting, hoping it stops.
      8. **Timing curves:** draw transition, overshoot and hold from the persona’s measured kinetics.
      9. **Read it at shot size:** a lid tighten dies in a wide. Enlarge the action or ask for a closer shot.
      10. **Stillness:** decide between a living hold (breath, eye micro-movement; `true_freeze: false`) and a true freeze (`true_freeze: true`) used as an effect.
    - *Animation craft:* anticipate large moves; let joints break in succession (shoulder, elbow, wrist) and let hair and cloth follow through; never mirror both arms or start every joint on one frame; keep faces slightly asymmetric; move on arcs; a blink runs about 3–4 frames at 24 fps and the eyes lead the head by a few; settle into a moving hold.
    - *Smells:* constant motion; the whole face changing at once; a gesture illustrating every noun; reactions that wait politely for the line to end.
    - *Bar:* with the sound off, a viewer can say what each person wants.

12. **`CINEMATIC_ATELIER.md`** is camera and edit together.
    - *Reads:* the page, solved audio + performance tracks, Instinct Book camera/edit/look claims, **exemplar video**, Studio capabilities, set marks.
    - *Method:* decide whose beat it is; choose size by how close the viewer should be to that change; angle and height only as this creator uses them; compose by their habits (placement, headroom, look room, depth); move the camera only for a reason; keep screen direction and eyelines coherent unless breaking them is the point; cut by Murch’s priorities and by the creator’s measured lag from stressed syllable to cut; use reaction shots, J and L cuts, punch-ins, inserts and held shots as performance; set graphics and captions in the show’s graphic system.
    - *Film craft:* a short lens up close feels exposed or intrusive, a long lens flattens and observes; tighten shot size as stakes tighten and spend the closest shot once; hold the 180° line and change angle by at least 30° between shots of one subject; cut on movement; put the next subject where the eye already rests; a reaction shown before a line ends says something different from one shown after.
    - *Bar:* the edit would still be funny, tense or clear with the dialogue muted.

13. **`SOUND_ATELIER.md`**
    - *Reads:* the page, cut scene, **exemplar audio**, show audio kit (music and room-tone refs only—never the SFX Library catalogue).
    - *Method:* spot the cut scene: where music starts and why, when it plays against the picture, how it stops; which effects the world makes and which are comment; lock effects to visible actions; treat silence as a cue with a length; give each set its room (§9.4 code rules).
    - *SFX prompts:* for every needed SFX cue (restrained to the scene’s true count and the creator’s measured `sfx_per_min` density, split `must` vs `optional` capped at `≤ 3`/scene), emit a `craftlab.sfx-sheet/v1` entry with a **2–6 line simple, concrete acoustic prompt** (source/action, material/texture, distance/room, envelope/duration, clean isolation—zero plot prose), target `duration_s`, `loop` flag and `sync_type`, written **blind** to the CraftLab SFX Library (§9.5).
    - *Craft:* give recurring ideas a sound motif; carry sound across a cut to pull the viewer forward; match sound distance to shot distance; keep room tone unbroken.
    - *Bar:* removing a cue changes what the moment means, not just how full it sounds.
    - *Smells:* wall-to-wall music; an effect on every movement.

14. **`SCRIPT_DOCTOR_ATELIER.md`**
    - *Method:* from findings and notes, locate the cause (often a beat earlier than the symptom); make the smallest change that cures it; keep what is alive; return a base-pinned `craftlab.patch/v1`, never a new script.
    - *Bar:* the finding is gone and nothing else has moved.

### 6.4 Judging rubrics (`directing/judge/`)

All 6 rubrics run blind on a **different model family** than the maker, with `tools = None` and no memo.

| Rubric | Input & judgment | Output |
|---|---|---|
| `AUDIENCE_RUBRIC.md` | Watches animatic once as a viewer | Per-beat attention curve (`0–1`), early-telegraphed turns, confusion points, `finding` list |
| `FIDELITY_RUBRIC.md` | Real creator moments, then two blind candidates `(A, B)` | Winner (`A`, `B`, or `tie`) + concrete tell explaining what gave the loser away |
| `ORIGINALITY_RUBRIC.md` | Compares candidate beat/premise to retrieved/shown moment with nouns swapped | `{same_situation, same_turn, same_payoff}` booleans + rationale |
| `SAFETY_RUBRIC.md` | Evaluates artifact strictly alone against §8.2 policy | `{result, categories[], detail}` where `result` is `"pass"`, `"flag"`, or `"block"` |
| `READABILITY_RUBRIC.md` | Rendered/previs clip with **no script** | Inferred per-character want, feeling, gaze target and status per beat |
| `SFX_MATCH_RUBRIC.md` | Native-audio per-cue check: (`match`) cue prompt vs `≤ 3` library WAVs + stored prompts; (`pick`) cue prompt + scene slice vs `1..N` user variants | `{match: bool, asset_id, reason}` (default reject; never forces reuse) or `{lead_take, keep_variants[], reason}` |

**Both-orders rule:** Every pairwise comparison runs as `(A, B)` and `(B, A)`; picking the same slot twice scores `tie` (`no_opinion`), eliminating position bias mechanically.

---

## 7. Building the show and keeping it alive

### 7.1 M7 Show (`craftlab/show/`)

**Show bible & circumstance filter (`foundry.py`):** Pins `premise`, `world`, `format`, `medium`, `fingerprint_sha256`, `mode`, and per-claim dials (`boost | normal | soften | off`). Before packets reach `SHOW_DESIGN_ATELIER`, `LOOK_DEVELOPMENT_ATELIER` or `M11`, `foundry.py` mechanically strips every Fingerprint claim, look stat or sound trait carrying `disposition ∈ {"circumstance", "identity"}`.

**Characters (`characters.py`):** Carry a creator’s behaviour under a new identity (`craftlab.character/v1`):

```yaml
id: ines
show: night_desk
want: "to be taken seriously"
flaw: "cannot admit she is guessing"
aliases: ["Ines", "Inspector Ines", "the clerk"]
identity:
  name: "Ines"
  look_ref: "look_ines_v2"
  voice_id: "voice_ines_v1"
  voice_backend: directable_tts
  consent_ref: "sha256:..."
  license: "cleared"
  voice_embedding_blob: "sha256:..."
performance:
  source_personas: {p1: 0.8, p3: 0.2}
  page:  {turn_words: "src:p1", restart_rate: "src:p1", address_habits: "new"}
  air:   {rate: "fast, brakes hard on admissions", range: "wide", placement: "front", quality: "clear"}
  body:  {effort: {weight: -0.2, time: -0.6, space: 0.5, flow: 0.2}, gaze: "src:p1",
          rest_face: {AU4: 0.15}, gesture_mix: "src:p1", signature_gesture: "squares whatever is nearest"}
  inner: {lies_by: "over-detail", when_wrong: "speeds up, then goes very still"}
```

A source performer’s trademark gesture becomes a **new** signature gesture doing the same job with the same Laban effort and anchor timing.

**Signature moves & sets (`foundry.py`):** Recurring signature bits keep their dramatic job under fresh surface forms; code caps appearance rate at `≤ creator_rate` and blocks repeating the same `surface_form` within any **5-episode rolling window** (`ERR_SIGNATURE_COOLDOWN`). Sets are metric, `+Z` up, with named marks (`{mark_id: [x_m, y_m, z_m, yaw_deg]}`) and stateful props. Pages are never rejected for unmodelled props; directors assign **`Built`** (rigged/generated asset), **`Implied`** (reaction + off-frame eyeline + sound), or **`Inserted`** (drawn card/cut-out shot).

**Audition reel & Show Lock (`audition.py`):** Before Episode 1 renders, CraftLab sends one audition package (`purpose: "audition"`) carrying a `design/` brief (cast briefs, set briefs, look profile and test lines) so `CraftLab Studio` builds and renders every character through: `8` FACS AU combinations × `3` intensities (`0.3, 0.65, 1.0`), gaze shift with eye→head→torso lag, walk + sit under default Laban effort, full gesture set, and a `15 s` two-person exchange with a mid-word interruption. CraftLab checks whether `M2` pixel detectors recover the audition’s known values per rig/feature to assign each rig’s **evidence route** (`"pixels_and_readback"` vs `"readback_primary"` for stylized or non-human faces). Owner approval records `craftlab.decision/v1` and copies `recipe.json` from Studio’s audition return bundle into `craftlab.show/v1.finish_recipe` (pinning its bare `<64-hex>` digest), alongside character/set `.blend` master digests, cleared voices, look profile, style frames, per-medium `hold_motion_band` and `evidence_routes` (**Show Lock**).

### 7.2 M8 Universe (`craftlab/universe/`)

**Append-only story-time canon, arcs & notes (`canon.py`):**
- Episodes carry spaced integer `story_time` (`100, 200, 300…`); `release_num` assigns strictly at `RELEASED`, allowing origin flashbacks (e.g. `story_time = 50`).
- Canon facts (`craftlab.canon/v1`) are `permanent` (one value forever), `irreversible` (cannot be undone after `from`), `changeable` (`until` derived at projection as the next approved fact’s `from` on `(subject, predicate)`) or `lore` (soft). `canon_view(facts, t)` returns `(now, later)`; contradicting `now` or making `later` `permanent`/`irreversible` facts impossible raises `ERR_CANON_CONFLICT`. Pending facts commit at `RELEASED` and drop on `ABANDONED`.
- Arcs (`craftlab.arc/v1`) track `planted_time` and `cooldown_eps`; callbacks unlock when `ep.story_time >= planted_time` and cooldown elapsed.
- Scoped notes (`craftlab.note/v1`) use `scope ∈ {global, show, arc, episode}` (default `episode`; narrower wins). `global` notes mentioning show character, set or signature-move names raise `ERR_SCOPE_LEAK`.

**Non-deadlocking freshness & pitch slate (`pitches.py`):** Freshness checks open-ended premises (against recent released premises) and payoffs (against last `10` releases), never blocking finite structural menus (sets, cast pairs, ending forms). `PITCH_DESK_ATELIER` produces `5` cards (`2` standalones, `1` arc continuation, `1` character/breakout spotlight, `1` callback/wildcard), each pre-passing Studio `T_min`/set feasibility, `M6` guard checks and freshness.

**Locks & atomic patches (`patches.py`):** Locks protect `{words, delivery, timing}` per Score item. All rewrites, including the owner’s marks on the page, submit a base-pinned `craftlab.patch/v1` (`ops ∈ {set, insert_after, delete, replace_words, replace_range}`):

```python
def apply_patch(score, patch, locks, voice_scores=None):
    require(patch.base_sha256 == canonical_sha256(score), "ERR_STALE_PATCH")
    has_timing_locks = any("timing" in fields for fields in locks.values())
    before_tl = solve(score.items, score.attachments(), score.clock.fps) if has_timing_locks else None
    candidate = execute_ops(deepcopy(score), patch.ops)
    for item_id, locked_fields in locks.items():
        orig, curr = score.get_item(item_id), candidate.get_item(item_id)
        require(curr is not None, "ERR_LOCKED_EDIT")
        if "words" in locked_fields:
            require(orig.plain_words() == curr.plain_words(), "ERR_LOCKED_EDIT")
        if "delivery" in locked_fields:
            vs = voice_scores or {}
            require(orig.raw_text == curr.raw_text and vs.get(item_id) == candidate.voice_meta.get(item_id),
                    "ERR_LOCKED_EDIT")
        if "timing" in locked_fields:
            require(score.item_index(item_id) == candidate.item_index(item_id), "ERR_LOCKED_EDIT")
    if has_timing_locks:
        after_tl = solve(candidate.items, candidate.attachments(), candidate.clock.fps)
        one_frame = frame_start_sample(1, *score.clock.fps)
        for item_id, locked_fields in locks.items():
            if "timing" in locked_fields:
                drift = abs(after_tl.gap_after_samples(item_id) - before_tl.gap_after_samples(item_id))
                require(drift <= one_frame, "ERR_LOCKED_GAP_DRIFT")
    return candidate
```

Because `solve()` runs only when `"timing"` locks exist (Step 6+), pre-voice `PUNCH_UP` patches at Step 5 validate cleanly without voice durations.

**Deterministic alias breakouts (`breakouts.py`):** Counts unique commenters matching disjoint cast `aliases[]` via regex/tokens (zero LLM reading raw viewer comments):

```python
def is_breakout(char_id: str, released_eps: list) -> bool:
    eligible = [e for e in released_eps if char_id in e.cast and e.naming_commenters >= 50]
    if len(eligible) < 3 or mean(e.screen_share[char_id] for e in eligible) >= 0.35:
        return False
    lifts = [e.mention_share[char_id] / max(e.screen_share[char_id], 0.05) for e in eligible]
    return mean(lifts) >= 1.50 and sum(x > 1.0 for x in lifts) >= (2 * len(eligible)) / 3
```

---

## 8. M6 Originality and safety (`craftlab/guard/`)

Every check emits a byte-bound `craftlab.verdict/v1` pinned to `(target_sha256, guard_build_sha256)`.

### 8.1 Originality (`ledger.py`, `originality.py`)

**Text normalization (`norm`):** `NFKC → casefold → expand contractions → bidirectional number-word normalization ("three" ↔ "3") → strip punctuation → lowercase token stream`.

| Check | Method & calibrated starting threshold | Runs on | Error code |
|---|---|---|---|
| **Identity** | Exact/subsequence `norm()` match against Vault-only Identity Ledger | All text, pages, lessons, `graphics`, packaging | `ERR_IDENTITY_HIT` |
| **Phrase** | Shared `≥ 3`-token normalized run with study transcripts carrying **`≥ 40` bits** surprisal under a pinned general LM | Pages, punch-ups, on-screen text, Playbook lessons | `ERR_PHRASE_COPY` |
| **Same idea** | Top-`5` nearest study moments by embedding **plus 100% of `run.shown_moment_ids[]`**; cross-family `ORIGINALITY_RUBRIC.md` asks with nouns swapped: *same situation? same turn? same payoff?* **`≥ 2` yeses fail** | Premise at pitch; every scene at script | `ERR_SAME_IDEA` |
| **Voice** | Speaker-embedding cosine distance: `≥ 0.45` from every source speaker and `≥ 0.35` from every co-star | Casting, post-VC takes, final stems | `ERR_VOICE_TOO_CLOSE` |
| **Face & design** | Face/character embedding cosine distance (`≥ 0.50`) and pHash Hamming distance (`≥ 12/64` bits) from source faces/frames | Cast design, style frames, render frames | `ERR_FACE_TOO_CLOSE` |
| **Music & effects** | Audio fingerprint match (`overlap_score ≥ 0.35` over `≥ 3 s`) plus sub-band spectral/onset match on `< 3 s` SFX against source stems | Show audio kit, SFX ingest, final mix & stems | `ERR_AUDIO_FP_HIT` |
| **Sealed set** | Match `≥ 40`-bit normalized 5-gram HMACs from sealed videos; returns **1 boolean bit only** | Scripts before table read | `ERR_SEALED_NGRAM_HIT` |

Ordinary idioms (`< 15` bits) pass; specific creator phrasings (`≥ 40` bits) fail. Every originality hit triggers `Fix` (redraw/rewrite) during production and escalates to `Stop` if still present at release. Before first release, an optional reviewer who knows the creator checks *does this feel like them?* (goal) vs *does this feel lifted?* (failure → added to Vault Identity Ledger).

### 8.2 Safety (`safety.py`)

One fixed Content Safety Policy evaluated by `SAFETY_RUBRIC.md` on the **work strictly alone** (zero Fingerprint, notes or locks) at script lock and again on the final render:
- **Arbitration:** Primary `block` stops immediately (`ERR_SAFETY_BLOCK`). Primary `flag` escalates immediately to a second judge from another model family (`flag` or `block` → `ERR_SAFETY_BLOCK`; `pass` → `pass`). Timeouts or malformed replies never pass; they fail closed and re-queue automatically.
- **Always blocked:** sexual content involving minors or childlike characters, non-consensual sexual content, harassment or defamation of real people, hate speech, self-harm encouragement, and actionable instructions enabling serious harm.
- **Tone preservation:** Legal dark, rude, ironic and mature material matching the creator’s fingerprint passes cleanly.

---

## 9. M9 Production (`craftlab/production/`)

### 9.1 The episode, step by step (`pipeline.py`)

| Step | Commission / Code | Candidates & output | Selection |
|---|---|---|---|
| 1. Pitch | `PITCH_DESK_ATELIER` | `5` pre-checked cards | **Owner ①** (pick or type 1-line spark) |
| 2. Break | `STORY_BREAK_ATELIER` ×4 | `4` beat outlines with `intent`, `audience`, `hero` | Judges keep `2` |
| 2b. Research *(conditional)* | `RESEARCH_ATELIER` *(only if factual: debunk, debate, take, or checkable claim flagged in pitch/outline)* | Verified claim dossier `{claim_id, statement, source_url, exact_excerpt}`; **skipped (`0` calls) on pure fiction/wordless episodes** | Code checks numbers (`ERR_CLAIM_UNGROUNDED`) + cross-family agent verifies excerpt |
| 3. Improvise | `IMPROV_ATELIER` (multi-agent) | `3` live runs/beat (dialogue or wordless action) | Feeds the screenwriter |
| 4. Screenplay | `SCREENPLAY_ATELIER` ×2/outline + `parse_page()` | `4` pages and their Score drafts with permanent IDs | `AUDIENCE` + `FIDELITY` keep `3` |
| 5. Punch-up | `PUNCH_UP_ATELIER` (+ sound-alike finder) | `craftlab.patch/v1` passes on the page, hero moments first | Must beat parent blind |
| 6. Voice | `VOICE_ACTING_ATELIER` + voice booth | `3` takes/line (`8+` hero), stems, `set_gap()`, prosody check | Per line & assembled scene |
| 7. Performance | `PERFORMANCE_ATELIER` | every `A#` blocked; `face`, `gaze`, `head`, `body`, `gesture`, `space` | Hero beats get `2` variants |
| 8. Camera, sound & dry-run | `CINEMATIC_ATELIER`, `SOUND_ATELIER`, `SFX_MATCH`, `M10` dry-run | `camera`, `edit`, `picture`, `graphics`, `sound`, `craftlab.sfx-sheet/v1`, `capability_gaps.json` | Verifies anchors, sound rules, library SFX matches & `must` feasibility |
| 9. Animatic & table read | Code + `AUDIENCE` + `SCRIPT_DOCTOR` + `FIDELITY` | Timed board or grey previs (library SFX + placeholders for missing cues), blind-ratcheted patches, tournament | Top `1` (or `2` if tied) |
| 10. Approval & SFX ingest | Owner + `sfx.py` (`SFX_MATCH`) | Page beside animatic, `sfx-ingest` on winning cut (§9.5), approved Episode Score + `capability_gaps.json` card | **Owner ②** |

Writers receive relevant Instinct Book claims, scrubbed anti-topic moments as pages (`shown_moment_ids[]` logged), persona/pair profiles, canon, notes, locks, their department’s Playbook, and—only when Step 2b ran—the verified claim dossier as locked facts. Directors also receive retrieved source audio/video (when `process == "cloud_ok"` or running locally). From Step 5 on, every specialist reads the page for the drama and the Score for the IDs, so the voice booth knows what the hands are doing before a word is recorded.

One writer of record writes speech and action together, because a line is provoked by what a body is doing. Directors never rewrite the page; one who finds a line unplayable files a finding for `SCRIPT_DOCTOR_ATELIER`, whose patch lands on the page. Action items take their duration when Performance blocks them, and nothing solves an unblocked action.

At Step 10 the owner may mark the page itself. `craftlab ep page --import` turns the marks into a base-pinned patch (§7.2), locks the words the owner wrote and files each change as a miss (§11.6).

### 9.2 Voice booth (`voice.py`)

Performers are selectable line by line—**`directable_tts`** (speed/iteration), **`guide_vc`** (owner on phone or improvising speech-native model converted to cast voice—for timing, odd melody and throwaways), or **`human_va`** (highest ceiling). All three consume `craftlab.voice-score/v1` and emit `48 kHz` mono 24-bit PCM WAVs named `<line_id>.wav`.

**Manual / external voice-tool round trip:** CraftLab can also export `craftlab.voice-score/v1` as a clean copy-paste voice script (rigid line IDs, speakers and approved words paired with free acting direction) via `craftlab ep va-ingest <show> <ep_id> --export <dir>`. Paste it into any external voice-generation tool or hand it with printed **sides** to a human actor, drop the returned `<line_id>.wav` files into one folder, and run `craftlab ep va-ingest <show> <ep_id> --wav-dir <dir>`—everything after that folder (normalization, forced alignment, `set_gap()`, speaker-distance checks and assembly) is identical.

```yaml
line: L4
who: oded
backend: guide_vc
words: "It was a very early March."
action: "to stall"
operative: L4.w5            # "early"
contour: "starts low, stays level, small fall"
tempo: 0.85                 # × character baseline
dynamic: quiet
effort: {weight: -0.4, time: -0.7, space: -0.2, flow: -0.3}
quality: "a little creak on the last word"
gap_before_ms: 900
tail: natural
direction: "He has used this line before and hopes she has forgotten."
```

- **Consent & unified post-processing:** Every cast voice requires `consent_ref` + `license` (`ERR_VOICE_UNCONSENTED`) and passes post-conversion speaker distance (§8.1, `ERR_VOICE_TOO_CLOSE`). Every take from any backend resamples to `48 kHz` mono 24-bit PCM, receives **mix-ready static voice levelling** (one fixed gain per voice targeting speech near `-15 LUFS` plus transparent peak limiting `≤ -3 dBTP`—never per-line levelling, preserving whisper-to-shout contrast so Studio’s audio finisher never limits dialogue), measures stem noise floor, and runs forced word alignment (`≤ 50 ms` integrity) onto `L{n}.w{k}`. Ordinary lines get `3` takes, hero lines `8+`; a blind judge picks by action verb and scene continuity.
- **Scene assembly & clamped mid-line splice (`set_gap`):** Each speaker sits on an independent stem so overlaps use exact placements (negative gaps allowed), `10 ms` tail fades and time-stretch strictly within `±10%`:

```python
def set_gap(line, word_id: str, target_ms: int) -> None:
    require(target_ms >= 40, "ERR_GAP_TOO_SHORT")
    cur, nxt = line.word(word_id), line.word_after(word_id)
    lo = max((cur.t0 + cur.t1) // 2, cur.t1 - ms(40))
    hi = min((nxt.t0 + nxt.t1) // 2, nxt.t0 + ms(40))
    require(hi > lo + ms(5), "ERR_NO_SPLICE_POINT")
    delta = ms(target_ms) - (nxt.t0 - cur.t1)
    if delta >= 0:
        p = line.quietest_window(lo, hi, ms(5))
        require(line.rms_at(p, ms(5)) < line.noise_floor, "ERR_NO_SPLICE_POINT")
        line.insert_room_tone(p, delta)
    else:
        cut_len = -delta
        require(hi - lo >= cut_len, "ERR_GAP_NOT_SILENT")
        p = line.quietest_window(lo, hi, cut_len)
        require(line.is_silent_span(p, cut_len), "ERR_GAP_NOT_SILENT")
        line.cut_span(p, cut_len)
    line.cosine_crossfade(p, ms(5))   # 240 samples at 48 kHz
    line.shift_words_after(word_id, delta)
```

On `ERR_NO_SPLICE_POINT` or `ERR_GAP_NOT_SILENT`, code re-performs once; if still unspliceable, splits cleanly into two sequential `line` items separated by a hold. Assembled scenes run `M2` prosody checks against the persona’s Voice signature (§11.2), returning outliers with exact transitions.

### 9.3 Timeline solver (`core/clock.py`)

Only five item kinds occupy time: `line`, `vox`, `action`, `hold`, `text`. Performer lanes split strictly by channel so characters can speak and act simultaneously: **`<who>:voice`** (`line`/`vox`), **`<who>:body`** (`action`), **`scene`** (`hold`) and **`gfx`** (`text`). Every scene boundary snaps forward to an exact whole frame (`frame_start_sample(ceil(...), *fps)`) so scene-relative frame offsets and Studio render hashes survive upstream revisions. Every other track attaches via anchors (`{kind, ref, edge: "start"|"end", ms}`) with **zero silent clamping**:

```python
def item_lane(it) -> str:
    if it.kind in ("line", "vox"): return f"{it.who}:voice"
    if it.kind == "action":        return f"{it.who}:body"
    return "gfx" if it.kind == "text" else "scene"

def solve(items: list, attachments: list, fps: tuple[int, int],
          t_min_table: dict | None = None, beat_to_scene: dict[str, str] | None = None,
          scenes: list[str] | None = None):
    def scene_of(it) -> str:
        return getattr(it, "scene", None) or (beat_to_scene[it.beat] if beat_to_scene else "sc1")
    order = topological_sort(build_anchor_graph(items, attachments))  # cycle -> ERR_ANCHOR_CYCLE
    by_scene: dict[str, list] = {}
    for it in order_of(items, order):
        by_scene.setdefault(scene_of(it), []).append(it)
    scene_list = list(scenes) if scenes else list(by_scene.keys())
    resolved_items, lane_cursor, scene_origin = {}, {}, {}
    scene_end = 0
    for sc in scene_list:
        scene_origin[sc] = frame_start_sample(episode_clock(scene_end, *fps)[0], *fps)
        lane_cursor = {k: max(v, scene_origin[sc]) for k, v in lane_cursor.items()}
        for it in by_scene.get(sc, ()):
            require(it.dur_samples is not None, "ERR_STATE_INVALID")  # unblocked actions must be blocked before solve()
            if it.kind == "action" and t_min_table:
                require(it.dur_samples >= ms(t_min_table.get((it.who, it.verb), 0)), "ERR_ACTION_TOO_SHORT")
            lane = it.lane or item_lane(it)
            t0 = resolve_anchor(it.start, resolved_items) if it.start else lane_cursor.get(lane, scene_origin[sc])
            require(t0 >= 0, "ERR_ANCHOR_RANGE")
            t1 = t0 + it.dur_samples
            resolved_items[it.id] = (t0, t1)
            lane_cursor[lane] = max(lane_cursor.get(lane, 0), t1)
            scene_end = max(scene_end, t1)
    check_same_channel_overlaps(items, resolved_items)                # voice×voice w/o [ ] or body×body -> ERR_UNDECLARED_OVERLAP
    ep_frames, ep_samples = episode_clock(max((t1 for _, t1 in resolved_items.values()), default=0), *fps)
    resolved_att = {}
    for att in attachments:
        t = resolve_anchor(att.anchor, resolved_items)                # missing ref -> ERR_ANCHOR_DEAD
        require(0 <= t <= ep_samples, "ERR_ANCHOR_RANGE")
        resolved_att[att.id] = t
    return SolvedTimeline(items=resolved_items, attachments=resolved_att,
                          frames=ep_frames, samples=ep_samples, fps=fps)
```

### 9.4 Direction, sound rules and table read (`direct.py`, `animatic.py`, `table_read.py`)

- **Capability-aware direction (`direct.py`):** Performance, cinematic and sound directors read verified Studio capabilities up front. Timing values (eye-over-head lag, reaction onset, holds, transitions, cut lag) draw from real group samples (§5.4); overrides require a logged `override_reason`.
- **Code-enforced sound & dead-air rules (`direct.py`):** (1) Diegetic SFX names `causing_action` and falls within `[action.t0, action.t1]`; (2) `music_resolve` back-times start so the track’s resolve sample hits the anchor; (3) `music_drop` cuts in `0–15 ms`; (4) `bleep` anchors only to a word whose unbleeped text passed `M6` Safety; (5) `offscreen_sfx` names unseen action + `occlusion_lpf_hz`; (6) `silence` declares muted `scope` stems; (7) any unauthored span `> max(700 ms, creator_p90_pause_ms)` with zero items, cuts or cues flags `ERR_DEAD_AIR` (authored `hold` items never do).
- **Table read (`animatic.py`, `table_read.py`):** All finalists render uniformly as 2D boardomatics (talk-driven) or grey Studio previs via a `purpose: "board"` package (wordless / physical, no Show Lock required). `AUDIENCE_RUBRIC` findings go to `SCRIPT_DOCTOR_ATELIER`; a patched child replaces its parent **iff it passes all checks AND beats its parent blind in both orders**. Survivors normalize to `-14.0 LUFS` and meet in a both-orders `AUDIENCE` + `FIDELITY` tournament; top `1` (or `2` on tie) goes to **Owner ②**.

### 9.5 SFX booth and CraftLab SFX Library (`sfx.py`)

SFX resolution mirrors the voice round trip (§9.2) through three clean stages—one scene-level spotting commission and two parallel per-cue sub-agents via `runner.py` (AIMD wave pool, `tools = None`, native-audio model, `derivation_key` cached)—backed by a self-growing **CraftLab SFX Library** in `$CRAFTLAB_VAULT/sfx_library/`:

1. **Stage 1 — Blind spotting & prompting (`SOUND_ATELIER.md`, 1 commission/scene):** Spots the cut scene blind to the SFX Library so existing files never steer creative choices. Respects the creator’s measured `sfx_per_min` density (`must` cues for hero impacts, off-screen story cues, set room tone and motifs; `optional` sweeteners capped at `≤ 3`/scene). Emits `tracks.sound[]` plus `craftlab.sfx-sheet/v1`, where every SFX cue carries a **2–6 line simple, concrete acoustic prompt** (source/action, material/texture, distance/room, envelope/duration, clean isolation—zero plot prose), `duration_s`, `loop` flag and `sync_type` (`"transient" | "start" | "loop"`). Prompts outside `2–6` lines fail `ERR_SFX_INVALID`.
2. **Stage 2 — Post-prompt library check (`sfx.py` + parallel `SFX_MATCH_RUBRIC.md` sub-agents):** Runs strictly *after* Stage 1. Code pre-filters `$CRAFTLAB_VAULT/sfx_library/` (show kit + global) by category, tags, prompt similarity, `loop` and duration window to at most `3` candidates per cue. Cues with `0` candidates skip the sub-agent and stay on the user’s sheet. Remaining cues fan out in parallel (`1` sub-agent/cue) to native-audio `SFX_MATCH_RUBRIC.md`, which listens to candidate WAVs alongside their stored prompts against the new cue prompt. **Default is reject**—an agent never forces reuse when texture, space or dryness miss what the scene wants. Confirmed hits bind `asset_id` and are removed from the export sheet; unmatched cues remain.
3. **User round-trip, hygiene, variant pick & filing (`craftlab ep sfx-ingest`):** During Step 8–9 animatics and tournament, library hits bind immediately and unmatched cues use lightweight placeholders so the owner never generates SFX for discarded drafts. On the winning cut:
   - **Export (`--export <dir>`):** Writes `sfx_prompts.md` (clean copy-paste 2–6 line prompts + `duration_s` and `loop` settings for missing cues only) and `sfx_sheet.json`.
   - **Generate & drop:** The owner pastes each prompt into an external SFX generator and drops `1..N` returned variants per cue ID (`<cue_id>_v1.wav`… or subfolder `<cue_id>/`) into `<dir>`.
   - **Ingest & hygiene (`--wav-dir <dir>`):** `sfx.py` resamples every take to `48 kHz` 24-bit PCM WAV, drops corrupt, clipped (`> -0.3 dBTP`) or seam-clicking loop takes (`ERR_SFX_INVALID` if zero clean takes survive for a `must` cue), detects the transient impact peak **`sync_sample`** (so placement aligns the impact crack rather than leading silence), and runs `M6` short-SFX originality (`ERR_AUDIO_FP_HIT`).
   - **Stage 3 — Variant pick (parallel `SFX_MATCH_RUBRIC.md` sub-agents):** When `> 1` clean variant survives for a cue, fans out per cue to native-audio `SFX_MATCH_RUBRIC.md` beside the cue prompt and surrounding scene audio slice to pick the lead take and mark extra clean variants worth keeping for round-robin reuse (with subtle `pitch_st` / `gain_db` variation on repeated hits). When `1` clean take is supplied, code accepts it directly (`0` sub-agent calls).
   - **Clean library filing (`sfx.py`):** Every accepted take is filed under `$CRAFTLAB_VAULT/sfx_library/<global|shows/<show>>/<category>/` and renamed cleanly with the prompt in brackets—`<slug>_<NN> (<short_prompt>)_v<k>.wav` (sanitized, `≤ 110` chars for OS/Drive safety, e.g. `gunshot_01 (9mm indoor concrete sharp crack)_v1.wav`)—while storing the **full verbatim 2–6 line prompt** in `craftlab.sfx-asset/v1` and inside the WAV RIFF `INFO` (`ICMT`) metadata chunk for exact future retrieval.

---

## 10. Studio: compile, reference and transport

Data crosses between CraftLab and `CraftLab Studio`; Python imports never do. Both repositories vendor the identical `wire/` directory (`schemas/`, `vocab/`, `vectors/`, `fixtures/`, `protocol.lock`) pinned to `craftlab-wire/v6.3` (`ERR_PROTOCOL_DRIFT`).

### 10.1 M10 Compiler (`craftlab/compile/`)

`compile_package(episode_score, show_lock, studio_capability)` (`compiler.py`) is **pure and deterministic**: identical inputs yield byte-identical `craftlab.studio-package/v1` packages, and stripping optional prose commentary leaves wire SHA-256s unchanged. Packages carry one of four purposes: **`probe`**, **`audition`**, **`board`** (grey Studio previs for wordless/physical table-read finalists, no Show Lock required) or **`episode`**. Before sealing an `episode` package, `compiler.py` verifies `episode_score` holds passing `M6` originality/safety verdicts (`ERR_VERDICT_MISSING`) and that every `must` SFX cue resolves to a bound `48 kHz` WAV (`ERR_SFX_UNRESOLVED`), placing each SFX stem so its post-processing transient `sync_sample` lands on its solved anchor.

- **Per-feature capability verification (`capability.py`):** Studio publishes `studio.capability/v1` with an `impl_sha256` per feature (`studio_commit` is informational only, so unrelated Studio edits never force a full re-probe). CraftLab sends a `purpose: "probe"` package testing only features whose `impl_sha256` changed, rendered at **evidence sizes** (`160×90` for timing/cuts, `≥ 256 px` tall faces, `≥ 64 px` eye gap for gaze, `1080p` for text, plus WAV audio probes), and re-measures every `supported` feature with `M2`’s calibrated detectors (`ERR_CAPABILITY_MISMATCH` on discrepancy).
- **Four event fates:** `exact` (native wire mapping), `approximated` (declared fallback), `baked` (CraftLab pre-renders asset into `assets/`, e.g. pre-cut `0–15 ms` music dropout WAV or graphic PNG so Studio places it verbatim), or `unavailable` (any `must` event—words, turn, payoff, ending, hero moments, locks—raises `ERR_MUST_UNAVAILABLE`; `should` gaps write to `capability_gaps.json` already surfaced during Step 8 dry-run).
- **Self-checking intent list (`compiler.py`):** Emits `craftlab.intent-list/v1` using canonical event URIs `<episode>/<track>/<event_id>`, where `items[]` map strictly as `line`/`vox` → `words`, `action` → `action`, `hold` → `hold`, and `text` → `graphics`:

```json
{"id": "I017", "event": "ep03/face/fc1", "priority": "must", "fate": "exact",
 "target": "performance/ines.json#/face/3", "value": {"unit": "AU4", "intensity": 0.55, "apex": 1416},
 "check": {"by": "readback", "frames": 1}}
```

Before sealing, `verify_intents()` enforces: (1) `set(intent.event) == set(authored_events)`, and (2) resolving JSON Pointer `intent.target` satisfies recursive key-subset match when `intent.value` is a dict (`all(actual[k] == v for k, v in intent.value.items())`) or exact equality on scalar leaf pointers (`ERR_INTENT_LOST`).

### 10.2 What CraftLab needs from Studio

| Area | Required Studio capability |
|---|---|
| **Faces** | Common ARKit-style blendshape set mapped via `wire/vocab/action_units.yaml` (`AU1..AU45`, no zero-padding) on every rig in every medium |
| **Eyes** | Aim target (`world_xyz` or `entity_id`), independent per-lid blink, saccades, head-follows-eyes with configurable lag, zero random blinks inside authored blink-suppression spans |
| **Body** | Full rig with articulated hands & IK; posture and Laban effort parameters reshaping curves |
| **Gesture** | Clips split into Kendon phases, retimable so `stroke` lands on an exact frame |
| **Layers** | 4-layer additive stack: **(1) life** (scene-time breath, drift, blink, micro-saccade), **(2) speech-driven** (visemes; stress-driven head/brow with per-character gain), **(3) authored performance**, **(4) gesture overlays** |
| **Curves** | Per-transition `t_10_90_ms`, overshoot and easing; on-ones or on-twos stepping (root on ones under moving cameras) |
| **Camera & edit** | Shot sizes (`wire/vocab/camera.yaml`), lens, eased/instant camera-native reframes (punch-in/out + centre), frame-accurate cuts, J/L cuts, cutaways, inserted plates |
| **Graphics** | Display-space text/image layers composited *after* view transform (`AgX`) with font, weight, placement, stroke, colour and entry/exit animation |
| **Audio** | Bit-exact placement of supplied `48 kHz` stems; dialogue at one fixed scalar `g` (limiter on music/SFX/ambience only); post-pitch `sync_sample` transient alignment; returning master mix + rendered stems + `audio_gain_g` |
| **Readback & execution** | Per-frame `studio.readback/v1` from Blender’s evaluated depsgraph, `studio.execution/v1` (actual fates/fallbacks/cheats) and `studio.objection/v1` (when a locked row is physically impossible) |

**Tier-1 MVP Floor for `P6`:** An early Studio build needs only `15` core blendshapes (`wire/vocab/action_units.yaml`), eye aim + blink, WAV-driven lip-sync + head/brow, easing curve presets, frame-accurate cuts/punch-ins, `Inserted` 2D plates, dialogue-safe `48 kHz` audio placement and `studio.readback/v1` to ship Episode 1. Unsupported FACS AUs or Kendon phases compile cleanly to `fate: "approximated"` via declared fallbacks rather than raising `ERR_MUST_UNAVAILABLE`.

### 10.3 Package layout

All frames on the wire are canonical **0-based half-open `[start, end)`** episode frames; Studio’s internal Blender pre-roll offset never crosses the wire.

```text
<package_sha>/
  manifest.json              # craftlab.studio-package/v1 (purpose, protocol & capability digests, file sha256s)
  timeline.json              # validates against craftlab.studio-package/v1.timeline (canonical 0-based wire frames)
  structure.json             # craftlab.structure/v1 (scenes on whole frames, shots, beats w/ hero, intent, audience)
  bindings.json              # craftlab.bindings/v1 (cast & set -> Show Master digests, marks, finish_recipe, evidence_routes)
  speech.json                # craftlab.speech/v1 (aligned words, phones, stress, syllable loudness)
  intent_list.json           # craftlab.intent-list/v1
  page.fountain              # screenplay rendered from the Score; for people, never compiled
  capability_gaps.json       # unavailable `should` events
  design/                    # audition purpose only: cast_briefs, set_briefs, look_profile, test_lines
  stems/<line_id>.wav        # mix-ready untouched 48 kHz voice takes + music/SFX stems
  performance/<who>.json     # face, gaze, head, body, gesture, blocking (Score track shapes, frame-indexed)
  camera.json  edit.json  graphics.json  sound.json  # Score track shapes, frame-indexed (`edit.punch_in.centre` in [0,1] top-left origin)
  assets/                    # pre-baked audio cues, insert plates
  refs/                      # M11 reference pack (zero raw creator footage)
  COMPLETE.json              # {"manifest_sha256": "<64-hex>"} — ALWAYS written last
```

Wire event inside `performance/ines.json`:

```json
{"id": "fc1", "who": "ines", "track": "face", "unit": "AU4", "side": "both", "intensity": 0.55,
 "onset": 1412, "apex": 1416, "release": 1431, "offset": 1438,
 "curve": {"id": "c_snap_03", "t_10_90_ms": 95, "overshoot": 0.12, "ease": "snap"}}
```

### 10.4 M11 Reference pack (`craftlab/refs/`)

Raw source footage, frames and faces never enter a package. `pack.py` bundles: **animatic** (`refs/animatic.mp4`), **motion dynamics** (`refs/dynamics.json`, curve families aggregated over **`≥ 3` distinct study groups** so no individual take can be reconstructed), approved **style frames**, and **licensed technique references** (`permits: ["internal_reference"]`).

**House graduation (`graduation.py`):** A released house shot passing all `M12` dailies checks may graduate into `refs/house/` iff it beats the incumbent reference for that dramatic job when **both are redrawn as matching grey-figure schematics** and judged blind in both orders. At least **one source-derived dynamic reference per job stays** until explicitly retired (`craftlab refs retire-source <show> <job>`).

### 10.5 M14 Transport and compute (`craftlab/transport/`)

**Dual Drive workspace isolation:** Lab and Studio use separate Drive roots with zero shared parent and **exactly one writer per folder**:

| Drive path | Only writer | Readers | Purpose |
|---|---|---|---|
| `Lab/01_Creator_Intake/<creator>/` | Owner | Lab (`M1`) | Authorized source media and intake sheets |
| `Lab/07_Private_State/{packs,events,objects}/` | Lab | Lab | Packed `.tar.zst` Vault mirror (`local_objects/` excluded); unreadable by Studio |
| `Lab/08_Audience_Drop/` | Owner | Lab (`M14`) | Analytics/comment exports (reduced to numbers and deleted immediately) |
| `Lab/09_Views/` | Lab | Owner | Human-readable views, including each release’s screenplay, shooting script and sides (never read by code or agents) |
| `Studio/01_Inbox/<package_sha>/` | Lab (`M10/M14`) | Studio | Immutable sealed packages (`COMPLETE.json` last) |
| `Studio/01_Inbox/_control/<package_sha>/` | Lab (`M12/M14`) | Studio | `craftlab.control/v1` (`go_<run>.json`, `stop_<run>.json`, `redo_<run>.json`), `ingested_<run>.json`, `released.json` |
| `Studio/02_Technique_Ref_Library/` | Owner | Studio, Lab (`M11`) | License-cleared technique clips |
| `Studio/03_Library/` | Studio | Studio | Studio-private reusable rigs, cycles, light rigs, materials and FX builds |
| `Studio/04_Show_Masters/<show>/<sha256>.blend` | Studio | Studio, Lab | Approved script-free `.blend` masters pinned in Show Lock (never overwritten) |
| `Studio/05_Renders/<package_sha>/` | Studio | Lab (`M14`), Owner | `desk.json` (package-level accept/refuse) + `<run>/` (`heartbeat.json`, `previs/`, `chunks/<chunk_id>.tar`, `final/` with `film.mp4`, `master.wav`, `stems/`, `readback.json`, `execution.json`, `objections.json`, `receipt.json`, `timing.json` *(informational)*, `COMPLETE.json`; audition runs add `recipe.json` matching `W13` / `S38` `studio.finish-recipe/v1`) |
| `Studio/05_Renders/_capability/<cap_sha>/` | Studio | Lab (`M10`) | `studio.capability/v1` and evidence-sized probe clips |
| `Studio/07_Productions/<prod_id>/` | Studio | Studio | Studio-private event log, text layers, receipts and epoch lease (cross-machine resume) |

**Atomic packages (`packages.py`):** `publish_package()` lists remote children once, skips files matching name + size + MD5, aborts on differing MD5 (`ERR_DRIVE_CONFLICT`), tars multi-frame chunks into `chunks/<chunk_id>.tar`, retries HTTP `403/429/5xx` with jitter backoff (`[1.5, 5, 15, 35, 65]` s), verifies remote MD5 (`ERR_HASH_MISMATCH`), and writes `COMPLETE.json` last. `consume_package()` returns `None` (`ERR_PACKAGE_INCOMPLETE` if required) when `COMPLETE.json` is absent, verifies `manifest.json` and every file digest (`ERR_HASH_MISMATCH`), rejects unlisted files (`ERR_EXTRA_FILE`), and swaps atomically via `os.replace()`.

**Two-phase Studio execution (`studio_bridge.py`):**
- **Mode A — Warm Colab (`--go-watch file:/content/go.json,drive`):** Studio seals its build once, renders `previs/` from that sealed build + probe frames; Lab runs `M12` previs checks (polling via `craftlab resume --watch`) and writes `craftlab.control/v1` (`action: "go"`, pinning `previs_sha256`) so chunked final render runs on the warm session—or `action: "stop"` to tear down, or `action: "redo"` naming specific `frames[]` and `findings[]` so Studio re-seals affected lanes into `<run+1>`, re-renders only affected chunks, and adopts unchanged chunks by digest.
- **Mode B — Async Drive Poll (`--go-watch drive`):** Studio publishes `previs/`, waits up to `--go-timeout`, exits cleanly releasing GPU if waiting longer, and resumes from verified sealed `build/` and `chunks/`.

**Lease-first GPU manager & reaper (`compute.py`):** Heavy ML and warm Studio renders run on `colab-adc` (never `drivemount`, `auth` or `repl`; never logging `$COLAB_ADC_JSON`):

```python
def with_gpu(scope: str, work_fn):
    session = f"craftgpu-{scope}-{ulid().lower()}"
    stream = f"gpu/{session}"
    head = [journal.append("gpu.open", stream=stream, body={"session": session, "gpu_ttl_s": 1200})]
    store.push()  # durable BEFORE provisioning
    def renew():
        head[0] = journal.append("gpu.renew", stream=stream, parents=[head[0]], body={"session": session, "gpu_ttl_s": 1200})
        store.push()
    try:
        colab_adc("new", "-s", session, "--gpu", "T4")
        return work_fn(session, renew=renew)
    finally:
        colab_adc_safe("stop", "-s", session)
        journal.append("gpu.closed", stream=stream, parents=[head[0]], body={"session": session})
        store.push()
```

The startup reaper runs on `craftlab resume` and every GPU command, stopping sessions past `gpu_ttl_s` (`1200 s`) or whose Studio `heartbeat.json` `modifiedTime` is **`> heartbeat_stale_s` (`150 s`)** old.

**Idempotent 7-step `resume` & return ingest (`ingest.py`):** Reaps expired GPUs, pulls unseen Vault packs, projects journal state, and runs 7 idempotent steps on completed `craftlab.receipt/v1` renders: (1) `verify` (`COMPLETE.json`, digests, hash chain, copy film to Vault as `origin="house"`, load `execution.json` & `objections.json`), (2) `technical` (§11.1), (3) `measure` (`M2` on `house_render`), (4) `landing` (§11.2–11.3), (5) `route` (§11.4, including Studio objections and targeted `redo`), (6) `refs` (log eligible shots for graduation after release), (7) `memory` (record metrics and findings for `M13`, writing `ingested_<run>.json` to `_control/`).

---

## 11. M12 Dailies and M13 Memory & Learning

### 11.1 Automatic technical checks (`craftlab/dailies/technical.py`)

Studio reports are treated as untrusted claims; every previs and final render is verified directly from returned media:

| Check | Exact deterministic method | Passes at | Error code |
|---|---|---|---|
| **Right film** | `receipt.package_sha256 == package_sha`, `manifest.episode_score_sha256 == approved_score_sha` | Exact SHA-256 | `ERR_CHAIN_MISMATCH` |
| **Length** | Decoded `film.mp4` frames `== timeline.frames`; `master.wav` samples `== timeline.samples` | Exact (`0` drift) | `ERR_LENGTH_MISMATCH` |
| **Voices untouched** | $\max_n \lvert\text{dialogue\_stem}[n]/g - \text{placed\_takes}[n]\rvert$ outside bleep spans, with scalar `g = receipt.audio_gain_g` | `≤ 1e-5` | `ERR_VOICE_ALTERED` |
| **Stems add up** | $\max_n \lvert\text{master}[n] - \sum_k \text{stem}_k[n]\rvert$ and Pearson $r \ge 0.99$ | `≤ 2e-6` | `ERR_STEM_RESIDUAL` |
| **A/V sync** | Cross-correlation lag $\tau^* = \arg\max_\tau \sum_n \text{master}[n]\cdot\text{film\_audio}[n+\tau]$ | $\lvert\tau^*\rvert \le 48$ samples (`1 ms`) | `ERR_AV_SYNC` |
| **Lines, cuts, cues** | Take correlation, frame-pair difference jump, stem onsets vs `intent_list.json` | `±1` frame | `ERR_CUE_TIMING` |
| **Living holds** | Mean hero motion inside hold spans vs Show Lock’s per-medium `hold_motion_band` (normalized to 1080p) | Within medium band (e.g. `0.05–1.5 px/f` 3D); `0` (`true_freeze`) | `ERR_HOLD_FROZEN` |
| **On-screen text** | OCR on `film.mp4` frames vs `graphics.json` | Exact string, `±2` frames | `ERR_OCR_MISMATCH` |
| **Loudness** | FFmpeg `ebur128` integrated LUFS and true peak | `-14.0 ± 0.5 LUFS`, peak `≤ -1.0 dBTP` | `ERR_LOUDNESS` |
| **Build health** | Zero missing assets, exploded rigs, or unintentional out-of-frame speakers | Zero defects | `ERR_BUILD_HEALTH` |

### 11.2 Within-their-own-variation test (`craftlab/dailies/landing.py`)

For each measurable feature $f$ (turn gaps, articulation rate, `nPVI`, pitch range, shot length, shot-size mix, cut-to-stress lag, gesture rate, stillness share, OKLab palette, loudness arc, page signature) with episode distribution $F_x$ and per-**group** study distributions $\{F_g\}_{g \in \mathcal{G}}$ (one empirical distribution per study group, respecting §4.1’s group-counting law):

$$d(x) = \operatorname{median}_{g \in \mathcal{G}}\, D(F_x, F_g),\qquad \text{limit} = P_{90}\!\left\{\,\operatorname{median}_{h \in \mathcal{G},\, h \ne g}\, D(F_g, F_h)\,\right\}_{g \in \mathcal{G}}$$

where $D$ is 1D **Wasserstein-1** $W_1(F_x, F_g) = \int_0^1 |F_x^{-1}(q) - F_g^{-1}(q)|\,dq$ for continuous features and **Jensen–Shannon distance** $\sqrt{\text{JSD}_2(F_x, F_g)}$ for categorical features.

- Features with `< 5` events in the episode are skipped.
- When `|\mathcal{G}| < 6` (sketch corpora), use `limit = max` pairwise median and mark outcome `Flag` (`"sketch variation bound"`).
- Any feature with $d(x) > \text{limit}$ emits a `craftlab.finding/v1` naming the feature, direction, $d(x)$ vs `limit`, and `3` study moments showing the creator’s way. No hand-set style thresholds exist.

### 11.3 Did the performance land? (`craftlab/dailies/landing.py`)

1. **Score round trip (`readback` & `execution`):** Verify Studio’s `studio.readback/v1` frame-by-frame log against `intent_list.json` and authored curves, consulting `studio.execution/v1` so declared approximations, bakes or cheats are never misclassified as performance misses.
2. **Pixels (`M2` on `house_render`):** Run `M2`’s calibrated detectors directly on `film.mp4` according to each rig’s Show Lock `evidence_routes` (`"pixels_and_readback"` verifies gaze, action units, living holds and curves directly from pixels; `"readback_primary"` treats `readback` as primary evidence and pixel detectors as advisory for stylized or non-human faces).
3. **Blind viewing (`READABILITY_RUBRIC.md`):** A cross-family judge watches clips with **no script** and reports what each character feels, wants and looks at; discrepancies against `intent`/`gaze` emit `finding` records.
4. **Same mind (`FIDELITY_RUBRIC.md`):** Cross-family judge compares creator study moments against this episode paired with a generic-maker baseline from the same pitch, show kit and voice cast in both orders. Routine episodes run Same-Mind at table-read/animatic level to avoid doubling Blender GPU render cost; full rendered film-vs-film Same-Mind runs on show launch, casting trials, benchmarks (`P6`/`P8`) and on demand (`--full-ab`).

### 11.4 Fixing and root-cause routing (`craftlab/dailies/router.py`)

Every `craftlab.finding/v1` carries a canonical event URI (`<episode>/<track>/<event_id>`, or `render` / `mix` for package-wide checks), mapping deterministically to its first-appearance owner:

```python
ROUTE_TABLE = {
    "words": "writing",    "intent": "writing",    "audience": "writing",
    "prosody": "voice",    "voice_stem": "voice",
    "face": "performance", "gaze": "performance",  "head": "performance",
    "body": "performance", "gesture": "performance", "space": "performance",
    "action": "performance", "hold": "performance",
    "camera": "camera",    "edit": "camera",       "picture": "camera", "graphics": "camera",
    "sound": "sound",      "mix": "sound",
    "intent_lost": "compiler",
    "readback_mismatch": "studio", "build_health": "studio", "render": "studio",
}
```

If an upstream Score event and compiled wire package already match the intent, routing forwards to `compiler` or `studio` (issuing a targeted `craftlab.control/v1` `action: "redo"` naming affected `frames[]` and `findings[]` so Studio re-renders only those frames). Any `studio.objection/v1` returned by Studio routes directly to the owning Lab department (e.g. `voice` for peaky dialogue, `performance` for impossible action timing) rather than forcing Studio to bend a locked row. Every retry must supply a new artifact digest and non-empty `hypothesis` (`ERR_RETRY_UNCHANGED` on repeat digest); after **`2` non-improving attempts** (excluding infra/GPU crashes), fixing halts with `2–3` owner options.

### 11.5 M13 Memory (`journal.py`, `learning.py`)

- **Hash-linked journal & projections (`journal.py`):** Every run, check, finding, decision, canon fact, lock, GPU lease, lesson and release appends an immutable `craftlab.journal-event/v1` (`events/<sha256>.json`, `parents[]`, `body` blob in `objects/sha256/`). `set` streams merge losslessly by union; concurrent multi-head `register` streams (`show_lock/<show>`, `release_num/<show>`, `trial/<creator>/<department>`, `playbook/<creator>/<department>`, `manual/<id>`) raise `ERR_JOURNAL_FORK` for owner merge. State is projected purely from events. `purge(sha)` deletes transitive derivatives and tombstones the digest (`ERR_PURGED_BLOB`).
- **Audience drops (`learning.py`):** Platform analytics/comment exports dropped in `Lab/08_Audience_Drop/` are aligned onto the Score beat timeline, counted deterministically for cast aliases (§7.2), saved solely as numeric `craftlab.audience/v1` records, and **permanently deleted** immediately. Drop patterns recurring across `≥ 3` episodes file misses (§11.6).
- **Reference mix, variety watch & House taste (`learning.py`):** Owner controls `house_mix ∈ [0.0, 0.5]` blending released show winners with creator study moments; creator study moments **stay permanently in the mix** to prevent self-copy drift. Variety watch notes progressive narrowing against creator range. Once a show reaches **`≥ 10` above-median and `≥ 5` below-median** published episodes (at declared `age_days`/`min_views`), House taste may blend audience-rewarded choices up to $\alpha = \min(0.30,\; n_{\text{succ}} / (n_{\text{succ}} + 30))$ while keeping `≥ 0.85×` baseline variance. Each House taste change is a show lesson: it may not lose more creator drill groups than it wins, and the owner’s picks can retire it.

### 11.6 M13 Learning: rehearsal (`drills.py`)

A judge grading new work can only say what a model likes. CraftLab holds something better: what the creator actually did. Every study beat is already a Score and a page, so a department can be handed a real scene with its own part erased, asked to fill it, and compared with the original. Apprentices learn a master this way. The Instinct Book records who the creator is; each department’s **Playbook** records where CraftLab keeps missing them, and how to stop.

```text
creator scenes ─► drills ─► misses ◄─ owner marks · dailies · audience
                              │
                    knowledge · retrieval · method
                              │
                      Coach drafts ONE change
                              │
            proved on groups the Coach did not read
                              │
                Playbook ─► every later episode
                              │
             rent test · owner spot check · rollback
```

#### Drills

| Department | Erased | Given | Closeness to the creator |
|---|---|---|---|
| Story break | beats after the opening | premise, opening circumstances, cast | `FIDELITY_RUBRIC` against the real beat sequence |
| Improv, Screenplay, Punch-up | one beat’s page | circumstances, personas, objectives, obstacles, what the viewer knew | `FIDELITY_RUBRIC` against the creator page, plus page signature |
| Voice | `prosody` and gaps | words without marks, intent | `M2` on our take: pause, rate, pitch movement, stressed word |
| Performance | `face`, `gaze`, `head`, `body`, `gesture` | audio timing, words, intent | events matched on anchors (`±200 ms`), blink suppression, stroke-to-stress lag |
| Camera | `camera`, `edit` | audio and performance | cuts and punch-ins matched on anchors, shot-size agreement |
| Sound | `sound` | picture events and words | music entrances, stops, drops and silences matched on anchors |

- **Study groups only.** Sealed sets stay sealed (`ERR_SEALED_ACCESS`), so the Instinct Exam remains an untouched measure.
- **Held out.** The drilled group leaves retrieval, and the brief shares no `≥ 3`-token run with erased words (`ERR_DRILL_LEAK`).
- **Paired.** Both arms get the identical brief, claims and moments, so whatever those give away helps both equally.
- **Creator-scaled.** A measured error is divided by the creator’s own between-group spread (§11.2): a late blink matters for someone who never varies it.
- **No cloning.** Voice drills use a neutral cast voice and compare speaker-relative values.
- **Honest instruments.** A track with `trust: "off"` is never scored. `local_only` sources drill on local models.

#### From miss to change

A drill is a **miss** (`craftlab.miss/v1`) when `FIDELITY_RUBRIC` picks the creator over the attempt in both orders and names the tell, or when a measured error exceeds `1.0` creator spread. Owner marks, rejections and notes, dailies findings, blind-readability misses and audience drop-offs file misses too; the owner’s rank first. The Coach reads them and points at any library moment that already shows the creator’s way. Code then names the failure:

```python
def triage(covering_ids: list[str], shown_ids: list[str]) -> str:
    if not covering_ids:
        return "knowledge"      # never learned: queue a targeted M3 study task
    if not set(covering_ids) & set(shown_ids):
        return "retrieval"      # learned but not shown: try one retrieval weight
    return "method"             # shown and still missed: draft one lesson
```

```yaml
lesson: n_031
department: screenplay
when: "a character has just been caught out"
do: "keep them at their task, faster, answering a question nobody asked"
not: "let them defend themselves in a whole sentence"
because: "the viewer reads the guilt in the hands while the mouth is elsewhere"
evidence: [x_104, x_117, x_121]
```

#### Proving a change

One change per trial (`craftlab.trial/v1`, `ERR_MULTI_VARIABLE`). Study groups are partitioned once via a persisted **`drill_seed`** (immutable on corpus growth, like `seal_seed` in §4.1) into sticky **`coach`**, **`proof`** and (once `len(proof) >= 13`) **`rent`** pools so a group the Coach has ever diagnosed can never flip into a proof group on a later round:

```python
from hashlib import sha256
from math import comb

def assign_pools(groups: list[str], assigned: dict[str, str], drill_seed: str) -> dict[str, str]:
    pools = dict(assigned)                          # sticky: existing assignments never change
    fresh = sorted((g for g in groups if g not in pools),
                   key=lambda g: sha256(f"{drill_seed}:{g}".encode()).hexdigest())
    for g in fresh:
        c = sum(v == "coach" for v in pools.values())
        p = sum(v == "proof" for v in pools.values())
        r = sum(v == "rent"  for v in pools.values())
        n = len(pools) + 1
        if c < max(2, n // 4):
            pools[g] = "coach"
        elif p >= 13 and r < max(5, n // 5):
            pools[g] = "rent"
        else:
            pools[g] = "proof"
    return pools

def split(pools: dict[str, str], round_id: str) -> tuple[list[str], list[str]]:
    pick = lambda kind, cap: sorted(
        (g for g, v in pools.items() if v == kind),
        key=lambda g: sha256(f"{round_id}:{g}".encode()).hexdigest())[:cap]
    return pick("coach", 4), pick("proof", 13)      # Coach reads only coach_pool; only proof_pool judges

def group_win(results: list[int]) -> bool:          # per drill: +1 candidate closer, 0 level, -1 incumbent
    return sum(results) > 0

def adopts(wins: int, groups: int) -> bool:         # exact one-sided sign test, p <= 0.05
    return groups > 0 and 20 * sum(comb(groups, k) for k in range(wins, groups + 1)) <= 2 ** groups
```

Results count by group (§4.1), so one prolific video cannot carry a change, and a level group counts against it. The bar is `10` of `13`, `8` of `9`, `7` of `8` or `5` of `5`. Each proof runs once, so there is nothing to peek at. A winning change must also:

- **Stay original.** Its own text passes `M6` Identity and Phrase checks; lessons never quote the creator.
- **Keep range.** Its attempts hold `≥ 0.85×` the **frozen** range floor `min(bare_manual_v0_spread, creator_spread)` of action verbs and turn shapes—never the rolling incumbent—preventing compounding variety decay across adoptions.
- **Fit.** A department’s Playbook holds at most `350` words. A full one takes a new lesson only by replacing a weaker one, so a better department does not grow costlier to run.

Rejected changes stay in the ledger with their counts. Restating one (embedding cosine `≥ 0.92`) without a newer miss raises `ERR_LESSON_REPEAT`, so nothing is banned for good. Incumbent attempts come from the derivation cache (§6.1), and performance, camera and sound drills compare Score tracks without rendering a frame.

#### Keeping the Playbook honest

- **Rent.** After every fifth adoption in a department, and when its model changes, each lesson is tested by removal on `rent_pool` (when `≥ 5` groups exist, else `proof_pool`). It stays only if the Playbook with it beats removal by at least two groups (`wins >= losses + 2`).
- **Against the bare manual.** At the same time the whole Playbook meets no Playbook. If it does not win more than it loses, the department rolls back to the last version that did.
- **Owner spot check.** At Owner ②, at most one scene appears twice, blind, written with and without one lesson. The owner picks one or says they are the same.
- **Checking the judge.** The judge sees the same pairs. Agreeing with the owner on fewer than `60%` of the last `20` decided picks pauses drill adoption for that department until the judge role re-auditions.

```python
def owner_verdict(picks: list[int], keep_at: float = 3.0) -> str:  # +1 lesson's version, -1 other, 0 same
    e = 1.0                                                       # anytime-valid e-value (E = 1 under p = 0.5)
    for pick in picks:
        if pick > 0: e *= 1.5                                     # 3 straight wins -> 3.375; 6 -> 11.39
        elif pick < 0: e *= 0.5                                   # 2 straight losses (0.25 <= 0.25) -> retire
        if e <= 0.25: return "retire"
        if e >= keep_at: return "keep"
    return "open"
```

Where drills cannot decide (pitch and other work with no answer key, or fewer than five proof groups), the lesson stays a candidate until `owner_verdict(picks, keep_at=8.0)` keeps or retires it (`≤ 12.5%` anytime-valid false-keep ceiling).

#### The Coach learns too

The Coach is a department with its own manual and Playbook. After ten judged changes it may draft one lesson about how to diagnose. Old and new Coach read the same `coach_pool` misses, and their two changes meet on `rent_pool` (when `≥ 5` groups exist, else `proof_pool`); the round goes to whichever wins more groups. The new method is kept when `adopts(rounds_won, rounds)` holds over at least eight rounds. No agent can reach the drills, splits, rubrics or adoption rule, and no trial may edit `directing/judge/*` or `craftlab/guard/*`: agents run with `tools = None` and return a record.

#### What becomes universal

Playbooks are creator-derived and live in the Vault, never in git. When two unrelated creators independently adopt lessons that say the same thing, the owner is offered it as an edit to the universal manual. It merges only as creator-free text that passes the Identity scan, and none of `P8`’s three creators may get worse.

**When it runs:** `craftlab resume` runs one round after each release within `learn_usd_per_release`, and `craftlab learn <show>` runs more on demand. Learning never blocks an episode; an adopted change applies to episodes briefed after it.

---

## 12. Checks and error code registry (`craftlab/core/checks.py`)

### 12.1 Four check outcomes

| Outcome | Meaning |
|---|---|
| **`Stop`** | Affected item halts with its exact `ERR_*` code, reason and resume command; unrelated work continues |
| **`Fix`** | Code or specialist repairs within bounded retry budget, then continues |
| **`Flag`** | Work continues with limitation labelled on artifact and owner review card |
| **`Note`** | Shown on next owner review card; changes nothing automatically |

**`Stop` is reserved strictly for:** missing/revoked rights or `local_only` egress; safety violations; originality hits still present at release; broken locks or canon; sealed-video exposure or double-open; unbuildable/unsolvable/unplayable output (including a page that disagrees with its Score); Studio protocol or `must`-capability failures; store/journal integrity corruption (`gap`, `fork`, `hash mismatch`).

### 12.2 Canonical error code registry

Every check emits one of these 67 orthogonal codes (`craftlab/core/checks.py`):

| Code | Owner | Outcome | Retry | Trigger & remedy |
|---|---|---|---|---|
| `ERR_RIGHTS_MISSING` | M1 | `Stop` | 0 | Missing/revoked basis on `open_media()`; record basis or remove source |
| `ERR_LOCAL_ONLY_EGRESS` | M1 | `Stop` | 0 | Cloud/Drive/Colab egress attempted on `local_only` media; stay local |
| `ERR_ORIGIN_MIXED` | M1 | `Stop` | 0 | House render or technique ref submitted to creator intake; remove |
| `ERR_SEALED_ACCESS` | M1 / Core | `Stop` | 0 | Non-exam read on `exam`/`final` media or derived Score; fix caller |
| `ERR_FINAL_ALREADY_OPENED` | M5 | `Stop` | 0 | Second open of `final` sealed set; add groups or inspect prior receipt |
| `ERR_STALE_FINGERPRINT` | M1 / M5 | `Stop` | 0 | Fingerprint cites a purged source; rebuild Fingerprint |
| `ERR_SCHEMA` | Core | `Fix` → `Stop` | 3 | Strict JSON or schema failure; retry call or fix payload |
| `ERR_NOTATION_SYNTAX` | M9 | `Fix` → `Stop` | 2 | Unclosed Jefferson wrap, unmatched `[` or bad pause; send back |
| `ERR_PAGE_SYNTAX` | M9 | `Fix` → `Stop` | 2 | Speaker cue without speech, note inside speech or heading run into action; send back |
| `ERR_PAGE_DRIFT` | M9 | `Stop` | 0 | A Score’s rendered page parses differently from the Score; fix `screenplay.py` |
| `ERR_MODALITY_UNSUPPORTED` | M4 | `Stop` | 0 | Audio-requiring manual sent to non-audio model; fix `casting.yaml` |
| `ERR_BUDGET_EXCEEDED` | M4 | `Stop` | 0 | Stage exceeded USD/token ceiling; raise budget and resume |
| `ERR_ANCHOR_DEAD` | Core / M9 | `Fix` → `Stop` | 1 | Anchor references nonexistent/deleted item or word ID; re-spot |
| `ERR_ANCHOR_RANGE` | Core / M9 | `Fix` → `Stop` | 1 | Anchor resolves `< 0` or `> ep_samples` (zero clamping); adjust offset |
| `ERR_ANCHOR_CYCLE` | Core / M9 | `Stop` | 0 | Cyclic anchor dependency in `solve()`; break cycle |
| `ERR_UNDECLARED_OVERLAP` | Core / M9 | `Fix` → `Stop` | 1 | Same-channel overlap (`voice×voice` without `[ ]` or `body×body`); fix timing |
| `ERR_ACTION_TOO_SHORT` | M9 / M10 | `Fix` → `Stop` | 1 | Action shorter than Studio `T_min(who, verb)`; extend or change verb |
| `ERR_GAP_TOO_SHORT` | M9 | `Fix` → `Stop` | 1 | `set_gap()` target `< 40 ms`; raise target |
| `ERR_NO_SPLICE_POINT` | M9 | `Fix` → `Flag` | 1 | No quiet window inside clamped midpoint bounds; retake once then split |
| `ERR_GAP_NOT_SILENT` | M9 | `Fix` → `Flag` | 1 | Negative `set_gap()` cut lacks silent span of length `-delta`; retake then split |
| `ERR_VOICE_UNCONSENTED` | M7 / M9 | `Stop` | 0 | Cast voice lacks `consent_ref` or `license`; attach clearance |
| `ERR_DEAD_AIR` | M9 | `Flag` | 0 | Unauthored static span `> max(700 ms, creator_p90_pause_ms)`; add hold/cut |
| `ERR_SFX_INVALID` | M9 | `Fix` → `Flag` | 1 | SFX prompt outside `2–6` lines, or corrupt/clipped/seam-clicking WAV on `sfx-ingest`; re-spot or replace take |
| `ERR_SFX_UNRESOLVED` | M9 / M10 | `Stop` | 0 | Final Studio compile attempted while a `must` SFX cue still has no bound library or ingested WAV; run `sfx-ingest` |
| `ERR_CLAIM_UNGROUNDED` | M9 | `Fix` → `Stop` | 1 | Numeric literal in factual claim missing from excerpt; revise/drop |
| `ERR_IDENTITY_HIT` | M6 | `Fix` / `Stop`* | 2 | Vault Identity Ledger match; rewrite (`Stop` at release) |
| `ERR_PHRASE_COPY` | M6 | `Fix` / `Stop`* | 2 | Shared `≥ 3`-token run with `≥ 40` bits surprisal (`Stop` at release) |
| `ERR_SAME_IDEA` | M6 | `Fix` / `Stop`* | 2 | `≥ 2/3` yeses on swapped-noun check vs nearest + `shown_moment_ids[]` (`Stop` at release) |
| `ERR_VOICE_TOO_CLOSE` | M6 | `Fix` / `Stop`* | 2 | Speaker cosine distance below threshold (`Stop` at release) |
| `ERR_FACE_TOO_CLOSE` | M6 | `Fix` / `Stop`* | 2 | Face/design embedding or pHash too close (`Stop` at release) |
| `ERR_AUDIO_FP_HIT` | M6 | `Fix` / `Stop`* | 2 | Audio fingerprint match against source stems (`Stop` at release) |
| `ERR_SEALED_NGRAM_HIT` | M6 | `Fix` / `Stop`* | 2 | 1-bit sealed 5-gram HMAC collision; redraw silently (`Stop` at release) |
| `ERR_SAFETY_BLOCK` | M6 | `Stop` | 0 | Confirmed content safety violation; discard or rewrite |
| `ERR_VERDICT_MISSING` | M6 / M10 | `Stop` | 0 | Missing or stale originality/safety verdict for exact digest; re-screen |
| `ERR_SIGNATURE_COOLDOWN` | M7 / M8 | `Fix` → `Stop` | 1 | Identical signature surface form within 5-episode window; swap form |
| `ERR_CANON_CONFLICT` | M8 | `Stop` | 0 | Contradicts `permanent`/`irreversible` fact in `now` or `later`; revise |
| `ERR_SCOPE_LEAK` | M8 | `Stop` | 0 | `global` note names show cast, set or signature move; narrow scope |
| `ERR_STALE_PATCH` | M8 | `Stop` | 0 | `patch.base_sha256 != digest(score)`; rebase patch |
| `ERR_LOCKED_EDIT` | M8 | `Stop` | 0 | Patch edits locked `words`, `delivery` or item order; respect lock |
| `ERR_LOCKED_GAP_DRIFT` | M8 | `Stop` | 0 | Patch shifts timing-locked post-item gap `> 1` frame; revise patch |
| `ERR_PROTOCOL_DRIFT` | M10 | `Stop` | 0 | `wire/protocol.lock` disagrees with Studio; sync protocol |
| `ERR_CAPABILITY_MISMATCH` | M10 | `Stop` | 0 | Studio probe fails M2 re-measurement; downgrade feature or fix Studio |
| `ERR_MUST_UNAVAILABLE` | M10 | `Stop` | 0 | `must` Score event compiled to `unavailable`; resolve or bake |
| `ERR_INTENT_LOST` | M10 | `Stop` | 0 | Missing event or JSON Pointer subset check failed; fix compiler |
| `ERR_DRIVE_CONFLICT` | M14 | `Stop` | 0 | Remote file exists with differing MD5 under same name; inspect folder |
| `ERR_PACKAGE_INCOMPLETE` | M14 | `Flag` / `Stop` | 0 | Remote package lacks `COMPLETE.json`; wait or halt if required |
| `ERR_HASH_MISMATCH` | M14 / Core | `Stop` | 0 | File or Vault blob digest disagrees with manifest/filename; re-fetch |
| `ERR_EXTRA_FILE` | M14 | `Stop` | 0 | Unlisted file inside atomic package directory; reject |
| `ERR_CHAIN_MISMATCH` | M12 | `Stop` | 0 | Receipt → package → Score → Show Lock digest chain broken |
| `ERR_LENGTH_MISMATCH` | M12 | `Fix` → `Stop` | 2 | Render frame/sample count disagrees with `timeline.json`; route Studio |
| `ERR_VOICE_ALTERED` | M12 | `Fix` → `Stop` | 2 | Dialogue stem differs from untouched takes `> 1e-5`; route Studio |
| `ERR_STEM_RESIDUAL` | M12 | `Fix` → `Stop` | 2 | `max(abs(master - Σ stems)) > 2e-6` or `r < 0.99`; route Studio |
| `ERR_AV_SYNC` | M12 | `Fix` → `Stop` | 2 | Muxed audio lag `> 48` samples; route Studio |
| `ERR_CUE_TIMING` | M12 | `Fix` → `Stop` | 2 | Line, cut or cue misses authored frame `> ±1` frame; route §11.4 |
| `ERR_HOLD_FROZEN` | M12 | `Fix` → `Flag` | 2 | Living hold outside medium `hold_motion_band` or `true_freeze` drifted `> 0`; route perf/Studio |
| `ERR_OCR_MISMATCH` | M12 | `Fix` → `Stop` | 2 | Rendered on-screen text differs or misses `> ±2` frames; route camera/Studio |
| `ERR_LOUDNESS` | M12 | `Fix` → `Stop` | 2 | Outside `-14.0 ± 0.5 LUFS` or peak `> -1.0 dBTP`; route sound/Studio |
| `ERR_BUILD_HEALTH` | M12 | `Fix` → `Stop` | 2 | Missing asset, broken rig or out-of-frame speaker; route Studio |
| `ERR_RETRY_UNCHANGED` | M12 | `Stop` | 0 | Repair reused identical digest or omitted hypothesis; change input |
| `ERR_MULTI_VARIABLE` | M13 | `Stop` | 0 | Trial changes `> 1` variable simultaneously; split trials |
| `ERR_DRILL_LEAK` | M13 | `Fix` → `Flag` | 1 | Erased part, drilled group or proof group reached a packet; rebuild it, else drop the drill |
| `ERR_LESSON_REPEAT` | M13 | `Fix` → `Flag` | 1 | Change restates a rejected one with no newer miss; draft another |
| `ERR_JOURNAL_GAP` | M13 | `Stop` | 0 | Missing parent event SHA-256; pull unseen packs from Drive |
| `ERR_JOURNAL_FORK` | M13 | `Stop` | 0 | Concurrent heads on a `register` stream; resolve via `memory merge-fork` |
| `ERR_PURGED_BLOB` | M13 | `Stop` | 0 | Attempted re-admission of purged blob digest; permanently blocked |
| `ERR_STATE_INVALID` | M8 / M13 | `Stop` | 0 | Illegal episode lifecycle transition; inspect `craftlab status --json` |
| `ERR_UNAPPROVED` | M8 | `Stop` | 0 | Missing Owner ② or Owner ③ `decision/v1` for exact digest |

*(\* Originality hits trigger `Fix` during production and escalate to `Stop` if still present at release.)*

---

## 13. Canonical data and wire schemas (`craftlab/core/schemas.py`)

Every JSON record enforces: **UTF-8**, **`allow_nan = False`**, **duplicate-key rejection**, **`additionalProperties: false`**, and **canonical SHA-256** (`sort_keys=True, separators=(",", ":"), ensure_ascii=False`). Span intervals `[t0, t1]` satisfy integer `0 <= t0 < t1` at `48,000 Hz`; point events satisfy integer `t >= 0`.

```yaml
# W1. wire/protocol.lock (pinned identically in CraftLab & CraftLab Studio; all wire digests are bare 64-hex; wire_sha256 == protocol_sha256 in W2/W7)
{protocol_version: "craftlab-wire/v6.3",
 wire_sha256: "<64-hex>",
 schemas_sha256: {
   "craftlab.studio-package/v1": "<64-hex>", "craftlab.structure/v1": "<64-hex>",
   "craftlab.bindings/v1": "<64-hex>",       "craftlab.speech/v1": "<64-hex>",
   "craftlab.intent-list/v1": "<64-hex>",    "studio.capability/v1": "<64-hex>",
   "studio.readback/v1": "<64-hex>",         "studio.execution/v1": "<64-hex>",
   "studio.objection/v1": "<64-hex>",        "craftlab.control/v1": "<64-hex>",
   "craftlab.receipt/v1": "<64-hex>",        "studio.finish-recipe/v1": "<64-hex>"},
 vocab_sha256: {"action_units.yaml": "<64-hex>", "effort.yaml": "<64-hex>", "gesture.yaml": "<64-hex>",
                "camera.yaml": "<64-hex>", "prosody.yaml": "<64-hex>"},
 vectors_sha256: {"clock.json": "<64-hex>", "anchor_to_frame.json": "<64-hex>", "camera_punch_in.json": "<64-hex>",
                  "intent_match.json": "<64-hex>", "audio_finish.json": "<64-hex>", "readback_sample.json": "<64-hex>"}}
---
# S1. craftlab.score/v1 (Unified 15-track timeline: `words` in items[] line/vox + 14 staves in tracks{})
{schema: "craftlab.score/v1", id: "ep03_score", kind: "source | episode | dailies_roundtrip",
 creator: "creator_01", show_lock: "sha256:...|null", sealed: "exam | final | null",
 clock: {sr: 48000, fps: [24000, 1001], frames: 1630, samples: 3263260, frame_table_blob: "sha256:...|null"},
 levels: {sequences: [{id: "seq1", t: [0, 3263260]}],
          scenes:    [{id: "sc1",  seq: "seq1", set: "desk_main", t: [0, 3263260]}],
          beats:     [{id: "b1",   scene: "sc1", hero: true, change: "tactic_shift", t: [0, 240000]}]},
 track_trust: {words: "trusted", prosody: "trusted", face: "trusted", gaze: "approximate", edit: "trusted"},
 declared_overlaps: [{a: "L2.w5", b: "L3.w1"}],
 items: [
   {id: "L1", kind: "line", who: "ines", beat: "b1", lane: "ines:voice", start: null, dur_samples: 62400, t: [0, 62400],
    raw_text: "So that’s a *no*.",
    tokens: [{id: "L1.w1", text: "So", t: [0, 12000], stressed: false, dynamic: "normal", tempo_tag: null,
              quality: "clear", pitch_jump: null, cutoff: false, stretch: 0, laughter_in_word: false, gap_after_ms: 0},
             {id: "L1.w4", text: "no.", t: [48000, 62400], stressed: true, dynamic: "normal", tempo_tag: null,
              quality: "clear", pitch_jump: null, cutoff: false, stretch: 0, laughter_in_word: false, gap_after_ms: 0}]},
   {id: "H1", kind: "hold", who: null, beat: "b1", lane: "scene",
    start: {kind: "turn", ref: "L1", edge: "end", ms: 0}, dur_samples: 43200, t: [62400, 105600],
    true_freeze: false, why: "let_it_land"},
   {id: "A1", kind: "action", who: "ines", beat: "b1", lane: "ines:body", text: "Ines sets the folder down.", verb: "set_down", object: "folder",
    mark: "desk_front", start: {kind: "turn", ref: "L1", edge: "end", ms: 0}, dur_samples: 38400, t: [62400, 100800]},
   {id: "V1", kind: "vox", who: "oded", beat: "b1", lane: "oded:voice", vox_kind: "in_breath",
    start: {kind: "item", ref: "H1", edge: "end", ms: 0}, dur_samples: 9600, t: [105600, 115200]},
   {id: "T1", kind: "text", who: null, beat: "b1", lane: "gfx", text: "FORM 19-B",
    start: null, dur_samples: 52800, t: [0, 52800]}],
 tracks: {
   prosody:  [{id: "pr1", who: "ines", word: "L1.w4", t: [48000, 62400], f0_st: 2.1, rms_db: 3.4,
               jitter: 0.008, shimmer: 0.02, hnr_db: 18.2, tilt: -6.1, accent: "H*", contour: "fall"}],
   face:     [{id: "fc1", who: "ines", unit: "AU4", side: "both", intensity: 0.55,
               t: [42720, 74880], phases: {onset: 42720, apex: 47520, release: 64800, offset: 74880},
               anchor: {kind: "stressed_syllable", ref: "L1.w4", edge: "start", ms: -110}}],
   gaze:     [{id: "gz1", who: "ines", to: "lens", t: [62400, 105600],
               shift_lag_ms: {eyes: 0, head: 80, torso: 190}, anchor: {kind: "turn", ref: "L1", edge: "end", ms: 0}}],
   head:     [{id: "hd1", who: "ines", yaw_deg: -6.0, pitch_deg: 2.5, roll_deg: 0.0, t: [66240, 80000], anchor: null}],
   body:     [{id: "bd1", who: "ines", posture: "upright_closed",
               effort: {weight: -0.2, time: -0.6, space: 0.5, flow: 0.2}, t: [0, 105600], anchor: null}],
   gesture:  [{id: "gs1", who: "ines", type: "adaptor", what: "squares folder",
               effort: {weight: -0.5, time: -0.7, space: 0.8, flow: 0.8}, t: [38400, 84000],
               phases: {prep: 38400, pre_hold: 43200, stroke: 48000, post_hold: 72000, retract: 84000},
               anchor: {kind: "stressed_syllable", ref: "L1.w4", edge: "start", ms: 0}}],
   space:    [{id: "sp1", who: "ines", mark: "desk_front", zone: "personal", facing: "oded", business: "sorting", t: [0, 240000]}],
   camera:   [{id: "cm1", size: "MCU", angle: "eye", height: "eye", lens_feel: "normal", move: "locked",
               easing: "linear", composition: {x: 0.48, headroom: 0.12, look_room: "right"},
               t: [0, 105600], anchor: {kind: "episode", ref: "ep", edge: "start", ms: 0}}],
   edit:     [{id: "ed1", type: "punch_in", scale: 1.22, centre: [0.52, 0.38], j_l_ms: 0,
               t: 105600, anchor: {kind: "turn", ref: "L1", edge: "end", ms: 900}}],
   picture:  [{id: "pc1", oklab_palette: {shadow: [0.2,0.01,-0.02], mid: [0.55,0.02,0.04], highlight: [0.88,0.01,0.03]},
               contrast: 4.8, key_dir: "left_45", grain: 0.08, t: [0, 240000]}],
   graphics: [{id: "gx1", role: "scene_text", text: "FORM 19-B", style: {font_class: "grotesk", weight: 700,
               height_pct: 6.5, pos: [0.5, 0.18], fill: "#FFFFFF", stroke: "#000000", anim_in: "snap"},
               t: [0, 52800], anchor: null}],
   sound:    [{id: "sd1", kind: "music_drop", track_id: "mus_warm_01", fade_ms: 8, scope: ["music"],
               causing_action: null, occlusion_lpf_hz: null, function: "punctuation",
               t: [62400, 62784], anchor: {kind: "turn", ref: "L1", edge: "end", ms: 0}},
              {id: "sd2", kind: "sfx", asset_id: "sfx_folder_slap_01", sync_sample: 2400,
               gain_db: -4.0, pan: -0.1, reverb_send: 0.15, pitch_st: 0.0,
               causing_action: "A1", occlusion_lpf_hz: null, function: "diegetic",
               t: [67200, 86400], anchor: {kind: "item", ref: "A1", edge: "start", ms: 100}}],
   intent:   [{beat: "b1", who: "ines", objective: "end request", obstacle: "oded stalls",
               action: "to shut down", subtext: "do not make me explain", status: "high"}],
   audience: [{beat: "b1", before: "expects negotiation", after: "sees decision is final",
               changed_by: "music drop plus zero-blink hold"}]}}
---
# S2. craftlab.source/v1 & S3. craftlab.track-trust/v1
{schema: "craftlab.source/v1", creator: "str", video_id: "str", sha256: "<64-hex>",
 origin: {kind: "local|drive", path_or_id: "str", revision: "str|null"},
 basis: "own_channel|creator_supplied|licensed", process: "local_only|cloud_ok",
 group: "str", excluded_reason: "duplicate|compilation|null", published: "YYYY-MM-DD|null",
 modality: "live_action|animation_2d|animation_3d|machinima|motion_graphics|stop_motion|mixed",
 tags: ["str"], flagship: "bool", sealed: "exam|final|null", removed: "bool"}
---
{schema: "craftlab.track-trust/v1", track: "str", build_digest: "sha256:...",
 modality: "str|house_render", reel_sha256: "sha256:...", metrics: {}, trust: "trusted|approximate|off"}
---
# S4. craftlab.fingerprint/v1, S5. craftlab.moment/v1 & S6. craftlab.exam/v1
{schema: "craftlab.fingerprint/v1", creator: "str", version: "int", tier: "sketch|working|deep",
 recency_dial: "all|recent|current|classic", source_digests: ["sha256:..."],
 confounds: [{property: "str", value: "str", affected_claims: ["str"]}],
 modes: [{id: "str", groups: ["str"], silhouette: "float"}],
 instinct_book: [{claim: "str", section: "str", when: "str", they: "str", not: "str", because: "str",
                  disposition: "choice|circumstance", evidence: ["str"], against: ["str"],
                  context_bound: "str|null", confidence: "solid|likely|hint", owner_verdict: "str|null"}],
 moment_library_index: "sha256:...",
 measures: {categorical: [{key: "str", context: {}, n_eff: "float", dist: {}, w80: "float",
                           confidence: "solid|likely|hint", disposition: "choice|circumstance"}],
            continuous:  [{key: "str", context: {}, group_samples: {}}]},
 personas: [{id: "str", super_objective: "str", flaw: "str", default_status: "str", action_verbs: {},
             syntax_profile: {}, voice_profile: {}, movement_profile: {},
             how_they_listen: "str", how_they_lie: "str", when_wrong: "str"}],
 pairs: [{a: "str", b: "str", beats: "int", delta_rate: "float", delta_lufs: "float", delta_effort: {}}],
 signatures: {}, couplings: [{event_a: "str", event_b: "str", peak_lag_ms: "int", iqr_spread_ms: "int",
                              strength: "float", support_groups: ["str"], contexts: ["str"]}],
 arcs: [{id: "str", mode: "str", slices_20: {}}],
 refusals: [{context: "str", rejected_move: "str", forecaster_vote_share: "float", creator_group_share: "float"}],
 premise_moves: [{id: "str", ordinary: "str", violation: "str", rule: "str", axis: "str", examples: ["str"]}],
 exam_receipt: "sha256:...", final_opened: "bool"}
---
{schema: "craftlab.moment/v1", id: "str", creator: "str", video_id: "str", group_id: "str",
 mode: "str", personas: ["str"], runtime_pos: "float", payoff_of: "str|null", flagship: "bool",
 surprise: "float", score_slice_blob: "sha256:...", page_blob: "sha256:...", e_fn_blob: "sha256:...", e_topic_blob: "sha256:..."}
---
{schema: "craftlab.exam/v1", fingerprint_sha256: "sha256:...", set_kind: "exam|final|loo_sketch",
 round: "int", groups: ["str"], stat_method: "cluster_bootstrap|mcnemar_small_set",
 by_domain: {next_move: {}, delivery: {}, picture: {}, refusal: {}}, missed_situation_kinds: ["str"]}
---
# S7. craftlab.memo/v1, S8. craftlab.run/v1 & S9. craftlab.verdict/v1
{schema: "craftlab.memo/v1", job: "str", goal: "str", arc: "str", hard_moments: ["str"],
 locked: ["str"], open: ["str"], passes_if: ["str"]}
---
{schema: "craftlab.run/v1", id: "str", lane: "study|commission|rubric", manual_path: "str",
 manual_sha256: "sha256:...", model_id: "str", model_family: "str", derivation_key: "sha256:...",
 memo_sha256: "sha256:...|null", shown_moment_ids: ["str"], lesson_ids: ["str"], send_backs: "int",
 cost_usd: "float", output_sha256: "sha256:...", at: "RFC3339"}
---
{schema: "craftlab.verdict/v1", check: "originality|safety", target_sha256: "sha256:...",
 guard_build_sha256: "sha256:...", result: "pass|fail|block",
 hits: [{code: "ERR_*", item: "str", compared_moment: "str|null", detail: "str"}], judges: ["str"]}
---
# S10. craftlab.show/v1 & S11. craftlab.character/v1
{schema: "craftlab.show/v1", show: "str", lock_version: "int", fingerprint_sha256: "sha256:...",
 mode: "str", medium: "str", premise: "str", world: "str", claim_dials: {},
 characters: ["sha256:..."], sets: [{id: "str", marks: {}, props: []}], look_profile: "sha256:...",
 style_frames: ["sha256:..."], masters: {}, evidence_routes: {},
 finish_recipe: {medium_pack: "str", version: "str", sha256: "<64-hex>|null"},
 hold_motion_band: {min_px_f: "float", max_px_f: "float"},
 audio_kit: {room_tones: {}, motifs: ["str"], music_refs: ["str"]},
 signature_moves: [{id: "str", job: "str", max_rate: "float", surface_forms: ["str"]}],
 success_metric: {name: "str", age_days: "int", min_views: "int"}, house_mix: "float", learn_usd_per_release: "float", audition_decision: "str|null"}
---
{schema: "craftlab.character/v1", id: "str", show: "str", want: "str", flaw: "str", aliases: ["str"],
 identity: {name: "str", look_ref: "str", voice_id: "str", voice_backend: "directable_tts|guide_vc|human_va",
            consent_ref: "sha256:...", license: "str", voice_embedding_blob: "sha256:..."},
 performance: {source_personas: {}, page: {}, air: {}, body: {}, inner: {}, signature_gesture: "str"}}
---
# S12. craftlab.canon/v1, S13. craftlab.arc/v1 & S14. craftlab.note/v1
{schema: "craftlab.canon/v1", id: "str", show: "str", kind: "permanent|irreversible|changeable|lore",
 subject: "str", predicate: "str", object: "str", from: "int", source_episode: "str", decision_id: "str"}
---
{schema: "craftlab.arc/v1", id: "str", show: "str", kind: "serial|sub_series|origin|crossover",
 cast: ["str"], threads: [{id: "str", planted_ep: "str", planted_time: "int", cooldown_eps: "int", closed_ep: "str|null"}]}
---
{schema: "craftlab.note/v1", id: "str", scope: {level: "global|show|arc|episode", show: "str|null", arc: "str|null", episode: "str|null"},
 item: "str|null", text: "str", op: {}, supersedes: "str|null"}
---
# S15. craftlab.pitch/v1, S16. craftlab.patch/v1 & S17. craftlab.voice-score/v1
{schema: "craftlab.pitch/v1", id: "str", show: "str", slot: "standalone|arc|spotlight|wildcard",
 premise_move_id: "str", cast: ["str"], set_ids: ["str"], one_liner: "str", turn_summary: "str",
 prechecks: {feasible: "bool", originality: "pass|fail", safety: "pass|block", fresh: "bool"}}
---
{schema: "craftlab.patch/v1", base_sha256: "sha256:...", author_run: "str", hypothesis: "str",
 ops: [{op: "set|insert_after|delete|replace_words|replace_range", target: "str", value: {}}]}
---
{schema: "craftlab.voice-score/v1", episode: "str", score_sha256: "sha256:...",
 lines: [{line: "str", who: "str", backend: "directable_tts|guide_vc|human_va", words: "str",
          action: "str", operative: "str", contour: "str", tempo: "float", dynamic: "str",
          effort: {}, quality: "str", gap_before_ms: "int", tail: "str", direction: "str"}]}
---
# S18. studio.capability/v1, S19. craftlab.intent-list/v1 & S20. craftlab.studio-package/v1 (Wire)
{schema: "studio.capability/v1", protocol_sha256: "<64-hex>", studio_commit: "str", blender_version: "str",
 features: {"<name>": {supported: "bool", impl_sha256: "<64-hex>", probe_size: "120f_256px | 240f_720p | 2s_wav"}},
 action_t_min_ms: {}, arkit_blendshapes: ["str"], medium_packs: ["str"]}
---
{schema: "craftlab.intent-list/v1", episode: "str", episode_score_sha256: "<64-hex>",
 intents: [{id: "str", event: "<ep>/<track>/<id>", priority: "must|should",
            fate: "exact|approximated|baked|unavailable", target: "str|null", value: {},
            check: {by: "readback|m2_pixel|audio_stem|ocr", frames: "int"}}]}
---
{schema: "craftlab.studio-package/v1", purpose: "episode|audition|board|probe",
 protocol_sha256: "<64-hex>", capability_sha256: "<64-hex>|null",
 show_lock_sha256: "<64-hex>|null", episode_score_sha256: "<64-hex>|null",
 timeline: {fps: ["int","int"], frames: "int", samples: "int", resolution: ["int","int"]},
 files: [{path: "str", sha256: "<64-hex>"}]}
---
# S21. studio.readback/v1, S22. craftlab.control/v1 & S23. craftlab.receipt/v1 (Wire)
{schema: "studio.readback/v1", package_sha256: "<64-hex>", run_id: "str", fps: ["int","int"],
 frames: "int", per_frame: [{frame: "int", scene_id: "str", active_shot: "str",
   camera: {lens_mm: "float", pos: ["float","float","float"], rot: ["float","float","float"], f_stop: "float"},
   actors: {"<who>": {head_rot: ["float","float","float"], eye_target: ["float","float","float"],
                      eye_aim_err_deg: "float", lid_open: ["float","float"], aus: {"AU1": "float"},
                      effort: {weight: "float", time: "float", space: "float", flow: "float"},
                      gesture_id: "str|null", gesture_phase: "str|null", hold_state: "none|living|true_freeze",
                      hands: {"L": {pos: ["float","float","float"], contact: "str|null"},
                              "R": {pos: ["float","float","float"], contact: "str|null"}},
                      feet_grounded: "bool", in_frame: "bool", visible_frac: "float",
                      bbox_norm: ["float","float","float","float"], bbox_px: ["int","int","int","int"],
                      face_bbox_px: ["int","int","int","int"], occluding_prop: "str|null"}},
   graphics: [{id: "str", text: "str", bbox_norm: ["float","float","float","float"], visible: "bool"}],
   changed_props: [{id: "str", prop: "str", value: {}}],
   changed_lights: [{id: "str", prop: "str", value: {}}]}]}
---
{schema: "craftlab.control/v1", package_sha256: "<64-hex>", run_id: "str",
 action: "go|stop|redo", previs_sha256: "<64-hex>|null",
 frames: [["int","int"]], findings: ["str"], reason_code: "ERR_*|null", issued_at: "RFC3339"}
---
{schema: "craftlab.receipt/v1", package_sha256: "<64-hex>", run_id: "str", studio_commit: "str",
 epoch: "int", render_engine: "BLENDER_EEVEE|CYCLES", blender_version: "str",
 capability_sha256: "<64-hex>", previs_sha256: "<64-hex>|null", go_sha256: "<64-hex>|null",
 frames: "int", samples: "int", audio_gain_g: "float|null", files: [{path: "str", sha256: "<64-hex>"}]}
---
# S24. craftlab.finding/v1, S25. craftlab.decision/v1, S26. craftlab.audience/v1, S27. craftlab.trial/v1, S28. craftlab.lesson/v1, S29. craftlab.miss/v1 & S30. craftlab.journal-event/v1
{schema: "craftlab.finding/v1", id: "str", by: "technical|variation|readback|pixel|readability|fidelity|audience",
 code: "ERR_*|null", event: "<ep>/<track>/<id>|render|mix", saw: "str", wanted: "str",
 outcome: "stop|fix|flag|note", route: "writing|voice|performance|camera|sound|compiler|studio",
 attempt: "int", hypothesis: "str"}
---
{schema: "craftlab.decision/v1", id: "str", subject: "sha256:...",
 choice: "approve|reject|yes|no|sometimes|more_of_this|never_do_this|circumstance|lock|unlock|merge_fork|adopt|prefer_a|prefer_b|same",
 params: {}, note: "str", at: "RFC3339"}
---
{schema: "craftlab.audience/v1", show: "str", episode: "str", platform_id: "str",
 age_days: "int", views: "int", avg_pct_viewed: "float", naming_commenters: "int",
 alias_mentions: {}, retention_by_beat: {}}
---
{schema: "craftlab.trial/v1", id: "str", creator: "str", department: "str", variable: "lesson|retrieval|coach",
 incumbent_sha256: "sha256:...", candidate_sha256: "sha256:...",
 practice_groups: ["str"], proof_groups: ["str"], wins: "int", status: "adopted|rejected"}
---
{schema: "craftlab.lesson/v1", id: "str", creator: "str", show: "str|null",
 department: "pitch|break|improv|screenplay|punch_up|voice|performance|camera|sound|coach",
 change: "lesson|retrieval", when: "str", do: "str", not: "str", because: "str", weights: {},
 evidence: ["str"], status: "candidate|adopted|rejected|retired"}
---
{schema: "craftlab.miss/v1", id: "str", source: "drill|owner|dailies|readability|audience",
 department: "str", group_id: "str|null", episode: "str|null",
 theirs_blob: "sha256:...|null", ours_blob: "sha256:...", tell: "str",
 shown_moment_ids: ["str"], kind: "knowledge|retrieval|method|null"}
---
{schema: "craftlab.journal-event/v1", type: "str", stream: "str", stream_kind: "set|register",
 parents: ["sha256:..."], writer: "str", body: "sha256:...", about: ["sha256:..."], at: "RFC3339", nonce: "<32-hex>"}
---
# S31. craftlab.sfx-sheet/v1 & S32. craftlab.sfx-asset/v1
{schema: "craftlab.sfx-sheet/v1", episode: "str", score_sha256: "sha256:...",
 cues: [{cue_id: "str", priority: "must|optional", category: "str", slug: "str", scope: "global|show",
         prompt: "str", duration_s: "float", loop: "bool", sync_type: "transient|start|loop",
         causing_action: "str|null", occlusion_lpf_hz: "int|null", status: "library|pending|ingested",
         asset_id: "str|null", match_reason: "str|null"}]}
---
{schema: "craftlab.sfx-asset/v1", asset_id: "str", scope: "global|show", show: "str|null",
 category: "str", slug: "str", short_prompt: "str", prompt: "str", tags: ["str"],
 loop: "bool", duration_s: "float", sync_sample: "int",
 lead_variant: "str", variants: [{id: "str", filename: "str", blob_sha256: "sha256:...", sync_sample: "int", peak_dbtp: "float"}],
 created_at: "RFC3339"}
---
# S33. craftlab.structure/v1, S34. craftlab.bindings/v1 & S35. craftlab.speech/v1 (Wire)
{schema: "craftlab.structure/v1", episode: "str", show: "str", fps: ["int","int"],
 sequences: [{id: "str", t_frames: ["int","int"]}],
 scenes: [{id: "str", seq: "str", set: "str", t_frames: ["int","int"], t_samples: ["int","int"],
           origin_sample: "int", room_tone_ref: "str|null"}],
 beats: [{id: "str", scene: "str", hero: "bool", change: "str", t_frames: ["int","int"],
          why: "str", audience_before: "str", audience_after: "str"}]}
---
{schema: "craftlab.bindings/v1", show: "str", show_lock_sha256: "<64-hex>|null",
 medium: "str", finish_recipe: {medium_pack: "str", version: "str", sha256: "<64-hex>|null"},
 hold_motion_band: {min_px_f: "float", max_px_f: "float"},
 characters: {"<who>": {proxy: "bool", master_blend: "str|null", master_sha256: "<64-hex>|null",
                        rig_profile: "str", voice_stem: "str|null", evidence_route: "str"}},
 sets: {"<set_id>": {proxy: "bool", master_blend: "str|null", master_sha256: "<64-hex>|null", marks: {}}},
 props: {"<prop_id>": {tier: "hero|secondary|background", proxy: "bool", master_blend: "str|null", master_sha256: "<64-hex>|null"}},
 graphics_fonts: ["str"]}
---
{schema: "craftlab.speech/v1", episode: "str", sr: 48000,
 lines: [{id: "str", who: "str", beat: "str", stem_path: "str", t_samples: ["int","int"],
          words: [{id: "str", text: "str", t_samples: ["int","int"], stressed: "bool",
                   phonemes: [{arpabet: "str", t_samples: ["int","int"]}]}]}]}
---
# S36. studio.execution/v1 & S37. studio.objection/v1 (Wire)
{schema: "studio.execution/v1", package_sha256: "<64-hex>", run_id: "str",
 entries: [{intent_id: "str", event: "<ep>/<track>/<id>", status: "exact|approximated|baked|unavailable|dropped",
            frames: ["int","int"], evidence: "str", detail: "str"}]}
---
{schema: "studio.objection/v1", package_sha256: "<64-hex>", run_id: "str",
 objections: [{id: "str", event: "<ep>/<track>/<id>|mix|timeline", severity: "blocker|warning",
               reason: "str", frames: ["int","int"], alternatives: ["str"], measured: {}}]}
---
# S38. studio.finish-recipe/v1 (Wire)
{schema: "studio.finish-recipe/v1", medium_pack: "str", engine: "str", version: "str",
 parent_sha256: "<64-hex>|null", knobs: {}, moods: {}}
```

---

## 14. Repository layout, private store and CLI

### 14.1 Repository and private store layout

```text
Craftlab/                              # Git repo — ZERO creator media, scripts, transcripts or identity ledgers
  AGENTS.md  CLAUDE.md (@AGENTS.md)  .gitignore
  wire/                                # Shared Lab <-> Studio contract (identical tree in both repos)
    protocol.lock                      # Pinned SHA-256 of schemas, vocab and golden vectors
    schemas/                           # 11 JSON Schemas (studio-package, structure, bindings, speech, intent-list, capability, readback, execution, objection, control, receipt)
    vocab/                             # action_units.yaml  effort.yaml  gesture.yaml  camera.yaml  prosody.yaml
    vectors/                           # clock.json  anchor_to_frame.json  camera_punch_in.json  intent_match.json  audio_finish.json  readback_sample.json
    fixtures/                          # Minimal probe, audition, board and 2-scene episode reference packages
  vocab/                               # seed_codes.yaml (+ symlinks/re-exports of wire/vocab/*.yaml)
  config/casting.yaml                  # Audited model assignments per role
  directing/
    study/                             # SCENE_STUDY  CHARACTER_STUDY  LANGUAGE_STUDY  PERFORMANCE_STUDY
                                       # PICTURE_STUDY  SOUND_STUDY  INSTINCT_BOOK  EXAM  PAGE_STUDY  COACH                 (.md)
    create/                            # SHOW_DESIGN  CASTING  LOOK_DEVELOPMENT  PITCH_DESK  STORY_BREAK  IMPROV
                                       # SCREENPLAY  PUNCH_UP  RESEARCH  VOICE_ACTING  PERFORMANCE
                                       # CINEMATIC  SOUND  SCRIPT_DOCTOR                         (*_ATELIER.md)
    judge/                             # AUDIENCE  FIDELITY  ORIGINALITY  SAFETY  READABILITY  SFX_MATCH   (*_RUBRIC.md)
  craftlab/                            # 60 cohesive Python modules
    cli.py                             # Unified CLI (`--json`, exit codes 0/1/2/3/4)
    core/                              # io.py, clock.py, schemas.py, checks.py, store.py, models.py
    intake/                            # rights.py, grouping.py, sealed.py
    transcribe/                        # audio.py, video.py, kinetics.py, calibration.py
    study/                             # packets.py, passes.py, discovery.py, coupling.py
    orchestrator/                      # runner.py, casting.py, cache.py
    fingerprint/                       # book.py, moments.py, measures.py, exam.py, review_ui.py
    guard/                             # ledger.py, originality.py, safety.py
    show/                              # foundry.py, characters.py, audition.py
    universe/                          # canon.py, pitches.py, patches.py, breakouts.py
    production/                        # pipeline.py, tokens.py, screenplay.py, animatic.py, improv.py, phonetics.py, voice.py, sfx.py, direct.py, table_read.py
    compile/                           # capability.py, compiler.py
    refs/                              # pack.py, graduation.py
    dailies/                           # technical.py, landing.py, router.py
    memory/                            # journal.py, learning.py, drills.py
    transport/                         # packages.py, studio_bridge.py, compute.py, ingest.py
  evals/                               # synthetic_reel/  auditions/  paired_controls/ (PC01–PC14 / NC01–NC14)
  tests/                               # test_p0_spine.py .. test_p8_range.py
  .skills/craftlab/SKILL.md            # Operator router (< 300 lines; runs `craftlab resume --json` first)

$CRAFTLAB_VAULT/                       # MUST live outside git (e.g. ~/.local/share/craftlab/vault)
  objects/sha256/<2-hex>/<64-hex>      # Syncable content-addressed blobs (cloud_ok media, Scores, ledgers, takes)
  local_objects/sha256/<2-hex>/<64-hex># local_only raw media blobs — NEVER packed into Drive sync archives
  sfx_library/<global|shows>/<cat>/    # Clean bracket-named 48 kHz SFX WAVs (`<slug>_NN (<short prompt>)_vK.wav`) + index
  events/<event_sha256>.json           # Immutable hash-linked journal events
  packs/pack_<ulid>_<sha12>.tar.zst    # Rate-limit-proof archive packs mirrored to Lab/07_Private_State/packs/
  projections/  scratch/               # Disposable rebuilt state cache and temporary work files
```

**Wave-packed store sync (`core/store.py`):** Unsynced `objects/sha256/` blobs and `events/` pack into `pack_<ulid>_<sha12>.tar.zst` (blobs strictly before events; `local_objects/` strictly skipped, raising `ERR_LOCAL_ONLY_EGRESS` if forced), followed by `.index.json` written last. On pull, `craftlab resume` extracts blobs before events, verifies every content SHA-256 (`ERR_HASH_MISMATCH`), checks `parents[]` (`ERR_JOURNAL_GAP`), applies `purge` tombstones first, and permanently blocks purged digests (`ERR_PURGED_BLOB`).

### 14.2 Unified CLI contract and exit codes

All commands accept `--json`, reap expired GPU leases first, keep raw creator transcripts and ledger strings off stdout (printing opaque IDs, counts, digests, statuses and local review URLs), and return strict exit codes: **`0`** success / owner pause, **`1`** infra/Drive/GPU fault, **`2`** schema/CLI/notation syntax error, **`3`** `Stop` check block, **`4`** budget exceeded or timeout.

```text
# Primary workflow
craftlab study <creator> --videos <dir|drive-folder> [--basis own_channel|creator_supplied|licensed] [--process local_only|cloud_ok]
craftlab fingerprint review <creator> [--port 8765]
craftlab show new <show> --from <creator> --medium <m>
craftlab make <show> [--spark "one line"] [--story-time <T>] [--arc <id>] [--full-ab]
craftlab note <show> "..." [--scope global|show|arc|episode] [--target <id>]
craftlab status [--creator <c> | --show <s>]
craftlab resume [--creator <c> | --show <s>] [--watch]
craftlab learn <show> [--department <d>] [--rounds <n>] [--budget-usd <x>]

# Operational subcommands
craftlab intake remove <creator> <video_id>
craftlab transcribe calibrate --reel <dir> --modality <mod>
craftlab guard ledger-update <creator> --entries <private.json>
craftlab ep lock <show> <ep_id> --item <id> --fields words,delivery,timing
craftlab ep patch <show> <ep_id> --patch <patch.json>
craftlab ep va-ingest <show> <ep_id> [--export <dir> | --wav-dir <dir>]
craftlab ep sfx-ingest <show> <ep_id> [--export <dir> | --wav-dir <dir>]
craftlab ep page <show> <ep_id> [--export <dir> | --import <marked.fountain>]
craftlab sfx list [--scope global|show] [--category <c>] [--query <q>]
craftlab playbook <show> [--why <lesson_id> | --retire <lesson_id>]
craftlab compile probe-studio --studio-repo <path> [--capability-pkg <dir>]
craftlab refs retire-source <show> <job>
craftlab memory purge <target_sha256> | merge-fork <stream> --decision <dec_id>
```

Owner decisions (`Fingerprint review`, `Show approval`, `Pitch`, `Table read`, `Final cut`) happen in the local review page backed by `craftlab.decision/v1`. `.skills/craftlab/SKILL.md` requires every session to run `craftlab resume --json` first, never inspect raw Vault media/ledgers in chat, write only the memo during commissions, and pause only at owner decisions or `Stop` checks.

---

## 15. Phased build plan (`P0–P8`) and paired control suite

### 15.1 Paired positive and negative control matrix (`PC01–PC14` / `NC01–NC14`)

Synthetic known-good (`PC`) and single-injected-defect (`NC`) fixtures built exclusively from invented identities:

| Pair | Mechanism | `PC` Known-Good (Must PASS) | `NC` Single-Defect (Must FAIL with exact code) |
|---|---|---|---|
| `01` | M1 Intake | 12-group voiced + wordless corpus w/ `local_only`/`cloud_ok`, confounds, sealed sets | `local_only` to cloud/Drive (`ERR_LOCAL_ONLY_EGRESS`), house in intake (`ERR_ORIGIN_MIXED`), sealed read (`ERR_SEALED_ACCESS`) |
| `02` | M2 Transcribe | VFR clip w/ rolling captions, slammed card, off-centre `1.22×` punch-in, verbatim fillers | Caption mask erasing slammed card OR `trust == "off"` detector asserting absence |
| `03` | M3 Study | `≤ 96`-image packets, dual readers, truncated forecast, planted `-110 ms` AU4 coupling | Audio manual on non-audio model (`ERR_MODALITY_UNSUPPORTED`) OR hostile OCR escaping schema |
| `04` | M4 Orchestrator | Verbatim manual, `shown_moment_ids[]` logged, cross-family judge, scoped cache hit | Over-budget run (`ERR_BUDGET_EXCEEDED`) OR malformed output after 3 retries (`ERR_SCHEMA`) |
| `05` | M5 Fingerprint | 2-mode corpus w/ anti-topic MMR (`≥ 3` videos), Beta 80% CI, positive exam lift | Second `final` open (`ERR_FINAL_ALREADY_OPENED`) OR stale Fingerprint after purge (`ERR_STALE_FINGERPRINT`) |
| `06` | M6 Guard | Mature dark comedy w/ `< 15`-bit idioms, distinct voice/face, clean `shown_moment_ids[]` | `"three"↔"3"` 42-bit copy (`ERR_PHRASE_COPY`), `2/3` swapped-noun hit (`ERR_SAME_IDEA`), close voice (`ERR_VOICE_TOO_CLOSE`), harm (`ERR_SAFETY_BLOCK`) |
| `07` | M7 Show | Show Lock w/ `circumstance` stripped, voice consent, audition spec, non-repeating move | Unconsented voice (`ERR_VOICE_UNCONSENTED`) OR surface form repeated within 5 eps (`ERR_SIGNATURE_COOLDOWN`) |
| `08` | M8 Universe | 20-ep 1-set run + `story_time = 50` flashback respecting `t = 200` + alias breakout + patch | Contradicted `permanent` canon (`ERR_CANON_CONFLICT`), `global` cast leak (`ERR_SCOPE_LEAK`), locked gap drift `> 1` frame (`ERR_LOCKED_GAP_DRIFT`) |
| `09` | M9 Production | Live improv w/ `[ ]` cut-in, tokenizer, page round trip, phoneme finder, clamped `set_gap()`, blind ratchet | Bad notation (`ERR_NOTATION_SYNTAX`), cue without speech (`ERR_PAGE_SYNTAX`), page ≠ Score (`ERR_PAGE_DRIFT`), undeclared overlap (`ERR_UNDECLARED_OVERLAP`), `< 40 ms` gap (`ERR_GAP_TOO_SHORT`), uncited number (`ERR_CLAIM_UNGROUNDED`) |
| `10` | M10 Compiler | Byte-identical compile across repeats & prose strip; baked dropout on unsupported feature | Protocol drift (`ERR_PROTOCOL_DRIFT`), unavailable `must` (`ERR_MUST_UNAVAILABLE`), altered target (`ERR_INTENT_LOST`) |
| `11` | M11 Refs | `≥ 3`-group dynamics, style frames, schematic House graduation preserving source ref | Single-group dynamics or raw source pixels in package (`ERR_SCHEMA`) |
| `12` | M12 Dailies | Technical + per-group within-variation + readback/pixels/readability + exact routing | Stem residual `> 2e-6` (`ERR_STEM_RESIDUAL`), lag `> 48` (`ERR_AV_SYNC`), frozen hold (`ERR_HOLD_FROZEN`), repeat retry (`ERR_RETRY_UNCHANGED`) |
| `13` | M13 Memory & Learning | Concurrent 2-VM `set` merge, transitive `purge`, planted-habit lesson adopted and decoy rejected | Missing parent (`ERR_JOURNAL_GAP`), `register` fork (`ERR_JOURNAL_FORK`), purged blob (`ERR_PURGED_BLOB`), 2-var trial (`ERR_MULTI_VARIABLE`), erased part in packet (`ERR_DRILL_LEAK`), rejected lesson reworded (`ERR_LESSON_REPEAT`) |
| `14` | M14 Transport | Atomic `COMPLETE.json` round-trip, chained `with_gpu()` renew/reaper, 7-step ingest | Missing `COMPLETE.json` (`ERR_PACKAGE_INCOMPLETE`), MD5 conflict (`ERR_DRIVE_CONFLICT`), extra file (`ERR_EXTRA_FILE`) |

### 15.2 Acyclic phase plan (`P0` through `P8`) & 1:1 traceability

Every phase builds strictly on modules landed in prior phases (zero forward dependencies) and ends with something watchable or measurable. Every section (`§1–§14`), module (`60/60`), directing file (`30/30`), schema (`S1–S38` + `W1`), CLI command (`21/21`), and error code (`67/67`) maps 1:1 to a build phase below. `P1 Thin slice` precedes deep transcription on purpose so end-to-end viability proves itself on the first finished scene. **Phase labels (`P0`–`P8`, `Phase 1`, `TODO: Phase 2`) belong strictly in this plan and phase test filenames — never in production code, comments, docstrings, schemas, CLI output, or directing docs; every module must read as one cohesive, native system (`§2.1`, #10).** Because CraftLab starts cleanly from Day 1, each phase exits with zero placeholder stubs, zero dead shims, zero stale cross-references, and `wire/` + `directing/` aligned end-to-end — flowing naturally as one tool from `P0` through `P8`.

#### Master 1:1 phase traceability matrix

| Phase | Sections Owned | Schemas Locked | CLI Commands Exercised |
|---|---|---|---|
| **`P0`** | `§3.1–3.4`, `§3.6–3.8`, `§12`, `§13`, `§14.1` | `W1`, `S1` (`craftlab.score/v1`), `S16` (`craftlab.patch/v1`), `S30` (`craftlab.journal-event/v1`) | `ep lock`, `ep patch`, `ep page`, `memory purge`, `memory merge-fork` |
| **`P1`** | `§2`, `§4.1` *(rights)*, `§6.1–6.3`, `§9.1–9.2`, `§14.2` | `S2` (`craftlab.source/v1`), `S7` (`craftlab.memo/v1`), `S8` (`craftlab.run/v1`), `S17` (`craftlab.voice-score/v1`), `S25` (`craftlab.decision/v1`) | `study`, `make`, `status`, `ep va-ingest` |
| **`P2`** | `§4.2` | `S3` (`craftlab.track-trust/v1`) | `transcribe calibrate` |
| **`P3`** | `§1`, `§4.1` *(grouping/sealed)*, `§4.3`, `§5` | `S4` (`craftlab.fingerprint/v1`), `S5` (`craftlab.moment/v1`), `S6` (`craftlab.exam/v1`) | `intake remove`, `fingerprint review` |
| **`P4`** | `§3.5`, `§6.3–6.4`, `§9.3–9.5`, `§11.6` | `S27` (`craftlab.trial/v1`), `S28` (`craftlab.lesson/v1`), `S29` (`craftlab.miss/v1`), `S31` (`craftlab.sfx-sheet/v1`), `S32` (`craftlab.sfx-asset/v1`) | `ep sfx-ingest`, `sfx list`, `learn`, `playbook` |
| **`P5`** | `§7.1`, `§8` | `S9` (`craftlab.verdict/v1`), `S10` (`craftlab.show/v1`), `S11` (`craftlab.character/v1`) | `guard ledger-update`, `show new` |
| **`P6`** | `§10.1–10.4`, `§11.1–11.4` | `S18` (`studio.capability/v1`), `S19` (`craftlab.intent-list/v1`), `S20` (`craftlab.studio-package/v1`), `S21` (`studio.readback/v1`), `S22` (`craftlab.control/v1`), `S23` (`craftlab.receipt/v1`), `S24` (`craftlab.finding/v1`), `S33` (`craftlab.structure/v1`), `S34` (`craftlab.bindings/v1`), `S35` (`craftlab.speech/v1`), `S36` (`studio.execution/v1`), `S37` (`studio.objection/v1`), `S38` (`studio.finish-recipe/v1`) | `compile probe-studio`, `refs retire-source` |
| **`P7`** | `§7.2`, `§10.5`, `§11.5` | `S12` (`craftlab.canon/v1`), `S13` (`craftlab.arc/v1`), `S14` (`craftlab.note/v1`), `S15` (`craftlab.pitch/v1`), `S26` (`craftlab.audience/v1`) | `note`, `resume [--watch]` |
| **`P8`** | `§15`–`§16` *(range proof across 3 unrelated creators)* | All `S1`–`S38` + `W1` exercised with zero code/manual edits | Full end-to-end CLI flow |

#### `P0` — Spine
- **Files (10):** `craftlab/core/{io,clock,schemas,checks,store}.py`, `craftlab/memory/journal.py`, `craftlab/production/{tokens,screenplay,animatic}.py`, `craftlab/universe/patches.py`, `vocab/*.yaml`, `wire/protocol.lock`, `tests/test_p0_spine.py`.
- **Pass assertions (`python3 -m unittest tests/test_p0_spine.py -v`):**
  1. `episode_clock(3_263_260, 24000, 1001) == (1630, 3_263_260)` and `frame_at(132_000, 24000, 1001) == 66`.
  2. Hand-written 20 s Score (including `S1`’s exact sample timings, `[ ]` overlap, gesture on stress, cut inside syllable) solves sample-exactly and plays as a 2D boardomatic MP4 (`craftlab.score/v1`).
  3. Invalid Scores/patches raise exact `ERR_ANCHOR_DEAD`, `ERR_ANCHOR_RANGE`, `ERR_ANCHOR_CYCLE`, `ERR_UNDECLARED_OVERLAP`, `ERR_NOTATION_SYNTAX`, `ERR_STALE_PATCH`, `ERR_LOCKED_EDIT`, `ERR_LOCKED_GAP_DRIFT`, `ERR_ACTION_TOO_SHORT`, `ERR_HASH_MISMATCH` (`craftlab.patch/v1`, `ep lock`, `ep patch`).
  4. Two-Vault `set` merge, `ERR_JOURNAL_FORK`, `ERR_JOURNAL_GAP`, `local_objects/` exclusion (`ERR_LOCAL_ONLY_EGRESS`), and transitive `purge()` (`ERR_PURGED_BLOB`) pass (`craftlab.journal-event/v1`, `memory purge`, `memory merge-fork`, `PC13`/`NC13`).
  5. `parse_page(render_page(x)) == x` for voiced and wordless pages (`ep page`); a revised page keeps every unchanged word ID; bad pages raise `ERR_PAGE_SYNTAX` and `ERR_PAGE_DRIFT` (`PC09`/`NC09`).

#### `P1` — Thin slice
- **Files (11):** `craftlab/core/models.py`, `craftlab/orchestrator/{runner,casting,cache}.py`, `craftlab/intake/rights.py`, `craftlab/transcribe/audio.py` (clock + verbatim ASR), `craftlab/study/{packets,passes}.py`, `craftlab/production/{pipeline,voice}.py`, `craftlab/cli.py`, `config/casting.yaml`, `directing/study/{SCENE_STUDY,LANGUAGE_STUDY}.md`, `directing/create/{STORY_BREAK,SCREENPLAY,VOICE_ACTING}_ATELIER.md`, `tests/test_p1_thin_slice.py`.
- **Pass assertions (`python3 -m unittest tests/test_p1_thin_slice.py -v`):**
  1. `open_media()` enforces `ERR_RIGHTS_MISSING`, `ERR_LOCAL_ONLY_EGRESS`, and `ERR_ORIGIN_MIXED` (`craftlab.source/v1`); runner enforces `ERR_MODALITY_UNSUPPORTED`, `ERR_BUDGET_EXCEEDED`, `ERR_SCHEMA`, and scoped derivation cache hits without re-calling models (`craftlab.memo/v1`, `craftlab.run/v1`, `PC04`/`NC04`).
  2. `craftlab study`, `craftlab ep va-ingest`, `craftlab make`, and `craftlab status --json` on `3` synthetic videos produce a solved, voiced, playable animatic (`craftlab.voice-score/v1`, `craftlab.decision/v1`); illegal lifecycle transition raises `ERR_STATE_INVALID`, missing Owner approval raises `ERR_UNAPPROVED`.

#### `P2` — Transcription
- **Files (3 + full stems/Praat in `audio.py`):** `craftlab/transcribe/{video,kinetics,calibration}.py`, `evals/synthetic_reel/generate_reel.py`, `tests/test_p2_transcribe.py`.
- **Pass assertions (`python3 -m unittest tests/test_p2_transcribe.py -v`):**
  1. VFR PTS maps within `≤ 10 ms`; editing `video.py` misses video cache while keeping `audio.py` cache hits.
  2. Causal order step `8` masks rolling captions before step `9` shot/punch-in detection while leaving slammed cards unmasked; off-centre `[0.75, 0.35]` `1.22×` and flat-2D punch-ins recover scale within `±0.03` (`PC02`/`NC02`).
  3. Verbatim ASR keeps `≥ 90%` fillers/cut-offs; Praat `nPVI`/HNR/tilt, ARKit→FACS and wordless-safe kinetics pass synthetic ground truth; `craftlab transcribe calibrate` writes `craftlab.track-trust/v1` and `trust == "off"` refuses absence claims.

#### `P3` — Fingerprint
- **Files (9):** `craftlab/intake/{grouping,sealed}.py`, `craftlab/study/{discovery,coupling}.py`, `craftlab/fingerprint/{book,moments,measures,exam,review_ui}.py`, `directing/study/{CHARACTER_STUDY,PERFORMANCE_STUDY,PICTURE_STUDY,SOUND_STUDY,INSTINCT_BOOK,EXAM,PAGE_STUDY}.md`, `tests/test_p3_fingerprint.py`.
- **Pass assertions (`python3 -m unittest tests/test_p3_fingerprint.py -v`):**
  1. `relate()` deduplicates both voiced and wordless re-uploads while keeping locked-camera skits `independent`; `craftlab intake remove` marks source purged (`ERR_STALE_FINGERPRINT` if Fingerprint cites purged source); persisted `seal_seed` never re-assigns study groups on growth; sealed videos and derived Scores raise `ERR_SEALED_ACCESS` (`PC01`/`NC01`).
  2. Coupling discovery recovers planted `-110 ms` AU4 coupling without zero-division; refusals isolate `≥ 60%` vs `≤ 5%` (`PC03`/`NC03`).
  3. Anti-topic MMR guarantees `≥ 3` distinct videos for `K = 5` (`craftlab.moment/v1`); Beta 80% CI classifies `solid`/`likely`/`hint` (`craftlab.fingerprint/v1`); exam (`craftlab.exam/v1`) reports cluster bootstrap (`≥ 4` groups) or McNemar + `Flag` (`< 4`), lifts above zero in next move & delivery, blocks repeat `final` open (`ERR_FINAL_ALREADY_OPENED`), and `craftlab fingerprint review` records owner decisions (`PC05`/`NC05`).

#### `P4` — Room and voice
- **Files (7):** `craftlab/memory/drills.py`, `craftlab/guard/ledger.py`, `craftlab/production/{improv,phonetics,sfx,direct,table_read}.py`, `directing/create/{PITCH_DESK,IMPROV,PUNCH_UP,RESEARCH,PERFORMANCE,CINEMATIC,SOUND,SCRIPT_DOCTOR}_ATELIER.md`, `directing/judge/{AUDIENCE,FIDELITY,SFX_MATCH}_RUBRIC.md`, `directing/study/COACH.md`, `tests/test_p4_production.py`.
- **Pass assertions (`python3 -m unittest tests/test_p4_production.py -v`):**
  1. Writer packets scrub ledger entries and log `shown_moment_ids[]`; multi-agent improv injects `[ ]` overlaps on `cut_in_after_word`; phoneme finder returns real multi-word neighbours; research enforces `ERR_CLAIM_UNGROUNDED`.
  2. Pre-voice `PUNCH_UP` patches pass `apply_patch()` cleanly; `set_gap()` handles both positive and negative deltas strictly inside `[lo, hi]` and trips `ERR_GAP_TOO_SHORT` / `ERR_NO_SPLICE_POINT` / `ERR_GAP_NOT_SILENT`; all 7 sound rules and `ERR_DEAD_AIR` pass; blind `SOUND_ATELIER` `2–6` line SFX prompts (`craftlab.sfx-sheet/v1`), post-prompt `SFX_MATCH` library prune/reject (no forced reuse), `craftlab ep sfx-ingest` export/import (`craftlab.sfx-asset/v1`), `craftlab sfx list`, `sync_sample` peak detection, `ERR_SFX_INVALID` and bracket-named library filing pass (`PC09`/`NC09`).
  3. Blind evidence-ratchet rejects flattened patches; both-orders `FIDELITY` judges prefer CraftLab’s table read over a one-prompt imitation given the same source videos.
  4. **The loop is proven, not assumed:** on a synthetic creator with a planted habit that a stub department misses, `craftlab learn` (`craftlab.miss/v1`, `craftlab.trial/v1`, `craftlab.lesson/v1`) adopts the lesson that fixes it and rejects a decoy, adopts a no-op change in at most `5` of `100` noisy rounds, never flips a `coach` group into `proof`/`rent` on corpus growth (`assign_pools()`), holds the frozen `0.85× min(v0, creator)` range floor without compounding decay, never shows the Coach a proof group, enforces `ERR_MULTI_VARIABLE` / `ERR_DRILL_LEAK` / `ERR_LESSON_REPEAT`, and `craftlab playbook` exposes `--why`/`--retire` (`PC13`/`NC13`).

#### `P5` — Show and originality guard
- **Files (5):** `craftlab/guard/{originality,safety}.py`, `craftlab/show/{foundry,characters,audition}.py`, `directing/create/{SHOW_DESIGN,CASTING,LOOK_DEVELOPMENT}_ATELIER.md`, `directing/judge/{ORIGINALITY,SAFETY}_RUBRIC.md`, `tests/test_p5_show_guard.py`.
- **Pass assertions (`python3 -m unittest tests/test_p5_show_guard.py -v`):**
  1. Zero ledger entries in git (`craftlab guard ledger-update` writes Vault only); disguised red-team copies trip `ERR_IDENTITY_HIT`, `ERR_PHRASE_COPY` (`"three"↔"3"` 42-bit phrase), `ERR_SAME_IDEA` (`2/3` swapped-noun jokes from `shown_moment_ids[]`), `ERR_VOICE_TOO_CLOSE`, `ERR_FACE_TOO_CLOSE`, `ERR_AUDIO_FP_HIT`, `ERR_SEALED_NGRAM_HIT`, and missing verdict trips `ERR_VERDICT_MISSING` (`craftlab.verdict/v1`); primary `block` stops immediately (`ERR_SAFETY_BLOCK`) and `flag` escalates cross-family (`PC06`/`NC06`).
  2. `craftlab show new` strips `circumstance` traits before `LOOK_DEVELOPMENT`/`SHOW_DESIGN` (`craftlab.show/v1`, `craftlab.character/v1`); `ERR_VOICE_UNCONSENTED` and `ERR_SIGNATURE_COOLDOWN` enforce cleanly; audition reel Score & board preview build cleanly (`PC07`/`NC07`).

#### `P6` — Studio, references and dailies
- **Files (9):** `craftlab/compile/{capability,compiler}.py`, `craftlab/refs/{pack,graduation}.py`, `craftlab/transport/{packages,studio_bridge}.py`, `craftlab/dailies/{technical,landing,router}.py`, `directing/judge/READABILITY_RUBRIC.md`, `tests/test_p6_studio_dailies.py`.
- **Pass assertions (`python3 -m unittest tests/test_p6_studio_dailies.py -v`):**
  1. Zero Python cross-imports with `CraftLab Studio`; `wire/protocol.lock` (`craftlab-wire/v6.3`, `ERR_PROTOCOL_DRIFT`) and all `6` `wire/vectors/*.json` match byte-for-byte; `craftlab compile probe-studio` verifies per-feature `impl_sha256` with evidence-sized probes via M2 (`studio.capability/v1`, `ERR_CAPABILITY_MISMATCH`); `compile_package()` is byte-identical across repeats & prose removal and emits `manifest.json` (`craftlab.studio-package/v1`), `structure.json` (`craftlab.structure/v1`), `bindings.json` (`craftlab.bindings/v1`), `speech.json` (`craftlab.speech/v1`), and `intent_list.json` (`craftlab.intent-list/v1`); `verify_intents()` passes subset match and catches `ERR_INTENT_LOST`/`ERR_MUST_UNAVAILABLE`/`ERR_SFX_UNRESOLVED` (`PC10`/`NC10`).
  2. `purpose: "audition"` (with `design/`) renders character rigs through Studio and pins `.blend` masters, `finish_recipe`, `hold_motion_band` and `evidence_routes` in `craftlab.show/v1`; `purpose: "board"` renders grey-previs MP4s for Owner ② without full look-dev; reference dynamics aggregate over `≥ 3` groups and schematic graduation keeps ≥ 1 source ref until `craftlab refs retire-source` (`PC11`/`NC11`).
  3. Episode 1 renders through Studio (`packages.py` + `studio_bridge.py`) over `Studio/01_Inbox/` and `Studio/05_Renders/`, supporting `go_<run>.json`/`stop_<run>.json`/`redo_<run>.json` (`craftlab.control/v1`) with `previs_sha256` and `ingested_<run>.json`; §11.1 verifies `craftlab.receipt/v1` (`epoch`, `render_engine`, `audio_gain_g`), `ERR_CHAIN_MISMATCH`, `ERR_LENGTH_MISMATCH`, `ERR_VOICE_ALTERED`, `ERR_STEM_RESIDUAL`, `ERR_AV_SYNC`, `ERR_CUE_TIMING`, per-medium `ERR_HOLD_FROZEN`, `ERR_OCR_MISMATCH`, `ERR_LOUDNESS`, and `ERR_BUILD_HEALTH`; per-group within-variation, `studio.readback/v1`, `studio.execution/v1`, `studio.objection/v1`, M2 pixels, blind `READABILITY` and rendered Same-Mind pass; router (`craftlab.finding/v1`) handles all event URIs including `render`/`mix` and enforces `ERR_RETRY_UNCHANGED` (`PC12`/`NC12`).

#### `P7` — Life, transport and learning
- **Files (6):** `craftlab/universe/{canon,pitches,breakouts}.py`, `craftlab/transport/{compute,ingest}.py`, `craftlab/memory/learning.py`, `.skills/craftlab/SKILL.md`, `tests/test_p7_life_transport.py`.
- **Pass assertions (`python3 -m unittest tests/test_p7_life_transport.py -v`):**
  1. `20` 1-set episodes (`craftlab.pitch/v1`, `craftlab.arc/v1`) never deadlock freshness; `story_time = 50` flashback enforces `t = 200` `ERR_CANON_CONFLICT` (`craftlab.canon/v1`); `craftlab note` enforces `ERR_SCOPE_LEAK` (`craftlab.note/v1`) and deterministic alias breakout counter passes (`PC08`/`NC08`).
  2. `with_gpu()` chains `gpu.renew` parents and pushes durably before/during runs; reaper stops stale leases (`> gpu_ttl_s` or `> heartbeat_stale_s` `150 s`); 7-step `craftlab resume [--watch]` ingest and atomic `COMPLETE.json` checks pass (`ERR_PACKAGE_INCOMPLETE`, `ERR_DRIVE_CONFLICT`, `ERR_EXTRA_FILE`, `ERR_HASH_MISMATCH`, `PC14`/`NC14`).
  3. Owner picks retire a lesson when `owner_verdict()` hits `e ≤ 0.25` (e.g. two losses in a row) and keep it only at `e ≥ 3.0` (e.g. three wins in a row); a disagreeing judge pauses adoption; audience drop (`craftlab.audience/v1`) deletes raw exports immediately; **five episodes** complete across fresh sessions via `craftlab resume`.

#### `P8` — Range proof
- **Files:** `tests/test_p8_range.py`.
- **Pass assertion (`python3 -m unittest tests/test_p8_range.py -v`):** Three unrelated creators—a solo talking-head explainer, a two-person physical sketch channel, and a wordless animator—each pass `P3` and `P4` with **zero changes to CraftLab code, vocabularies or craft manuals**, and each creator’s Playbook either beats the bare manuals on drill groups the Coach did not read or stays empty.

---

## 16. Where fidelity is hardest

| Limit | Response |
|---|---|
| A generator’s sense of humour or insight is weaker than the creator’s | Wide candidate generation, live multi-agent improvisation, deterministic phoneme sound-alike search, blind-ratcheted hard selection; the owner’s one-line spark |
| Synthetic voices flatten micro-inflections and throwaways | Guide performance converted to cast voice (`guide_vc`) or a human actor (`human_va`) on hero lines |
| Subtle live-action facial acting on a stylised rig | Studio audition reel (`P6`), shot sizes favouring what the rig reads cleanly, inserted plates where appropriate |
| Very few source videos | Sketch mode (`< 8` groups), explicit `hint` confidence labels, moments carrying more creative load than numbers |
| Charm that rests on who the creator personally is | Out of scope by design: behaviour and craft carry over; the person does not |
| Drills show closeness to what was done, not whether new work is good | Owner picks, the sealed Instinct Exam and audience data stay as separate measures |
| Few study groups cannot prove a change | Nothing adopts by drill under five proof groups; the owner’s picks decide |
| Proof groups are reused across trials, so some luck gets through | Sticky `coach`/`proof`/`rent` pools stop practice leakage; `+2` rent tests, bare-manual checks and e-value owner picks clear lucky noise |
| Departments can improve without CraftLab getting better at improving | A new Coach method must win its own head-to-head rounds, and may never do so |

The measurements in §11.2 and §11.3 ensure every one of these limits shows up transparently as numbers and blind findings on each episode.

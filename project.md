# Smart Annotation Tool: full project context (Weeks 1–4)

Decom Robotics intern project · December 2026 – January 2027
Me: **Taha Yasin Shah**, algorithm side (data, pipeline, tests). Partner: **Rimsha Mahmood**, models (training and everything after it).
Sources: `Week 1/Smart Annotation Tool - Intern Guide.pdf`, `Week 1/Smart Annotation Tool - Week 1 Pack.pdf`. Later weekly packs arrive on Days 6, 11 and 16; add them to this file when they come.

---

## 1. What the project is

**The problem.** Our laptop-disassembly robot is going to work in the USA. Its vision models must keep up with new laptops, new lighting and the new **Intel RealSense D405** camera. On D405 images the current models detect poorly, mostly because of lighting; a new end-effector with a ring light fixes the lighting. Today, collecting, cleaning, labeling, training and comparing models is done by hand, with no fixed process and no record of which data made which model.

**What we build in 4 weeks.** A local Python package `smart_annotator` with one CLI, **`annotator`**. It:
takes raw camera images → cleans them → lets the current best model draft labels → sends only the checking to a person in CVAT → blocks bad labels → saves versioned datasets → trains a new model → tests it once on a hand-checked test set → replaces the current model **only if the new one is better**. Every dataset, model and result is versioned; any model can be rolled back with one command. People only check labels; the tool does the rest.

**What must exist after 4 weeks**
- A working tool that runs the whole loop from raw images to a promoted or rejected model.
- Hand-checked D405 locked test sets for all 4 models.
- All 4 models retrained on D405 in 3 rounds (targets 300 / 300 / 300 / 400 labeled images); every model that passes the gates becomes the new champion.
- Tests, how-to docs, and a fresh install that works for someone who has never seen the tool.

**Out of scope:** web UI or dashboard, deployment to the robot or Jetson, a labeling tool built into the pipeline, and the safety model `person_detection`.

### The 4 models

| Model | Task | Classes | Labeled by |
|---|---|---|---|
| `lid_localization_model` | Detection (boxes) | `roi` | Taha |
| `lid_mb_detection` | Segmentation (polygons) | `lid`, `motherboard` | Taha |
| `motherboard_Screw_localization` | Detection (boxes) | `screw_roi` (one class, schema v2; check whether the current weights still have 2 classes) | Taha |
| `screw_segmentation` | Segmentation (polygons) | `no_screw`, `phillips`, `stripped_phillips`, `torx`, `stripped_torx` | Rimsha |

### Image targets per model

| Model | Locked set | Round 1 | Round 2 | Round 3 | Labeled by |
|---|---|---|---|---|---|
| `lid_localization_model` | ~100 | 100 | 100 | 100 | Taha |
| `motherboard_Screw_localization` | ~50 | 100 | 100 | 100 | Taha |
| `lid_mb_detection` | ~200 | 100 | 100 | 100 | Taha |
| `screw_segmentation` | ~200 | 100 | 150 | 150 | Rimsha |

---

## 2. Key terms

| Term | Meaning |
|---|---|
| **Champion** | The model in use now, marked `champion` in the registry. It drafts labels and is the bar every new model must beat. |
| **Challenger** | A model fine-tuned from the champion on the latest dataset version. A candidate until it passes the locked test and the gates. |
| **Promote** | The challenger passed and becomes the new champion. |
| **Previous champion** | The champion before the last promotion, kept so `rollback` can restore it. |
| **Targeted review** | The challenger failed; the champion stays, and suspect labels or causes go back for review. |
| **Locked test set** | Hand-checked images used only for the final test, never for training or tuning. |
| **Dataset version (`ds-vNNN`)** | An immutable, versioned dataset with its manifest and checksums. |
| **Model version (`m-vNNN`)** | One trained model with all its artifacts and the dataset it came from. |
| **NexiGo** | The old camera. Existing data and test sets; used for the pilot in Weeks 1–2. |
| **D405** | The new RealSense camera. Its data is used from Week 2 (ingest) and Week 3 onward. |

Example: `m-v003` is champion. Training on `ds-v004` makes challenger `m-v004`. If it passes, `m-v004` becomes champion and `m-v003` previous champion; if it fails, `m-v003` stays champion.

---

## 3. The workflow (11 steps, in this order)

1. **Ingest** raw images with session, camera, robot and laptop ID and a SHA-256 fingerprint.
2. **Clean / quarantine** corrupt, duplicate, near-duplicate, blurry, badly exposed and wrong-size images. Nothing is deleted.
3. **Champion auto-annotate:** the current model drafts boxes or polygons with confidence.
4. **CVAT review:** a person fixes wrong labels, removes false ones and adds missed ones; every change is recorded.
5. **Annotation QA** blocks bad labels (exit code 3).
6. **Immutable dataset:** a read-only `ds-v` split by session, with locked test sets kept apart.
7. **Train challenger** from the champion, mixing old and new data (replay ratio, start 50/50).
8. **Auto-diagnose + max 3 retries** with safe changes only, judged on validation data.
9. **One-time locked test** on the final candidate.
10. **Auto-promote or targeted review**, by the configured gates.
11. **Version history + rollback:** every version kept; one command restores the previous champion.

Then the new champion drafts the next round's labels, so each round needs fewer fixes.

---

## 4. Roles and the 4-week plan

Each intern has one task per day (task IDs T01–T42); Days 1–2 also have joint tasks T03 and T04. You both label in CVAT and both write tests and how-to pages for your own modules on the day you build them.

| Week | Rimsha (models) | Taha (algorithm side) |
|---|---|---|
| **1 · Setup and core** (Days 1–5) | Her laptop as training machine (CVAT, GPU, CI, `handoff/`); model registry and champion snapshot; model adapters; auto-annotate; training wrapper | Repo structure and tests; CVAT on my laptop; core (label format, manifest, lineage DB, config); ingest; clean; near-duplicates |
| **2 · Full pipeline on NexiGo** (Days 6–10) | Detection review in CVAT; CVAT polygon adapter; evaluate and dataset import; diagnose, promote, rollback; first pilot training Day 9 evening; full loop for both pilots Day 10 | CVAT box adapter; segmentation review; annotation QA and dataset versions (pilot datasets by Day 8); pipeline runner; CI end-to-end tests; how-to docs; ingest the D405 data |
| **3 · D405 test sets and round 1** (Days 11–15) | `screw_segmentation` locked set and round 1; freeze all 4 locked sets (Day 12); train screw (Day 13), the 2 box models (Day 14), `lid_mb_detection` (Day 15); record decisions | Clean D405; pick locked sessions; send screw images to Rimsha (Day 11); locked sets and round 1 for `lid_localization_model`, `motherboard_Screw_localization`, `lid_mb_detection`; hand over dataset versions (2 on Day 13, 1 on Day 14) |
| **4 · Rounds 2–3 and handover** (Days 16–20) | Screw rounds 2–3; every training; diagnose; reproducibility check (Day 17); final decisions (Day 19); spot-check Taha's labels; rollback drill, results and demo (Day 20) | Rounds 2–3 for my 3 models and their dataset versions; fix labels sent back; spot-check Rimsha's labels (Day 17); SKIP test; bug fixes; fresh install by another engineer (Day 20) |

### Module ownership in the repo
- **Taha:** `core/`, `ingest/`, `clean/`, `review/` (segmentation), `qa/`, `dataset/` (versions, split, leakage check), `pipeline/`, `adapters/formats/` (boxes), `tests/e2e/`
- **Rimsha:** `annotate/`, `review/` (detection), `dataset/` (import), `train/`, `evaluate/`, `diagnose/`, `promote/` (incl. `registry.py`), `adapters/models/`, `adapters/formats/` (polygons), `.github/workflows/ci.yml`, `configs/registry.yaml`
- **Both:** `configs/default.yaml` (Day 2), `docs/adr/`

### Weekly gates (shown at the Tuesday 3:30–4:30 review with the CTO and CEO)

| Due | Shown | Gate |
|---|---|---|
| Day 5 (Mon 14 Dec) | Tue 15 Dec | `ingest`, `clean`, `annotate` and `train` run on NexiGo sample data |
| Day 10 | Tue 22 Dec | The full loop runs end to end on NexiGo for both pilot models; D405 data ingested |
| Day 15 | Tue 5 Jan | 4 D405 locked sets frozen; all 4 models trained in round 1 with recorded decisions |
| Day 20 | Tue 12 Jan | All success checks pass; another engineer runs the tool from the docs |

Calendar: Fri 25 Dec is a holiday. ⚠ The guide also says "Day 14 is Mon 28 Dec and Day 20 is Tue 5 Jan", which conflicts with the gate table above (Day 15 shown Tue 5 Jan). **Ask the supervisors which dates are right.**

### End-of-month success checks
Clean install; end-to-end tests; bad labels blocked; no data leakage; D405 locked sets ready; reproducible training; safe promotion and rollback; all 4 models trained on D405; at least 3 full rounds; checking faster than drawing; everything traceable; someone new can run the tool from the docs.

**Quality checks measured:** 10% spot-check error rate on each other's labels; minutes per image (fixing drafts vs drawing from zero); reproducibility (same seed: mAP within ±0.5 pt); whether bad labels are blocked.

---

## 5. Week 1 in detail (Tue 8 Dec – Mon 14 Dec)

Goal: one installable package; `ingest`, `clean`, `annotate`, `train` work on NexiGo sample data; data contract frozen (ADR 001, 002, 003, exit codes 0–5); `configs/default.yaml` with a one-line reason per value; `core/`, registry with snapshot/sync, model adapters for all 4 models; every module merged with tests, CI green and a how-to page. No labeling and no D405 data this week.

| Day | Taha | Rimsha | Together | Proof by evening |
|---|---|---|---|---|
| 1 · Tue 8 Dec | **T01** Repo structure, tests, CVAT on my laptop | T02 Pipeline machine, CVAT, CI, handoff | **T03** Freeze label format, manifest, adapter interface | PR "repo skeleton"; `setup.md`; CI green; drawn outputs of 4 models; ADR 001 + 002 approved; test zip verified through `sat-handoff` |
| 2 · Wed 9 Dec | **T05** core: labels, manifest, lineage DB, config | T06 Model registry and champion snapshot | **T04** CLI and exit codes; research thresholds | ADR 003; `default.yaml` PR with reasons; `core/` and registry merged with tests |
| 3 · Thu 10 Dec | **T07** ingest | T08 Model adapters | – | `ingest` counts on the NexiGo sample; drawn predictions of 1 image per model |
| 4 · Fri 11 Dec | **T09** clean: duplicates, blur, exposure, resolution | T10 annotate | – | Clean report; 5 quarantined + 5 borderline images checked; drafts for accepted images only |
| 5 · Mon 14 Dec | **T11** near-duplicates, bursts, clean report | T12 train wrapper | – | Near-dup report; 2 short GPU runs; Week 1 gate met |

**Week 1 gate demo (Tue 15 Dec):** `annotator ingest → clean → annotate` on the NexiGo sample, then `train` on `lid_mb_detection` and `lid_localization_model`.

### My Week 1 cards

**T01 – Repo structure, tests and my own CVAT.**
Steps: clone, branch `setup/skeleton`; `pyproject.toml` (package `smart_annotator`, deps `ultralytics`, `typer`, `opencv-python`, `imagehash`, `cvat-sdk`, `pyyaml`, `pytest`); all module folders; empty Typer `cli.py`; one smoke test; README "Install"; `.gitignore`; install CVAT Community and open it.
Check: fresh clone + `pip install -e .` works; folder names match; no images/weights committed; CVAT opens on localhost. Unlocks T05, T13.

**T03 (both) – Freeze label format, manifest and adapter interface.**
- `docs/adr/001-label-format.md`, fields: `image, sha256, camera, session, robot, laptop_id, model, schema_version, task, class, box, mask/polygon, confidence, source, status, reviewer, history`.
- Boxes in pixels `(x1, y1, x2, y2)`; polygons as pixel point lists; YOLO normalized **only at export**.
- Status `draft` / `verified` / `rejected`; every change appends to `history`.
- `docs/adr/002-manifest.md`: `ds-vNNN`, parent version, sessions, image list with SHA-256, split per image, class counts, checksums.
- Adapter interface: `predict(images) -> labels`, `export(labels, format, folder)`, `import(folder, format) -> labels`.
- Handoff rule written down (see section 6).
- 2 example label files (detection, segmentation).
Check: both can explain every field; examples validate; supervisors approve. Frozen after Day 2.

**T04 (both) – Freeze CLI and exit codes; research config defaults.**
`docs/adr/003-cli.md` (every command and argument; exit codes 0–5). Rimsha researches promotion margin, regression limits, slices, locked-test rules, replay ratio (start 50/50), reproducibility tolerance. **I test blur, exposure and pHash thresholds on 20 NexiGo images and check the SKIP rule.** `configs/default.yaml` with a one-line reason per value; open PR for team approval (TM3).
Check: every value has a reason; any changed value has a test behind it; changed values noted.

**T05 – core: labels, manifest, lineage DB, config.**
`core/labels.py` (dataclass, JSON read/write, validation with clear errors); `core/manifest.py` (create/read); `core/lineage.py` (SQLite tables images, labels, datasets, models, runs, events, keyed by SHA-256, in `lineage.db` at the data root; `import_manifest()` checks checksums of a received dataset version); `core/config.py` (load `default.yaml` with overrides); unit tests.
Check: invalid label raises a clear error; importing a copied `ds-v` with a changed file fails the checksum; lineage answers "which images are in ds-v001?". Unlocks T07, T17, T18.

**T07 – ingest.**
`annotator ingest --src <folder> --dataset <model>` → images land in `datasets/<model>/`. Session, camera, robot, laptop ID from folder layout or sidecar JSON. SHA-256; re-ingesting does not duplicate. Unreadable files → quarantine with reason. `--legacy` for old NexiGo data (IDs from source folder, laptop `unknown`, marked `legacy`); without it, missing metadata → quarantine. Lineage records; how-to page.
Check: counts printed on NexiGo sample; running twice adds nothing; corrupt file lands in quarantine; non-legacy image without metadata quarantined. Unlocks T09, T21.

**T09 – clean: duplicates, blur, exposure, resolution.**
Exact duplicates by SHA-256; blur = Laplacian variance below config threshold; exposure outside config range; resolution check per camera; states accepted / quarantined / rejected-with-reason (never delete); report at `reports/clean/<model>.md`.
Check: 5 quarantined images really bad; 5 accepted borderline images really fine; `raw/` untouched. Watch: thresholds that throw away usable D405 frames. Unlocks T11, T17.

**T11 – clean: near-duplicates, bursts, clean report.**
pHash distance ≤ config threshold; bursts in a session: keep one; finish clean report and how-to.
Check: 10 flagged pairs really near-identical; distinct images not flagged; report readable. Watch: flagging different screws on similar laptops. Unlocks T17.

### Rimsha's Week 1 cards (for context)
- **T02:** CVAT on her laptop (box + polygon test tasks); GPU check; load 4 weights and predict; GitHub Actions running pytest on CPU per PR; handoff layout + test zip with SHA-256 that I verify; `docs/how-to/setup.md` with exact versions.
- **T06:** `configs/registry.yaml` for the 4 models (task, weights, architecture, classes, class-schema version, critical classes, input size, confidence threshold); `annotator registry snapshot` / `registry sync` in `promote/registry.py`.
- **T08:** `adapters/models/yolo_detect.py`, `yolo_seg.py`; device auto; output in our label format; `source = model:<name>@<version>`.
- **T10:** `annotator annotate --dataset <name> --model <model>`; accepted images only; drafts with status `draft`.
- **T12:** `annotator train --model <model> --dataset <ds-vNNN>`; fine-tune from champion; fixed seed; artifacts under `registry/<model>/m-vNNN`.

### Upcoming task IDs mentioned
T13–T16 CVAT import/export adapters and review (Week 2; T13 uses my CVAT); T17 annotation QA + dataset versions (Week 2); T18 evaluate; T20 promote/gates; T21 ingest D405; T23, T24 use drafts.

---

## 6. How we work

**People**
- **Two supervisors:** technical guidance, daily meeting, evening check of deliverables, hand out weekly packs.
- **Project manager, Nayab Ali:** project plan and progress. Give updates when asked; tell her early if a task or handoff will be late.
- **CTO and CEO:** weekly review every Tuesday 3:30–4:30. Day 1 (Tue 8 Dec) is the kickoff, where we present the plan.

**Laptops, code and data**
- Each person works only on their own laptop.
- **Code moves through GitHub:** small PRs, reviewed and merged within one working day.
- **Data moves through the `sat-handoff` tab** in Slack `#computer-vision-internship`, as named zips with checksums (e.g. `ds-v004.zip`) plus one line saying what it is. Only handoff files go in that tab; chat stays in the channel. The receiver saves the file into local `handoff/` the same day. Zips over 1 GB are split into parts under 1 GB. Files in `handoff/` are never deleted; Rimsha's copy is the permanent record.
- **All training runs on Rimsha's laptop** (RTX 3080, 16 GB). My laptop has an AMD GPU that PyTorch can't train on, so I run no trainings; my drafts run on CPU.
- **One record of versions:** lineage DB and model registry live on Rimsha's laptop. Every dataset version I make is imported there with `annotator dataset import` (checksums checked).
- **Champion sync:** after every promotion Rimsha runs `annotator registry snapshot`; I run `annotator registry sync` before drafting.
- **Locked sets:** Rimsha freezes all 4 on Day 12 and shares manifests; my dataset creation checks against them so no locked image leaks into training.
- **Timing:** a dataset handed over in the evening is trained the next morning.

**Stay in step**
1. Day N+1 starts only when both Day N cards are Done.
2. Finished first? Help the other (review PR, tests, how-to). Don't start tomorrow's card alone.
3. Card not done by evening? Say so in the daily log; finish it together next morning. Owner signs off; write "Helped by".
4. If both cards are done, you may start the next day's cards together. Finishing the week early → show the gate to supervisors.

**My day**
1. Morning: read today's card; close anything left from yesterday first.
2. Daily meeting with supervisors.
3. Work on that one task; stuck > 1 hour → ask.
4. Merge PR with tests + how-to page (or log labeled-image count).
5. Before leaving: post the daily log.

**Daily log template**
```
Day N – Taha Yasin Shah
Done: <task ID> → <PR link or images labeled: model, count>
Handoff: <file posted in the sat-handoff tab and time> (or none)
Time: <minutes per image: fixing drafts vs drawing from zero>
Blocked: <what, who can unblock> (or none)
Tomorrow: <task ID>
```

**What "done" means**
| Work | Done when |
|---|---|
| Code | PR merged; tests pass in CI; how-to page written; follows frozen label format and CLI; values from config |
| Labels | Daily count reached; labeling standard met; QA passes; minutes per image logged |
| Handoffs | Right files in `sat-handoff` by the stated time and saved by the receiver the same day |

---

## 7. Rules

**Always**
- One task per day, in plan order; finish yesterday's missing proof first.
- Small PRs with tests and the how-to page in the same PR.
- Use the frozen label format, manifest, adapter interface and CLI.
- Read every threshold and setting from `configs/`; never hard-code.
- Record every label change with reviewer and time; keep raw images untouched.
- Post handoff files as named zips with checksums by the stated time; save received files into `handoff/` the same day.
- Run `annotator registry sync` before making drafts.
- Log minutes per image on every labeling day.
- Ask early: stuck for more than an hour means ask.
- **Every piece of code has proper QA tests and must pass them before it is merged** (my own rule; details in `CLAUDE.md`).

**Never**
- Train, tune or look at per-image errors on a locked test set; never re-run a locked test to get a better number.
- Delete raw images (quarantine with a reason instead).
- Delete a file in `handoff/`.
- Edit a dataset version after creation (make a new version).
- Promote a model by hand or override a gate.
- Change the label format, manifest or CLI after Day 2 without supervisor approval.
- Put business logic in `cli.py`.
- Commit images, datasets, model weights, passwords, API keys or tokens.
- Use another person's laptop or log into it remotely.
- Paste company code, data, images, passwords or keys into public AI chat tools.
- Post code in the `sat-handoff` tab.
- Label with LabelImg (CVAT is the only labeling tool).

### Labeling standard
- **Boxes:** tight to the object edge (within ~2 px); one box per object; never one box around a group.
- **Polygons:** follow the visible edge (within ~2 px); no table, shadow or neighbouring part inside.
- **Screw classes:** on Day 11 agree on one reference picture per class and keep it next to CVAT. If unsure, add a review note; don't guess.
- **Partly visible objects:** label the visible part if more than half is visible; otherwise skip and note it.
- **Drafts:** fix wrong geometry and classes, delete false labels, add missed objects. Never accept a draft without looking.
- **Locked test sets** are labeled before any training data and come from laptops not used for training.
- **Log minutes per image** every labeling day, separately for fixing drafts and drawing from zero.

---

## 8. Directory structure

### Repo: `automated-data-pipeline` (code only)
```
automated-data-pipeline/
├── README.md  pyproject.toml  .gitignore
├── .github/workflows/ci.yml        tests on every PR (Rimsha)
├── configs/  default.yaml (both, Day 2)  registry.yaml (Rimsha)
├── smart_annotator/
│   ├── cli.py                      commands only, no logic
│   ├── core/ ingest/ clean/ qa/ pipeline/            (Taha)
│   ├── annotate/ train/ evaluate/ diagnose/ promote/ (Rimsha)
│   ├── review/                     detection (Rimsha), segmentation (Taha)
│   ├── dataset/                    versions, split, leakage (Taha); import (Rimsha)
│   └── adapters/ models/ (Rimsha)  formats/ boxes (Taha), polygons (Rimsha)
├── tests/  sample_data/  e2e/ (Taha)  test_<module>.py
└── docs/   how-to/ (one page per command)  adr/ (001 label, 002 manifest, 003 CLI)
```

### `handoff/` (each laptop, never in Git, never delete)
```
handoff/
├── datasets/          Taha → Rimsha: ds-vNNN folders with manifest + checksums
├── locked/            Taha → Rimsha: my 3 locked sets (Day 12)
│   └── manifests/     Rimsha → Taha: frozen d405-t001 manifests
├── champions/         Rimsha → Taha: registry snapshots after each promotion
├── labels/screw/      Taha → Rimsha: screw frames and locked sessions (Day 11)
├── labels/fix/        Rimsha → Taha: labels diagnose sent back
└── reports/           comparison reports, spot-check notes
```

### Data (never in Git)
```
datasets/<model>/
├── raw/               original images, never edited
├── quarantine/        flagged images with reasons
├── labels.json        all labels in our format, with history
└── versions/ds-v001/  read-only: images/, labels/, data.yaml, manifest.json
locked_test/<model>/   nexigo-t000/ (guard)  d405-t001/ (never trained on)   [Rimsha]
registry/<model>/      champion -> m-v003/   m-v001/ m-v002/ m-v003/         [Rimsha]
reports/clean/         one clean report per model
lineage.db             one record of every image, dataset, model and run    [Rimsha = record]
```
My laptop has the same `datasets/` and `reports/` layout but no `registry/` of record; my registry is the synced snapshot.

---

## 9. My local setup and current state

| Item | Value |
|---|---|
| Work folder | `E:\Work\internship\` |
| Repo clone | `E:\Work\internship\automated-data-pipeline\` (remote `https://github.com/aliikramdecom/automated-data-pipeline.git`) |
| Handoff folder | `E:\Work\internship\handoff\` |
| Data folder | `E:\Work\internship\data\` (`datasets\`, `reports\clean\`) |
| Planning notes | `E:\Work\internship\Week N\Day N\checklist.md` (outside the repo) |
| Python | 3.12 (venv at `automated-data-pipeline\.venv`, CPU-only PyTorch) |
| CVAT | Community v2.84.0 at `E:\Work\internship\cvat`; start Docker Desktop, `docker compose up -d`, open `http://localhost:8080` (setup guide: `Task2/docs/setup_guide.md`) |
| Earlier work to reuse | `Task1/` (cleaning scripts, lid/MB dataset, auto-annotation), `Task2/` (CVAT ↔ YOLO upload/download/compare tool) |

**Decisions and open questions**
- ✅ `cvat-sdk` pinned to `2.84.0` to match the CVAT server. It needs Python 3.11+.
- ❓ Python 3.11+ instead of the card's 3.10+: needs supervisor approval (raised in the T01 PR).
- ❓ `tests/sample_data`: images can't be committed, but CI e2e tests need them. Where should CI get them?
- ❓ CI on Linux: plain `pip install` pulls the CUDA PyTorch build (several GB). Rimsha's workflow should install CPU torch first.
- ❓ Calendar conflict between "Day 20 is Tue 5 Jan" and the gate table (Day 15 shown Tue 5 Jan).
- ℹ Running `annotator` with no arguments exits with code 2 (Typer default); check it doesn't clash with ADR 003's exit codes.

- ✅ ADR 001 and 002 agreed by both interns (9 Dec), on branch `T03`; awaiting supervisor approval.
- ✅ Schema version: follow T03 as pushed. `schema_version: "v1"` (string) in labels, manifests and `registry.yaml`. Rimsha told to change T06's `class_schema_version: 1` to match (waiting). Until then T05's registry class check stops with a clear error.
- ❓ Rules T05 added beyond the ADRs, raised in the T05 PR: a verified/rejected object needs a reviewer; first history entry must be `create`; locked sets may use ids like `d405-t001`.
- ✅ PRs are approved and merged by the supervisors, never by us.
- ⏸ T04 (ADR 003 CLI + `configs/default.yaml`) postponed, to be started later with Rimsha. My share: blur/exposure/pHash thresholds on 20 NexiGo images + SKIP rule. T07 (Day 3) needs ADR 003 merged and the `default.yaml` PR open.
- ℹ Screw localization weights still have 2 classes (`no_screw`, `screw_roi`); noted in PR #3 (T06).

**Progress**
- Day 1: branch `T01` pushed (commit `963a54b`; renamed from the card's `setup/skeleton`); PR raised. CVAT still to start.
- Day 2 (9 Dec): Rimsha pushed T02, T03 (ADRs, agreed), T06 (PR #3). Received `champions_2026-12-09.zip` and `day1_smoke.zip` (checksum verified), saved in `handoff/`. `registry sync` tested OK. PRs raised for T01 and T03 (awaiting supervisors). T05 pushed (branch `T05` from `T03`, commit `d0e1cfc`, 104 tests, rigorous check passed: clean install, ruff, warnings-as-errors, T06 integration, real-image end-to-end); PR to open with base `main`. T04 postponed. Next: T07 ingest (Day 3).

# Day 1 · Tue 8 Dec 2026 · Taha Yasin Shah (algorithm side)

Project: **Smart Annotation Tool**, a Python package `smart_annotator` with one CLI, `annotator`.
Source docs: `../Smart Annotation Tool - Intern Guide.pdf` and `../Smart Annotation Tool - Week 1 Pack.pdf`.

**Day goal:** Contract and machines: one repo, CVAT on both laptops, GPU and CI ready, data contract frozen.

My cards today:
- **T01 (mine):** repo structure, tests, and my own CVAT
- **T03 (together with Rimsha):** freeze the label format, manifest and adapter interface

Rimsha does **T02** (her laptop as the training machine, CI, handoff test zip). I have to help verify her test zip.

---

## 0. Before starting: check that the team gave us these (TM1, TM2, TM4)
- [ ] Access to the shared private GitHub repo (TM1)
- [ ] NexiGo datasets, NexiGo test sets, and a 20–50 image sample with labels (detection + segmentation) (TM2)
- [ ] Weights of the 4 models: `lid_localization_model`, `lid_mb_detection`, `motherboard_Screw_localization`, `screw_segmentation`
- [ ] Access to the `sat-handoff` tab in Slack `#computer-vision-internship` (TM4)
- [ ] My laptop: Python 3.10+, Docker with 8 GB+ RAM free for CVAT (CPU only, I run no training)

If anything is missing, tell the supervisors at the daily meeting. It blocks my work.

---

## 1. T01: Repo structure, tests and my own CVAT (mine)

### Steps
- [ ] Clone the shared repo and create branch `setup/skeleton`
- [ ] Write `pyproject.toml`:
  - package name `smart_annotator`, `requires-python = ">=3.10"`
  - dependencies: `ultralytics`, `typer`, `opencv-python`, `imagehash`, `cvat-sdk`, `pyyaml`, `pytest`
  - console script: `annotator = "smart_annotator.cli:app"`
- [ ] Create the folders exactly as the proposal says (each Python package gets an `__init__.py`):
  ```
  smart-annotator/
  ├── README.md
  ├── pyproject.toml
  ├── .gitignore
  ├── configs/                      (default.yaml comes on Day 2)
  ├── smart_annotator/
  │   ├── __init__.py
  │   ├── cli.py                    commands only, NO logic
  │   ├── core/  ingest/  clean/  annotate/  review/  qa/
  │   ├── dataset/  train/  evaluate/  diagnose/  promote/  pipeline/
  │   └── adapters/
  │       ├── models/
  │       └── formats/
  ├── tests/
  │   ├── sample_data/              (keep it empty in Git: images are not committed)
  │   ├── e2e/
  │   └── test_smoke.py
  └── docs/
      ├── how-to/
      └── adr/
  ```
  Git does not track empty folders, so put a `.gitkeep` in the folders that have no files.
- [ ] `cli.py`: an empty Typer app, so `annotator --help` works. No business logic.
- [ ] One smoke test (for example: import `smart_annotator` and run `annotator --help` through `typer.testing.CliRunner`, expecting exit code 0)
- [ ] README with an "Install" section (`pip install -e .`, then `annotator --help`)
- [ ] `.gitignore` containing: `datasets/`, `runs/`, `registry/`, `*.pt`, images (`*.jpg`, `*.jpeg`, `*.png`, `*.bmp`), plus `handoff/`, `.venv/`, `__pycache__/`, `.env`
- [ ] Install CVAT Community on my laptop with docker-compose and open it at `http://localhost:8080`
  - I already did this in Task 2 (CVAT v2.84.0, `E:\Work\internship\cvat`, guide in `Task2/docs/setup_guide.md`). Start Docker Desktop, then `docker compose up -d` in the `cvat` folder.
- [ ] Open the PR "repo skeleton", have it reviewed, and merge it

### Deliverables
- [ ] PR "repo skeleton" merged
- [ ] `pip install -e .` and `annotator --help` work
- [ ] CVAT opens on my laptop

### How the supervisors check it (evening)
- [ ] A fresh clone plus `pip install -e .` works. Test this myself in a new folder and a new venv before the evening.
- [ ] Folder names match the proposal
- [ ] No images or weights are committed (`git ls-files` shows no `.pt`, `.jpg` or `.png`)
- [ ] CVAT opens at localhost on my laptop

**Watch for:** business logic in `cli.py`; committing data or weights.
**Unlocks:** T05 (core, my Day 2 card); T13 uses my CVAT.

---

## 2. T03: Freeze label format, manifest and adapter interface (together with Rimsha)

### Steps
- [ ] `docs/adr/001-label-format.md`, one label with these fields:
      `image, sha256, camera, session, robot, laptop_id, model, schema_version, task, class, box, mask/polygon, confidence, source, status, reviewer, history`
- [ ] Conventions:
  - boxes in **pixels** `(x1, y1, x2, y2)`
  - polygons as lists of **pixel** points
  - YOLO normalized coordinates **only at export**
- [ ] Status is one of `draft` / `verified` / `rejected`. Every change **appends** to `history` and never overwrites it.
- [ ] `docs/adr/002-manifest.md`: `ds-vNNN` id, parent version, sessions, image list with SHA-256, split per image, class counts, checksums
- [ ] Adapter interface, written into the ADRs:
  - `predict(images) -> labels`
  - `export(labels, format, folder)`
  - `import(folder, format) -> labels`
- [ ] Handoff rule, written into the ADRs:
  - code goes through GitHub only
  - labels, dataset versions, locked manifests, champion snapshots and reports go through the `sat-handoff` tab as named zips with checksums
  - the receiver saves each file into `handoff/` the same day
  - zips over 1 GB are split into parts under 1 GB
  - files in `handoff/` are never deleted, and Rimsha's copy is the permanent record
- [ ] 2 example label files: one detection (box) and one segmentation (polygon)
- [ ] Get the supervisors to approve ADR 001 and 002, then merge them

### Deliverables
- [ ] ADR 001 and 002 merged
- [ ] 2 example label files

### How the supervisors check it
- [ ] Both interns can explain **every** field. They will ask, so know why each field exists.
- [ ] The detection and segmentation examples validate
- [ ] The supervisors approve the ADRs

**Watch for:** changing the format later breaks both tracks. It is frozen after Day 2.

---

## 3. Help Rimsha with T02 (her card, one part needs me)
- [ ] Create my local handoff layout: `handoff/datasets`, `handoff/locked/manifests`, `handoff/champions`, `handoff/labels/screw`, `handoff/labels/fix`, `handoff/reports`
- [ ] Download her test zip from the `sat-handoff` tab into `handoff/` and verify its SHA-256:
  ```powershell
  Get-FileHash .\handoff\<file>.zip -Algorithm SHA256
  ```
  It must match the checksum she posted. Tell her it matches.
- [ ] If I finish first: review her PRs (CI workflow, `setup.md`). Do not start Day 2 cards alone.

---

## 4. Meetings and end of day
- [ ] Daily meeting with the supervisors: today's tasks, questions, blockers
- [ ] **3:30–4:30: kickoff review with the CTO and CEO.** Rimsha and I present the plan, so prepare a short walk-through of the project, our roles, the 11-step workflow and the Week 1 plan.
- [ ] Stuck for more than 1 hour? Ask the supervisors.
- [ ] Before leaving, post the daily log in the team channel:
  ```
  Day 1 – Taha Yasin Shah
  Done: T01 → <PR link>; T03 (with Rimsha) → <ADR PR link>
  Handoff: verified Rimsha's test zip checksum (or none)
  Time: n/a (no labeling this week)
  Blocked: <what, who can unblock> (or none)
  Tomorrow: T04 (with Rimsha), T05
  ```

---

## Rules that matter today
- Never commit images, datasets, `.pt` weights, passwords, API keys or tokens.
- Never put business logic in `cli.py`.
- Never paste company code, data or keys into public AI chat tools.
- Never post code in the `sat-handoff` tab.
- Keep PRs small, with tests and a how-to page in the same PR.
- Read every threshold from `configs/` and never hard-code values (this starts mattering from Day 2).
- Label format, manifest, adapter interface and CLI are **frozen after Day 2**.

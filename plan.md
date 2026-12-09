# Plan: T03, Freeze label format, manifest and adapter interface

| | |
|---|---|
| **Task** | T03 (both interns) · Epic E1 Setup and Data Contract · Day 1, Tue 8 Dec 2026 |
| **Owners** | Taha Yasin Shah and Rimsha Mahmood |
| **Status** | **Agreed** by Taha and Rimsha (9 Dec 2026), with Rimsha's changes. **The source of truth is now `docs/adr/001-label-format.md` and `002-manifest.md` on branch `T03`**; where this plan differs, the ADRs win. Awaiting **supervisor approval** before merge. |
| **Changes from this plan** | One JSON file per image (image fields at top, `objects` list); `width`/`height` added; object `id` (`obj-001`, never reused); deleting = `status: rejected`; manifest has `kind` (`train`/`locked_test`) and `class_order` copied from `registry.yaml`; leak check by SHA-256; `handoff/locked/` is transport only. |
| **Branch** | `T03`, created from `T01` (or from `main` once T01 is merged), so `docs/adr/` exists |
| **Depends on** | Nothing. Uses the proposal sections "One label in our format" and "What a dataset looks like on disk". |
| **Unlocks** | Every module. T05 (`core/labels.py`, `core/manifest.py`) turns these ADRs into code on Day 2. |
| **Frozen** | After Day 2. Any later change needs supervisor approval. |

## Goal
One data contract both interns build against, so we can work in parallel on separate laptops without our code drifting apart.

## Deliverables
1. `docs/adr/001-label-format.md`
2. `docs/adr/002-manifest.md`
3. The adapter interface and the handoff rule, written into the ADRs
4. Two example label files: one detection, one segmentation
5. PR from branch `T03`, approved by the supervisors and merged

---

## 1. ADR 001: label format

One label per object. Fields:

| Field | Holds | Why |
|---|---|---|
| `image` | Image file name | Human-readable reference |
| `sha256` | SHA-256 of the image file | Identifies the image even if renamed or copied; key in the lineage DB |
| `camera` | e.g. `nexigo`, `d405` | Results are compared per camera |
| `session` | Capture session ID | Datasets are split by session, so no session is in both train and test |
| `robot` | Robot ID | Traceability |
| `laptop_id` | Laptop being disassembled (`unknown` for legacy NexiGo data) | Locked test sets come from laptops never used for training |
| `model` | One of the 4 models | Which model this label is for |
| `schema_version` | Class-list version (e.g. v2 for `screw_roi`) | Stops labels from one class list being mixed with another |
| `task` | `detect` or `segment` | Says whether `box` or `polygon` is used |
| `class` | e.g. `roi`, `lid`, `motherboard`, `screw_roi`, `torx` | Must be in the model's class list |
| `box` | `[x1, y1, x2, y2]` in **pixels** | Used when `task` is `detect` |
| `polygon` (mask) | `[[x, y], …]` in **pixels** | Used when `task` is `segment` |
| `confidence` | Model score (0–1) for drafts; empty for human-drawn labels | |
| `source` | `model:<name>@<version>` (e.g. `model:lid_mb_detection@m-v003`) or `human` | Who made it and with which model version |
| `status` | `draft` / `verified` / `rejected` | Only `verified` labels go into datasets |
| `reviewer` | Who checked it in CVAT | Every label change records reviewer and time |
| `history` | List of changes; entries are **only ever appended** | Nothing is silently overwritten; everything traceable |

**Conventions** (proposed; to confirm with Rimsha)
- Labels are stored as JSON.
- Coordinates are always pixels in our format. YOLO normalized (0–1) coordinates are produced **only at export**.
- Each `history` entry records `{time, who, action, old, new}`.
- Status flow: drafts start as `draft`; review sets `verified` or `rejected`; every change appends a `history` entry.

## 2. ADR 002: dataset manifest

Each dataset version `ds-vNNN` has a `manifest.json` with:
- `ds-vNNN` id and **parent version**
- **sessions** included
- **image list** with SHA-256 per image
- **split per image** (train / val)
- **class counts**
- **checksums** of the files, so the receiving laptop can verify the dataset arrived unchanged (`import_manifest()` in T05 fails on a changed file)

Layout on disk (from the Intern Guide): `datasets/<model>/versions/ds-vNNN/` containing `images/`, `labels/`, `data.yaml`, `manifest.json`. A version is read-only and never edited after creation.

## 3. Adapter interface

Every model or format plug-in follows the same shape:
- `predict(images) -> labels` (model adapters, Rimsha)
- `export(labels, format, folder)` (our labels → YOLO / CVAT files)
- `import(folder, format) -> labels` (YOLO / CVAT files → our labels)

## 4. Handoff rule

- Code moves only through GitHub.
- Labels, dataset versions, locked-set manifests, champion snapshots and reports move through the `sat-handoff` tab in Slack `#computer-vision-internship`, as named zips with checksums.
- The receiver saves each file into their local `handoff/` folder the same day.
- A zip over 1 GB (the Slack limit) is split into parts under 1 GB.
- Files in `handoff/` are never deleted. Rimsha's copy is the permanent record, because Slack is not an archive.

## 5. Example label files

- **Detection:** `lid_localization_model`, class `roi`, with a `box`.
- **Segmentation:** `lid_mb_detection`, class `motherboard`, with a `polygon`.

Both must pass validation against ADR 001.

---

## Steps
1. Rimsha reviews this plan; we agree every field and detail (open).
2. Create branch `T03` from `T01`.
3. Write `docs/adr/001-label-format.md` and `docs/adr/002-manifest.md`, including the adapter interface and handoff rule.
4. Write the two example label files.
5. Add a test that the two examples validate (required fields present, valid status values, pixel coordinates).
6. Commit and push `T03`; open the PR "ADR 001 and 002: label format and manifest".
7. Supervisors review and approve; merge into `main`.

## How it's checked (task card)
- [ ] Both interns can explain every field
- [ ] Detection and segmentation examples validate
- [ ] Supervisors approve the ADRs

## Watch for
Changing the format later breaks both tracks. Get every detail right before it is frozen after Day 2.

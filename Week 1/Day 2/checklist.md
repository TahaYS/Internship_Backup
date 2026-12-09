# Day 2 · Wed 9 Dec 2026 · Taha Yasin Shah

**Day goal:** commands, config, core and registry: the building blocks every module uses.
**My cards:** **T05** (mine) and **T04** (together with Rimsha). Rimsha's card today: T06 (done, PR #3).

**Order:** T05 can start now. Its only dependency is T03's ADRs (on branch `T03`). Nothing below in "Alongside" blocks it.

## 1. T05 – core: labels, manifest, lineage DB, config (mine)
Branch `T05`, from `T03` (has T01 + the ADRs; nothing is merged into `main` yet).
- [x] `core/labels.py`: dataclasses for the ADR 001 format; JSON read/write; validation with clear errors (required fields, sha256 format, width/height, task ↔ box/polygon, pixel coordinates inside the image, unique `obj-NNN` ids, status values, history entries, class in the registry's class list for that `schema_version`)
- [x] `core/manifest.py`: create and read ADR 002 manifests (`kind`, `class_order`, images with split, class counts, checksums)
- [x] `core/lineage.py`: SQLite `lineage.db` at the data root; tables images, labels, datasets, models, runs, events, keyed by SHA-256; `import_manifest()` checks every checksum before adding a received dataset version
- [x] `core/config.py`: load `configs/default.yaml` with overrides (`default.yaml` comes from T04, so tests use a small test config)
- [x] Unit tests for each file (normal, edge and error cases)
- [x] `docs/how-to/core.md`
- [x] Branch `T05` pushed (commit `d0e1cfc`, 104 tests passing, rigorous check done)
- [ ] PR "T05: core" opened (base `main`); supervisors review and merge

**How it's checked**
- [x] An invalid label raises a clear error
- [x] Importing a copied `ds-v` with a changed file fails the checksum
- [x] Lineage answers "which images are in ds-v001?"

**Schema version (decided):** follow T03 as pushed. `schema_version` is a string like `"v1"` in labels, manifests **and** `registry.yaml`. T05 compares them directly, with no translation.

## 2. Alongside (not blocking T05)
- [x] Asked Rimsha to change `registry.yaml` on `T06` to `schema_version: "v1"` / `"v2"` (string, same field name), plus her loader and tests. **Waiting for her change.**
- [ ] Tell Rimsha: `day1_smoke.zip` checksum matches; `registry sync` works on `champions_2026-12-09.zip`
- [ ] CVAT running on my laptop (`docker compose up -d` in `E:\Work\internship\cvat`, open `localhost:8080`)
- [ ] Ask the supervisors for the proposal sections "Exit codes", "Config defaults", "How a full run looks" (needed for T04)

## 3. T04 – CLI, exit codes, config defaults (together)
**Postponed: will be started later** (agreed with Rimsha). Carry it over before T07 if possible: T07 needs ADR 003 and the `default.yaml` PR open.
- [ ] `docs/adr/003-cli.md`: every command and argument; exit codes 0–5 (from the proposal)
- [ ] **My share:** test blur, exposure and pHash thresholds on 20 NexiGo images (e.g. from `Task1/lid_mb_dataset`); check the SKIP rule
- [ ] Rimsha's share: promotion margin, regression limits, slices, locked-test rules, replay ratio (start 50/50), reproducibility tolerance
- [ ] `configs/default.yaml`: every value with a one-line reason
- [ ] Open the PR for team approval (TM3)

**How it's checked:** every value has a reason; any changed value has a test behind it; changed values noted.

## Done / waiting
- [x] PRs raised for `T01` and `T03`. **Supervisors approve and merge them, not us.**
- [x] `day1_smoke.zip` checksum verified; saved in `handoff/reports/`
- [x] `champions_2026-12-09.zip` saved in `handoff/champions/`; `registry sync` (from T06) tested OK
- [x] ADR 001 and 002 agreed with Rimsha (branch `T03`)

## End of day
- [ ] Daily log:
  ```
  Day 2 – Taha Yasin Shah
  Done: T05 → <PR link>; T04 (with Rimsha) → postponed, starting later
  Handoff: received champions_2026-12-09.zip and day1_smoke.zip, verified, saved in handoff/
  Time: n/a (no labeling this week)
  Blocked: <e.g. proposal sections for T04> (or none)
  Tomorrow: T07 ingest
  ```

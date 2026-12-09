# Internship workspace: Smart Annotation Tool

I am **Taha Yasin Shah**, algorithm side (data, pipeline, tests). Full project context, plan, rules and directory layout: **`project.md`** in this folder. Read it before starting any task. Today's checklist is in `Week N/Day N/checklist.md`.

The code lives only in `automated-data-pipeline/` (GitHub: `aliikramdecom/automated-data-pipeline`). Data stays in `data/` and `handoff/`, outside Git.

## Working rules

### Every piece of code must have proper QA tests and pass them
No code is committed, pushed or merged without tests that prove it works. "Proper" means:
1. **Tests in the same PR as the code.** One `tests/test_<module>.py` per module, written the same day as the module.
2. **Cover more than the happy path.** Each public function gets tests for:
   - the normal case (expected input gives expected output);
   - edge cases (empty folder, one image, duplicate input, running the same command twice);
   - error cases (invalid label, corrupt image, missing metadata, changed checksum). Check that the right error or exit code comes back and that the message is clear.
3. **Turn the task card's "How you check it" list into tests** wherever it can be automated (e.g. "running ingest twice adds nothing", "an invalid label raises a clear error", "raw/ untouched").
4. **Test the project's rules too:** nothing deleted from `raw/`, values come from `configs/` and not code, label format matches ADR 001.
5. **Tests are fast, CPU-only and need no network.** Use tiny generated images or `tests/sample_data`. Use `tmp_path` and never touch real data folders.
6. **All tests must pass before committing:** run `pytest` locally in the repo venv (`.venv\Scripts\python.exe -m pytest`), and CI must be green before merging. A failing or skipped test is never merged. Fix the code, or explain why in the PR and get approval.
7. **Bug found → test first:** write a test that reproduces the bug, then fix it.

### Agreed decisions (details in the repo's `docs/adr/`; the ADRs win)
- **ADR 001 label format** (agreed 9 Dec): one JSON file per image; pixel coordinates (YOLO 0–1 only at export, via `width`/`height`); objects have `id` (`obj-001`, never reused), status `draft`/`verified`/`rejected`, append-only `history` `{time, who, action, old, new}`; no deletes (reject instead).
- **ADR 002 manifest** (agreed 9 Dec): read-only `ds-vNNN`; `kind` = `train`/`locked_test`; `class_order` copied from `registry.yaml`; checksums verified on import; creation fails if any image SHA-256 is in a locked manifest.
- **Schema version:** a string like `"v1"`, field `schema_version`, the same in labels, manifests and `registry.yaml`.
- Status: agreed by both interns, awaiting supervisor approval (PR from branch `T03`).
- PRs are approved and merged by the supervisors, never by us.

### Keeping the context files useful
- **`CLAUDE.md` stays short.** It is loaded every session, so it holds only rules, key decisions as one-line summaries, and pointers. No long explanations or copied documents.
- **Details go in `project.md`** (full project context, read on demand) or in the repo's `docs/adr/` (official decisions).
- **One source of truth per fact.** Don't copy the same content into several files. Summarize and point to the source instead. If a summary and its source disagree, the source wins: ADRs for decisions, `project.md` for plan and context.
- **Keep them current.** When a decision is approved, a plan changes or a question is answered, update the right file the same day: the decision → ADR + one-line summary here; plan, progress, open questions → `project.md`.

### Git commits and PRs
- **Never add Claude as a co-author.** No `Co-Authored-By: Claude …` line, no `Claude-Session:` line, no "Generated with Claude Code" line in commit messages or PR descriptions. Commits are authored by me alone.

### Other rules (from the Intern Guide; full list in `project.md`)
- No business logic in `cli.py`. Every threshold comes from `configs/`.
- Never commit images, datasets, weights (`*.pt`), passwords, keys or tokens.
- Label format, manifest, adapter interface and CLI are frozen after Day 2. Changes need supervisor approval.
- Never delete raw images or files in `handoff/`; never edit a dataset version after creation.
- Small PRs on a feature branch → review → merge to `main`. Never push straight to `main`.
- Every PR includes its tests and its `docs/how-to/` page.
- I don't train models (AMD GPU). Inference runs on CPU only.

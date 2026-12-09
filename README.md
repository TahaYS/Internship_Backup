# Internship_Backup

Private backup of my internship planning and context (Smart Annotation Tool, Dec 2026 – Jan 2027).

| Path | Contents |
|---|---|
| `CLAUDE.md` | Working rules (loaded by Claude Code) |
| `project.md` | Full 4-week project context |
| `plan.md` | Current task plan |
| `Week N/` | Weekly pack PDFs and `Day N/checklist.md` files |

Not in this repo (by design): the code (`automated-data-pipeline`, its own repo), CVAT (install separately: CVAT Community v2.84.0 with docker-compose), and all data (`data/`, `handoff/`, `Task1/`, `Task2/`, images, weights).

## Restore on a new machine
```bash
git clone https://github.com/TahaYS/Internship_Backup.git internship
cd internship
git clone https://github.com/aliikramdecom/automated-data-pipeline.git
git clone https://github.com/cvat-ai/cvat.git   # then check out v2.84.0 and docker compose up -d
mkdir -p data/datasets data/reports/clean handoff/{datasets,locked/manifests,champions,labels/screw,labels/fix,reports}
```

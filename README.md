# ObserveSign Quality Check

> Development is inactive. This repository preserves the ObserveSign take-home assignment, including its reflection, tests and sample report. For newer work, see [Ariel Anders' portfolio](https://arii.github.io/).

**Ariel Anders** | Takehome Assignment

Install commands and the test suite (27 tests) checked on 2026-12-29 with Python 3.10. The live Scale API path was not run.

See [REFLECTION.md](REFLECTION.md) for approach, quality checks, per-task results, and future work.

---

### Installation

```bash
pip install -e .
# or
pip install -r requirements.txt
```

### Environment Setup (for live API usage)

Set the key in your shell:

```bash
export SCALE_API_KEY=your_api_key_here
```

A `.env` file in the `traffic_light_quality_check/` directory also works, but only if `python-dotenv` is installed. Neither install command above installs it, so run `pip install python-dotenv` first.

This is only required when running against the live Scale API (i.e. without `--file`). When using `--file` with a pre-collected JSON dump, no API key is needed.

### Running the CLI

**From the Scale API** (primary — requires `SCALE_API_KEY`):
```bash
PYTHONPATH=src python3 -m observe_sign \
  --project-id <your-project-id> \
  --output results/audit.json \
  --html results/report_output.html
```

**Save a local snapshot for offline reuse** (add `--save-tasks`):
```bash
PYTHONPATH=src python3 -m observe_sign \
  --project-id <your-project-id> \
  --output results/audit.json \
  --save-tasks tasks_snapshot.json
```

**Re-run from a saved snapshot** (no API key needed):
```bash
PYTHONPATH=src python3 -m observe_sign \
  --file tasks_snapshot.json \
  --project-id <your-project-id> \
  --output results/audit.json \
  --html results/report_output.html
```

### Output
- **Audit JSON:** [results/audit.json](results/audit.json)
- **Interactive Visualizer Report:** [results/report_output.html](results/report_output.html) — open in a browser to inspect bounding boxes, findings, and task annotations side-by-side.

> **Note:** The committed results in `results/` were generated for project ID `5f124e5671c7b700170a16fb` (the 8 assigned Traffic Sign Detection tasks). To run against a different project, pass `--project-id <id>` and specify new output paths.

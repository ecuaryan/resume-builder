# resume-builder

Generate a PDF resume from Python using [ReportLab](https://www.reportlab.com/).

## Setup

Requires [uv](https://docs.astral.sh/uv/) (`brew install uv`).

```bash
uv python install    # reads .python-version (3.14)
uv venv
uv pip install -r requirements.txt
```

## Build

```bash
uv run python resume.py
```

Or activate the venv first: `source .venv/bin/activate`, then `python resume.py`.

The PDF is written to `output/Ryan Willmore Resume.pdf`. That directory is gitignored so generated files stay local.

## Workflow

Edit content and styling in `resume.py`, run the script to regenerate the PDF, then commit and push source changes only.

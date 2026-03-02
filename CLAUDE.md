# CLAUDE.md — AI Assistant Guide for `data-science`

This file provides guidance for AI assistants (and human contributors) working
in this repository. It describes the intended project structure, conventions,
tooling decisions, and development workflows.

---

## Repository Overview

**Repository:** `antoniopsc/data-science`
**Purpose:** Data science project — exploratory analysis, modelling, and
reproducible research.
**Current state:** Early-stage / scaffolded. Only a bare `README.md` exists.
All structure below represents the _intended_ conventions to follow as the
project grows.

---

## Recommended Project Structure

```
data-science/
├── CLAUDE.md               # This file
├── README.md               # Project overview for humans
├── .gitignore              # Ignore data, secrets, caches, build artefacts
├── pyproject.toml          # Project metadata and dependency management
├── Makefile                # Common task shortcuts (see §Makefile conventions)
│
├── data/
│   ├── raw/                # Immutable original data — never modified
│   ├── interim/            # Intermediate, partially-processed data
│   ├── processed/          # Final, clean datasets ready for modelling
│   └── external/           # Data sourced from third parties
│
├── notebooks/
│   ├── 01-eda.ipynb        # Exploratory Data Analysis
│   ├── 02-features.ipynb   # Feature engineering experiments
│   └── 03-modelling.ipynb  # Model development experiments
│
├── src/
│   └── data_science/       # Importable Python package (snake_case)
│       ├── __init__.py
│       ├── data/           # Data loading and preprocessing logic
│       ├── features/       # Feature engineering
│       ├── models/         # Model definitions and training
│       └── visualization/  # Plot helpers
│
├── tests/
│   ├── conftest.py         # pytest fixtures
│   ├── test_data.py
│   ├── test_features.py
│   └── test_models.py
│
├── scripts/                # One-off CLI scripts (not part of the package)
│   └── train.py
│
├── reports/
│   └── figures/            # Generated charts for the final report
│
└── models/                 # Serialised model artefacts (git-ignored if large)
```

> **Rule:** Raw data is read-only. Never overwrite files in `data/raw/`.
> Always save transformed outputs to `data/interim/` or `data/processed/`.

---

## Language and Runtime

- **Python 3.11+** is the primary language.
- Manage the Python version with `.python-version` (pyenv) or a
  `[tool.python]` constraint in `pyproject.toml`.
- Virtual environments: use `venv` or `conda`. Do **not** commit environment
  directories (`env/`, `.venv/`, `envs/`).

---

## Dependency Management

Use **`pyproject.toml`** with [PEP 517/518](https://peps.python.org/pep-0517/)
as the single source of truth.

```toml
# pyproject.toml (minimal example)
[project]
name = "data-science"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "numpy>=1.26",
    "pandas>=2.0",
    "scikit-learn>=1.4",
    "matplotlib>=3.8",
    "seaborn>=0.13",
    "jupyter>=1.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=8.0",
    "pytest-cov>=5.0",
    "ruff>=0.4",
    "mypy>=1.9",
    "pre-commit>=3.7",
]
```

Install for development:

```bash
pip install -e ".[dev]"
```

---

## Code Style and Linting

- **Formatter & linter:** [`ruff`](https://docs.astral.sh/ruff/) — replaces
  Black, isort, Flake8.
- **Type checking:** `mypy` for library/src code (not required for notebooks).
- Line length: **88** characters (ruff default).

Minimum `ruff` configuration in `pyproject.toml`:

```toml
[tool.ruff]
line-length = 88
target-version = "py311"

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM"]
ignore = []
```

Run checks:

```bash
ruff check .          # lint
ruff format .         # format
mypy src/
```

---

## Makefile Conventions

Provide a `Makefile` with at least these targets:

```makefile
.PHONY: install lint test clean

install:
	pip install -e ".[dev]"

lint:
	ruff check . && ruff format --check .

test:
	pytest tests/ -v --cov=src/data_science

clean:
	find . -type d -name __pycache__ -exec rm -rf {} +
	find . -type f -name "*.pyc" -delete
```

---

## Testing

- Framework: **pytest**
- Test files live in `tests/` and mirror the `src/` layout.
- Aim for unit tests on all non-trivial logic in `src/`.
- Notebooks are excluded from the automated test suite; validate them
  manually or via `nbval` if required.
- Coverage target: **≥ 80 %** for `src/` code.

Run tests:

```bash
pytest tests/ -v --cov=src/data_science --cov-report=term-missing
```

---

## Jupyter Notebooks

- **Naming:** prefix with a two-digit sequence number followed by a short
  description — e.g. `01-eda.ipynb`, `02-feature-engineering.ipynb`.
- **Cell order:** notebooks should run top-to-bottom without errors after a
  fresh kernel restart (`Kernel → Restart & Run All`).
- **Outputs:** commit notebook outputs (charts, tables) only when they aid
  review; strip outputs from large notebooks before committing to keep diffs
  clean (`nbstripout` or `jupyter nbconvert --clear-output`).
- **Imports:** put all imports in the first cell. Heavy configuration
  (logging, plot style) goes in the second cell.
- Move reusable logic from notebooks into `src/` — notebooks should stay
  exploratory, not become the production code.

---

## Git Conventions

### Branching

| Branch pattern | Purpose |
|---|---|
| `main` / `master` | Stable, releasable state |
| `feature/<short-description>` | New features or analysis |
| `fix/<short-description>` | Bug fixes |
| `experiment/<name>` | Throwaway exploration |
| `claude/<description>` | AI-assistant working branches |

### Commit messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short summary>

[optional body]
```

Common types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `data`.

Examples:
```
feat(features): add lag features for time-series modelling
fix(models): correct cross-validation fold leakage
data: add raw sales dataset for Q1 2024
docs: update README with dataset descriptions
```

### What to commit / ignore

**Commit:**
- Source code (`src/`, `tests/`, `scripts/`)
- Notebooks (with or without output — see §Notebooks)
- Configuration (`pyproject.toml`, `Makefile`, `.gitignore`, `CLAUDE.md`)
- Small reference data files (< 1 MB)

**Do NOT commit:**
- Raw or processed data files > 1 MB (use DVC or cloud storage)
- Model artefacts / weights (use MLflow, DVC, or object storage)
- Secrets, API keys, or credentials (use `.env` + `python-dotenv`)
- Virtual environment directories
- `.DS_Store`, `__pycache__/`, `*.pyc`, `.ipynb_checkpoints/`

A minimal `.gitignore` should include:

```
# Python
__pycache__/
*.pyc
*.pyo
.mypy_cache/
.ruff_cache/
.venv/
env/
*.egg-info/

# Jupyter
.ipynb_checkpoints/

# Data & Models (track with DVC or cloud storage)
data/raw/
data/interim/
data/processed/
models/

# Secrets
.env
*.key

# OS
.DS_Store
Thumbs.db
```

---

## Environment Variables and Secrets

- Never hard-code credentials or paths.
- Store secrets in a `.env` file (git-ignored) and load with
  [`python-dotenv`](https://pypi.org/project/python-dotenv/):

```python
from dotenv import load_dotenv
import os

load_dotenv()
API_KEY = os.environ["MY_API_KEY"]
```

- Provide a `.env.example` file (committed) listing all required variables
  with placeholder values.

---

## Data Versioning

For datasets too large for git, use [DVC](https://dvc.org/):

```bash
dvc init
dvc add data/raw/sales.csv
git add data/raw/sales.csv.dvc .gitignore
git commit -m "data: track raw sales dataset with DVC"
```

Remote storage options: S3, GCS, Azure Blob, SSH.

---

## Reproducibility

- Pin exact dependency versions in a lock file
  (`pip-compile` → `requirements.lock` or `uv lock`).
- Set random seeds explicitly for any stochastic operations:

```python
import numpy as np
import random

RANDOM_SEED = 42
random.seed(RANDOM_SEED)
np.random.seed(RANDOM_SEED)
```

- Record experiment parameters and metrics with
  [MLflow](https://mlflow.org/) or a simple YAML config + results file.

---

## AI Assistant Instructions

When working in this repository, an AI assistant (such as Claude) should:

1. **Follow the project structure** described above when creating new files.
2. **Prefer editing existing files** over creating new ones unless genuinely
   needed.
3. **Do not commit data files** > 1 MB or any secrets.
4. **Write tests** in `tests/` for any logic added to `src/`.
5. **Keep notebooks exploratory** — move production-quality logic to `src/`.
6. **Use conventional commit messages** (see §Git Conventions).
7. **Run linting and tests** before committing:
   ```bash
   ruff check . && ruff format --check . && pytest tests/ -v
   ```
8. **Work on the designated branch** — never push directly to `main`/`master`
   without explicit instruction.
9. **Ask before deleting files or performing irreversible operations.**
10. **Do not add unnecessary abstractions** — keep solutions simple and
    focused on the task at hand.

---

## Quick-Start Checklist (for new contributors)

- [ ] Clone the repo and `cd data-science`
- [ ] Create and activate a virtual environment
- [ ] `pip install -e ".[dev]"` to install all dependencies
- [ ] Copy `.env.example` to `.env` and fill in secrets
- [ ] `make lint` — confirm linting passes
- [ ] `make test` — confirm tests pass
- [ ] Create a feature branch: `git checkout -b feature/my-analysis`
- [ ] Do your work, commit, push, and open a pull request

---

*Last updated: 2026-03-02*

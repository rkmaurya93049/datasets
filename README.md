# Dataset Preparation Experiments

A small data-preparation repository containing notebook-based experiments for creating, transforming or validating datasets used in machine-learning workflows.

## Current Contents

```text
datasets/
├── feedback_dataset.ipynb  # Notebook for feedback-dataset work
└── README.md
```

## Purpose

This repository acts as a lightweight workspace for dataset-oriented experiments that do not yet belong to a larger application repository.

Typical work in this type of repository may include:

- Creating structured datasets
- Cleaning and normalizing fields
- Preparing labels/features
- Inspecting generated data
- Exporting data for downstream ML experiments

## Recommended Environment

```bash
python -m venv .venv
pip install pandas numpy jupyter
jupyter notebook feedback_dataset.ipynb
```

Individual notebook cells may require additional libraries depending on the experiment.

## Status

**Experimental data workspace.** The repository is intentionally small and should be treated as supporting ML/data-engineering work rather than a standalone product.

---

Maintained by [@rkmaurya93049](https://github.com/rkmaurya93049).
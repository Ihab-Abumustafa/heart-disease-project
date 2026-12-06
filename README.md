
# Heart Disease and Maximum Heart Rate Analysis

**Data Science Project — MScT Complex Systems Engineering**  
**Centrale Méditerranée | 2026–2027**  
**Student:** Ihab Abumustafa

## Research Question

Does maximum heart rate differ between patients with and without recorded heart disease, and how is this difference related to age?

## Dataset

We use the Cleveland Heart Disease dataset from the UCI Machine Learning Repository.

- **Source:** https://archive.ics.uci.edu/dataset/45/heart+disease
- **Original data:** `data/processed.cleveland.data`
- **Documentation:** `data/heart-disease.names`
- **Size:** 303 patient records and 14 variables

The original data files are kept unchanged. All processing is done in Python.

## Main Findings

- Patients with recorded heart disease have a lower mean maximum heart rate (139.26 bpm) than patients without recorded heart disease (158.38 bpm).
- Maximum heart rate has a negative correlation with age (r = -0.394).
- The difference between the two patient groups remains visible within four age groups.

These findings describe associations, not causal relationships.

## Requirements

- Python 3.13 or later
- uv
- Visual Studio Code with Python and Jupyter extensions

## How to Run

1. Download or clone this repository.
2. Open the project folder in VS Code.
3. Open a terminal in the project folder.
4. Install the project dependencies:

```bash
uv sync
```

5. Open `Heart_Disease_Analysis.ipynb`.
6. Select the Python kernel from `.venv`.
7. Click **Run All** to reproduce the analysis.

The dataset files are included in the `data` folder. No additional downloads or API keys are required.

## Project Files

- `Heart_Disease_Analysis.ipynb` — Analysis, results, and figures
- `data/` — Original dataset and documentation
- `pyproject.toml` — Project dependencies
- `uv.lock` — Locked dependency versions
- `.gitignore` — Files excluded from Git
- `README.md` — Project information and instructions

## Public Repository

GitHub URL: https://github.com/Ihab-Abumustafa/heart-disease-project
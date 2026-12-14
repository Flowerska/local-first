# Local-First: Human-Centered Routing Between Local and Frontier Language Models

**Author:** Kaleb Flowers  
**Course:** CS567 – Human-Centered Spatial AI  
**Institution:** Colorado State University  
**Semester:** Fall 2026

## Project Overview

This project investigates whether model source attribution influences human evaluation of AI generated Python code. Rather than comparing the actual capabilities of local and frontier language models, the study examines whether labeling code as originating from a local or frontier model influences evaluation accuracy, confidence, and subjective workload.

The experiment uses a randomized within-subjects design implemented in Qualtrics. A total of 14 participants completed the study, producing 56 code evaluations.

## Repository Structure

```text
local-first/
├── data/
│   └── processed/       # Deidentified data and statistical results
├── experiment/
│   └── survey.qsf       # Qualtrics experiment
├── figures/             # Publication figures
├── analysis.ipynb       # Statistical analysis
├── preprocessing.ipynb  # Data cleaning and reconstruction
├── requirements.txt     # Python dependencies
└── README.md
```

## Environment Setup

The project was developed using Python 3.12.4 on macOS (ARM64).

Clone the repository:

```bash
git clone https://github.com/Flowerska/local-first.git
cd local-first
```

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the required dependencies:

```bash
python -m pip install -r requirements.txt
```

Open the notebooks using VS Code or another Jupyter-compatible environment. Select the virtual environment as the notebook kernel and execute the notebooks from the repository root.

## Running the Experiment

The experiment is provided as a Qualtrics Survey Format (QSF) file.

1. Log in to Qualtrics.
2. Create a new survey project by importing `experiment/survey.qsf`.
3. Preview the survey to verify its functionality.
4. Publish the survey to generate a participant access link.

The survey includes the experimental stimuli, model source labels, randomization logic, confidence measures, and NASA-TLX workload questionnaires.

## Data Preprocessing

The `preprocessing.ipynb` notebook performs data ingestion, cleaning, validation, experimental dataset reconstruction, and participant summary generation.

Original Qualtrics response exports are excluded from the public repository to protect participant privacy. Consequently, the preprocessing notebook requires access to the original response exports and cannot be executed using the public repository alone.

The processed datasets required for statistical analysis are provided in `data/processed/`.

## Reproducing the Statistical Analysis

Open `analysis.ipynb`, select the configured Python environment, restart the kernel, and execute all cells sequentially.

The notebook performs:

- Descriptive statistical analysis
- Bayesian hierarchical logistic regression
- Bayesian ordinal regression
- Bayesian paired difference analysis
- Exploratory and sensitivity analyses
- Model convergence diagnostics
- Posterior predictive checks
- Publication figure generation

Statistical tables are exported to `data/processed/`, and publication figures are exported to `figures/`.

The statistical analysis uses a fixed random seed of 42. Minor numerical differences may occur across computing environments.

## Data Availability and Privacy

The repository includes deidentified experimental data, aggregate participant characteristics, statistical results, and validation summaries.

Original Qualtrics response exports are not included to protect participant privacy.

## AI Usage Disclosure

Generative AI tools, including ChatGPT, were used during project development to assist with experimental design refinement, Python implementation, debugging, statistical analysis, documentation, and manuscript revision.

The author reviewed the generated code, executed the experimental and analytical workflows, and evaluated the resulting statistical outputs. The author is responsible for the final implementation, research methodology, interpretation, and conclusions.
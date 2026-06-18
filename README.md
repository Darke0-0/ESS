# European Social Survey (ESS) Data Exploration

A Jupyter Notebook and Python analysis workspace focused on exploring and modeling survey data from the European Social Survey (ESS).

## Project Overview

- **Analysis Pipeline (`code.ipynb`)**:
  - Performs data loading, cleaning, and preprocessing of survey indicators.
  - Explores social and demographic variables (such as age, gender, education, and trust indicators).
  - Evaluates correlations and plots statistical distributions.
- **Dataset (`ess.csv`)**:
  - Sample demographic dataset containing social indicators, political alignments, and values.

## Repository Structure

```text
├── code.ipynb       # Exploratory Data Analysis (EDA) and modeling notebook
├── ess.csv          # Local survey dataset
└── .gitignore       # Filters Jupyter notebook checkpoints
```

## Getting Started

### 1. Setup Environment
Ensure you have Python 3.x and the required libraries installed:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install numpy pandas matplotlib seaborn scikit-learn jupyterlab
```

### 2. Execution
Start Jupyter and run the notebook:
```powershell
jupyter lab
```
Run `code.ipynb` to execute the data cleaning, exploratory analysis, and visualization sweeps.

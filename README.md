# Empirical Study on Pull Request Size and Review Efficiency

**Author:** Mario Ibáñez Millán  
**Course:** Software Systems Evolution (ESS) — Technical University of Košice (TUKE)  
**Track:** Variant B — Mining Software Repositories (MSR) Empirical Study  

## Overview
This repository contains the replication package for an empirical study analyzing **1,200 closed Pull Requests** across four open-source repositories (`microsoft/vscode`, `facebook/react`, `django/django`, and `godotengine/godot`). The study evaluates how Pull Request size (total lines changed) impacts review turnaround latency (RQ1) and acceptance vs. rejection rates (RQ2).

## Repository Contents
- `Empirical Study - Pull Request Size vs Review Time.pdf` (and `.docx`): Full research paper formatted following MSR standards.
- `analisis_prs.py`: Reproducible Python pipeline for dataset generation, statistical testing (Mann-Whitney U and Chi-Square), and visualization.
- `dataset_prs.csv`: Processed dataset containing 1,200 Pull Request records.
- `pr_review_time_boxplot.png`: High-resolution boxplot comparing review latency across PR size categories.
- `Pull Request Size & Review Efficiency.pptx`: Presentation slides for the oral defense.

## Requirements & Execution
To run the analysis script locally, install the required Python libraries:

```bash
pip install pandas numpy matplotlib scipy
```

Then execute the pipeline:

```bash
python analisis_prs.py
```
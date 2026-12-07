# Whether Patient Covariates Change Disease Co-occurrence in Diabetic Inpatients

Final project for DATASCI 507. Author: Jialin He

This project tests whether the association between pairs of diagnoses in diabetic inpatients depends on age, sex, or race. It measures pairwise
co-occurrence with the relative risk, then fits logistic regressions with an interaction term and controls the false discovery rate. Of 291 interaction tests, 58 are significant, and age is the main modifier (42.5% of age tests, against 14.7% for race and 9.6% for sex). Details are in `report.pdf`.

## Data

*Diabetes 130-US Hospitals for Years 1999-2008*, UCI Machine Learning
Repository: https://huggingface.co/datasets/edithatogo/uci-diabetes-130-us-hospitals

We download the dataset from the Hugging Face Hub, so the notebook runs without placing any file by hand.

## How to run

    pip install -r requirements.txt

Then open `code.ipynb` and run all cells from top to bottom.

## Files

- `code.ipynb`: the full analysis with explanations
- `requirements.txt`: required Python packages
- `Report.pdf`: summary report
- `fig1_prevalence.png`: the 15 most common diagnosis categories
- `fig2_heatmap.png`: clustered heatmap of co-occurrence for all pairs of categories
- `fig_prevalence_by_group.png`: prevalence of each category by age, sex, and race
- `fig_model_results.png`: share of significant interaction tests and the 15 strongest tests

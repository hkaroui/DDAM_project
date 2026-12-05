# DDAM_project
Distributed Data Analysis and Mining project: PySpark analysis of a sample of Scored.co posts and comments from The Donald community (Nov 2020 – Jun 2021)

## Data
The data are not included in this repository.
- Source: data provided by the Dr Andrea Failla for the DDAM exam project. Not redistributed here.
- Sample: `posts` (120,000 rows) and `comments` (1,095,811 rows).
- Notebook 01 creates the cleaned Parquet files in `data/cleaned_data/` (`posts_clean_v1`, `comments_clean_v1`), used by notebooks 02–04.

## Setup
Requirements: Java 8/11/17 (needed by Spark) and conda.

    conda env create -f environment.yml
    conda activate DDAM
    jupyter notebook

Spark runs locally (`local[4]`, driver memory 4g, 16 shuffle partitions, session timezone UTC).

## What to run (in this order)
1. `notebooks/01_data_understanding_cleaning.ipynb`: data understanding and cleaning; **run this first**, it writes the cleaned data.
2. `notebooks/02_analytic_questions.ipynb`: four analytical questions (A1–A4).
3. `notebooks/03_clustering.ipynb`: unsupervised learning (KMeans and Bisecting KMeans on author-level features).
4. `notebooks/04_supervised_learning.ipynb`: supervised learning (predict whether a post gets more than the median number of comments; Logistic Regression and Random Forest, two feature versions, majority-class as baseline).



## Main results
- 


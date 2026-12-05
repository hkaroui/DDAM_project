# DDAM_project
Distributed Data Analysis and Mining project: PySpark analysis of a sample of Scored.co posts and comments from The Donald community (Nov 2020 – Jun 2021)

## Data
The data are not included in this repository.
- Source: data provided by Dr. Andrea Failla for the DDAM exam project. Not redistributed here.
- Sample: `posts` (120,000 rows) and `comments` (1,095,811 rows).
- Notebook 01 creates the cleaned Parquet files in `data/cleaned_data/` (`posts_clean_v1`, `comments_clean_v1`), used by notebooks 02–04.

## Requirements 
Python 3, Java, and the packages: pyspark==3.5.3, pandas, numpy, matplotlib, jupyter.


## What to run (in this order)
1. `notebooks/01_data_understanding_cleaning.ipynb`: data understanding and cleaning; **run this first**, it writes the cleaned data.
2. `notebooks/02_analytic_questions.ipynb`: four analytical questions (A1–A4).
3. `notebooks/03_clustering.ipynb`: unsupervised learning (KMeans and Bisecting KMeans on author-level features).
4. `notebooks/04_supervised_learning.ipynb`: supervised learning (predict whether a post gets more than the median number of comments; Logistic Regression and Random Forest, two feature versions, majority-class as baseline).



## Main results
- **01 Data understanding and cleaning.** Sample of 120,000 posts (15,000 per month, Nov 2020 – Jun 2021) and 1,095,811 comments; every comment links to a post in the sample. 19 columns were dropped from posts (67 → 48) and 10 from comments (48 → 38), and 15,012 comments flagged both as deleted and removed were fixed. Missing toxicity scores (removed or deleted text) were left as NULL and not imputed.
- **02 Analytical questions.**
  - A1 (phases of the presidency): participation is stable (47–52% of posts with more than 2 comments); mean post toxicity rises from 0.118 to about 0.144; removed posts are about 15% until January 2021 and about 7% afterwards.
  - A2 (type of post): images are 39.4% of posts but receive 49.5% of comments and 59.8% of score; Twitter links have the highest median score (46).
  - A3 (toxic authors): 15.9% of comments are toxic (toxicity ≥ 0.7) and 51.5% of authors wrote at least one toxic comment; the 10 authors with most toxic comments write only 2.3% of them, and the toxic rate is similar across volume groups (13.4–16.3%).
  - A4 (daily toxicity): the share of toxic comments rises slowly from about 13% to 16–17%; daily peaks are small and only one (20 Jan 2021) matches a known event.
- **03 Clustering.** 17,018 authors with at least 5 comments, described by log number of comments, log comments per active day and share of toxic comments. KMeans (k = 3, silhouette 0.50) finds very active authors (28% of authors, 75% of comments), occasional toxic authors (20%, 35% toxic comments) and occasional low-toxicity authors (52%, 8% toxic comments). Bisecting KMeans (k = 4, 3 non-empty clusters) agrees on 90.6% of authors.
- **04 Supervised learning.** Target: a post receives more than the training median (2) of comments; temporal split (Nov 2020 – Mar 2021 train, Apr – Jun 2021 test). Test ROC-AUC: baseline 0.50; Logistic Regression 0.606 (version A, metadata) and 0.630 (version B, + content); Random Forest 0.609 (A) and 0.636 (B). Adding content helps a little, the two algorithms perform very similarly, and the information available at publication time is not enough to predict accurately whether a post will receive more than 2 comments.


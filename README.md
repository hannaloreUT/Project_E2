# Project E2: KAGGLE-NETFLIX AND IMDB RATING ANALYSIS

TEAM: Hannalore Menning, Alisia Olli, Grete Vällo

LTAT.02.002 Introduction to Data Science, University of Tartu, autumn 2026

## Motivation and goal
A streaming platform has to decide which movies and TV shows to add to its catalogue, but before a title is added it does not know how viewers will like it.

The aim of this project is to analyze Netflix movies and TV shows and predict their IMDb ratings based on available metadata, such as genre, release year, duration, production country and age rating. We also want to find out which of these characteristics are most related to higher ratings.

The project follows the CRISP-DM methodology and compares different regression models to determine which method provides the best prediction performance.

## Main results
- The Netflix and IMDb datasets were matched by title, type (movie / TV show) and year. The final dataset contains 6952 titles with at least 100 IMDb votes.
- We compared a baseline (always predicting the mean rating) with Ridge Regression, Random Forest and Histogram Gradient Boosting.
- The tuned Histogram Gradient Boosting model performed best. On the test set it achieved an MAE of 0.694 rating points (baseline: 0.924, about 25% better), and 77.6% of its predictions were within one rating point of the actual IMDb rating.
- The most important features were duration, release year and the number of listed actors.
- The model is useful for comparing and shortlisting titles, but not precise enough to be the only basis for a decision.

## Repository contents
- `Graphs/` -contains visualizations generated in IDS2026_HW10.ipynb and used in the project poster.
- `E2.pdf` - our poster
- `IDS2026_HW07.ipynb` - business understanding and data understanding (CRISP-DM steps 1-2)
- `IDS2026_HW10.ipynb` - data preparation, modeling, evaluation and graphs (CRISP-DM steps 3-6); this is the main analysis
- `README.md` - this file

## Datasets
- Netflix Movies and TV Shows: https://www.kaggle.com/datasets/shivamb/netflix-shows
- IMDb Non-Commercial Datasets: https://www.kaggle.com/datasets/nhondangcode/imdb-non-commercial-datasets

### Required data files

- netflix_titles.csv

- title.basics.tsv

- title.ratings.tsv

The large IMDb data files are not included in this repository due to their size.

## How to run the project

1. Download the required datasets using the links above.

2. Place the three data files in the same directory as the Jupyter Notebook.

3. Install the required Python libraries: pandas, numpy, matplotlib and scikit-learn.

4. Open `IDS2026_HW10.ipynb` and run all cells (Kernel > Restart & Run All). Reading `title.basics.tsv` needs a few GB of memory and can take a few minutes.

The data preparation process generates a cleaned dataset called prepared_data.csv. All random steps use a fixed seed (42), so the results are the same on every run. If a newer version of the IMDb data is used, the numbers may differ slightly.

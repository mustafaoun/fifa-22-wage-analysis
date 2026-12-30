# FIFA 22 Player Wage Analysis

[Streamlit app](https://fifa-22-wage-analysis-ihqiw9m8jsappywhqytznpe.streamlit.app/)  |  [GitHub repo](https://github.com/mustafaoun/fifa-22-wage-analysis)

Badges

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://fifa-22-wage-analysis-ihqiw9m8jsappywhqytznpe.streamlit.app/)  [![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](https://www.python.org/)  [![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## Project overview

This repository contains a data exploration analysis of FIFA 22 player wages, focused on answering:

- Which attributes drive weekly wage for outfield players?
- Which goalkeeping attributes most correlate with wage?

The analysis is built in Python, visualized in Streamlit, and backed by a data quality audit using Cleanlab.

The source is the FIFA 22 complete player dataset from Kaggle. Saved output in `fifa_wage_eda.ipynb` reports 19,239 players and 110 attributes.

## What I built

- Interactive Streamlit dashboard for outfield vs goalkeeper analysis
- Correlation heatmaps with wage and attribute comparisons
- Scatter plots with log-scaled wage to highlight non-linear relationships
- Cleanlab label-quality audit using wage categories as a classification proxy
- CSV-based pipeline: `df_outfield_clean.csv`, `df_gk_clean.csv`, `flagged_players.csv`

## Problem

Recruitment analysts may want to explore how player attributes vary with recorded wages. This project uses exploratory analysis only; correlations do not establish that an attribute causes a wage difference or support a specific contract decision.

## Results

Saved output in `fifa_wage_eda.ipynb` reports 19,239 input players, with 17,107 outfield players and 2,132 goalkeepers in the category split. It reports Pearson correlations of about 0.42 for outfield dribbling, 0.13 for outfield pace, and 0.28 for goalkeeper speed. These are exploratory associations, not causal or business-impact estimates.

## Cleanlab data quality audit

Cleanlab is used as a classification proxy on wage categories. Its flags are candidates for review, not confirmed data errors; binning can create borderline labels. No flagged rows should be treated as verified mislabels.

## Out‑of‑distribution (OOD) note

This analysis is a snapshot of one FIFA edition. Wage patterns and attribute relationships may differ in other editions or real-world recruitment data; they should be rechecked before reuse.

## Technical approach (summary)

- **Data cleaning**: Filtered records with missing values required for each analysis and separated outfield players from goalkeepers using position-specific attributes.
- **Correlations**: Pearson (linear) – limitation noted. Spearman would better capture exponential wage jumps.
- **Visualisation**: Scatter plot with log scale (passing vs wage), correlation heatmaps.
- **Cleanlab**: Used RandomForest with cross‑validation to find label inconsistencies.
- **Dashboard**: Streamlit app with a radio button to toggle outfield/goalkeeper views, interactive heatmaps, and scatter plots.

## App Screenshots

The app dashboard and visualizations are shown in these samples (streamlit screenshots):

![Main view](images/Capture1.PNG)

![Correlation heatmap](images/Capture2.PNG)

![Scatter plot](images/Capture3.PNG)

![Cleanlab flagged sample](images/Capture4.PNG)

## Live demo & code

Streamlit app: https://fifa-22-wage-analysis-ihqiw9m8jsappywhqytznpe.streamlit.app/

The hosted demo link was not checked during this README update.

Jupyter notebook: fifa_wage_eda.ipynb

Run locally:

These are documented setup instructions; they were not run during this README update.

```bash
git clone https://github.com/mustafaoun/fifa-22-wage-analysis.git
cd fifa-22-wage-analysis
pip install -r requirements.txt
streamlit run streamlit_app.py
```

## License

This project is distributed under the MIT License.


## Limitations & future work

- **Pearson vs. Spearman**: Our correlations assume linearity; future work will use Spearman for monotonic relationships.
- **Temporal drift**: Wages and attribute importance change yearly – analysis is a snapshot.
- **Cleanlab binning**: Category boundaries can produce flags that are not genuine data errors; review flagged records before drawing conclusions.
- **Interpretation**: Findings are associations in game data, not evidence of causal effects or real-world savings.

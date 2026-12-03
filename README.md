# FIFA Player Statistics Analysis

A beginner-level **EDA / visualization** project exploring 16,155 football players from the FIFA
game, age, overall rating, potential, market value, wage, position, and nationality.

## Problem Statement
Who are the highest-rated players, how are age and ratings distributed, and how is player rating related to market value? This is an exploratory analysis using statistics and visualizations; it does not train a predictive model.

## Dataset
- **Source**: [FIFA players dataset](https://github.com/rashida048/Datasets) (`fifa.csv`)
- **16,155 players × 81 columns**: short/long name, age, dob, height, weight, nationality, club,
  league, overall, potential, value_eur, wage_eur, positions, and per-skill attributes.

## Project Structure
```
FIFA Player Statistics Analysis/
├── 01_eda.ipynb        # Overview: structure, missing, age/overall/value distributions
├── 02_analysis.ipynb   # Best players, age & rating dists, nationalities, value drivers
├── utils.py · requirements.txt · README.md
└── data/fifa.csv
```

## Key Findings
- The dataset contains 16,155 players, with a mean age of 24.8 and mean overall rating of 63.8.
- Messi (93), Ronaldo (92), and Robben (90) have the highest overall ratings.
- England has the most players (1,627), followed by Spain, France, Argentina, and Italy.
- Overall rating has a moderate positive correlation with market value (Pearson r ≈ 0.57). The correlation with log-transformed market value is ≈ 0.56.
- Market values vary widely among highly rated players. This analysis shows association, not that rating alone causes a higher market value.

## Tech Stack
- pandas, numpy, matplotlib, seaborn

## Getting Started
```bash
pip install -r requirements.txt
jupyter notebook 01_eda.ipynb
```

# ⚽ FootballIQ — Barcelona UCL 2024–25 Analysis

A Python-based football analytics project exploring FC Barcelona's 2024–25 UEFA Champions League campaign through match-level statistics and data visualization.

## Project Overview

FootballIQ investigates Barcelona's attacking and defensive performance using goals, expected goals (xG), possession, and match outcomes across 14 Champions League matches.

## Key Findings

- Scored 43 goals from 32.1 expected goals.
- Exceeded xG in 12 out of 14 matches.
- Recorded a goals-to-xG ratio of 133.96%.
- Actual goals and xG had a Pearson correlation of 0.883.
- Home and away performances showed notable differences.

## Inter vs Barcelona Case Study

Analysis of the 3–4 semifinal defeat:

- Barcelona: 22 shots, 10 on target, 2.7 xG.
- Inter: 13 shots, 7 on target, 2.3 xG.
- Inter converted their chances more effectively despite recording fewer shots.

## Visualizations

### Home vs Away Performance
![Home vs Away](figures/home_vs_away.png)

### Actual Goals vs Expected Goals
![Goals vs xG Timeline](figures/goals_vs_xg_timeline.png)

### xG vs Actual Goals
![xG Scatter Plot](figures/xg_vs_goals_scatter.png)

### Barcelona vs Inter
![Barcelona vs Inter](figures/barca_vs_inter.png)

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Repository Structure

```text
FootballIQ/
├── data/
├── figures/
├── FootballIQ.ipynb
├── README.md
└── requirements.txt
```

## How to Run

Clone this repository:

```bash
git clone https://github.com/official-samyak/FootballIQ.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter notebook
```

Open `FootballIQ.ipynb`.

## Data Source

Match-level statistics sourced from the [Barcelona Champions League 2024–25 dataset](https://github.com/aliratel1/Fc-Barcelona-Champions-League-24-25-Stats).

## Limitations

This project uses match-level aggregate statistics rather than event-level data. Correlations and xG differences are descriptive and do not establish tactical causation or individual finishing ability.

## Author

Built as a hands-on football analytics and Python data science project.

## Dataset Setup

The original match dataset is not included in this repository.

1. Download the CSV from the original dataset repository.
2. Create a `data/` folder in the project root.
3. Place the CSV inside `data/` using its original filename.

The notebook expects the file at:

`data/Scores_and_Fixtures_2024-2025_Barcelona__Champions_League.csv`

# 🎬 Case Study: Investigating Netflix Movies & Guest Stars in The Office

A data analysis case study using Python and pandas to investigate trends in Netflix movies and explore guest star appearances in the TV show *The Office*. Based on the DataCamp project of the same name.

---

## Project Overview

This case study is split into two investigations:

### Part 1 — Netflix Movies
Explores a dataset of Netflix movies to answer: **Are Netflix movies getting shorter over time?**

- Filters the dataset to movies only
- Analyses movie duration trends by year
- Identifies genres with shorter-than-average runtimes
- Visualises duration over time with a scatter plot coloured by genre

### Part 2 — Guest Stars in The Office
Explores which guest stars appeared in the most-watched episodes of *The Office* (US).

- Loads episode data including viewership figures
- Identifies the top guest star(s) in the highest-rated episode
- Visualises guest appearances vs. viewership

---

## Project Structure

```
netflix-office-casestudy/
├── notebook.ipynb              # Full analysis notebook
├── datasets/
│   ├── netflix_data.csv        # Netflix titles dataset
│   └── office_episodes.csv     # The Office episodes dataset
└── README.md
```

---

## Tech Stack

| Tool | Purpose |
|---|---|
| `Python` | Analysis scripting |
| `pandas` | Data loading and manipulation |
| `matplotlib` | Visualisation |

---

## Setup & Run

```bash
pip install pandas matplotlib jupyter

jupyter notebook notebook.ipynb
```

---

## Key Questions Answered

- What is the average duration of Netflix movies by year?
- Are movies getting shorter on Netflix?
- Which genres tend to have shorter movies?
- Who guest starred in the most-watched episode of The Office?

---

## Key Concepts

- Filtering and grouping with `pandas`
- Scatter plots with colour-coded categories
- Exploratory data analysis (EDA) workflow

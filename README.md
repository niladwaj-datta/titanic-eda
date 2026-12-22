# Titanic Passenger Analysis

**Niladwaj Datta** · Exploratory data analysis · GDGC MSIT

A Python analysis of the Titanic passenger dataset: who was on board, how fares differed by class, and what share of passengers survived. The work covers cleaning, summary statistics, and charts built with Pandas, NumPy, Matplotlib, and Seaborn.

Dataset: [phihung/titanic](https://huggingface.co/datasets/phihung/titanic) (`train.csv`), loaded in-script from Hugging Face.

## Questions this analysis answers

- How is age spread across the ship, and which age bands have the most passengers?
- How many passengers are male and female, and how many travel in 1st, 2nd, and 3rd class?
- What is the overall survival rate?
- How does average ticket fare change across passenger class?
- Which numerical fields move together (survival, class, age, and family counts)?

## What I did

### 1. Inspect and clean

- Loaded the training table and checked the first and last rows, shape, column names, dtypes, and non-null counts.
- Counted exact duplicate rows and repeated `PassengerId` values, then dropped duplicates so each passenger is counted once.
- Filled missing `Age` with the median, so a few extreme ages do not pull the fill value.
- Filled missing `Embarked` with the most common port.
- Dropped `PassengerId`, `Name`, `Ticket`, and `Cabin`. Identifiers and ticket strings are not useful for these comparisons, and cabin is too sparse to chart reliably.
- Stored `Pclass`, `Sex`, and `Embarked` as categories so class, gender, and port are treated as groups rather than free text or plain numbers.

`Fare` still has no fill step. The class-fare chart uses the fares that are present.

### 2. Summarize the passengers

From the cleaned table the script reports:

- Mean, median, and standard deviation of age
- Counts of male and female passengers
- Counts in 1st, 2nd, and 3rd class
- Survival as a percentage of all remaining passengers (`Survived` sum divided by row count)

### 3. Visualize

| Chart | What it shows |
| --- | --- |
| Bar chart of age bands | Passengers in 0–10, 11–20, 21–30, 31–40, 41–50, 51–60, 61–70, and 71–80, with the count labeled on each bar |
| Bar chart of average fare by class | Rounded mean `Fare` for 1st, 2nd, and 3rd class |
| Correlation heatmap | Pairwise correlation among `Survived`, `Pclass`, `Age`, `SibSp`, and `Parch`, annotated to two decimals on a −1 to 1 color scale |

## Stack

- Python
- Pandas for loading, cleaning, grouping, and aggregation
- NumPy (imported with the analysis stack)
- Matplotlib for the bar charts
- Seaborn for the heatmap

## Run it

```bash
pip install pandas numpy matplotlib seaborn huggingface_hub
python titanic_eda.py
```

The script reads `hf://datasets/phihung/titanic/train.csv`, so it needs network access the first time the file is downloaded. Charts open with `plt.show()`.

## Project layout

```text
titanic-eda/
├── README.md
└── titanic_eda.py
```

`titanic_eda.py` is the Colab notebook export for this GDGC MSIT evaluation, kept as the analysis script.

## LinkedIn

Use this repo as a Featured item, or paste this into a post or the Featured description:

> I analyzed the Titanic passenger dataset in Python (Pandas, Matplotlib, Seaborn) for GDGC MSIT: cleaned missing age and embarkation values, removed duplicate passengers, and compared age bands, gender, class, average fare by class, and survival. The write-up and script are on GitHub.

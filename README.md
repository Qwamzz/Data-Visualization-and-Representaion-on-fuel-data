# Data Visualization and Representation on Fuel Data

A data visualisation exercise on the **FERC Form 1 fuel dataset**, records of the
fuel that US power plants burned between 1994 and 2018. The notebook shows how
the right chart, and the right scale, makes a dataset easier to understand.

## What I did

- **Bar charts of fuel units:** counted the records for each unit (BBL, GAL,
  MCF, TON and others). Some units appear thousands of times and others fewer
  than a hundred, so I redrew the chart on a **log scale** to make the small
  categories readable.
- **Regression plot:** fuel cost per MMBtu against utility, on a random sample
  of 50 records.
- **Box plot:** the spread of utilities for each fuel type.
- **KDE plot:** the distribution of fuel cost per unit burned.

## Tech stack

Python, pandas, Matplotlib and seaborn.

## Running the notebook

Open it in [Google Colab](https://colab.research.google.com/) or run it locally
with Jupyter:

```bash
git clone https://github.com/Qwamzz/Data-Visualization-and-Representaion-on-fuel-data.git
cd Data-Visualization-and-Representaion-on-fuel-data
pip install pandas matplotlib seaborn jupyter
jupyter notebook
```

Place `fuel_ferc1.csv` next to the notebook before running it.

Related: [Data Types and Data Wrangling on Fuel Data](https://github.com/Qwamzz/Data-Types-and-Data-Wrangling-on-fuel-data)

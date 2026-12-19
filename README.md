# Wine Reviews Data Analysis

A Python project that explores and visualizes wine review data using data analysis and visualization libraries.

## Overview

This project uses a wine reviews dataset to examine wine ratings, prices, varieties, countries of origin, and wineries. It demonstrates basic data loading, inspection, and visualization using Python.

## Features

- Loads wine review data from a CSV file.
- Selects relevant dataset columns.
- Displays the first five records.
- Explores wine ratings.
- Generates a histogram showing the distribution of wine points.

## Technologies Used

- **Python 3:** Programming language used to write the code.
- **Jupyter Notebook / Google Colab:** Environments for writing and running Python code.
- **Data Set Download:** https://drive.google.com/file/d/1fakbbdmqXLY8cyQdbd2kbHDQaN_XzCQb/view?usp=drive_link.
- **DataFrame** = Table of data.
- **Set** = Collection of unique values.
- **NumPy:** Used for numerical calculations.
- **Pandas:** Used for loading, organising, and analysing data.
- **Matplotlib:** Used for creating graphs and visualizing data.
- **TensorFlow:** Framework for machine learning.
- **TensorFlow Hub:** Provides access to reusable, pre-trained machine learning models.

## Dataset

The project uses `wine-reviews.csv`.

The selected columns include:

| Column | Description |
|---|---|
| `country` | Country where the wine originates. |
| `description` | Written review of the wine. |
| `points` | Rating assigned to the wine. |
| `price` | Price of the wine. |
| `variety` | Type of wine. |
| `winery` | Name of the wine producer. |

## Installation

Install the required Python libraries:

```bash
pip install numpy pandas matplotlib tensorflow tensorflow-hub
```

## Getting Started

1. Clone or download this repository.
2. Open `Learning.ipynb` in Jupyter Notebook or Google Colab.
3. Make sure `wine-reviews.csv` is available in the working directory.
4. Run the notebook cells sequentially.

## Project Structure

```text
Wine-Reviews/
│
├── Learning.ipynb
├── wine-reviews.csv
└── README.md
```

## Example Visualization

The notebook generates a histogram titled **Distribution of Points**, showing the frequency of different wine ratings.

## Learning Objectives

- Understand basic Python data analysis.
- Learn how to load and inspect CSV datasets.
- Work with Pandas DataFrames.
- Perform basic numerical operations.
- Create data visualizations using Matplotlib.

## Author

Developed as a Python data analysis learning project.

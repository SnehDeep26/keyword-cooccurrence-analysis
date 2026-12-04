# Exploring Keyword Co-occurrence Networks

**IE6400 – Project 3**

## Project Overview

This project explores keyword relationships in scientific publications using network analysis. The goal is to identify important keywords, find frequently occurring keyword pairs and also understand the relationship between node degree and strength.

## Dataset

The dataset provided for this project is `keywords_data.csv`, located in the `data` folder.

- 66 rows and 13 columns
- One article title column
- Twelve keyword columns
- Missing values in some keyword columns
- 49 rows contain keywords
- 17 rows do not contain keywords and do not contribute to the network 

The original dataset is kept unchanged.

## Methodology

1. Load the dataset using pandas.
2. Extract keywords, remove missing values and convert them to lowercase.
3. Generate keyword pairs and create a weighted adjacency matrix.
4. Create a weighted undirected network using NetworkX.
5. Calculate node degree and strength.
6. Identify the top 10 keywords and keyword pairs.
7. Plot the relationship between degree and strength.

## Repository Structure

```text
keyword-cooccurrence-analysis/
├── data/
│   └── keywords_data.csv
├── adjacency_matrix_example.png
├── notebook.ipynb
├── requirements.txt
├── README.md
├── report.md
└── .gitignore
```

## How to Run

1. Clone the repository.
2. Open the project folder in VS Code with Python and Jupyter support.
3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Open `notebook.ipynb` and select the Python environment containing the installed libraries.
5. Run all cells in order.

## Key Findings

| Metric | Result |
|---|---:|
| Unique keywords | 248 |
| Unique keyword pairs | 2,141 |
| Total co-occurrences | 2,439 |
| Highest node degree | 166 |
| Highest node strength | 265 |
| Highest edge weight | 11 |
| Pearson correlation | 0.993 |
| Edges with weight 1 | 90.8% |

Organizational behavior has the highest degree and strength in the network. Organizational behavior and organizational effectiveness are the most frequent keyword pair.

The scatter plot shows a positive relationship between degree and strength.
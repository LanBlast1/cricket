# Cricket Data Analysis

![Python Version](https://img.shields.io/badge/python-%3E%3D3.13-blue.svg)
![Version](https://img.shields.io/badge/version-0.1.0-green.svg)

## What the project does

The **Cricket Data Analysis** project is a comprehensive Exploratory Data Analysis (EDA) toolkit designed for deriving insights from historical cricket matches, deliveries, and team performances. Using Python's powerful data science stack, this project interactively analyzes large cricket datasets to uncover patterns regarding player statistics (most runs, averages, strike rates), team dynamics, and home vs. away match performance.

### Dataset Information
This project utilizes the **Indian Premier League (IPL) Dataset**, originally sourced from **[Kaggle](https://www.kaggle.com/)**. The dataset covers IPL seasons spanning from 2008 to 2019 and includes several files (stored locally in the `/archive/` folder):
- `deliveries.csv`: Extensive ball-by-ball data for every match.
- `matches.csv`: High-level summary of every match (teams, toss, venue, umpires, player of the match).
- Along with additional aggregate files outlining team performances and player stats.

*(Note: The data files are already included in this repository, so no additional downloads are required to run the analysis!)*

## Why the project is useful

Cricket data often comes in large arrays of deliveries, player stats, and match summaries. This repository serves as an educational and analytical toolkit that saves time by offering pre-built visualizations and processing steps. 

**Key Features and Benefits:**
- **Automated Data Processing:** Quickly merge and structure raw delivery records and match outcomes.
- **Visual Insights:** Built-in plots using Seaborn, Matplotlib, and Plotly to explore team metrics visually.
- **Statistical Summaries:** Computes aggregations like strike rates, averages, and home/away advantages without manual spreadsheet labor.
- **Interactive Notebooks:** Easy-to-follow Jupyter Notebook (`Cricket_analysis.ipynb`) to intuitively explore the metrics step-by-step.

## Sample Visualizations and Insights

The exploratory data analysis inside the notebook aimed to answer core questions about player consistency and match history:

### Key Questions Answered:
1. **Who won the most 'Player of the Match' awards per season?**
2. **Who was the top scorer in the inaugural 2008 season?** (SE Marsh with 616 runs)
3. **Who is the top scorer of *every* season from 2008-2019?**
4. **How do the top-tier, long-standing players compare against one another over the seasons?**

Here are a few visualizations generated from our EDA:

### 1. Top Run-Scorer Per Season
This bar chart visualizes the highest run-scorer for each IPL season from 2008 to 2019, highlighting standout performances by legendary players like Virat Kohli, Chris Gayle, and David Warner.

![Top Run-Scorer Per Season](images/top_scorer_per_season.png)
*Figure 1: Top Run-Scorer Per Season in IPL, broken down by player and total runs.*

### 2. Batsman Performance Comparison
An interactive line chart (built with Plotly) to compare the consistency and peak seasons of iconic batsmen (like AB de Villiers, RG Sharma, and V Kohli) who have played across multiple seasons.

![Batsman Performance Comparison](images/batsman_comparison.png)
*Figure 2: Performance Comparison of Batsmen Across Seasons.*

## How users can get started

### Prerequisites

You need Python 3.13 or higher installed. The project relies on pip for dependency management.

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/cricket.git
   cd cricket
   ```

2. **Set up a virtual environment (Recommended):**
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows, use .venv\Scripts\activate
   ```

3. **Install dependencies:**
   The project is managed via `pyproject.toml`. You can install the required packages using pip:
   ```bash
   pip install .
   ```
   *This will install `pandas`, `seaborn`, `matplotlib`, `plotly`, `openpyxl`, and `jupyter` notebook utilities.*

### Usage Example

The main entry point for analysis is the interactive Jupyter Notebook. 

1. Start Jupyter:
   ```bash
   jupyter notebook
   ```
2. Open the [`Cricket_analysis.ipynb`](Cricket_analysis.ipynb) file.
3. The notebook will automatically load the CSV datasets stored in the `archive/` folder (such as `matches.csv`, `deliveries.csv`, etc.).
4. Run the cells sequentially to visualize match distributions and read out statistical trends.

## Who maintains and contributes

This project is a personal utility.

While this repository is public for portfolio and demonstration purposes, it is not currently open for external contributions or pull requests. However, you are welcome to fork the repository and modify it for your own personal use!



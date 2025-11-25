# Predicting Price Moves with News Sentiment: Financial News & Stock Correlation Analysis

## Project Overview

This project, undertaken for Nova Financial Solutions, focuses on using a large corpus of financial news data (FNSPID) to uncover predictive correlations between news sentiment and daily stock market movements. The goal is to enhance Nova Financial Solutions' forecasting accuracy and operational efficiency by integrating qualitative data (news sentiment) with quantitative data (stock prices and technical indicators).

This analysis is structured into three main phases:

1.  **Data Engineering & Environment Setup** (Task 1)
2.  **Quantitative Analysis** using PyNance and TA-Lib (Task 2)
3.  **Correlation Analysis** between Sentiment and Returns (Task 3)

## Business Objective

As a Data Analyst, the primary task is a rigorous analysis focused on two key areas:

1.  **Sentiment Analysis:** Quantify the tone of financial news 'headlines' using NLP techniques to derive sentiment scores associated with specific stock symbols.
2.  **Correlation Analysis:** Establish statistical correlations between the derived news sentiment and corresponding stock price movements (daily returns).

**Deliverable:** A final report providing clear, actionable insights and innovative investment strategies leveraging the relationship between news sentiment and stock price fluctuations to predict future movements.

## Dataset Overview (FNSPID)

The Financial News and Stock Price Integration Dataset (FNSPID) is a comprehensive resource combining financial news headlines with associated stock information.

| Column | Description | Type |
| :--- | :--- | :--- |
| `headline` | The title of the news article. This is the primary feature for sentiment analysis. | Text |
| `url` | Direct link to the full news article. | Text |
| `publisher` | Author or source organization of the article. | Text |
| `date` | Publication date and time (includes timezone information: UTC-4). | Timestamp |
| `stock` | Stock ticker symbol (e.g., AAPL, TSLA, MSFT). | Categorical |

## Project Timeline & Team

  * **Facilitator Team:** Kerod, Mahbubah, Filimon
  * **Challenge Introduction:** Wednesday, 19 Nov 2025 (10:30 AM UTC)
  * **Interim Submission:** Sunday, 23 Nov 2025 (8:00 PM UTC)
  * **Final Submission:** Tuesday, 25 Nov 2025 (8:00 PM UTC)

-----

## Task 1: Git, Environment Setup, and Initial EDA

*Focus: Establishing a reproducible environment and gaining deep understanding of the raw data.*

### Learning Objectives

  * Configure a reproducible Python data-science environment.
  * Perform Exploratory Data Analysis (EDA) on text and time series data.
  * Demonstrate statistical understanding through suitable plots.

### Minimum Essential Deliverables

#### A. Dev Environment Setup & Version Control

1.  Create a GitHub repository.
2.  Create a branch named **`task-1`**.
3.  Commit work frequently (at least three times a day) with descriptive messages.
4.  Implement the suggested folder structure:
    ```
    ├── .vscode/
    ├── .github/
    │   └── workflows/
    │       ├── unittests.yml
    ├── .gitignore
    ├── requirements.txt
    ├── README.md
    ├── src/
    ├── notebooks/
    ├── tests/
    └── scripts/
    ```
    **STATUS: Initial files for this structure (`requirements.txt`, `src/__init__.py`, and `notebooks/README.md`) have been generated.**

#### B. Exploratory Data Analysis (EDA)

| Analysis Type | Tasks | KPIs/Output |
| :--- | :--- | :--- |
| **Descriptive Statistics** | Obtain basic statistics for textual lengths (e.g., headline length). | Mean, median, min/max headline length. |
| **Publisher Analysis** | Count articles per publisher. Identify unique domains from email publishers. | Bar chart of top N publishers; analysis of publisher distribution. |
| **Time Series Analysis** | Analyze publication dates (frequency over time). Explore spikes related to market events. | Time series plot of article count per day/week; analysis of high-volume publishing times (e.g., 08:00–10:00 UTC-4). |
| **Text Analysis** | Use NLP to identify common keywords and phrases (Topic Modeling). | Word clouds or bar charts of top N-grams (single words, bigrams) to extract key topics (e.g., "FDA approval," "price target"). |
**STATUS: A structured notebook (`notebooks/initial_eda.md`) outlining the steps and placeholder code for all required EDA tasks has been provided.**

-----

## Task 2: Quantitative Analysis using PyNance and TA-Lib

*Focus: Integrating external stock price data and calculating standard technical indicators.*

### Learning Objectives

  * Use TA-Lib to compute technical indicators.
  * Use PyNance for financial metrics.
  * Visualize data effectively to understand indicator impact.

### Minimum Essential Deliverables

1.  Merge branch `task-1` into `main` via Pull Request (PR).
2.  Create a new branch named **`task-2`**.
3.  Commit work with descriptive messages.
4.  **Data Preparation:** Load stock price data (Open, High, Low, Close, Volume) into a pandas DataFrame.
5.  **Calculate Basic Technical Indicators:**
      * **Moving Averages (MA):** Calculate Simple Moving Average (SMA) and Exponential Moving Average (EMA) (e.g., 10-day, 50-day).
      * **Oscillators:** Calculate Relative Strength Index (RSI).
      * **Momentum:** Calculate Moving Average Convergence Divergence (MACD).
6.  **Visualize Data:** Create plots showing stock price alongside calculated indicators (MA crossovers, RSI levels, MACD histogram). [Image of Stock Price Chart with Moving Averages and RSI]

-----

## Task 3: Correlation between News Sentiment and Stock Movement

*Focus: The core business objective of linking qualitative text data to quantitative market returns.*

### Learning Objectives

  * Align time series data from disparate sources (news and stock prices).
  * Run sentiment analysis on text data.
  * Measure and report the correlation between sentiment and returns.

### Minimum Essential Deliverables

1.  Merge branch `task-2` into `main` via Pull Request (PR).
2.  Create a new branch named **`task-3`**.
3.  Commit work with descriptive messages.

| Analysis Step | Description | Tools/KPIs |
| :--- | :--- | :--- |
| **Data Preparation & Alignment** | Normalize timestamps in the news dataset and align them with the corresponding stock trading days (e.g., align all news published before the market opens on Day T-1 to the return for Day T). | Date normalization, data joining (based on Date and Ticker). |
| **Sentiment Analysis** | Apply an NLP tool (e.g., VADER from NLTK, or TextBlob) to assign a numerical sentiment score (positive, negative, or compound score) to every `headline`. | Sentiment scores (Positive, Neutral, Negative, Compound). |
| **Calculate Stock Movements** | Compute the **Daily Stock Returns** (percentage change in daily closing prices) for each stock symbol. | `Daily_Return = (Close_t / Close_{t-1}) - 1` |
| **Correlation Analysis** | **Aggregate Sentiments:** Calculate the average daily sentiment score for each stock symbol. **Calculate Correlation:** Determine the Pearson correlation coefficient between the *Average Daily Sentiment Score* and the *Daily Stock Returns*. | Pearson Correlation Coefficient (r). |

**Final Output:** A comprehensive report documenting the findings, focusing on the strength and sign of the sentiment-return correlation, and suggesting actionable, data-backed investment strategies.

# P.U.L.S.E.
## (Predictive User Lead Scoring Engine)

**Sales Prioritization Engine & Automated Ranking**

## 📌 Overview
Instead of calling sales leads alphabetically or relying on guesswork, **P.U.L.S.E.** uses a Logistic Regression machine learning model to calculate the exact mathematical probability that a lead will convert. Built to mimic the efficiency needs of modern sales teams (like Allex.ai), this engine analyzes prospect behavior to generate a daily, prioritized "Golden Call List."

## 🚀 Key Features
* **Smart Feature Engineering**: Automatically flags "High Intent" leads (e.g., users who spend over 5 minutes on the website).
* **AI Scoring Model**: Uses scikit-learn's Logistic Regression to weigh key drivers of sales (Time on site, total visits, page views).
* **Automated Decision Making**: Assigns actionable tags to leads based on their propensity score:
  * 🔴 **Score ≥ 75**: `CALL EMM NOW (High Priority)`
  * 🟡 **Score ≥ 50**: `Personalized Email`
  * 🔵 **Score < 50**: `LET EM SLEEP`
* **Visual Dashboards**: Built-in data visualization to see average lead quality by source and win-probability distributions.

## 🛠️ Tech Stack
* **Python 3**
* **Pandas** (Data manipulation & cleaning)
* **Scikit-Learn** (Machine Learning / Logistic Regression)
* **Matplotlib & Seaborn** (Data Visualization)
* **Kagglehub** (Dataset importing)

## 📊 Dataset
This project uses the publicly available **[Lead Scoring Dataset](https://www.kaggle.com/datasets/amritachatterjee09/lead-scoring-dataset)** by Amrita Chatterjee from Kaggle. The script uses the `kagglehub` API to pull the `.csv` automatically.

## 🧠 How It Works (The Pipeline)

1. **Data Ingestion**: Automatically downloads the lead scoring dataset via Kaggle's API and loads it into a Pandas DataFrame.
2. **Data Hygiene**: Handles missing values (median imputation) and cleans messy categorical columns (e.g., grouping small lead sources into "Other").
3. **Training the Brain**: Splits the data (80/20) and trains a Logistic Regression model to predict the `Converted` target variable.
4. **Generating the "Golden List"**: Scores every lead in the database from 0 to 100%, sorts them by highest probability, and outputs a clean, actionable list for Sales Development Reps (SDRs) to use every morning. 

## 💻 Installation & Usage

1. Clone the repository:
   ```bash
   git clone [https://github.com/your-username/PULSE-Lead-Scoring.git](https://github.com/your-username/PULSE-Lead-Scoring.git)
   cd PULSE-Lead-Scoring

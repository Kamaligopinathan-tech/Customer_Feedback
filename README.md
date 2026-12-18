# 📊 ReviewSense – Customer Feedback Intelligence Platform

## 📌 Project Overview

ReviewSense is a Python-based Customer Feedback Analysis platform designed to analyze customer reviews, identify sentiments, extract meaningful keywords, and visualize customer opinions through an interactive dashboard.

The project uses Natural Language Processing (NLP), sentiment analysis, and data visualization techniques to transform raw customer feedback into meaningful business insights.

## 🎯 Project Objectives

- Collect and preprocess customer feedback.
- Clean text data using NLP techniques.
- Classify customer reviews into Positive, Negative, and Neutral sentiments.
- Calculate sentiment polarity scores.
- Extract frequently used keywords from customer reviews.
- Visualize customer sentiment distribution.
- Develop an interactive dashboard for analyzing customer feedback.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- TextBlob
- Streamlit
- Matplotlib
- Seaborn
- WordCloud
- Regular Expressions (RE)
- Excel / CSV

## 📂 Project Structure

```text
Customer_Feedback/
│
├── .gitignore
├── LICENSE
│
├── login.py
├── milestone1.py
├── milestone2.py
├── milestone3.py
├── milestone4.py
│
├── ReviewSense_Customer_Feedback_5000.xlsx
│
├── Milestone1_Cleaned_Feedback.csv
├── Milestone2_Sentiment_Results.csv
├── Milestone3_Keyword_Insights.csv
│
└── sentiment_bar_chart.png
```

## 🚀 Project Milestones

### Milestone 1: Data Collection & Preprocessing

- Load customer feedback from an Excel dataset.
- Convert text into lowercase.
- Remove URLs, numbers, and punctuation.
- Remove common stopwords.
- Generate cleaned customer feedback.
- Export the cleaned dataset into CSV format.

**Output:** `Milestone1_Cleaned_Feedback.csv`

### Milestone 2: Sentiment Analysis

- Analyze customer feedback using TextBlob.
- Calculate sentiment polarity scores.
- Classify reviews into three categories:
  - Positive
  - Negative
  - Neutral
- Generate sentiment distribution charts.
- Save sentiment analysis results.

**Output:** `Milestone2_Sentiment_Results.csv`

### Milestone 3: Keyword Extraction & Insights

- Extract keywords from cleaned customer feedback.
- Calculate keyword frequency.
- Identify frequently mentioned words.
- Generate keyword insights.
- Export keyword analysis results.

**Output:** `Milestone3_Keyword_Insights.csv`

### Milestone 4: Interactive Customer Feedback Dashboard

- Develop an interactive dashboard using Streamlit.
- Implement login authentication.
- Display total customer reviews.
- Show positive, negative, and neutral sentiment percentages.
- Filter feedback based on sentiment.
- Filter customer reviews by product.
- Apply date-range filters.
- Display customer feedback insights and visualizations.
- Provide keyword download functionality.

## 📊 Dashboard Preview

The ReviewSense dashboard provides:

- Total Reviews
- Positive Sentiment
- Negative Sentiment
- Neutral Sentiment
- Product Filters
- Date Filters
- Keyword Insights
- Sentiment Visualizations

## ⚙️ Installation & Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/Kamaligopinathan-tech/Customer_Feedback.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Customer_Feedback
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn streamlit textblob wordcloud openpyxl
```

### Step 4: Run the Project

Execute the milestones in sequence:

**Milestone 1:**

```bash
python milestone1.py
```

**Milestone 2:**

```bash
python milestone2.py
```

**Milestone 3:**

```bash
python milestone3.py
```

**Milestone 4:**

```bash
streamlit run milestone4.py
```

The Streamlit application will open in your web browser.

## 🔐 Demo Login Credentials

For dashboard demonstration:

- **Username:** admin
- **Password:** admin123

Note: These are demonstration credentials defined in the project source code. Change them before using the application in a production environment.

## 📈 Expected Outcomes

- Cleaned and structured customer feedback.
- Automated sentiment classification.
- Identification of frequently occurring keywords.
- Visual analysis of customer opinions.
- Interactive customer feedback dashboard.
- Improved understanding of customer satisfaction and feedback trends.

## 🔮 Future Enhancements

- Implement advanced NLP models.
- Improve sentiment classification accuracy.
- Add real-time customer feedback analysis.
- Generate automated PDF reports.
- Integrate machine learning-based predictions.
- Deploy the dashboard online.

## 👩‍💻 Author

**Kamali Gopinathan**

GitHub: https://github.com/Kamaligopinathan-tech

## 📜 License

This project is licensed under the MIT License.

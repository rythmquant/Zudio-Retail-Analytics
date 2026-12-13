# Zudio-Retail-Analytics
An end-to-end retail analytics project using Python, machine learning and statistical methods to analyse Zudio's retail data. Includes feature engineering, revenue prediction, stockout classification, time-series forecasting, customer sentiment analysis, NLP and actionable business insights.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Scikit--Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Statsmodels](https://img.shields.io/badge/Statsmodels-Statistics-informational)
![NLP](https://img.shields.io/badge/NLP-Text%20Analytics-green)
![Status](https://img.shields.io/badge/Project-Academic%20%7C%20Portfolio-success)

## 1. Project Overview

This project focuses on applying Data Science and Machine Learning techniques to retail analytics using a synthetic Zudio retail dataset.

The objective is to transform raw retail data into meaningful insights through exploratory data analysis, feature engineering, predictive modelling, time-series forecasting and customer review sentiment analysis.

The project combines quantitative analysis and text analytics to explore retail performance, understand customer experiences, identify potential inventory risks and examine future revenue patterns.

Rather than focusing only on descriptive statistics, this project explores how statistical models, machine learning algorithms and NLP techniques can support data-driven retail decision-making.

## 2. Business Problems

Retail businesses face several analytical challenges:

- Understanding the factors influencing product sales and revenue.
- Identifying potential stockout risks.
- Analysing historical sales patterns and forecasting future performance.
- Understanding customer satisfaction through textual reviews.
- Identifying positive and negative customer experiences.
- Converting customer feedback into actionable business recommendations.

This project approaches these challenges through predictive and descriptive analytical methods.

## 3. Project Objectives

1. Perform exploratory data analysis (EDA) to understand retail data.
2. Develop meaningful features using feature engineering.
3. Analyse relationships between sales, discounts, promotions, footfall and other variables.
4. Build regression models to explain and predict retail sales outcomes.
5. Develop classification models to examine stockout risk.
6. Compare model performance using appropriate evaluation metrics.
7. Perform time-series analysis and compare forecasting techniques.
8. Apply NLP and sentiment analysis to customer reviews.
9. Perform aspect-based sentiment analysis to identify specific customer experience areas.
10. Generate business insights and recommendations from analytical findings.

## 4. Analytical Workflow

The project is divided into two major analytical modules.

### Module 1: Predictive & Stochastic Analytics

This module focuses on numerical retail data, statistical relationships, predictive modelling and forecasting.

**A. Exploratory Data Analysis (EDA)**

- Dataset structure and data inspection.
- Missing-value and duplicate analysis.
- Descriptive statistics.
- Distribution analysis.
- Correlation analysis.
- Store-wise and time-based analysis.

**B. Feature Engineering**

- Creation of additional predictive variables.
- Lag-based features.
- Rolling averages.
- Revenue growth features.
- Store-level indicators.
- Promotional and seasonal indicators.
- Calendar and activity-based features.

**C. Regression Analysis**

The regression module examines the relationship between retail variables and sales outcomes.

Techniques include:

- Multiple Linear Regression.
- Decision Tree Regression.
- Random Forest Regression.
- Engineered-feature comparisons.

**D. Stockout Classification**

Classification models are used to examine the probability of stockout events.

The workflow includes:

- Stockout and no-stockout classification.
- Baseline versus engineered-feature comparisons.
- Training and testing.
- Confusion matrix analysis.
- Accuracy, precision, recall and F1-score.
- ROC-AUC evaluation.
- Type I and Type II error analysis.

**E. Time-Series Analysis & Forecasting**

Time-series techniques are used to examine historical revenue behaviour and compare forecasting approaches.

Methods explored include:

- Naive Forecasting.
- Simple Exponential Smoothing.
- Exponential Smoothing with different alpha values.
- ARMA.
- ARIMA.
- SARIMA.
- Trend and seasonal decomposition.
- Moving Average analysis.

Forecasting performance is assessed using measures such as:

- Mean Absolute Error (MAE).
- Root Mean Squared Error (RMSE).
- Mean Absolute Percentage Error (MAPE).

The analysis also explores future revenue forecasting and model comparison.

### Module 2: Text Analytics & Sentiment Analysis

This module focuses on customer reviews and extracting meaningful information from unstructured text.

**A. Store-Wise Review Analysis**

- Store-level review differentiation.
- Store type and location comparisons.
- Review distribution and customer experience analysis.

**B. Advanced Text Preprocessing**

- Text cleaning and normalization.
- Lowercase conversion.
- Special-character handling.
- Tokenization.
- Stopword handling.
- Negation preservation.
- Contrast-aware review processing.

**C. VADER Sentiment Analysis**

Customer reviews are analysed using VADER to identify:

- Positive sentiment.
- Negative sentiment.
- Neutral sentiment.
- Compound sentiment scores.

**D. Aspect-Based Sentiment Analysis**

Customer feedback is examined across different experience areas, such as:

- Product collection.
- Product quality.
- Product availability.
- Pricing and discounts.
- Staff behaviour.
- Billing experience.
- Trial-room experience.
- Store cleanliness and organization.

The purpose is to understand not only whether a review is positive or negative, but also which aspect of the shopping experience is being discussed.

**E. Text Vectorization**

Text is converted into numerical features using:

- TF-IDF.
- Unigrams.
- Bigrams.
- Trigrams.
- Word-frequency analysis.

**F. Machine Learning Classification**

Machine learning techniques are used to classify customer sentiment and compare model performance.

Evaluation includes:

- Train-test splitting.
- Model comparison.
- Accuracy.
- Precision.
- Recall.
- F1-score.
- Confusion matrices.
- Prediction analysis.

**G. Business Insights**

The final analysis connects customer feedback with potential retail improvements, including product availability, store experience, customer satisfaction and inventory-related concerns.

## 5. Model Evaluation Approach

Model evaluation is an important part of this project.

Instead of relying only on accuracy, the analysis considers multiple evaluation measures.

| Analytical Task | Evaluation Metrics |
|---|---|
| Regression | R², Adjusted R², MAE, RMSE |
| Classification | Accuracy, Precision, Recall, F1 |
| Stockout Prediction | Confusion Matrix, ROC-AUC |
| Forecasting | MAE, RMSE, MAPE |
| Sentiment Analysis | Classification Report, Confusion Matrix |

The project also examines the impact of feature engineering on model performance by comparing baseline and engineered feature sets.

## 6. Technologies & Libraries

**Programming Languages**
- Python
- SQL (supporting analytical skill)

**Data Manipulation**
- Pandas
- NumPy

**Data Visualization**
- Matplotlib
- Seaborn

**Machine Learning**
- Scikit-learn

**Statistical & Time-Series Analysis**
- Statsmodels

**Natural Language Processing**
- NLTK
- VADER
- TF-IDF
- Scikit-learn NLP tools

**Data Storage & Reporting**
- Microsoft Excel
- OpenPyXL
- Jupyter Notebook / Google Colab

## 7. Project Structure

```text
zudio-retail-analytics/
│
├── README.md
│
├── data/
│   └── README.md
│
├── notebooks/
│   ├── Predictive_Stochastic_Analytics.ipynb
│   └── Text_Analytics_Sentiment_Analysis.ipynb
│
├── reports/
│   └── Project_Report.pdf
│
├── visualizations/
│   └── charts_and_graphs/
│
├── requirements.txt
│
└── .gitignore
```

*The structure is a suggested organization. Include only files that are actually available in the repository.*

## 8. Key Analytical Outcomes

The project is designed to generate insights into:

- Factors associated with retail sales performance.
- The relationship between promotional activities and sales.
- Potential inventory and stockout risks.
- Historical revenue trends and seasonal behaviour.
- Comparative performance of forecasting models.
- Positive and negative customer experience patterns.
- Store-level differences in customer feedback.
- Opportunities to improve retail operations through data-driven decisions.

Actual numerical results and model comparisons should be added here after final execution of the notebooks.

## 9. Limitations & Considerations

- The dataset is synthetic and does not represent verified internal Zudio business records.
- Stockout observations are highly imbalanced, so classification results require careful interpretation.
- Repeated or limited customer review templates can restrict the generalizability of sentiment models.
- VADER-generated sentiment labels and satisfaction-derived proxy labels are not equivalent to human-verified sentiment.
- Forecasting performance depends on the selected time period, model assumptions and available historical observations.
- Model results from this project should be treated as exploratory rather than production-ready.

## 10. Future Improvements

- Experiment with advanced ensemble and boosting algorithms.
- Improve stockout prediction using more balanced and representative observations.
- Test forecasting models using rolling-origin validation.
- Explore advanced time-series methods and hyperparameter optimization.
- Build a more diverse, manually labelled customer review dataset.
- Explore deep learning and transformer-based NLP.
- Develop an interactive retail analytics dashboard using Power BI.
- Integrate predictive insights into inventory and business decision-support workflows.

## 11. Project Information

**Project:** Zudio Retail Analytics

**Author:** Rythm Gupta

**Institution:** SGT Global Business School, SGT University

**Program:** MBA – Business Analytics

**Project Domains:**
- Data Science
- Predictive Analytics
- Statistical Modelling
- Quantitative Analysis
- Time-Series Forecasting
- Natural Language Processing
- Retail Analytics

## 12. Connect

GitHub: https://github.com/rythmquant

LinkedIn: https://www.linkedin.com/in/rythm-gupta-6a4a71203

---

*This project is an academic and portfolio-based analytical study developed to explore the practical application of statistics, machine learning and NLP in retail business analytics.*

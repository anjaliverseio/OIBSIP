# 📱 Google Play Store Data Analysis & Sentiment Analysis

## 📌 Project Overview

This project focuses on analyzing Google Play Store applications to understand app performance, user engagement, ratings, pricing trends, and customer sentiment.

Using Python for data cleaning, Exploratory Data Analysis (EDA), and sentiment analysis, this project extracts meaningful insights from app-related data and user reviews.

The project also includes a **4-page interactive Power BI dashboard** design to present the findings through meaningful visualizations.

## 🎯 Project Objectives

- Analyze Google Play Store apps based on categories and installs.
- Identify top-performing apps and categories.
- Understand Free vs Paid app distribution.
- Analyze app ratings and review patterns.
- Explore the relationship between app size and installs.
- Perform sentiment analysis on user reviews.
- Compare original sentiment labels with VADER sentiment predictions.
- Build an interactive Power BI dashboard for data-driven insights.

## 📂 Datasets Used

Two datasets are used in this project:

**1. Google Play Store Apps Dataset**
- App
- Category
- Rating
- Reviews
- Size
- Installs
- Type
- Price
- Content Rating
- Genres
- Last Updated

**2. Google Play Store User Reviews Dataset**
- App
- Translated Review
- Sentiment
- Sentiment Polarity
- Sentiment Subjectivity

## 🛠️ Tools & Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- VADER Sentiment Analysis
- Power BI
- Microsoft Excel

## 🧹 Data Cleaning & Preprocessing

- Removed duplicate records.
- Handled missing values.
- Corrected inconsistent and malformed records.
- Converted Installs and Price into numeric formats.
- Converted app size into MB.
- Converted date columns into datetime format.
- Prepared valid review records for sentiment analysis.

## 📊 Exploratory Data Analysis (EDA)

The following analyses were performed:

- Category-wise app distribution.
- Category-wise total installs.
- Rating distribution.
- Average ratings by category.
- App installs distribution.
- Free vs Paid app analysis.
- Paid app price distribution.
- Estimated revenue analysis.
- App size vs installs analysis.

## 💬 Sentiment Analysis

VADER (Valence Aware Dictionary and sEntiment Reasoner) was used to classify user reviews into:

- Positive
- Negative
- Neutral

The predicted sentiment was compared with the original sentiment labels to evaluate the classification performance.

**VADER Classification Accuracy: 76.5%**

## 📈 Power BI Dashboard – 4 Pages

### Page 1 – Play Store Overview
- Total Apps
- Total Installs
- Average Rating
- Total Reviews
- Free vs Paid Apps
- Apps by Category
- Rating Distribution

### Page 2 – App Performance Analysis
- Top 10 Apps by Installs
- Top Rated Apps
- Category-wise Average Rating
- Category-wise Installs
- Free vs Paid App Ratings
- App Size vs Installs

### Page 3 – User Review & Sentiment Analysis
- Total Valid Reviews
- Positive Reviews %
- Negative Reviews %
- Neutral Reviews %
- Sentiment Distribution
- Category-wise Sentiment
- Original Sentiment vs VADER Sentiment

### Page 4 – App & Review Explorer
- App Name Search and Filter
- Category Filter
- App Rating, Installs and Price
- Selected App Reviews
- Positive, Negative and Neutral Review Text
- VADER Sentiment

## 🔍 Key Insights

1. FAMILY has the highest number of apps, with 1,943 applications.
2. GAME has the highest total installs, approximately 31.54 billion.
3. EVENTS has the highest average rating of approximately 4.44.
4. Approximately 92.6% of apps are free.
5. Positive sentiment represents 68.02% of VADER-classified reviews.
6. VIDEO_PLAYERS and SOCIAL categories have comparatively higher negative sentiment.
7. App size has a weak-to-moderate positive relationship with installs.

## 💡 Business Value

This analysis helps understand market competition, app popularity, pricing strategies, user satisfaction, and customer feedback.

The insights can help app developers identify opportunities, improve application quality, and make informed business decisions.

## 🚀 Conclusion

The Google Play Store Analysis project demonstrates how data analytics and sentiment analysis can transform raw application data and customer reviews into meaningful business insights.

By combining Python, VADER, and Power BI, this project provides a comprehensive view of the Google Play Store ecosystem.

---

**Project:** Google Play Store Data Analysis & Sentiment Analysis

**Domain:** Data Analytics

**Tools:** Python | Pandas | NumPy | Matplotlib | Seaborn | VADER | Power BI

**Author:** Anjali Kumari

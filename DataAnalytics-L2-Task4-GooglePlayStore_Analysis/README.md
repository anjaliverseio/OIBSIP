# Google Play Store Analysis with Sentiment Analysis

### End-to-End Data Analytics | Exploratory Data Analysis | VADER Sentiment Analysis

An end-to-end data analytics project focused on analyzing Google Play Store applications, understanding app performance, exploring user ratings and reviews, identifying category-wise trends, and evaluating customer sentiment using Python and Natural Language Processing (NLP).

---

## Project Overview

The Google Play Store contains applications across multiple categories, with varying ratings, installation counts, pricing models, and user feedback.

This project analyzes Google Play Store application data and user reviews to understand app distribution, popularity, user preferences, pricing patterns, and customer satisfaction.

The workflow combines data cleaning, exploratory data analysis (EDA), statistical analysis, data visualization, and sentiment analysis using VADER.

The objective is to transform raw application and review data into meaningful insights that can help understand app-market trends and user experiences.

## Project Objectives

- Analyze the distribution of applications across different categories.
- Examine app ratings and user review patterns.
- Identify the most popular categories based on total installations.
- Compare free and paid applications.
- Analyze pricing patterns among paid applications.
- Estimate revenue across application categories.
- Explore the relationship between app size and installations.
- Analyze user review sentiment using VADER.
- Compare VADER sentiment predictions with existing sentiment labels.
- Identify category-wise positive, neutral, and negative sentiment patterns.
- Present findings through meaningful visualizations.

## Dataset

**Dataset:** Google Play Store Apps and User Reviews  
**Source:** Kaggle

The project uses two datasets:

1. Google Play Store Apps Dataset
2. Google Play Store User Reviews Dataset

### Dataset Information

| Metric | Applications Dataset | User Reviews Dataset |
|---|---:|---:|
| Original Records | 10,841 | 64,295 |
| Original Columns | 13 | 5 |
| Final Records | 10,358 | 30,679 |
| Final Columns | 13 | 5 |
| Exact Duplicates Remaining | 0 | 0 |

The valid review subset used for sentiment analysis contains **29,692 records** after removing reviews with missing text or sentiment information.

### Applications Dataset Features

| Feature | Description |
|---|---|
| App | Application name |
| Category | Application category |
| Rating | Average user rating |
| Reviews | Number of user reviews |
| Size | Application size |
| Installs | Number of installations |
| Type | Free or Paid |
| Price | Application price |
| Content Rating | Target audience classification |
| Genres | Application genre |
| Last Updated | Last update date |
| Current Ver | Current application version |
| Android Ver | Minimum Android version requirement |

### User Reviews Dataset Features

| Feature | Description |
|---|---|
| App | Application name |
| Translated_Review | Translated user review |
| Sentiment | Existing sentiment label |
| Sentiment_Polarity | Sentiment polarity score |
| Sentiment_Subjectivity | Sentiment subjectivity score |

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- VADER Sentiment
- Scikit-learn
- Natural Language Processing (NLP)
- Git and GitHub

## Project Workflow

Raw Datasets  
↓  
Data Inspection  
↓  
Data Cleaning & Preprocessing  
↓  
Exploratory Data Analysis (EDA)  
↓  
Statistical Analysis  
↓  
Data Visualization  
↓  
VADER Sentiment Analysis  
↓  
Category-wise Sentiment Analysis  
↓  
Business Insights & Interpretation

## Data Cleaning & Preparation

Data cleaning was performed separately on the applications and user reviews datasets.

### Applications Dataset

The following operations were performed:

- Inspected dataset structure, column names, and data types.
- Identified and removed exact duplicate records.
- Corrected a malformed application record.
- Examined missing values in important columns.
- Retained missing ratings instead of replacing them with artificial values.
- Handled missing application type and version information.
- Converted Reviews into numeric format.
- Removed commas and plus signs from Installs before numeric conversion.
- Converted Price into numeric format.
- Standardized application Size into MB.
- Converted Last Updated into datetime format.
- Validated the cleaned dataset.

**Final Applications Dataset:**
- 10,358 records
- 13 columns
- 0 exact duplicate records
- 1,465 missing Rating values
- 1,526 missing Size values

### User Reviews Dataset

The following operations were performed:

- Inspected review text and sentiment columns.
- Removed exact duplicate records.
- Identified missing review text and sentiment values.
- Retained valid review records for sentiment analysis.
- Created a separate valid-review dataset.
- Verified data types and remaining missing values.

**Final Reviews Dataset:**
- 30,679 records after duplicate removal.
- 29,692 valid review records used for sentiment analysis.
- 0 exact duplicate records in the valid-review dataset.
- 0 missing values in the valid-review subset.

## Exploratory Data Analysis (EDA)

The EDA stage focuses on understanding application performance, popularity, ratings, pricing, and installation trends.

### 1. Application Category Distribution

- FAMILY has the highest number of applications with 1,943 records.
- GAME ranks second with 1,121 applications.
- TOOLS ranks third with 843 applications.
- BEAUTY has the lowest number of applications with 53 records.

### 2. Category-wise Total Installations

- GAME recorded the highest total installations with approximately 31.54 billion.
- COMMUNICATION ranked second with approximately 24.15 billion.
- SOCIAL ranked third with approximately 12.51 billion.
- FAMILY has the largest number of applications but does not lead in total installations.

### 3. Application Ratings

- The average application rating is approximately 4.19.
- The median rating is 4.3.
- Most applications have ratings between 4.0 and 4.5.
- EVENTS recorded the highest average category rating of approximately 4.44.
- DATING recorded the lowest average category rating of approximately 3.97.

### 4. Installation Distribution

- The average installation count is approximately 14.15 million.
- The median installation count is 100,000.
- A small number of applications account for very high installation counts.
- The installation distribution is highly right-skewed.

### 5. Free vs Paid Applications

- Free applications: 9,593
- Paid applications: 765
- Approximately 92.6% of applications are Free.
- Approximately 7.4% of applications are Paid.

The results indicate that free applications dominate the analyzed dataset.

### 6. Paid Application Pricing

- Median paid application price: $2.99.
- 75% of paid applications are priced at $4.99 or below.
- Maximum recorded application price: $400.

The price distribution is right-skewed due to a small number of expensive applications.

### 7. Estimated Revenue Analysis

Estimated revenue was calculated using:

`Estimated Revenue = Price × Installs`

Key findings:

- FAMILY recorded the highest estimated revenue at approximately $185.78 million.
- LIFESTYLE ranked second at approximately $57.58 million.
- GAME ranked third at approximately $40.99 million.

These figures represent estimated revenue based on listed prices and installation counts, not actual developer earnings.

### 8. App Size vs Installations

- The relationship between application size and log-transformed installations was examined.
- The correlation coefficient is approximately 0.33464.
- This indicates a weak-to-moderate positive relationship between application size and installations.

App size alone does not determine application popularity.

## EDA Visualizations

The following charts illustrate application distribution, ratings, installations, pricing, and estimated revenue.

| Visualization | Chart File |
|---|---|
| Top 10 Categories by Estimated Revenue | `top_10_category_by_estimated_revenue.png` |
| Distribution of Paid App Prices | `distribution_of_paid_app_prices.png` |
| Distribution of Free and Paid Apps | `distribution_of_free_and_paid_Apps.png` |
| Distribution of App Installs | `distribution_of_app_installs.png` |
| Average App Rating by Category | `avg_app_rating_by_category.png` |
| Distribution of App Ratings | `distribution_of_app_rating.png` |
| Top 10 Apps by Total Installs | `top_10_app_in_total_install.png` |
| Top 10 Categories by Total Installs | `top_10_category_by_total_install.png` |
| App Size vs Installations | `app_size_vs_installs.png` |

## Sentiment Analysis Using VADER

Sentiment analysis was performed to understand user opinions and feedback from application reviews.

### What is VADER?

VADER (Valence Aware Dictionary and sEntiment Reasoner) is a lexicon-based sentiment analysis tool designed to analyze the polarity and intensity of text-based opinions.

It classifies reviews into three sentiment categories:

- Positive
- Neutral
- Negative

### Sentiment Classification Rules

The VADER compound score was used to classify reviews.

| Compound Score | Sentiment |
|---|---|
| 0.05 or above | Positive |
| Between -0.05 and 0.05 | Neutral |
| -0.05 or below | Negative |

### Overall Sentiment Distribution

The VADER analysis was performed on 29,692 valid user reviews.

| Sentiment | Number of Reviews | Percentage |
|---|---:|---:|
| Positive | 20,197 | 68.02% |
| Negative | 5,866 | 19.76% |
| Neutral | 3,629 | 12.22% |
| **Total** | **29,692** | **100%** |

### Key Sentiment Findings

- Positive reviews represent the largest sentiment group at 68.02%.
- Negative reviews account for 19.76% of all classified reviews.
- Neutral reviews account for 12.22%.
- The results indicate that most analyzed reviews express positive opinions.
- Negative reviews provide opportunities to investigate user complaints and application improvement areas.

### VADER Classification Performance

VADER predictions were compared with the existing sentiment labels available in the dataset.

**Overall Classification Accuracy: 76.5%**

| Sentiment | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| Positive | 0.83 | 0.88 | 0.86 |
| Negative | 0.64 | 0.59 | 0.61 |
| Neutral | 0.60 | 0.50 | 0.55 |

Positive sentiment achieved the highest F1-score, while neutral sentiment had the lowest.

The comparison indicates that VADER performed better in identifying positive reviews than negative and neutral reviews.

The existing dataset sentiment labels are used as a comparison reference and should not be treated as perfect ground truth.

### Category-wise Sentiment Analysis

Sentiment analysis was further extended by connecting user reviews with application categories.

Key findings:

- COMICS recorded the highest positive sentiment percentage at 86.67%.
- AUTO_AND_VEHICLES ranked second with 82.33% positive sentiment.
- VIDEO_PLAYERS recorded the highest negative sentiment percentage at 31.90%.
- SOCIAL recorded the second-highest negative sentiment percentage at 31.47%.
- GAME recorded the highest number of positive reviews with 2,473.

These findings help identify differences in user feedback across application categories.

Category percentages should be interpreted alongside the number of available reviews.

## Sentiment Analysis Visualizations

The following charts represent the sentiment analysis results.

| Visualization | Chart File |
|---|---|
| Overall Sentiment Distribution Using VADER | `sentiment_distribution_using_vader.png` |
| Sentiment Distribution by App Category | `sentiment_distribution_by_app_category.png` |
| Average Rating by Category (Plotly) | `avg_rating_by_category.png` |

## Key Business Insights

The analysis provides several useful observations:

1. **Category Popularity:** GAME and COMMUNICATION lead in total installations, showing strong adoption in the analyzed dataset.
2. **Application Competition:** FAMILY contains the highest number of applications, but application count does not directly translate into installation leadership.
3. **User Satisfaction:** The average application rating is approximately 4.19, indicating generally positive ratings among apps with available ratings.
4. **Pricing Strategy:** Free applications dominate the dataset, while paid applications are concentrated around relatively low price points.
5. **Revenue Estimation:** FAMILY leads in estimated revenue among paid applications based on listed prices and installation counts.
6. **Customer Sentiment:** Positive sentiment accounts for 68.02% of VADER-classified reviews.
7. **User Experience:** Negative sentiment patterns in VIDEO_PLAYERS and SOCIAL categories may help identify areas requiring further investigation.
8. **Sentiment Model Performance:** VADER achieved 76.5% accuracy against the existing sentiment labels, with stronger performance on positive reviews.

## Project Outputs

The project repository includes:

- Cleaned applications dataset.
- Cleaned user reviews dataset.
- Jupyter Notebook containing data preparation, EDA, and sentiment analysis.
- Exported visualization images in PNG format.
- Project documentation and supporting information.

The `outputs/` directory is reserved for exported analytical summaries and reports.

## Repository Structure

```text
DataAnalytics-L2-Task4-GooglePlayStoreAnalysis/
│
├── assets/
│   └── charts/
│       ├── top_10_category_by_estimated_revenue.png
│       ├── distribution_of_paid_app_prices.png
│       ├── distribution_of_free_and_paid_Apps.png
│       ├── distribution_of_app_installs.png
│       ├── avg_app_rating_by_category.png
│       ├── distribution_of_app_rating.png
│       ├── top_10_app_in_total_install.png
│       ├── top_10_category_by_total_install.png
│       ├── app_size_vs_installs.png
│       ├── sentiment_distribution_using_vader.png
│       ├── sentiment_distribution_by_app_category.png
│       └── avg_rating_by_category.png
│
├── data/
│   ├── raw/
│   │   ├── googleplaystore_uncleaned.csv
│   │   └── googleplaystore_user_reviews_uncleaned.csv
│   │
│   └── processed/
│       ├── googleplaystore_cleaned.csv
│       └── googleplaystore_reviews_cleaned.csv
│
├── notebooks/
│   └── Google_Play_Store_Analysis.ipynb
│
├── outputs/
│   └── README.md
│
├── docs/
│   └── Google_Play_Store_Analysis_Documentation.docx
│
├── license.txt
└── README.md
```

## Limitations

- The analysis is based on the available dataset and may not represent the current Google Play Store.
- Missing ratings and application sizes were retained where appropriate.
- Estimated revenue is calculated using listed prices and installation counts; it is not actual revenue.
- VADER is a lexicon-based method and may not fully understand sarcasm, context, or domain-specific expressions.
- Sentiment accuracy is evaluated against existing dataset labels, which may contain classification errors.
- Category-wise sentiment percentages may be influenced by differences in review volume.
- The analysis identifies associations and patterns but does not establish causal relationships.

## Conclusion

This project demonstrates how Python-based data analytics and sentiment analysis can be used to understand application-market trends and customer feedback.

The analysis highlights differences in application popularity, category-wise ratings, installation patterns, pricing models, and estimated revenue.

The VADER sentiment analysis shows that positive reviews form the largest group, while negative reviews reveal opportunities for further investigation into user experience.

By combining exploratory data analysis with NLP-based sentiment classification, the project provides a structured view of Google Play Store applications and user opinions.

## Author

**Anjali Kumari**

Data Analytics Portfolio Project

## Disclaimer

This project is intended for educational and analytical demonstration purposes. The findings are based on the analyzed datasets and should not be interpreted as guaranteed current market performance or actual application revenue.

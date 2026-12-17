# *🎬 An Analysis of IMDb Top 1000 Movies Using R*

### Data Science | Data Analytics | Machine Learning | R Programming

A Data Science project that explores the IMDb Top 1000 Movies dataset using R programming, statistical analysis, data visualization, and machine learning techniques to understand movie ratings, critic scores, audience engagement, and box-office performance.

---

## 📌 Project Overview

The film industry generates large amounts of data related to audience preferences, movie ratings, genre popularity, critic reviews, and commercial success.

This project, **"An Analysis of IMDb Top 1000 Movies Using R,"** focuses on analyzing movie characteristics and identifying patterns and relationships among different attributes of highly rated movies listed on IMDb.

The project uses R programming to perform data cleaning, exploratory data analysis (EDA), statistical analysis, hypothesis testing, predictive modeling, and machine learning.

The analysis explores questions such as:

- Is there a relationship between IMDb ratings and critic scores?
- Do movies with longer runtimes receive higher audience ratings?
- Is movie genre associated with age certificate categories?
- Can IMDb ratings be predicted using other movie attributes?
- Can machine learning models classify movies based on ratings, genres, or gross revenue?
- Can similar movies be identified using numerical characteristics?

The project demonstrates the application of data analytics and machine learning techniques to a real-world movie dataset.

---

## 🎯 Project Objectives

- Analyze the characteristics of IMDb Top 1000 movies.
- Understand the distribution of movie ratings, runtimes, and gross revenue.
- Examine relationships between audience ratings, critic scores, and audience engagement.
- Identify associations between movie genres and certificate categories.
- Perform statistical hypothesis testing to validate observations.
- Develop predictive models for movie ratings.
- Apply classification algorithms to categorize movies.
- Identify similar movies using K-Nearest Neighbors.
- Group movies based on similarities using clustering techniques.
- Present analytical findings through visualizations and statistical results.

---

## 📂 Dataset Description

The project uses the **IMDb Top 1000 Movies dataset**.

### Original Dataset

- Total Records: 1,000 movies

### Cleaned Dataset

- Total Records: 750 movies
- Total Variables: 9
- Missing Values: 0
- Duplicate Records: 0

### Dataset Attributes

| Column | Description | Data Type |
|---|---|---|
| Series_Title | Name of the movie | Character |
| Genre | Movie genre or genre combination | Categorical |
| Certificate | Movie age certificate | Categorical |
| Runtime | Duration of the movie in minutes | Numeric |
| Meta_score | Professional critic score | Numeric |
| No_of_Votes | Number of IMDb user votes | Numeric |
| Released_Year | Year of movie release | Numeric |
| IMDB_Rating | Average IMDb audience rating | Numeric |
| Gross | Total box-office revenue | Numeric |

The dataset contains information about movie characteristics, audience reception, critic evaluation, and commercial performance.

---

## 🔄 Project Workflow

The project follows a structured Data Science workflow:

```text
Raw Dataset
     |
     ▼
Data Import
     |
     ▼
Data Inspection
     |
     ▼
Data Cleaning & Preprocessing
     |
     ▼
Exploratory Data Analysis (EDA)
     |
     ▼
Data Visualization
     |
     ▼
Descriptive Statistics
     |
     ▼
Correlation Analysis
     |
     ▼
Hypothesis Testing
     |
     ▼
Predictive Analysis
     |
     ▼
Machine Learning Implementation
     |
     ▼
Model Evaluation
     |
     ▼
Interpretation & Conclusion
```

---

## 🧹 Data Cleaning & Preprocessing

Data preprocessing was performed to prepare the dataset for statistical analysis and machine learning.

The following operations were carried out:

- Inspected dataset dimensions, column names, and data types.
- Examined missing values across all variables.
- Removed unnecessary columns such as poster links, movie overviews, and star cast details.
- Converted runtime values into numeric format.
- Removed commas from gross revenue values and converted them into numeric format.
- Handled missing values by removing incomplete records.
- Identified and removed duplicate records.
- Converted categorical variables into appropriate factor types.
- Prepared numerical and categorical variables according to the requirements of individual models.
- Applied transformations and standardization where required for machine learning algorithms.

### Final Dataset

After cleaning and preprocessing, the working dataset contained:

- 750 observations
- 9 variables
- 0 missing values
- 0 duplicate records

---

## 📊 Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand the distribution of movie attributes and identify patterns within the dataset.

### Analysis Performed

- Distribution of IMDb ratings
- Distribution of movie runtimes
- Average IMDb ratings across age certificate categories
- Frequency of movie genres
- Relationship between runtime and IMDb rating
- Descriptive statistics for ratings, critic scores, runtime, and gross revenue
- Comparison of audience ratings and professional critic scores

### Data Visualization

The project uses **ggplot2** to create visual representations of the data.

Visualizations include:

- Histogram of movie runtimes
- Scatter plot of runtime versus IMDb rating with a regression trendline
- Bar chart showing average IMDb ratings by certificate category
- Bar chart displaying the top 10 recorded genre combinations by frequency

These visualizations help identify distributions, trends, and relationships among movie attributes.

---

## 📈 Statistical Analysis

The project applies statistical methods to examine relationships and differences within the dataset.

### 1. Descriptive Statistics

Calculated statistical measures include:

- Mean
- Median
- Standard Deviation
- Minimum
- Maximum

These measures summarize the distribution of movie ratings, runtimes, critic scores, and gross revenue.

### 2. Correlation Analysis

Pearson correlation was used to examine the linear relationship between:

- Meta_score
- IMDB_Rating

**Reported Result:**

Correlation Coefficient: `0.2826898`

Interpretation:

The result indicates a weak positive linear association between critic scores and IMDb audience ratings.

Movies with higher critic scores tended, on average, to have higher audience ratings.

### 3. Welch Two-Sample t-Test

Research Question:

Is the mean IMDb rating significantly different between movies with runtimes below 120 minutes and movies with runtimes of 120 minutes or more?

The movies were divided into two groups:

- Shorter Runtime: Below 120 minutes
- Longer Runtime: 120 minutes or more

**Reported Results:**

| Metric | Result |
|---|---|
| t-statistic | 4.5643 |
| Degrees of Freedom | 714.05 |
| p-value | 5.901 × 10⁻⁶ |
| Mean Rating (Shorter Runtime) | 7.886757 |
| Mean Rating (Longer Runtime) | 7.981579 |

Interpretation:

The difference in mean ratings between the two runtime groups was statistically significant at the 0.05 significance level.

This indicates an association, not that longer runtime causes higher ratings.

### 4. Chi-Square Test of Independence

Research Question:

Is there a significant association between primary movie genre and certificate category?

The analysis grouped selected genres and certificate categories to examine their association.

**Reported Results:**

| Metric | Result |
|---|---|
| Chi-Square Statistic | 195.05 |
| Degrees of Freedom | 21 |
| p-value | < 0.001 |

Interpretation:

The null hypothesis was rejected at the 0.05 significance level.

The analysis indicates a statistically significant association between primary movie genre and certificate category.

### 5. One-Way ANOVA

Research Question:

Is the mean IMDb rating significantly different across the recorded genre combinations?

**Reported Results:**

| Metric | Result |
|---|---|
| F-statistic | 0.956 |
| Degrees of Freedom | 174, 575 |
| p-value | 0.635 |

Interpretation:

The result did not provide sufficient statistical evidence of a difference in mean IMDb ratings across the recorded genre combinations at the 0.05 significance level.

## 🤖 Machine Learning Implementation

The project applies multiple machine learning algorithms to explore prediction, classification, similarity analysis, and clustering.

### 1. Simple Linear Regression

**Type:** Regression

Purpose:

Examines the relationship between professional critic scores and IMDb audience ratings.

- Predictor: Meta_score
- Target: IMDB_Rating

Reported Results:

| Metric | Value |
|---|---|
| Intercept | 7.4281 |
| Regression Slope | 0.0065 |
| R-squared | 0.0799 |
| Adjusted R-squared | 0.0787 |
| p-value | 3.013 × 10⁻¹⁵ |
| In-sample RMSE | 0.2775 |

The model identifies a positive relationship between Meta_score and IMDb_Rating.

### 2. Random Forest Regression

**Type:** Regression

Purpose:

Predicts IMDb ratings using multiple movie attributes.

Features Used:

- Runtime
- Meta_score
- No_of_Votes
- Released_Year

Model Configuration:

- 300 decision trees
- 80:20 training and testing split

Reported Results:

| Metric | Value |
|---|---|
| Test RMSE | 0.2396 |
| Test MAE | 0.199 |
| Out-of-Bag Variance Explained | 49.83% |

Number of Votes was reported as the most important predictor in the model.

### 3. Logistic Regression

**Type:** Classification

Purpose:

Classifies movies into rating categories based on their characteristics.

Target Categories:

- High
- Below_8

Features Used:

- Runtime
- Meta_score
- No_of_Votes
- Released_Year

Reported Results:

| Metric | Value |
|---|---|
| Accuracy | 75.84% |
| Sensitivity | 83.72% |
| Specificity | 65.08% |

### 4. K-Nearest Neighbors (KNN)

**Type:** Similarity Analysis

Purpose:

Identifies movies with numerical characteristics similar to a selected movie.

The implementation uses Inception as the reference movie and compares selected numerical features using standardized Euclidean distance.

Features Used:

- IMDB_Rating
- Runtime
- Meta_score
- No_of_Votes

**Movies Identified as Similar to Inception:**

- Fight Club
- Forrest Gump
- The Matrix
- The Dark Knight
- Pulp Fiction

KNN was used for similarity discovery rather than classification, so accuracy was not calculated.

### 5. Naive Bayes

**Type:** Classification

Purpose:

Predicts the primary genre category of a movie using numerical attributes.

Selected Genre Categories:

- Action
- Biography
- Comedy
- Crime
- Drama

Features Used:

- Runtime
- IMDB_Rating
- Meta_score
- No_of_Votes
- Released_Year

Reported Result:

| Metric | Value |
|---|---|
| Accuracy | 41.53% |
| Correct Predictions | 49 |
| Testing Records | 118 |

### 6. Support Vector Machine (SVM)

**Type:** Classification

Purpose:

Classifies movies into gross revenue categories.

Target Categories:

- Low Gross
- High Gross

The classification target was created using the median gross revenue from the training dataset.

Features Used:

Movie attributes excluding Gross, which was used to create the target category.

Model Configuration:

- Radial kernel
- Cost parameter: 1
- 80:20 training and testing split

Reported Result:

| Metric | Value |
|---|---|
| Accuracy | 77.70% |
| Correct Predictions | 115 |
| Testing Records | 148 |

### 7. CART Decision Tree

**Type:** Classification

Purpose:

Classifies movies into IMDb rating categories using decision-based rules.

Target Categories:

- High
- Below_8

Features Used:

- Runtime
- Meta_score
- No_of_Votes
- Released_Year

Model Configuration:

- Maximum tree depth: 5
- Minimum split: 20
- Minimum bucket: 7
- Cross-validation: 10 folds
- Tree pruning applied

Reported Result:

| Metric | Value |
|---|---|
| Accuracy | 77.18% |
| Correct Predictions | 115 |
| Testing Records | 149 |

### 8. K-Means Clustering

**Type:** Unsupervised Learning

Purpose:

Groups movies into clusters based on similarities in selected numerical attributes.

Features Used:

- IMDB_Rating
- No_of_Votes
- Gross
- Meta_score

Preprocessing:

- Log transformation of No_of_Votes
- Log transformation of Gross
- Standardization of numerical variables

Model Configuration:

- Number of clusters: 3
- Multiple initializations: 25

Reported Cluster Sizes:

| Cluster | Movies |
|---|---:|
| Cluster 1 | 259 |
| Cluster 2 | 300 |
| Cluster 3 | 191 |

Reported Between-Cluster Variation: `46.9%`

### 9. Hierarchical Clustering

**Type:** Unsupervised Learning

Purpose:

Identifies hierarchical groups of movies based on their numerical characteristics.

Features Used:

- IMDB_Rating
- No_of_Votes
- Gross
- Meta_score

Methodology:

- Euclidean distance
- Ward.D2 linkage
- Standardized numerical features
- Dendrogram visualization
- Three clusters formed using the hierarchical structure

Reported Cluster Sizes:

| Cluster | Movies |
|---|---:|
| Cluster 1 | 301 |
| Cluster 2 | 249 |
| Cluster 3 | 200 |

---

## 📋 Machine Learning Summary

| Algorithm | Type | Purpose | Reported Result |
|---|---|---|---|
| Linear Regression | Regression | Examine critic scores and audience ratings | R² = 0.0799 |
| Random Forest | Regression | Predict IMDb ratings | RMSE = 0.2396 |
| Logistic Regression | Classification | Classify rating categories | 75.84% Accuracy |
| KNN | Similarity Analysis | Find movies similar to Inception | 5 similar movies |
| Naive Bayes | Classification | Predict primary genre | 41.53% Accuracy |
| SVM | Classification | Classify gross revenue categories | 77.70% Accuracy |
| CART | Classification | Classify IMDb rating categories | 77.18% Accuracy |
| K-Means | Clustering | Group movies into three clusters | 3 Clusters |
| Hierarchical Clustering | Clustering | Identify hierarchical movie groups | 3 Clusters |

## 🛠️ Technologies & Libraries

### Programming Language
- R Programming

### Development Environment
- RStudio

### Data Manipulation
- dplyr

### Data Visualization
- ggplot2

### Machine Learning
- randomForest
- e1071
- rpart

### Statistical Analysis
- Base R

 🔍 Key Findings

- The cleaned dataset contains 750 movies with 9 variables and no missing or duplicate records.
- IMDb ratings show a weak positive correlation with Meta_score.
- Movies with runtimes of 120 minutes or more had a higher average IMDb rating than shorter movies in the reported analysis.
- A statistically significant association was found between primary movie genre and certificate category.
- The reported ANOVA did not find a statistically significant difference in mean ratings across recorded genre combinations.
- Random Forest was used to predict IMDb ratings, with Number of Votes having the highest reported variable importance.
- SVM and CART achieved reported classification accuracies above 77%.
- KNN identified five movies with numerical characteristics similar to Inception.
- K-Means and Hierarchical Clustering grouped the movies into three clusters each.

 ⚠️ Limitations

- The analysis is restricted to the IMDb Top 1000 Movies dataset.
- Only 750 movie records remained in the cleaned dataset.
- The findings depend on the variables available in the dataset.
- Movie ratings and gross revenue may be influenced by factors not included in the analysis.
- Numerical attributes alone may not provide sufficient information for accurate genre classification.
- Statistical associations do not establish cause-and-effect relationships.
- Model performance may vary depending on data preparation, feature selection, and training/testing splits.

 🚀 Future Scope

- Include larger datasets containing more recent movie releases.
- Develop a movie recommendation system using similarity-based techniques.
- Apply Natural Language Processing to analyze movie descriptions and audience reviews.
- Explore additional machine learning algorithms for rating and gross revenue prediction.
- Develop interactive dashboards to present movie analysis results.
- Improve prediction models by incorporating additional movie attributes.

🎓 Learning Outcomes

Through this project, I gained practical experience in:

- R programming for data analytics.
- Data cleaning and preprocessing.
- Exploratory Data Analysis.
- Statistical

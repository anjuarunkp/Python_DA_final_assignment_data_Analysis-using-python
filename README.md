# Social Media Engagement Analytics Using Python

## Project Overview

This project focuses on analyzing social media engagement data using Python to understand user behaviour, content performance, and audience interaction patterns.

The analysis involves data cleaning, data transformation, exploratory data analysis (EDA), statistical analysis, and data visualization to generate meaningful insights that can help improve social media strategies and content performance.

## Project Objectives

- Analyze social media engagement across different post types and content categories.
- Identify the countries with the highest engagement rates.
- Understand the relationship between age and user engagement.
- Compare the performance of verified and unverified accounts.
- Analyze device usage and watch time.
- Identify posting trends based on impressions.
- Examine the relationship between sentiment and engagement.
- Generate actionable insights through data visualization.

## Dataset Description

The dataset contains 5,000 social media post records with 19 attributes covering user demographics, content characteristics, and engagement metrics.

- Dataset: social_media_engagement_5000.csv
- Total Records: 5,000
- Total Columns: 19
- Countries: 10
- Post Types: 4
- Time Period: 2022–2023

### Key Variables

| Variable | Description |
|----------|-------------|
| user_id | User identifier |
| age | Age of the user |
| gender | Gender of the user |
| country | Country associated with the user |
| post_id | Post identifier |
| post_type | Type of social media post |
| post_category | Content category |
| likes | Number of likes |
| comments | Number of comments |
| shares | Number of shares |
| watch_time_sec | Watch time in seconds |
| impression_count | Number of times a post was displayed |
| posted_at | Date of posting |
| follower_count | Number of followers |
| is_verified | Account verification status |
| device_type | Device used |
| sentiment | Sentiment associated with the post |
| hashtags | Hashtags used in the post |
| engagement_rate | Engagement relative to impressions |

## Tools and Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Plotly
- Jupyter Notebook
- Visual Studio Code

## Project Workflow

### 1. Data Import and Setup

- Imported the CSV dataset using Pandas.
- Examined dataset structure and data types.
- Converted posting dates into datetime format.
- Performed numerical operations using NumPy.

### 2. Data Cleaning and Preprocessing

- Identified missing values.
- Checked for duplicate records.
- Standardized categorical variables.
- Validated numerical values.
- Recovered missing engagement counts wherever possible.
- Handled incomplete records using appropriate estimation techniques.
- Cleaned sentiment labels.
- Extracted hashtags and calculated hashtag counts.
- Identified unusually high engagement rates.

### 3. Exploratory Data Analysis (EDA)

- Examined the dataset using head(), tail(), shape and info().
- Generated descriptive statistics.
- Analyzed categorical distributions.
- Identified unique values and frequency counts.
- Examined correlations between numerical variables.
- Compared engagement metrics across different categories.

### 4. Data Wrangling and Feature Engineering

Created additional features to support the analysis.

- Engagement Score
- Hashtag Count
- Engagement Rate Percentage
- Age Groups
- Day of the Week
- Log-transformed Likes

The engagement score was calculated using the following formula:

Engagement Score = Likes + Comments + Shares

Engagement Rate (%) = (Engagement Score / Impressions) × 100

### 5. Statistical Analysis

The following statistical measures were calculated for key engagement metrics:

- Mean
- Median
- Mode
- Minimum and Maximum
- Standard Deviation
- Variance
- Percentiles
- Skewness
- Kurtosis

### 6. Data Visualization

A total of 13 visualizations were created using Matplotlib, Seaborn and Plotly.

| Visualization | Purpose |
|---------------|---------|
| Scatter Plot | Relationship between likes and impressions |
| Line Chart | Daily engagement trends |
| Bar Chart | Number of posts by category |
| Pie Chart | Gender distribution |
| Histogram | Age distribution |
| Box Plot | Engagement rate distribution |
| Count Plot | Number of posts by post type |
| Bar Plot | Average likes by category |
| Violin Plot | Follower distribution across sentiment categories |
| Pair Plot | Relationships between numerical features |
| Heatmap | Correlation between numerical variables |
| Swarm Plot | Engagement across different devices |
| Interactive Bar Chart | Country-wise engagement comparison |

## Key Findings

### Content Performance

- Video posts recorded the highest average engagement rate.
- Food-related content recorded the highest average engagement rate among content categories.
- Educational content recorded the highest median engagement rate.
- Music-related posts received the highest average number of interactions.
- Brazil, Australia and France recorded the highest average engagement rates.

### User Behaviour

- Younger age groups showed slightly higher typical engagement compared with older age groups.
- No consistent relationship was observed between age and engagement.
- Verified accounts recorded higher average engagement rates, although verification did not guarantee better performance.

### Behavioural Insights

- Tuesday recorded the highest average number of impressions, with approximately 51,309 impressions per post.
- Mobile devices recorded the highest average watch time.
- Differences in watch time across devices were relatively small.

### Sentiment Analysis

- Negative posts recorded the highest average engagement rate.
- Positive, negative and neutral posts had similar median engagement rates.
- The findings suggest that sentiment alone does not determine audience engagement.

## Key Performance Indicators

| Metric | Result |
|--------|--------|
| Total Posts Analyzed | 5,000 |
| Total Countries | 10 |
| Average Post Engagement Rate | 96.44% |
| Median Engagement Rate | 25.39% |
| Overall Pooled Engagement Rate | 25.22% |
| Highest Average Engagement by Post Type | Video |
| Highest Average Engagement by Category | Food |
| Highest Average Engagement by Country | Brazil |
| Highest Average Watch Time | Mobile |
| Highest Average Impressions by Weekday | Tuesday |

## Data Quality Observations and Limitations

- The dataset contained 900 missing values across six columns.
- No exact duplicate records were identified.
- A total of 603 records had engagement rates exceeding 100%.
- Unusually high engagement rates influenced the overall average. Therefore, median and pooled engagement rates were also considered.
- The dataset contained posting dates without timestamps, limiting the analysis of the best time of day for posting.
- The analysis identifies associations and patterns without establishing causal relationships.

## Business Recommendations

- Experiment with video content to improve audience engagement.
- Explore educational, food and music-related content.
- Develop mobile-friendly content.
- Test posting strategies on Tuesdays to evaluate potential improvements in visibility.
- Consider audience demographics while planning content strategies.
- Evaluate content performance using multiple engagement metrics.
- Collect detailed posting timestamps for future analysis.
- Monitor data quality to improve the reliability of business insights.

## How to Run the Project

1. Download or clone this repository.
2. Install Python and the required libraries.
3. Keep the CSV dataset and Jupyter Notebook in the same directory.
4. Open the notebook using Jupyter Notebook, VS Code or Google Colab.
5. Execute all cells sequentially.

### Required Libraries

    pip install numpy pandas matplotlib seaborn plotly nbformat

## Skills Demonstrated

- Python Programming
- Data Cleaning and Preprocessing
- Data Manipulation
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Statistical Analysis
- Missing Value Treatment
- Correlation Analysis
- Data Visualization
- Interactive Visualization
- Analytical Thinking
- Business Insight Generation
- Data-Driven Decision Making

## Conclusion

This project demonstrates the application of Python for analyzing social media engagement data and extracting meaningful business insights. The analysis highlights how content type, content category, audience demographics, device usage and posting patterns are associated with audience engagement.

The findings can support businesses in understanding audience preferences, improving content planning and developing effective social media strategies.


Data Analytics | Python | SQL | Power BI | Data Visualization

GitHub: [anjuarunkp](https://github.com/anjuarunkp)

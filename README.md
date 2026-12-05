# NEXLEVR-Social-Media-Analytics
Social Media Performance Analysis and Insights using Excel and Power Query
Social Media Performance Analysis and Insights
![Social Media Analytics Dashboard]
(Social_Media_Dashboard.jpg)

Project Overview

This project analyses social media performance across Instagram, TikTok, X and YouTube Shorts over a three-month period (October–December 2024).

The objective was to transform raw social media data into meaningful business insights by examining engagement performance, content categories, monthly trends, viral-post rates and audience sentiment.

The project was completed as part of the NEXLEVR Intermediate Data Analyst Internship.

Business Problem

Organisations and marketing teams need to understand how their social media content performs across different platforms and topics.

This project addresses the need to:

- Measure overall social media performance.
- Compare engagement across platforms.
- Identify topics associated with stronger engagement.
- Examine monthly performance trends.
- Compare viral-post rates across platforms.
- Explore audience sentiment patterns.
- Present findings through an interactive dashboard.

Tools and Technologies

- Microsoft Excel
- Power Query
- PivotTables
- Excel Charts
- Excel Slicers

Dataset Overview

- Original dataset: 2,000 records.
- Analysis period: October–December 2024.
- Records after date filtering: 488.
- Final records after duplicate removal: 487.
- Number of columns: 15.
- Platforms: Instagram, TikTok, X and YouTube Shorts.

The dataset includes post information, content categories, views, likes, comments, shares, engagement rates, sentiment scores and viral classifications.

Data Cleaning and Preparation

The following procedures were performed using Power Query:

1. Filtered the dataset to October–December 2024.
2. Identified and removed one duplicate post ID.
3. Replaced missing values in content_type and language with "Unknown".
4. Corrected the post_datetime data type.
5. Checked numerical data types.
6. Standardised the is_viral field.
7. Applied Trim and Clean to relevant text columns.
8. Conducted validation checks to identify unusual engagement records.

Three unusual records where comments or shares exceeded views were retained and disclosed in the project report.

Key Performance Indicators

KPI| Result
Total Posts| 487
Total Views| 2,091,451,814
Total Likes| 5,865,801
Total Comments| 4,681,993
Total Shares| 721,000
Average Engagement Rate| 13.48%
Viral Posts| 343
Viral-Post Rate| 70.43%

Key Business Insights

1. Topic Performance

Politics recorded the highest average engagement rate at 16.72%, followed by Lifestyle at 14.17%. Education recorded the lowest at 12.02%.

Recommendation: Review successful posts in higher-engagement topics and test relevant approaches in lower-engagement categories.

2. Monthly Engagement Performance

November recorded the highest average engagement rate at 15.67%, compared with 11.72% in October and 12.75% in December.

Recommendation: Investigate the content characteristics and publishing patterns associated with November's stronger engagement.

3. Viral-Post Performance

YouTube Shorts recorded the highest viral-post rate at 74.79%, followed by X at 70.54%, Instagram at 68.67% and TikTok at 67.92%.

Recommendation: Study successful YouTube Shorts posts and test adaptable content approaches across other platforms.

4. Audience Sentiment

X recorded the highest positive average sentiment score (+0.105), while TikTok (-0.027) and YouTube Shorts (-0.024) recorded slightly negative averages.

Recommendation: Review audience feedback and recurring themes on platforms with negative average sentiment.

Dashboard Features

The interactive Excel dashboard includes:

- KPI summary cards.
- Platform engagement analysis.
- Content-type performance.
- Topic performance.
- Monthly engagement trends.
- Viral-post rate comparison.
- Sentiment analysis.
- Interactive slicers for Platform, Content Type and Topic.

Project Deliverables

- Excel analysis workbook.
- Interactive social media dashboard.
- Data cleaning and preparation process.
- Capstone project report.
- Business insights and recommendations.

Skills Demonstrated

- Data cleaning and transformation.
- Exploratory data analysis.
- KPI development.
- PivotTable analysis.
- Data visualisation.
- Dashboard development.
- Business insight generation.
- Analytical reporting.

Project Limitations

This analysis uses a public social media dataset and does not represent verified analytics from a named company's social media accounts. Three unusual records were retained after validation and should be considered when interpreting the results. Sentiment scores were analysed as supplied in the dataset.

Author

Moses Selzing

Aspiring Data Analyst | Excel | SQL | Power BI | Business Intelligence

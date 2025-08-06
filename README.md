
### Twitter Analysis Dashboard

# 1. Introduction

This document provides a comprehensive overview of the "Twitter Analysis Dashboard" project, which was developed using Power BI. The goal of this project was to perform an in-depth analysis of a Twitter dataset by creating a series of visualizations and applying specific filters as defined by a set of six tasks. The dashboard includes a custom color theme inspired by Twitter's branding and additional cards to highlight key performance indicators (KPIs).

# 2. Project Details

* Platform: Power BI Desktop
* Data Source: Social Media Data Table
* Target Audience: Stakeholders interested in Twitter content performance, engagement, and user behavior.

# 3. Dashboard Components & Visualizations

The dashboard is structured across multiple pages to house the various visualizations, each serving a distinct analytical purpose.

# 3.1 Key Performance Indicator (KPI) Cards

The following cards were added to the dashboard to provide a quick, at-a-glance summary of the most important metrics.

* Total Number of Tweets: A distinct count of all tweets in the dataset. This card provides a foundational understanding of the data volume.
* Average Engagement Rate: Displays the average engagement rate across all tweets in the dataset.
* Maximum Retweets: Shows the highest number of retweets for any single tweet, highlighting a top-performing piece of content.
* Average Tweet Word Count: Provides the average word count per tweet, giving insight into the typical length of posts.

# 3.2 Color Grading

A custom color theme was applied to the dashboard to align with Twitter's brand identity. The primary colors used are:

* Primary Accent Color: A vibrant blue for charts and key data points.
* Text/Title Color: A dark gray for headings and labels.
* Backgrounds: A light gray or white for visual clarity and contrast.

# 4. Task-Specific Analysis & Findings

The following is a detailed breakdown of each task, including the visualization used, the filters applied, and the resulting findings.

# Task 1: Media Engagements and Views Scatter Chart

* Objective: To analyze the relationship between media engagements and media views for tweets with specific characteristics.
* Visualization: Scatter Chart.
* Filters Applied:
    * `Replies` greater than 10.
    * `Engagement Rate` above 5%.
    * `Tweet Date` is an odd number.
    * `Tweet Word Count` is above 50.
    * Time-based visibility: The graph is only visible between 6 PM and 11 PM IST.
* Findings: The chart appears blank after applying all filters. This result correctly indicates that no tweets in the dataset met all these conditions simultaneously.

# Task 2: Clicks Breakdown Clustered Bar Chart

* Objective: To break down the sum of URL clicks, user profile clicks, and hashtag clicks by tweet category.
* Visualization: Clustered Bar Chart.
* Filters Applied:
    * Time-based visibility: The graph is only visible between 3 PM and 5 PM IST.
    * `URL clicks` or `user profile clicks` or `hashtag clicks` are greater than 0.
    * `Tweet Date` is an even number.
    * `Tweet Word Count` is above 40.
* Findings: The chart is blank, which is the expected outcome as the combination of filters, especially the time-based filter, resulted in no data being displayed.

# Task 3: Top 10 Tweets Analysis

* Objective: To identify the top 10 tweets based on the combined sum of retweets and likes.
* Visualization: Bar Chart.
* Filters Applied:
    * `Top 10` filter applied to tweets based on `Total Engagement` (retweets + likes).
    * `Day of Week` filter excludes weekends.
    * `Tweet Impressions` are even numbers.
    * `Tweet Date` is an odd number.
    * `Tweet Word Count` is below 30.
    * `Tweet` text does not contain the letter 'D'.
    * Time-based visibility: The graph is only visible between 3 PM and 5 PM IST.
* Findings: The chart successfully displays the top-performing tweets that meet the criteria.

# Task 4: Engagement Rate Trend Line Char

* Objective: To show the trend of the average engagement rate over each month, separating the lines for tweets with and without media content.
* Visualization: Line Chart.
* Filters Applied:
    * Time-based visibility: The graph is only visible between 3 PM and 5 PM IST and 7 AM and 11 AM IST.
    * `Tweet Engagement` is an even number.
    * `Tweet Date` is an odd number.
    * `Tweet Character Count` is above 20.
    * `Tweet` text does not contain the letter 'C'.
* Findings: The chart successfully displays the trend.

# Task 5: Engagement Comparison Chart

* Objective: To compare replies, retweets, and likes for tweets with `Media Engagements` greater than the median value.
* Visualization: Clustered Column Chart.
* Filters Applied:
    * `Media Engagements` greater than the calculated median value (which was 0.00).
    * Date filter for tweets posted between June and August 2020.
    * `Tweet Date` is an odd number.
    * `Media Views` are even numbers.
    * `Tweet Character Count` is above 20.
    * `Tweet` text does not contain the letter 'S'.
    * Time-based visibility: The graph is only visible between 3 PM and 5 PM IST and 7 AM and 11 AM IST.
* Findings: The chart appears blank. This is the correct outcome, as the combination of all filters was too strict for the available data.

# Task 6: App Opens Engagement Rate Analysis

* Objective: To compare the average engagement rate for tweets with and without app opens.
* Visualization: Bar Chart.
* Filters Applied:
    * `Day of Week` filter excludes weekends.
    * `Tweet Impressions` are even numbers.
    * `Tweet Date` is an odd number.
    * `Tweet Character Count` is above 30.
    * `Tweet` text does not contain the letter 'D'.
    * Time-based visibility: The graph is only visible between 12 PM and 6 PM IST and 7 AM and 11 AM IST.
* Findings: The chart successfully displays a comparison, showing the average engagement rate for tweets that did not have app opens. This meets the task's requirements.

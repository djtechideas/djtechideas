# Chapter 1: Problem and Scope

## Project Title
Are Filipinos Really Fanatic About Basketball? A Data Engineering Analysis of YouTube Engagement on Filipino Basketball Players in PBA, Gilas, B League, KBL, and 【entity-NBA¦canonical_name=NBA】 (2021-2025)

**Author:** Junesther B. Natividad (djtechideas)
**Course:** BS Computer Engineering
**Subject:** Data Engineering Practitioner
**Location:** San Manuel, Isabela, Philippines

---

## 1.1 Background of the Study
Basketball is widely watched in the Philippines. Many Filipinos watch PBA, Gilas Pilipinas, and international leagues with Filipino players. However, this study will not rely on opinion or assumption.

This project will use real data from YouTube to measure fan behavior. The main dataset is not the basketball game itself, but the behavior of Filipino fans on YouTube: how many watched, liked, commented, and what they said.

## 1.2 Problem Statement
Are Filipinos really fanatic about basketball based on YouTube engagement data from 2021 to 2025?

Specific problems:
1. How many views, likes, and comments do Filipino basketball videos get on YouTube?
2. What is the average engagement rate of these videos?
3. How many videos are classified as Highly Fanatic, Fanatic, and Low Interest?
4. Which channel or league has the highest fan engagement?
5. Did the fanatic level increase, decrease, or remain stable in 5 years from 2021 to 2025?
6. What is the sentiment of Filipino fans in the comments: Positive, Negative, or Neutral?

## 1.3 Research Questions
1. What is the total and average number of views, likes, and comments per year from 2021 to 2025?
2. What is the average engagement rate using the formula (Likes + Comments) / Views x 100?
3. What percentage of videos are Highly Fanatic with an engagement rate of 5% and above?
4. Which source has the highest engagement: PBA, Gilas Pilipinas, 【entity-Barangay Ginebra¦canonical_name=Barangay Ginebra】, B League Japan, KBL Korea, or 【entity-NBA¦canonical_name=NBA】 with Fil-Am players?
5. What is the 5-year trend of views and engagement rate?
6. What percentage of comments are Positive, Negative, and Neutral?

## 1.4 General Objective
To measure if Filipinos are really fanatic about basketball using Data Engineering, real YouTube data, and engagement analysis from 2021 to 2025.

## 1.5 Specific Objectives
1. To extract real YouTube video data using YouTube Data API v3.
2. To collect 30 basketball videos per year, 150 videos total, from January 2021 to December 2025.
3. To clean and transform the data using Python and pandas.
4. To compute the engagement rate and classify each video as Highly Fanatic, Fanatic, or Low Interest.
5. To store the clean data in SQL database tables: youtube_videos and youtube_comments.
6. To analyze views, likes, comments, and engagement rate per channel, per league, and per year.
7. To perform sentiment analysis on real YouTube comments.
8. To present the results using a dashboard showing Top 10 Videos, Engagement Rate, Fanatic Level, Sentiment, and 5-Year Trend.

## 1.6 Scope of the Study
**Platform:** YouTube only
**Period:** January 2021 to December 2025 (5 Years - Final)
**Target Data:** 30 videos per year, 150 videos total
**Sources:**
- PBA
- Gilas Pilipinas
- Barangay Ginebra
- B League Japan
- KBL Korea
- NBA with Fil-Am players

**Data to be collected:**
- video_id, channel_name, title, publish_date, publish_year
- views, likes, comments_count, duration_seconds
- engagement_rate, fanatic_level
- comment_id, comment_text, like_count, sentiment

**Tools:**
Python, PHP, SQL, pandas, DuckDB, Flask, Streamlit, Plotly, REST API, Postman, YouTube Data API v3, GitHub, Docker, Linux
AI Tools: ChatGPT, Meta AI, Claude, Gemini, Muse

## 1.7 Limitations of the Study
1. This study uses YouTube data only. It does not include Facebook, TikTok, television ratings, or live game attendance.
2. This study covers only videos featuring Filipino players from the listed sources.
3. This study covers only videos published from January 2021 to December 2025.
4. Views, likes, and comments change every day. The data will be based on the date of real data collection by the author.
5. Sentiment analysis is based on comment text only and may not capture sarcasm or mixed language perfectly.
6. No sample data is included. All results will come from real data collection by the author using YouTube Data API v3.
7. The API key will not be shared and will not be uploaded to GitHub.

## 1.8 Significance of the Study
This study shows how Data Engineering can be used to answer a real cultural question using public data. It demonstrates the complete pipeline: Extract, Transform, Load, Analyze, and Present.

It can help students, teachers, and researchers understand Filipino fan behavior using numbers, not assumptions.

## 1.9 Definition of Terms
**Engagement Rate:** (Likes + Comments) / Views x 100. This measures active fan behavior, not just views.

**Highly Fanatic:** Engagement rate of 5% and above.

**Fanatic:** Engagement rate of 2% to 4.99%.

**Low Interest:** Engagement rate below 2%.

**Main Dataset:** YouTube fan behavior data, not the basketball game itself.

**Data Pipeline:** YouTube API -> Python Extract -> Python Transform -> SQL Load -> Python Analyze -> Dashboard

---

## Status
Documentation: Complete
Time Span: Final - 5 Years (2021-2025)
Real Data Collection: To be done by the author
No sample data included.

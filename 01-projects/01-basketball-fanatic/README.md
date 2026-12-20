# 🏀 Project 01: Are Filipinos Really Basketball Fanatic?

## Title
Are Filipinos Really Fanatic About Basketball? A Data Engineering Analysis of YouTube Engagement on Filipino Basketball Players in PBA, Gilas, B League, KBL, and 【entity-NBA¦canonical_name=NBA】 (2021-2025)

**Submitted by:** Engr. Junesther B. Natividad (djtechideas)
**Course:** BS Computer Engineering
**Subject:** Data Engineering Practitioner
**Location:** San Manuel, Isabela, Philippines

---

## 1. Problem / Research Question
Are Filipinos really fanatic about basketball?

The answer will not be based on assumption. It will be based on real data from YouTube.

**My main dataset is not the basketball game itself, but the behavior of Filipino fans on YouTube** - how many watched, liked, commented, and what they said.

## 2. Scope
YouTube basketball videos featuring Filipino players from:
- PBA
- Gilas Pilipinas
- 【entity-Barangay Ginebra¦canonical_name=Barangay Ginebra】
- B League Japan
- KBL Korea
- 【entity-NBA¦canonical_name=NBA】 with Fil-Am players

**Period:** January 2021 to December 2025 (5 Years)
**Target:** 30 basketball videos per year, 150 videos total for real data collection

## 3. Data Pipeline
YouTube API -> Python (Extract) -> Python (Transform / Clean) -> SQL (Load / Store) -> Python (Analyze) -> Dashboard

<img width="1168" height="2064" alt="update-the-image" src="https://github.com/user-attachments/assets/73533fa8-11de-4308-94b7-16566f0fb452" />
*Figure 1: Data Pipeline - YouTube API to Streamlit Dashboard (2021-2025)*

## 4. Dataset Design

### Table 1: youtube_videos (Main Table)
This shows how fanatic the fans are in numbers.

| Column | Description |
| :--- | :--- |
| video_id | Unique ID of the video |
| channel_name | Channel that posted the video |
| title | Title of the video |
| publish_date | Date the video was published |
| publish_year | Year the video was published (2021-2025) |
| views | Number of views |
| likes | Number of likes |
| comments_count | Number of comments |
| duration_seconds | Length of the video in seconds |
| engagement_rate | Computed: (Likes + Comments) / Views x 100 |
| fanatic_level | Highly Fanatic / Fanatic / Low Interest |

### Table 2: youtube_comments (Supporting Table)
This shows the feelings and reactions of the fans.

| Column | Description |
| :--- | :--- |
| comment_id | Unique ID of the comment |
| video_id | Foreign key connected to youtube_videos |
| comment_text | Text of the comment |
| like_count | Number of likes on the comment |
| sentiment | Positive / Negative / Neutral |

## 5. Most Important Metric: Engagement Rate

Views alone may mean the viewer just passed by. If the viewer also liked and commented, that shows real fanatic behavior.

**Formula:**
Engagement Rate = (Likes + Comments) / Views x 100

**Interpretation:**
- 5% and above = Highly Fanatic
- 2% to 4.99% = Fanatic
- Below 2% = Low Interest

## 6. Step-by-Step Implementation

### Step 1: YouTube API Key
1. Go to Google Cloud Console
2. Create a New Project named Basketball Project
3. Enable YouTube Data API v3
4. In Credentials, create an API Key
5. Put the key in the Python code. Do not share it and do not upload it to GitHub.

### Step 2: Extract
File: `extract_youtube.py`
- Search YouTube videos using YouTube Data API v3
- Region: PH
- Filter videos published from January 2021 to December 2025
- Collect 30 videos per year, 150 videos total
- Save the result as `raw_videos.csv`

File: `get_stats.py`
- Get views, likes, and comments_count for each video_id
- Save the result as `final_videos.csv`

### Step 3: Transform / Clean
File: `transform.py`
- Remove duplicate video_id
- Remove videos with no views
- Format publish_date to YYYY-MM-DD
- Extract publish_year from publish_date
- Clean the title and remove emojis and special characters
- Compute engagement_rate
- Add fanatic_level label
- Save as `clean_basketball_data.csv`

### Step 4: Load to SQL
Database: `basketball_db`
Tables: `youtube_videos`, `youtube_comments`

File: `load_to_sql.py`
- Read the clean CSV file
- Insert the data into the SQL table
- Update views if the video_id already exists

### Step 5: Analysis Queries
- Total views and average views
- Top 10 most watched videos
- Channel with the highest average engagement_rate
- Count of Highly Fanatic / Fanatic / Low Interest videos
- Views per month
- Views and engagement_rate per year (2021, 2022, 2023, 2024, 2025)
- Fanatic level trend in 5 years: increasing, decreasing, or stable

### Step 6: Sentiment Analysis
File: `sentiment.py`
- Get real comments from the YouTube API
- Classify each comment as Positive, Negative, or Neutral
- Compute the percentage of Positive comments
- Compare sentiment per year from 2021 to 2025

## 7. How to Present
1. Show the Data Pipeline diagram
2. Show Python extracting live data from the YouTube API
3. Show the SQL database with real data
4. Show the Dashboard: Top 10 Videos, Engagement Rate, Fanatic Level, Sentiment, and 5-Year Trend

## 8. Expected Conclusion Format
Based on the real data to be collected:
- Average engagement_rate from 2021 to 2025
- Percentage of Highly Fanatic videos
- Percentage of Positive comments
- Most fanatic channel
- 5-year trend: Did fanatic level increase, decrease, or remain stable?

Only then can it be concluded if Filipinos are really fanatic about basketball.

## 9. Tools I Use
**Languages:** Python | PHP | SQL | Java | TypeScript
**Data:** pandas | DuckDB | Plotly | Streamlit
**Web & API:** Flask | REST API | Postman | YouTube Data API v3 | Open-Meteo API
**AI Tools:** ChatGPT | Meta AI | Claude | Gemini | Muse
**Others:** GitHub | Git | Docker | Linux

## 10. Status
Documentation: Complete
Time Span: Final - 5 Years (2021-2025)
Real Data Collection: To be done by the author
No sample data included.

## Author
Junesther B. Natividad (djtechideas)
San Manuel, Isabela, Philippines

---

## © Copyright

Copyright © 2026 Junesther B. Natividad (djtechideas). All Rights Reserved.

This project, including documentation, code, dataset design, and analysis, was created by the author for education and awareness. No part of this project may be copied, reproduced, or distributed without written permission from the author.

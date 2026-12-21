# Chapter 4: Data Dictionary

## Project Title
Are Filipinos Really Fanatic About Basketball? A Data Engineering Analysis of YouTube Engagement on Filipino Basketball Players in PBA, Gilas, B League, KBL, and 【entity-NBA¦canonical_name=NBA】 (2021-2025)

**Author:** Junesther B. Natividad (djtechideas)
**Database:** basketball_db
**Period:** January 2021 to December 2025 (5 Years - Final)
**Target:** 30 videos per year, 150 videos total

---

## 4.1 Overview
This data dictionary defines every table, column, data type, and meaning used in this project. It is the official reference for data collection, cleaning, SQL loading, analysis, and dashboard.

No sample data is included. All definitions are for real data collection by the author.

## 4.2 Table 1: youtube_videos
**Purpose:** Main table. Shows how fanatic Filipino fans are in numbers.
**Primary Key:** video_id
**One row =** One YouTube video

| No. | Column | Data Type | Required | Source | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | video_id | VARCHAR(50) | Yes | YouTube API | Unique ID of the video |
| 2 | channel_name | VARCHAR(100) | Yes | YouTube API | Channel that posted the video |
| 3 | league_source | VARCHAR(50) | Yes | Author classification | PBA, Gilas, 【entity-Ginebra¦canonical_name=Ginebra】, B League, KBL, or 【entity-NBA¦canonical_name=NBA】 |
| 4 | title | VARCHAR(500) | Yes | YouTube API, cleaned | Title of the video, emojis and special characters removed |
| 5 | publish_date | DATE | Yes | YouTube API | Date the video was published, format YYYY-MM-DD |
| 6 | publish_year | INT | Yes | Computed from publish_date | Year published, 2021 to 2025 only |
| 7 | views | BIGINT | Yes | YouTube API | Number of views on collected_date |
| 8 | likes | BIGINT | Yes | YouTube API | Number of likes on collected_date |
| 9 | comments_count | BIGINT | Yes | YouTube API | Number of comments on collected_date |
| 10 | duration_seconds | INT | No | YouTube API | Length of the video in seconds |
| 11 | engagement_rate | DECIMAL(5,2) | Yes | Computed | (Likes + Comments) / Views x 100 |
| 12 | fanatic_level | VARCHAR(50) | Yes | Computed | Highly Fanatic, Fanatic, or Low Interest |
| 13 | collected_date | DATE | Yes | Author | Date the author collected the real data |

### Allowed Values
**league_source:** PBA | Gilas Pilipinas | Barangay 【entity-Ginebra¦canonical_name=Ginebra】 | B League Japan | KBL Korea | 【entity-NBA¦canonical_name=NBA】

**publish_year:** 2021 | 2022 | 2023 | 2024 | 2025

**fanatic_level:** (**engagement_level:**)
- Highly Fanatic = engagement_rate 3.00 and above
- Fanatic = engagement_rate 1.50 to 2.99
- Moderate Interest = engagement_rate 0.80 to 1.49
- Low Interest = engagement_rate below 0.80

**fanatic_level (based on views):**

- Highly Fanatic = 1,000,000 views and above per video
- Fanatic = 500,000 to 999,999 views per video
- Moderate Interest = 100,000 to 499,999 views per video
- Low Interest = below 100,000 views per video

## 4.3 Table 2: youtube_comments
**Purpose:** Supporting table. Shows feelings and reactions of Filipino fans.
**Primary Key:** comment_id
**Foreign Key:** video_id references youtube_videos(video_id)
**One row =** One YouTube comment

| No. | Column | Data Type | Required | Source | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | comment_id | VARCHAR(100) | Yes | YouTube API | Unique ID of the comment |
| 2 | video_id | VARCHAR(50) | Yes | YouTube API | Video where the comment was posted |
| 3 | comment_text | TEXT | Yes | YouTube API | Text of the comment |
| 4 | like_count | INT | Yes | YouTube API | Number of likes on the comment |
| 5 | sentiment | VARCHAR(20) | Yes | Computed by sentiment.py | Positive, Negative, or Neutral |
| 6 | collected_date | DATE | Yes | Author | Date the author collected the real data |

### Allowed Values
**sentiment:** Positive | Negative | Neutral

## 4.4 Computed Columns

### engagement_rate
**Formula:** (likes + comments_count) / views x 100
**Data Type:** DECIMAL(5,2)
**Example of computation format only, not sample data:** If likes and comments are high compared to views, engagement_rate is high.
**Meaning:** Active fan behavior. Views alone may be passive, likes and comments show fanatic behavior.

### fanatic_level
**Based on:** engagement_rate
**Rule:**
- engagement_rate >= 5.00 = Highly Fanatic
- engagement_rate >= 2.00 and < 5.00 = Fanatic
- engagement_rate < 2.00 = Low Interest

### publish_year
**Formula:** YEAR(publish_date)
**Valid range:** 2021 to 2025 only. Videos outside this range must be removed during transform.

### sentiment
**Based on:** comment_text
**Output:** Positive, Negative, or Neutral
**Method:** Keyword-based classification in sentiment.py, to be updated after real data collection.

## 4.5 File Dictionary

| File | Stage | Description |
| :--- | :--- | :--- |
| raw_videos.csv | Extract | Direct search result from YouTube API |
| final_videos.csv | Extract Stats | Raw videos with views, likes, comments_count |
| clean_basketball_data.csv | Transform | Clean data with engagement_rate and fanatic_level |
| extract_youtube.py | Extract | Code to search videos 2021-2025 |
| get_stats.py | Extract Stats | Code to get views, likes, comments |
| transform.py | Transform | Code to clean and compute engagement |
| load_to_sql.py | Load | Code to insert clean data to SQL |
| sentiment.py | Analyze | Code to classify comment sentiment |
| sql/create_tables.sql | Load | SQL to create basketball_db and tables |
| sql/analysis_queries.sql | Analyze | SQL queries for results and dashboard |

## 4.6 Data Quality Rules
1. video_id must be unique, no duplicates.
2. views must be greater than 0.
3. publish_date must be between 2021-01-01 and 2025-12-31.
4. publish_year must match publish_date.
5. league_source must be from the allowed list only.
6. engagement_rate must be computed for all 150 videos.
7. fanatic_level must follow the classification rule.
8. Every comment video_id must exist in youtube_videos.
9. sentiment must be Positive, Negative, or Neutral only.
10. collected_date must be recorded because views, likes, and comments change daily.
11. API key must never be stored in the dataset or uploaded to GitHub.
12. No sample data. All rows must come from real collection.

## 4.7 Relationship
youtube_videos (1) -> (many) youtube_comments

One video can have many comments.
One comment belongs to only one video.
Connection column: video_id

---

## Status
Documentation: Complete
Time Span: Final - 5 Years (2021-2025)
Target: 150 Videos Total
Real Data Collection: To be done by the author
No sample data included.

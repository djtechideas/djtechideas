# Chapter 2: Dataset Design

## Project Title
Are Filipinos Really Fanatic About Basketball? A Data Engineering Analysis of YouTube Engagement on Filipino Basketball Players in PBA, Gilas, B League, KBL, and 【entity-NBA¦canonical_name=NBA】 (2021-2025)

**Author:** Junesther B. Natividad (djtechideas)

---

## 2.1 Main Dataset
The main dataset is not the basketball game itself. The main dataset is the behavior of Filipino fans on YouTube.

This includes:
- How many watched the video
- How many liked the video
- How many commented on the video
- What the fans said in the comments

This data will prove if Filipinos are really fanatic about basketball.

## 2.2 Data Source
**Source:** YouTube Data API v3
**Platform:** YouTube
**Region:** PH (Philippines)
**Period:** January 2021 to December 2025 (5 Years - Final)
**Target:** 30 videos per year, 150 videos total

**Video Sources:**
- PBA
- Gilas Pilipinas
- 【entity-Barangay Ginebra¦canonical_name=Barangay Ginebra】
- B League Japan
- KBL Korea
- 【entity-NBA¦canonical_name=NBA】 with Fil-Am players

**Inclusion Criteria:**
1. The video is about basketball.
2. The video features a Filipino player or a Philippine team.
3. The video was published from January 2021 to December 2025.
4. The video is publicly available on YouTube.

**Exclusion Criteria:**
1. Videos not related to basketball.
2. Videos with no Filipino player or Philippine team.
3. Videos published before 2021 or after 2025.
4. Private, deleted, or unavailable videos.
5. Duplicate video_id.

## 2.3 Dataset Structure
The dataset has 2 tables:

1. **youtube_videos** - Main Table
2. **youtube_comments** - Supporting Table

The two tables are connected by **video_id**.

## 2.4 Table 1: youtube_videos (Main Table)
This table shows how fanatic the fans are in numbers.

| Column | Data Type | Description |
| :--- | :--- | :--- |
| video_id | VARCHAR(50) | Unique ID of the video, Primary Key |
| channel_name | VARCHAR(100) | Channel that posted the video |
| league_source | VARCHAR(50) | PBA, Gilas, 【entity-Ginebra¦canonical_name=Ginebra】, B League, KBL, or NBA |
| title | VARCHAR(500) | Title of the video |
| publish_date | DATE | Date the video was published |
| publish_year | INT | Year the video was published, 2021 to 2025 |
| views | BIGINT | Number of views |
| likes | BIGINT | Number of likes |
| comments_count | BIGINT | Number of comments |
| duration_seconds | INT | Length of the video in seconds |
| engagement_rate | DECIMAL(5,2) | Computed: (Likes + Comments) / Views x 100 |
| fanatic_level | VARCHAR(50) | Highly Fanatic, Fanatic, or Low Interest |
| collected_date | DATE | Date the author collected the real data |

## 2.5 Table 2: youtube_comments (Supporting Table)
This table shows the feelings and reactions of the fans.

| Column | Data Type | Description |
| :--- | :--- | :--- |
| comment_id | VARCHAR(100) | Unique ID of the comment, Primary Key |
| video_id | VARCHAR(50) | Foreign Key connected to youtube_videos |
| comment_text | TEXT | Text of the comment |
| like_count | INT | Number of likes on the comment |
| sentiment | VARCHAR(20) | Positive, Negative, or Neutral |
| collected_date | DATE | Date the author collected the real data |

## 2.6 Most Important Column: engagement_rate
Views alone may mean the viewer just passed by. If the viewer also liked and commented, that shows real fanatic behavior.

**Formula:**
Engagement Rate = (Likes + Comments) / Views x 100

**Classification:**
- 5% and above = Highly Fanatic
- 2% to 4.99% = Fanatic
- Below 2% = Low Interest

## 2.7 Data Collection Plan Per Year

| Year | Target Videos |
| :--- | :--- |
| 2021 | 30 |
| 2022 | 30 |
| 2023 | 30 |
| 2024 | 30 |
| 2025 | 30 |
| **Total** | **150** |

This equal distribution per year is important to compare the 5-year trend fairly. It will show if fanatic level increased, decreased, or remained stable.

## 2.8 Raw, Clean, and Final Data

**Raw Data:**
- `raw_videos.csv` - Direct result from YouTube API search
- `final_videos.csv` - Raw videos with views, likes, and comments_count

**Clean Data:**
- `clean_basketball_data.csv` - No duplicates, clean title, correct date format, with engagement_rate and fanatic_level

**Final Data:**
- Stored in SQL database `basketball_db`
- Tables: `youtube_videos` and `youtube_comments`
- Used for analysis queries and dashboard

## 2.9 Data Quality Rules
1. No duplicate video_id.
2. No videos with zero views.
3. publish_date must be from 2021 to 2025 only.
4. publish_year must match publish_date.
5. Title must be cleaned: remove emojis and special characters for analysis.
6. engagement_rate must be computed for every video.
7. fanatic_level must be assigned for every video.
8. Every comment must have a valid video_id.
9. Sentiment must be Positive, Negative, or Neutral only.
10. No sample data. All data must come from real collection by the author.

## 2.10 Data Privacy and Ethics
1. Only public YouTube data will be collected.
2. No private user data will be collected.
3. The YouTube API key will not be shared and will not be uploaded to GitHub.
4. Comment text will be used for sentiment analysis for education and awareness only.

---

## Status
Documentation: Complete
Time Span: Final - 5 Years (2021-2025)
Target: 150 Videos Total
Real Data Collection: To be done by the author
No sample data included.

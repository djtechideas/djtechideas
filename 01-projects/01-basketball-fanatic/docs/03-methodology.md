# Chapter 3: Methodology

## Project Title
Are Filipinos Really Fanatic About Basketball? A Data Engineering Analysis of YouTube Engagement on Filipino Basketball Players in PBA, Gilas, B League, KBL, and 【entity-NBA¦canonical_name=NBA】 (2021-2025)

**Author:** Junesther B. Natividad (djtechideas)

---

## 3.1 Research Design
This project uses Data Engineering and descriptive analytics. Real data will be extracted from YouTube, transformed and cleaned using Python, loaded into SQL, analyzed using queries, and presented using a dashboard.

No sample data will be used. All results will come from real data collection by the author.

## 3.2 Data Pipeline
YouTube API -> Python (Extract) -> Python (Transform / Clean) -> SQL (Load / Store) -> Python (Analyze) -> Streamlit Dashboard

| Stage | Tool | Output |
| :--- | :--- | :--- |
| Extract | Python, YouTube Data API v3, REST API, Postman | raw_videos.csv |
| Extract Stats | Python, YouTube Data API v3 | final_videos.csv |
| Transform | Python, pandas | clean_basketball_data.csv |
| Load | SQL, Python | basketball_db |
| Analyze | SQL, Python, pandas, DuckDB | Analysis results |
| Present | Streamlit, Plotly, Flask | Dashboard |

*Figure 1: Data Pipeline - YouTube API to Streamlit Dashboard (2021-2025)*

## 3.3 Step 1: Get YouTube API Key
1. Go to Google Cloud Console.
2. Create a New Project named Basketball Project.
3. Enable YouTube Data API v3.
4. Go to Credentials and create an API Key.
5. Copy the API Key and put it in the Python code on the author's computer only.
6. Do not share the API Key. Do not upload the API Key to GitHub.
7. Add the API Key file to .gitignore.

## 3.4 Step 2: Extract Videos
File: `extract_youtube.py`

Process:
1. Connect to YouTube Data API v3 using the API Key.
2. Search for basketball videos featuring Filipino players.
3. Use regionCode PH.
4. Filter by publish date from January 2021 to December 2025.
5. Collect 30 videos per year, 150 videos total.
6. Sources: PBA, Gilas Pilipinas, 【entity-Barangay Ginebra¦canonical_name=Barangay Ginebra】, B League Japan, KBL Korea, 【entity-NBA¦canonical_name=NBA】 with Fil-Am players.
7. Save video_id, channel_name, league_source, title, and publish_date.
8. Save output as `raw_videos.csv`.

## 3.5 Step 3: Extract Video Statistics
File: `get_stats.py`

Process:
1. Read `raw_videos.csv`.
2. For each video_id, call YouTube Data API v3 videos endpoint.
3. Get views, likes, comments_count, and duration_seconds.
4. Merge statistics with the raw video data.
5. Save output as `final_videos.csv`.
6. Record collected_date, the date of real data collection.

Note: Views, likes, and comments change every day. Results are based on the collected_date.

## 3.6 Step 4: Transform and Clean Data
File: `transform.py`

Process:
1. Read `final_videos.csv`.
2. Remove duplicate video_id.
3. Remove videos with zero views.
4. Remove videos outside 2021 to 2025.
5. Format publish_date to YYYY-MM-DD.
6. Extract publish_year from publish_date.
7. Clean title: remove emojis and special characters.
8. Compute engagement_rate: (Likes + Comments) / Views x 100.
9. Classify fanatic_level:
   - 5% and above = Highly Fanatic
   - 2% to 4.99% = Fanatic
   - Below 2% = Low Interest
10. Save output as `clean_basketball_data.csv`.

## 3.7 Step 5: Load Data to SQL
Database: `basketball_db`
Tables: `youtube_videos`, `youtube_comments`

Files:
- `sql/create_tables.sql` - Create database and tables
- `load_to_sql.py` - Insert clean data into SQL

Process:
1. Create database basketball_db.
2. Create table youtube_videos with video_id as Primary Key.
3. Create table youtube_comments with comment_id as Primary Key and video_id as Foreign Key.
4. Read `clean_basketball_data.csv` using Python.
5. Insert each row into youtube_videos.
6. If video_id already exists, update views, likes, and comments_count.
7. Verify total rows loaded: target 150 videos.

## 3.8 Step 6: Extract and Analyze Comments
File: `sentiment.py`

Process:
1. For each video_id, get real comments using YouTube Data API v3.
2. Save comment_id, video_id, comment_text, and like_count.
3. Classify sentiment as Positive, Negative, or Neutral.
4. Save comments into youtube_comments table.
5. Compute percentage of Positive, Negative, and Neutral comments.
6. Compare sentiment per year from 2021 to 2025.

## 3.9 Step 7: Analysis
File: `sql/analysis_queries.sql`

Analysis to be performed after real data collection:
1. Total views and average views.
2. Top 10 most watched videos.
3. Channel with highest average engagement_rate.
4. League source with highest average engagement_rate.
5. Count of Highly Fanatic, Fanatic, and Low Interest videos.
6. Views per month.
7. Views and engagement_rate per year: 2021, 2022, 2023, 2024, 2025.
8. Five-year trend: increasing, decreasing, or stable.
9. Sentiment percentage per year.

## 3.10 Step 8: Dashboard and Presentation
Tools: Streamlit, Plotly, Flask

Dashboard will show:
1. Total videos collected: target 150
2. Total views, likes, and comments
3. Average engagement_rate
4. Top 10 most watched videos
5. Fanatic level distribution
6. Engagement by channel and league source
7. Five-year trend 2021 to 2025
8. Sentiment analysis result

Presentation flow:
1. Show Data Pipeline diagram.
2. Show Python extracting live data from YouTube API.
3. Show SQL database with real data.
4. Show dashboard and explain the conclusion.

## 3.11 Tools Used
**Languages:** Python, PHP, SQL, Java, TypeScript
**Data:** pandas, DuckDB, Plotly, Streamlit, Jupyter
**Web and API:** Flask, REST API, Postman, YouTube Data API v3, Open-Meteo API
**AI Tools:** ChatGPT, Meta AI, Claude, Gemini, Muse
**Others:** GitHub, Git, Docker, Linux

## 3.12 Update Plan After Real Data Collection
After the author collects real data, the following will be updated:
1. README.md - Add real results summary
2. docs/05-results.md - Add real findings, tables, and charts
3. docs/06-conclusion.md - Add final conclusion based on real data
4. Dashboard screenshots
5. Status changed from Documentation Complete to Real Data Collected

---

## Status
Documentation: Complete
Time Span: Final - 5 Years (2021-2025)
Target: 150 Videos Total
Real Data Collection: To be done by the author
No sample data included.

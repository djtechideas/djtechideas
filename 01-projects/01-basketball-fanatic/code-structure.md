# Code Structure

## Project
Are Filipinos Really Fanatic About Basketball? (2021-2025)

**Author:** Junesther B. Natividad (djtechideas)
© 2026 Junesther B. Natividad. All Rights Reserved.

---

## Notice
Full source code is kept private by the author and is not uploaded
to this public repository. This page shows the structure and process
only, for education and portfolio viewing.

## Files Kept Private by the Author

| File | Purpose | Input | Output |
| :--- | :--- | :--- | :--- |
| extract_youtube.py | Search videos per league and per year, 2021-2025 | YouTube Data API v3 | raw_videos.csv |
| get_stats.py | Get views, likes, comments_count | raw_videos.csv | final_videos.csv |
| transform.py | Clean data, compute engagement_rate and fanatic_level | final_videos.csv | clean_basketball_data.csv |
| load_to_sql.py | Load clean data to SQL database | clean_basketball_data.csv | basketball_db |
| sentiment.py | Classify comments as Positive, Negative, Neutral | YouTube comments | Sentiment result |
| sql/create_tables.sql | Create youtube_videos and youtube_comments tables | None | basketball_db |
| sql/analysis_queries.sql | Analysis for results and dashboard | basketball_db | Results |

## Process Flow
YouTube API -> Extract -> Get Statistics -> Transform / Clean ->
Load to SQL -> Analyze -> Streamlit Dashboard

## Private Data Not Uploaded
- YouTube API key
- SQL password
- raw_videos.csv
- final_videos.csv
- clean_basketball_data.csv
- Full Python source code

## Public Files in This Repository
- README.md
- docs/01-problem-and-scope.md
- docs/02-dataset-design.md
- docs/03-methodology.md
- docs/04-data-dictionary.md
- docs/05-results.md
- docs/06-conclusion.md
- code-structure.md

---
© 2026 Junesther B. Natividad (djtechideas). All Rights Reserved.

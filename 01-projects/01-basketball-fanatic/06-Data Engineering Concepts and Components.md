## Data Engineering Details

1. **Data Source:** YouTube Data API v3
   Example: Search results for "【entity-Kai Sotto¦canonical_name=Kai Sotto】 basketball highlights"

2. **Dataset:** 550 videos, 2021-2025
   Example: One row = one video, with title, channel, views, likes, comments

3. **Data Pipeline:** Batch ETL Pipeline
   Example: extract_youtube.py > get_stats.py > transform.py > sentiment.py > load_to_sql.py > app.py

4. **Data Lake:** Local file-based data lake
   Example: data/raw/ for original data, data/processed/ for cleaned data

5. **Raw Zone:** Original extracted data, unmodified
   Example: data/raw/youtube_videos.csv, data/raw/youtube_stats.csv

6. **Processed Zone:** Cleaned and transformed data
   Example: data/processed/basketball_videos_clean.csv

7. **Data Warehouse:** SQLite database
   Example: data/basketball.db, table name: basketball_videos

8. **Quantitative Data:** Numerical data
   Example: view_count = 1,050,877, like_count, comment_count, engagement_rate = 1.11

9. **Qualitative Data:** Text and categorical data
   Example: title, description, league = "B.League Japan", player = "Kai Sotto", sentiment_label = "Positive"

10. **Data Format:** JSON to CSV to SQLite
    Example: API returns JSON, saved as CSV, loaded into SQLite table

11. **Transformation:** Pandas data cleaning and merging
    Example: Merging videos and stats using video_id as key

12. **Feature Engineering:** New computed columns
    Example: engagement_rate = (like_count + comment_count) / view_count x 100

13. **Data Quality:** Duplicate removal and null handling
    Example: Removing duplicate video_id when a video appears in two player searches

14. **Analysis Type:** Descriptive Analytics
    Example: Total views per league, top players by views, views per year

15. **Sentiment Analysis:** Lexicon-based, rule-based
    Example: TextBlob reads title "【entity-Kai Sotto¦canonical_name=Kai Sotto】 AMAZING highlights" and labels it Positive

16. **Supervised Learning:** Not used
    Example: No labeled training data, no prediction model was trained

17. **Unsupervised Learning:** Not used
    Example: No clustering, no grouping algorithm was applied

18. **Classification:** Rule-based classification
    Example: 1,050,877 views per video = Highly Fanatic

19. **Visualization:** Streamlit, Plotly, Matplotlib
    Example: Bar chart of total views per league in the dashboard

20. **Orchestration:** Manual execution
    Example: Running each Python script one by one in the terminal, no Airflow yet

21. **Version Control:** Git and GitHub
    Example: Code and documentation pushed to GitHub repository

22. **Secrets Management:** Environment variables
    Example: YOUTUBE_API_KEY stored in .env, excluded in .gitignore

24. **Primary Key:** Unique identifier per record
    Example: video_id, no two videos have the same video_id

25. **Foreign Key / Join Key:** Column used to connect tables
    Example: video_id connects youtube_videos.csv and youtube_stats.csv

26. **Data Schema:** Structure of the dataset
    Example: video_id (text), title (text), view_count (integer), published_year (integer), engagement_rate (float)

27. **Data Types:** Text, integer, float, date
    Example: channel_title = text, like_count = integer, engagement_rate = 1.11 float, published_at = date

28. **Star Schema / Table Design:** Single fact table design
    Example: One main table basketball_videos containing all video metrics and attributes

29. **Fact Table:** Table containing measurable data
    Example: basketball_videos with view_count, like_count, comment_count

30. **Dimension Attributes:** Descriptive columns for grouping and filtering
    Example: league, player, channel_title, published_year, sentiment_label

31. **Measures / Metrics:** Computed numerical values for analysis
    Example: Total views = 577,982,197, average engagement rate = 1.11%

32. **Aggregation:** Summarizing data by group
    Example: SUM(view_count) GROUP BY league in SQL

33. **SQL Analysis:** Querying the warehouse for insights
    Example: SELECT league, SUM(view_count) FROM basketball_videos GROUP BY league ORDER BY SUM(view_count) DESC

34. **API Quota Management:** Limiting requests to avoid exceeding limits
    Example: 38 searches x 100 quota units = 3,800 units, below 10,000 daily limit

35. **Pagination / Result Limit:** Controlling number of records per request
    Example: maxResults = 20 videos per player search

36. **Idempotency:** Running the pipeline again produces the same result without duplicates
    Example: Duplicate video_id check using a seen set in extract_youtube.py

37. **Data Lineage:** Tracking where data came from and how it changed
    Example: YouTube API > raw CSV > clean CSV > sentiment CSV > SQLite > Streamlit dashboard

38. **Environment Management:** Separating configuration from code
    Example: API key in .env, dependencies listed in requirements.txt

39. **Reproducibility:** Others can run the project and get similar results
    Example: pip install -r requirements.txt, then run scripts in order

40. **Dashboard / BI Layer:** Presentation layer for end users
    Example: Streamlit app with League and Player filters, KPI cards, and charts

41. **Documentation:** Project explanation and results reporting
    Example: README.md, docs/README.md, ActualProjectResults.md on GitHub

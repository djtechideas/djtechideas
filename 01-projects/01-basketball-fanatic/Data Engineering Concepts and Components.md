23. **Primary Key:** Unique identifier per record
    Example: video_id, no two videos have the same video_id

24. **Foreign Key / Join Key:** Column used to connect tables
    Example: video_id connects youtube_videos.csv and youtube_stats.csv

25. **Data Schema:** Structure of the dataset
    Example: video_id (text), title (text), view_count (integer), published_year (integer), engagement_rate (float)

26. **Data Types:** Text, integer, float, date
    Example: channel_title = text, like_count = integer, engagement_rate = 1.11 float, published_at = date

27. **Star Schema / Table Design:** Single fact table design
    Example: One main table basketball_videos containing all video metrics and attributes

28. **Fact Table:** Table containing measurable data
    Example: basketball_videos with view_count, like_count, comment_count

29. **Dimension Attributes:** Descriptive columns for grouping and filtering
    Example: league, player, channel_title, published_year, sentiment_label

30. **Measures / Metrics:** Computed numerical values for analysis
    Example: Total views = 577,982,197, average engagement rate = 1.11%

31. **Aggregation:** Summarizing data by group
    Example: SUM(view_count) GROUP BY league in SQL

32. **SQL Analysis:** Querying the warehouse for insights
    Example: SELECT league, SUM(view_count) FROM basketball_videos GROUP BY league ORDER BY SUM(view_count) DESC

33. **API Quota Management:** Limiting requests to avoid exceeding limits
    Example: 38 searches x 100 quota units = 3,800 units, below 10,000 daily limit

34. **Pagination / Result Limit:** Controlling number of records per request
    Example: maxResults = 20 videos per player search

35. **Idempotency:** Running the pipeline again produces the same result without duplicates
    Example: Duplicate video_id check using a seen set in extract_youtube.py

36. **Data Lineage:** Tracking where data came from and how it changed
    Example: YouTube API > raw CSV > clean CSV > sentiment CSV > SQLite > Streamlit dashboard

37. **Environment Management:** Separating configuration from code
    Example: API key in .env, dependencies listed in requirements.txt

38. **Reproducibility:** Others can run the project and get similar results
    Example: pip install -r requirements.txt, then run scripts in order

39. **Dashboard / BI Layer:** Presentation layer for end users
    Example: Streamlit app with League and Player filters, KPI cards, and charts

40. **Documentation:** Project explanation and results reporting
    Example: README.md, docs/README.md, ActualProjectResults.md on GitHub

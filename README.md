# Spotify Music Analysis (Databricks)

**Course:** MADSC102 Unlocking the Power of Big Data, Final Exam

**Platform:** Databricks (Free Edition), PySpark, SQL, Databricks Dashboard

**Data source:** Kaggle "Spotify Music Dataset" (Option B, CSV)

## Project goal
Find out what separates popular songs from less popular ones, using Spotify audio features, genres and release years.

## Workflow
1. **Ingestion:** Uploaded two Kaggle CSV files (`high_popularity_spotify_data.csv`: 1,686 rows, `low_popularity_spotify_data.csv`: 3,145 rows) to a Databricks Volume and read them with PySpark.
2. **Cleaning and preparation (PySpark):**
   - added a `popularity_group` column (high/low) and combined both files with `unionByName` (4,831 rows)
   - kept 15 relevant columns and dropped technical IDs and links
   - converted data types safely with `try_cast`
   - trimmed text, created `release_year` and `duration_min`
   - removed malformed rows (for example, commas inside song titles shifted columns), missing values, impossible years and duplicate `track_id`s
   - result: **4,492 clean rows**
3. **Storage:** saved as the Delta table `workspace.default.spotify_clean`.
4. **SQL analysis:** three queries (genre ranking, popularity by decade, top artists).
5. **Notebook analysis:** schema, summary statistics, null check, genre and group comparisons, correlations with popularity.
6. **Dashboard:** Databricks dashboard with 3 charts and 2 filters (see `dashboard.png`).

## Key findings
- Electronic is the largest genre (561 songs) but has below-average popularity (51.9). Size does not mean popularity.
- Among genres with 50+ songs, R&B (76.2), gaming (67.4), punk (66.4) and rock (65.5) are the most popular.
- Popular songs are more danceable (0.652 vs 0.606), more energetic (0.663 vs 0.540) and happier (valence 0.527 vs 0.456).
- All correlations with popularity are weak (loudness 0.199, energy 0.178, acousticness -0.215), so no single audio feature explains popularity.
- Older decades show higher average popularity because the dataset contains only a few very popular old songs (sampling bias).

## Files
| File | Description |
|---|---|
| `spotify_analysis.ipynb` | Databricks notebook (ingestion, cleaning, SQL, exploration) |
| `high_popularity_spotify_data.csv`, `low_popularity_spotify_data.csv` | Raw Kaggle data |
| `dashboard.png` | Screenshot of the published dashboard |# spotify-databricks-project

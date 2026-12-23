# Movie Recommendation System

A movie recommender implementing **content-based (genre cosine similarity)**, a **popularity baseline with a minimum rating count threshold**, and **item-based collaborative filtering** using mean-centred user ratings.

**VirtualWorks AI & Machine Learning Internship — Task 4**

## Dataset
- **Source used:** VirtualWorks fictional practice dataset (`movies.csv` with **640 movies** and `ratings.csv` with **41,866 ratings** from **520 users**).
- **Schema compatibility:** Identical column structure to GroupLens **MovieLens `ml-latest-small`** (`movieId`, `title`, `genres` pipe-separated; `userId`, `movieId`, `rating`, `timestamp`). You can swap in `ml-latest-small` from [GroupLens](https://grouplens.org/datasets/movielens/) (crediting its licence) without changing the code.

## Files in This Repository
- `movie_recommender.ipynb` — Complete, executed notebook covering genre similarity, `recommend(title, n=5)`, popularity baseline, item-based collaborative filtering, and 3 test queries.
- `movies.csv`, `ratings.csv` — Practice dataset files.
- `outputs/rating_count_vs_mean.png` — Scatter plot illustrating why a minimum rating count threshold is necessary.
- `requirements.txt` — Python dependencies.

## Popularity Baseline & Why a Minimum Rating Count Matters
Without a minimum threshold, films with very few ratings dominate the top of the list (e.g., *Compass of Neelgiri 2 (2002)* with only 25 ratings and a 4.94 mean, or *The Burning Monsoon (2023)* with 38 ratings and a 4.75 mean). Setting **`MIN_RATINGS = 50`** removes low-sample outliers and surfaces consistently well-liked films such as *Pallavi and the Railway (2014)* (66 ratings, 4.705) and *Quiet Bazaars (2007)* (97 ratings, 4.634).

![Rating Count vs Mean Rating](outputs/rating_count_vs_mean.png)

## Example Comparison: Genre-Based vs Item-Based Collaborative Filtering
Tested with 3 popular films (including missing-title handling for `'Nonexistent Movie (2099)'`):
- **Input:** `The Iron Harbour (2008)` (`Sci-Fi|Adventure`)
  - *Genre-based:* Returns exact `Sci-Fi|Adventure` matches (cosine similarity `1.0`), such as *Ember of Sundarvan (1998)* and *The Iron Harbour 2 (2010)*.
  - *Item-based CF:* Discovers cross-genre taste neighbors from user rating patterns, such as *Burning Mirrors (2008)* (`0.461`), *Iron Fortresss (2010)* (`0.408`), and *Electric Orbits 2 (2018)* (`0.385`).
- **Input:** `The Secret Orbit (2025)` (`Action|Sci-Fi`)
  - *Genre-based:* Exact `Action|Sci-Fi` matches (`1.0`).
  - *Item-based CF:* *The Silent Frontier 2 (2007)* (`0.313`), *Signal of Kalindi (2007)* (`0.285`).

## The Cold-Start Problem
Collaborative filtering relies entirely on historical interaction data (ratings):
- **New user cold start:** A user who has not rated anything has no rating vector, so collaborative filtering cannot measure their taste.
- **New item cold start:** A brand-new movie with zero ratings cannot appear in the item-item similarity matrix.

**How to handle it:** Fall back to the **popularity baseline** (with minimum rating threshold) for brand-new users, and use **genre/content-based recommendations** for new movies until enough ratings accumulate.

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook movie_recommender.ipynb
```

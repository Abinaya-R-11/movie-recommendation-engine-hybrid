# Movie Recommendation System (Popularity, Content-Based, Collaborative & Hybrid)

This project implements five different recommendation strategies on the MovieLens 100K dataset to generate personalized and general movie suggestions.

## Project Overview
* Dataset: MovieLens 100K dataset (u.data and u.item) containing 100,000 ratings across 943 users and 1,682 movies.
* Data Preparation:
  * Merged rating records with movie titles and verified zero missing values.
  * Converted Unix timestamps into readable datetime formats for time-based filtering.
* Recommendation Engines Built:
  * Popularity-Based: Recommends top-rated movies with more than 50 user ratings (such as A Close Shave and Schindler's List).
  * Trending-Based: Filters recent interactions (post-January 1998) to surface trending titles.
  * Content-Based Filtering: Vectorizes movie titles using CountVectorizer (removing English stop words) and computes pairwise cosine similarity.
  * Item-Based Collaborative Filtering: Constructs a user-item rating matrix and calculates item-to-item cosine similarity across user rating patterns.
  * Hybrid Recommender: Combines top outputs from both Content-Based and Collaborative Filtering while removing duplicates.

## Tools Used
* Language: Python
* Libraries: Pandas, Scikit-Learn (CountVectorizer, cosine_similarity)

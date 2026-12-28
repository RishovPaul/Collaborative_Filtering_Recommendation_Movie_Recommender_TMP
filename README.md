# Collaborative_Filtering_Recommendation_Movie_Recommender_TMP
Movie recommender using collaborative filtering on 100,000 ratings from 943 users and 1,682 movies. Compares SVD, ALS and baseline models on hidden ratings. Sparse SVD gives the best top-10 list (Precision@10: 0.261), about twice as good as popular movies. Also finds similar movies and serves new users. Built with Python and Scikit-learn.
# Movie Recommender using Collaborative Filtering

A personalized movie recommendation system built on user ratings. It applies matrix factorization to a sparse user-movie matrix, compares several models on hidden ratings, and recommends movies to new users.

## Table of Contents

1. [Problem Definition](#problem-definition)
2. [Approach](#approach)
3. [Dataset](#dataset)
4. [Tech Stack](#tech-stack)
5. [Project Workflow](#project-workflow)
6. [Exploratory Analysis](#exploratory-analysis)
7. [User-Item Matrix](#user-item-matrix)
8. [Initial SVD Model](#initial-svd-model)
9. [Handling Sparsity](#handling-sparsity)
10. [Models and Quality Measures](#models-and-quality-measures)
11. [Model Selection and Results](#model-selection-and-results)
12. [Final Recommender](#final-recommender)
13. [Key Insights and Outcome](#key-insights-and-outcome)
14. [Business Recommendations](#business-recommendations)
15. [Limitations](#limitations)

## Problem Definition

Movie preferences span many genres and implicit tastes, so simple genre matching often fails to capture how users actually behave. The goal of this project is to build a collaborative filtering engine that uses matrix factorization with Singular Value Decomposition (SVD) to predict unobserved ratings and generate top-N movie recommendations for existing and new users.

## Approach

Collaborative filtering predicts a user's preferences from the preferences of other users, assuming that users who agreed in the past will agree in the future.

| Type | Idea |
| --- | --- |
| User-based | Find users similar to the target user and use their preferences |
| Item-based | Find items similar to those the target user has interacted with |

This project uses matrix factorization, which decomposes the user-movie matrix into a small number of hidden (latent) factors describing both users and movies.

## Dataset

The data is read from `Movie_Ratings.xlsx`, which contains three tables.

| Table | Columns | Content |
| --- | --- | --- |
| Movies | `Movie_ID`, `Movie_Title`, 18 genre indicators | 1,682 movies |
| Users | `User_ID`, `Age`, `Gender`, `Occupation` | User details |
| Ratings | `User_ID`, `Movie_ID`, `Rating` | 100,000 ratings from 943 users |

Ratings range from 1 to 5, with an average of 3.53. The ratings table has no missing values.

## Tech Stack

- Language: Python
- Data manipulation: pandas, NumPy
- Sparse matrices: SciPy (`csr_matrix`)
- Modeling: Scikit-learn (`TruncatedSVD`, `cosine_similarity`)
- Visualization: Matplotlib, Seaborn
- Environment: Jupyter Notebook / Google Colab

## Project Workflow

1. Import the dependencies.
2. Load the dataset and explore the data.
3. Build the user-item matrix.
4. Build the collaborative filtering model with SVD.
5. Handle the sparse matrix and compare models on hidden ratings.
6. Build the final recommender, explain its results and demonstrate it.
7. State business recommendations and limitations.

## Exploratory Analysis

- 93.7% of the user-movie matrix is empty.
- Ratings of 3 and 4 are the most common.
- A few movies receive many ratings, while 530 movies have fewer than 10.
- Drama and Comedy are the largest genres.

## User-Item Matrix

The ratings are pivoted into a matrix of 943 users (rows) by 1,682 movies (columns). In the initial model, movies a user has not rated are filled with 3.

## Initial SVD Model

`TruncatedSVD` is applied to the filled matrix with different numbers of components.

| Components | Explained variance | Observation |
| --- | --- | --- |
| 2 | 9.67% | Captures only a small part of the data |
| 500 | Curve approaches 100% | Used to study cumulative variance; 80% is reached at 208 components |
| 250 | 84.7% | Chosen for the initial recommender |

The 84.7% describes how well the filled matrix is rebuilt, where 93.7% of the values are the artificial rating 3. It does not measure recommendation accuracy.

A new user is tested with five ratings:

| Movie | Rating |
| --- | --- |
| The Usual Suspects (1995) | 5 |
| Mr. Holland's Opus (1995) | 3 |
| Batman Forever (1995) | 5 |
| The Shawshank Redemption (1994) | 5 |
| Ace Ventura: Pet Detective (1994) | 4 |

The predicted scores from this model are mostly very close to 3, so it separates movies only weakly. This motivates the improvements below.

## Handling Sparsity

A blank means that the user has not rated the movie, not that the user rated it 3. Only real ratings are therefore stored in a sparse matrix.

| Storage | Size |
| --- | --- |
| Full matrix | 12.7 MB |
| Sparse matrix | 1.2 MB |

The ratings are split randomly (seed 42):

| Split | Share | Purpose |
| --- | --- | --- |
| Training | 70% | Fit models while choosing settings |
| Validation | 10% | Choose the number of components |
| Test | 20% | Final comparison |

For the final comparison, models are trained on the training and validation data together (80%).

## Models and Quality Measures

| Model | Description |
| --- | --- |
| Overall average | Predicts the same average rating for everything |
| Baseline | Uses how generous each user is and how well each movie is rated |
| Filled with 3 SVD | The starting method, with blanks filled with 3 |
| Centred SVD | Applies SVD only to what the baseline cannot explain |
| ALS | Alternating Least Squares, which learns only from existing ratings |
| Sparse SVD | Applies SVD directly to the sparse matrix to rank movies |
| Most popular movies | Ranks movies by number of ratings |

| Measure | Meaning |
| --- | --- |
| RMSE | Average size of the rating error (lower is better) |
| Precision@10 | Share of the 10 recommendations that the user rated 4 or 5 in the hidden data |
| Recall@10 | Share of the user's hidden liked movies that appear in the top 10 |
| Catalogue coverage | Share of all movies that appear in at least one top 10 list |

## Model Selection and Results

### Choosing the number of components (validation data)

| Components | Filled with 3 (RMSE) | Centred SVD (RMSE) | Sparse SVD (Precision@10) |
| --- | --- | --- | --- |
| 5 | 1.103 | 0.936 | 0.105 |
| 10 | 1.094 | 0.935 | 0.116 |
| 20 | 1.102 | 0.938 | 0.119 |
| 50 | 1.140 | 0.943 | 0.096 |

Centred SVD works best with 10 components and Sparse SVD with 20.

### Final comparison (test data)

| Model | RMSE | Precision@10 | Recall@10 | Coverage |
| --- | --- | --- | --- | --- |
| Overall average | 1.133 | - | - | - |
| Baseline | 0.950 | 0.086 | 0.066 | 0.022 |
| Filled with 3, 250 components | 1.232 | 0.058 | 0.068 | 0.483 |
| Centred SVD, 10 components | 0.932 | 0.098 | 0.069 | 0.074 |
| ALS, 10 components | 0.925 | 0.097 | 0.069 | 0.139 |
| Sparse SVD, 20 components | - | 0.261 | 0.286 | 0.213 |
| Most popular movies | - | 0.132 | 0.136 | 0.029 |

Sparse SVD and the popularity model are used for ranking only, so RMSE does not apply to them.

## Final Recommender

The final model is Sparse SVD with 20 components, trained on all ratings. For each recommendation it shows a match score, the movie's average rating, the number of ratings and the closest movie the user rated. The match score is used for ranking and is not a star rating.

| Function | What it does |
| --- | --- |
| `recommend_new_user(liked, top_n=10)` | Recommends movies from a dictionary of movie IDs and ratings |
| `find_movie(word)` | Searches movie titles |
| `similar_movies(movie_id, top_n=5)` | Finds similar movies using cosine similarity of latent factors |
| `trending(top_n=10, m=50)` | Weighted top rated list for users with no ratings |

Example usage:

```python
recommend_new_user({50: 5, 172: 5, 181: 4})
similar_movies(50)
trending()
```

### Sample results

For the new user described above, the top five recommendations are:

| Movie | Match score | Average rating |
| --- | --- | --- |
| Schindler's List (1993) | 0.61 | 4.47 |
| Pulp Fiction (1994) | 0.53 | 4.06 |
| Dead Man Walking (1995) | 0.47 | 3.90 |
| Braveheart (1995) | 0.46 | 4.15 |
| Fargo (1996) | 0.44 | 4.16 |

A genre check shows that these recommendations lean strongly towards Drama.

Other demonstrations:

| Scenario | Result |
| --- | --- |
| Movies similar to Star Wars | Return of the Jedi (0.97), The Empire Strikes Back (0.68) |
| Science fiction fan | The Godfather, Men in Black, Raiders of the Lost Ark |
| User with no ratings | Schindler's List, The Shawshank Redemption, Casablanca |

## Key Insights and Outcome

Outcome: a recommender that gives personalized suggestions to new users, finds similar movies, and offers a top rated list when no ratings are available.

Insights:

- Sparse SVD gives the best top 10 list (0.261), about twice as good as recommending popular movies and 4.5 times the starting model.
- ALS predicts ratings best (RMSE 0.925).
- Filling blanks with 3 and using 250 components has a higher rating error than the overall average.
- Explaining more variance does not mean better recommendations.
- The best model depends on the goal: ranking movies or predicting star ratings.

## Business Recommendations

| Situation | What to use | Why |
| --- | --- | --- |
| New user with no ratings | Weighted top rated list | No personal history is available yet |
| New user with a few ratings | Sparse SVD recommender | Gives personal suggestions immediately |
| Movie page | Similar movies | Helps the user find the next title |
| Showing an expected star rating | ALS | Lowest rating error |
| New movie with no ratings | Genre based matching (future work) | Rating based methods cannot recommend it |

## Limitations

- Recommendations favour popular movies and some genres. A real system could mix in other genres for variety.
- The test hides random ratings, not future ratings, because no dates are used.
- Offline scores should be confirmed with real user feedback.

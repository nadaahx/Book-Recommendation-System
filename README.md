# 📚 Multi-Stage Book Recommendation System

This project implements a comprehensive recommendation engine developed as part of a professional AI portfolio. It demonstrates a progression from basic similarity calculations to a hybrid system capable of handling "cold-start" scenarios by combining content-based filtering, popularity metrics, and personalized user profiling.

---

## 📖 Project Overview

The system analyzes a dataset of over **11,000 books** through three distinct architectural stages:

### 1. Simple Content-Based Filtering

- **Mechanism**: Utilizes `StandardScaler` for numerical features like page counts and ratings, alongside `OneHotEncoder` for categorical data such as authors and language codes.
- **Similarity Metric**: Employs **Cosine Similarity** to identify books with the most similar metadata.
- **Primary Use Case**: Finding books strictly similar in style or length to a specific title.

### 2. Hybrid Similarity-Popularity Engine

- **Mechanism**: Integrates content similarity with "Quality & Popularity" signals to refine results.
- **Scoring Formula**: *(formula not shown in original text — commonly implemented as weighted combination of normalized similarity and popularity score)*
- **Primary Use Case**: Ensuring recommendations are both relevant **and** highly regarded by the community.

### 3. Personalized Profile Aggregation

- **Mechanism**: Constructs a "User Profile" by averaging the feature vectors of all books a user has previously liked.
- **Cold-Start Handling**: If no user history exists, the system automatically falls back to recommending the most popular high-rated books.
- **Primary Use Case**: Real-world applications where recommendations need to evolve with user preferences.

---

## 🛠️ Technical Stack

- **Language**: Python
- **Data Manipulation**: `pandas`, `numpy`
- **Machine Learning**: `scikit-learn` (`StandardScaler`, `OneHotEncoder`, `MinMaxScaler`, `Cosine Similarity`)
- **Visualization**: `matplotlib`

---

## 📊 Dataset Highlights

The engine processes a `books.csv` dataset with the following characteristics:

- **Initial Size**: 11,123 entries
- **Data Cleaning**:
  - Renaming malformed columns
  - Handling missing values
  - Filtering out "NOT A BOOK" entries to maintain high recommendation quality
- **Feature Engineering**: Includes a custom `popularity_score` derived by aggregating `ratings_count` and `text_reviews_count`

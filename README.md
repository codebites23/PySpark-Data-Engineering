# Book Recommendation System (PySpark Data Engineering Project)

## Overview

This project implements a **Book Recommendation System** using **PySpark** for distributed data processing and machine learning. It is designed as a **data engineering solution** to efficiently process large-scale datasets, compute book similarities, predict user ratings, and generate personalized recommendations.

---

## Features

* **Data Preprocessing**: Cleans and transforms raw datasets, handles duplicates, null values, and filters ratings.
* **Sampling**: Extracts representative subsets of data for efficient computation while preserving diversity in books and users.
* **Feature Extraction**: Computes book features based on user rating patterns.
* **Similarity Calculation**: Uses **Pearson Correlation Coefficient** to measure similarity between books.
* **Rating Prediction**: Predicts user ratings using collaborative filtering techniques with bias adjustments.
* **Model Evaluation**: Calculates **Root Mean Squared Error (RMSE)** to evaluate prediction accuracy.
* **Recommendation Generation**: Provides personalized book recommendations for users.
* **Evaluation File Completion**: Fills missing ratings in evaluation files with predicted scores.

---

## Technologies Used

* **PySpark**: Distributed data processing and machine learning.
* **Python**: Programming language for data engineering workflows.
* **Pandas & Numpy**: Data manipulation and numerical computation.
* **Matplotlib & Seaborn**: Data visualization.
* **NetworkX**: Graph-based analysis.

---

## Dataset

The project uses a dataset of book ratings. Each record contains:

* `user_id`: Unique identifier for the user.
* `book_id`: Unique identifier for the book.
* `rating`: User rating (1 to 5).
* `timestamp`: Time of the rating.

---

## Installation

1. Install Python dependencies:

   ```bash
   pip install pyspark findspark pandas matplotlib seaborn networkx nltk wordcloud
   ```
2. Ensure **Java 8** is installed for PySpark:

   ```bash
   sudo apt install openjdk-8-jdk-headless
   ```

---

## Usage

1. **Data Preprocessing**: Load and clean the dataset, rename columns, and filter ratings.
2. **Sampling**: Extract top books and users for efficient processing.
3. **Feature Extraction**: Compute features and hash values for books.
4. **Similarity Calculation**: Compute book-to-book similarity using Pearson correlation.
5. **Rating Prediction**: Predict ratings for users using collaborative filtering with bias.
6. **Model Evaluation**: Calculate RMSE to measure accuracy.
7. **Recommendation Generation**: Generate personalized book recommendations.
8. **Evaluation File Completion**: Fill missing ratings in evaluation datasets.

---

## Results

* **RMSE**: Achieved **0.863**, indicating strong prediction accuracy.
* **Recommendations**: Personalized book recommendations are generated efficiently for users.

---

## Future Improvements

* **Weight Normalization**: Improve similarity calculations by normalizing weights.
* **Regularization**: Reduce overfitting in bias calculations.
* **Scalability**: Optimize for larger datasets and high-throughput pipelines.

---

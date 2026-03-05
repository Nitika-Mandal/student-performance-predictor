# Student Performance Predictor (Linear Regression)

## Overview

This project builds a machine learning model to predict student performance based on study behavior.
Using a dataset from Kaggle, the model analyzes how factors like weekly self-study hours affect the final score.

The goal of this project is to demonstrate a complete machine learning workflow including:

* Data exploration
* Feature selection
* Model training
* Model evaluation
* Prediction for new inputs



## Dataset

Source: Kaggle Student Performance Dataset

Columns in the dataset:

* student_id
* weekly_self_study_hours
* attendance_percentage
* class_participation
* total_score
* grade



## Exploratory Data Analysis

Correlation analysis showed that **weekly_self_study_hours** had the strongest relationship with total score.

Correlation with `total_score`:

 Feature                      Correlation 
 weekly_self_study_hours      ~0.81       
 class_participation          ~0         
 attendance_percentage        ~0         

This indicates that study hours are the most influential factor in predicting student performance in this dataset.


## Model

The project uses **Linear Regression** from `scikit-learn`.

Final model equation:

Predicted Score = **1.82 × weekly_self_study_hours + 56.95**


## Model Performance

Evaluation metrics:

* **Mean Absolute Error (MAE):** ~7.16
* **R² Score:** ~0.66

This means the model explains approximately **66% of the variation in student scores**.



## Visualization

A scatter plot was created to visualize the relationship between study hours and total score.

This confirms a strong positive linear relationship between study hours and student performance.



## Example Prediction

The model can predict the score of a new student.

Example:

Weekly study hours: **15**
Predicted total score: **~84**



## Project Structure


student-performance-predictor

data/                # Dataset (not uploaded to GitHub)
notebooks/           # Jupyter notebook for analysis and modeling
src/                 # Saved trained model
README.md
requirements.txt




## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* Jupyter Notebook



## Future Improvements

Possible improvements for the project include:

* Adding more predictive features
* Comparing different models (Random Forest, Decision Trees)
* Building a small web application for predictions
* Expanding dataset size for better generalization



## Author

Created as part of learning machine learning and building practical AI projects.

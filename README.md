# Workout Recommendation and Caloric Burn Prediction

CSE437 Course Project - BRAC University

A deep learning system that predicts calories burned during exercise
and recommends personalized workouts based on user profile.

## What It Does

- Predicts caloric expenditure based on age, weight, height,
  heart rate, exercise type, and intensity
- Recommends top exercises ranked by predicted calorie burn
  for a given user profile

## Model

- Architecture: Multi-Layer Perceptron (MLP) - 128 -> 64 -> 32 neurons
- Activation: ReLU with Dropout (0.2) for regularization
- Optimizer: Adam | Loss: MSE | Metric: MAE
- Early stopping with patience of 10 epochs

## Tech Stack

Python · TensorFlow/Keras · scikit-learn · Pandas · NumPy · Matplotlib

## Project Structure

- notebook/ - Jupyter notebook (built on Google Colab)
- data/ - Raw exercise dataset
- results/ - Output metrics and plots

## How to Run

1. Clone the repo
2. Upload notebook to Google Colab
3. Place exercise_dataset.csv in your Google Drive
   under MyDrive/dataset/PersonalisedWorkout/
4. Run all cells in order

## Dataset

Exercise records with features: age, gender, height, weight,
heart rate, BMI, exercise type, duration, intensity,
weather conditions, and calories burned.

## Authors

Zahidul Islam Khan - BRAC University
Nayem Bin Omar - BRAC University

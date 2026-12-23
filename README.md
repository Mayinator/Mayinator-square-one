# Mayinator-Square-One
This repository contains the files that were to be submitted for the Square One Task by IITG.ai club. 
# Square One Recruitment Task 1 - Chess Player Elo Prediction
# Candidate Information
**Name:** Mayank Hegde

**Roll Number:** 260121029

## Project Description
This project predicts the Elo ratings of both White and Black players from a chess game, using the moves played, the result, the time control and other game details. The idea is that stronger and weaker players leave different patterns in how they play.

## Exploratory Data Analysis
We first checked the data for wrong data types, missing values, duplicate games, inconsistent text and unusual ratings. We also plotted how ratings are spread and how they relate to each other, game length and time control.

## Data Cleaning
Duplicate games were merged, and results and time controls were converted to consistent formats. Invalid and likely default ratings were removed. The number of moves and some game results were reconstructed from the moves themselves.

## Feature Engineering
Each game was replayed move by move to capture opening play, captures, checks, blunders, castling, piece activity and material balance, including separate features for the opening, middlegame and endgame. We also used TF-IDF to learn common move patterns. No chess engine was used.

## Model Selection
The training data was split into 80% for training and 20% for validation. We compared Ridge, Extra Trees, HistGradientBoosting, LightGBM, XGBoost, CatBoost and a BiGRU neural network that reads the move sequence.

## Final Model
The final prediction is a weighted blend of the models that performed best together on the 20% validation data. After choosing them, we retrained these models on the full cleaned training data (the original 80% plus the 20% validation part), so they could learn from every available game. The retrained models were then used to create the submission file.

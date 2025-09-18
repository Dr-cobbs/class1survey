# Class 1 Survey Data Analysis

## Project Description
This repository contains the Class 1 survey dataset and the R Markdown used to analyze it.  
Goal: The project is part of an exercise to practice loading data, simple cleaning, and producing a basic summary/plot in R markdown, and document the work on GitHub.

## Files Included
- `class1_survey.csv` – survey dataset (58 rows × 27 columns)
- `class_1_survey_lab_work.Rmd` – annotated R Markdown with the analysis
- `README.md` – this description

## What the Code Does
- Reads the dataset with `readr::read_csv()`
- (Light) cleaning: standardizes column names and recodes the chronotype variable
- Creates table 1 for **Lark / Owl / Hummingbird**
- Produces a bar plot of chronotype distribution

## How to Run
1. Download/clone this repository to your computer
2. Open `class_1_survey_lab_work.Rmd` in RStudio
3. Ensure the working directory is the repository folder (RStudio projects handle this automatically)
4. Click **Run All** (or knit)

## Author
- Name: Michael Kudom-Agyemang  
- Course: Advanced Data Analysis  
- Date: September 17, 2025

# SmartTrack – Student Career Track Recommendation

## Overview
SmartTrack is a machine learning-based approach designed to recommend suitable technical career tracks for students based on their skills and knowledge.

## Dataset
- Synthetic dataset containing 10,000 records initially.
- 31 columns.
- 9,900 records after removing duplicates.
- 10 technical tracks.

## Methodology
The workflow includes:
- Data cleaning and preprocessing.
- Handling missing values and outliers.
- Feature scaling and categorical encoding.
- Training and evaluating multiple machine learning models.

## Models
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- Naive Bayes

## Results

| Model | Accuracy |
|---|---:|
| Logistic Regression | 35.05% |
| SVM | 32.88% |
| Naive Bayes | 31.36% |
| Random Forest | 30.05% |
| KNN | 25.10% |
| Decision Tree | 16.46% |

- Top-1 Accuracy: 35.05%
- Top-3 Accuracy: 66.87%

## How to Run
1. Clone the repository.
2. Install the required libraries:
   `pip install -r requirements.txt`
3. Open the Jupyter Notebook.
4. Run all cells.

## Limitations
The study uses a synthetic dataset. Further evaluation using real-world student data is needed.

## Authors
- Shorouq Medhat Elmahallawy
- Samar Hamam Mohamed

Artificial Intelligence Department  
Faculty of Computers and Information, Mansoura University

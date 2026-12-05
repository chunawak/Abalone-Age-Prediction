# Abalone Age Prediction Using Machine Learning

**Course:** INFO40975 – Artificial Intelligence  
**Project:** Final Research Project – Project 3  
**Author:** Akshata Chunawala

## Abstract

Determining the age of abalone traditionally requires counting its shell rings, which can be a time-consuming process. This project applies machine learning algorithms to predict abalone age based on its physical characteristics. The dataset was obtained from the UCI Machine Learning Repository and contained 4,177 records. PyCaret was used to compare 24 regression models, perform hyperparameter tuning, and evaluate model performance. The results showed that Gradient Boosting Regressor performed the best, achieving a cross-validation R² score of 0.5527. On the test dataset, the model achieved an R² score of 0.5146, MAE of 1.5399 years, and RMSE of 2.1894 years. Feature importance analysis revealed that shell weight was the most significant feature in predicting age. Overall, the results demonstrate that machine learning can estimate abalone age using physical measurements, although there is still room for improvement.

## Dataset

Source: UCI Machine Learning Repository
Original records: 4,177
Records after cleaning: 4,175
Input features: 8
Target variable: Age (Rings + 1.5)

Dataset link: https://archive.ics.uci.edu/dataset/1/abalone

## Technologies Used
Python
Google Colab
PyCaret
Pandas
NumPy
Matplotlib
Scikit-learn
Joblib

## Final Model

Gradient Boosting Regressor

## Experimental Results

| Performance Metric | Test Result |

| R² | 0.5146 |
| MAE | 1.5399 |
| MSE | 4.7934 |
| RMSE | 2.1894 |

## Key Findings

Gradient Boosting performed best among 24 regression models.
Hyperparameter tuning did not improve the original model's performance.
Shell weight was the most important feature for age prediction.
The average absolute prediction error was approximately 1.54 years.

## Video Presentation

https://youtu.be/wzK6llLusg8

## Conclusion

This project demonstrates how machine learning can be used to estimate abalone age using physical measurements. PyCaret simplified the process of comparing, training, and evaluating regression models.

## License

This project is licensed under the MIT License.

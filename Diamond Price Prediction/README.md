# Diamond Price Prediction

## 📌 Project Description
This project aims to predict the price of diamonds based on their physical characteristics (such as carat, cut, color, clarity, depth, table, and dimensions x, y, z). By leveraging various machine learning regression models, this project demonstrates the end-to-end process of data preprocessing, model training, and evaluation to find the most accurate model for price estimation.

## 🛠️ Tech Stack & Skills
- **Programming Language**: Python
- **Libraries**: Pandas, Scikit-learn, XGBoost
- **Machine Learning Models**: 
  - Linear Regression
  - Decision Tree Regressor
  - Random Forest Regressor
  - K-Nearest Neighbors (KNN) Regressor
  - XGBoost Regressor
  - Ridge Regression
- **Data Processing Techniques**: Handling Anomalous Data (dropping 0 dimensions), Label Encoding, Feature Scaling (StandardScaler)

## 📊 Results
The models were evaluated using multiple metrics including Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE), and R² Score.

| Model | MAE | MSE | RMSE | R² Score |
|-------|-----|-----|------|----------|
| **Random Forest** | 264.9220 | 272603.15 | 522.1141 | **0.9827** |
| XGBoost | 275.9199 | 290818.63 | 539.2760 | 0.9815 |
| Decision Tree | 354.2690 | 535477.94 | 731.7636 | 0.9660 |
| KNeighbors | 405.4477 | 638317.12 | 798.9475 | 0.9594 |
| Linear Regression| 848.4154 | 1762425.25| 1327.5637| 0.8880 |
| Ridge | 848.5121 | 1762149.56| 1327.4598| 0.8880 |

## 💡 Key Insights & Recommendations
- **Best Model**: The **Random Forest Regressor** proved to be the most accurate model for this dataset, explaining roughly 98.27% of the variance in diamond prices. XGBoost also performed exceptionally well, closely following Random Forest.
- **Data Quality**: The dataset contained anomalies where physical dimensions (x, y, z) were exactly 0. Identifying and removing these instances was a critical data cleaning step.
- **Recommendation**: For production or practical use, the Random Forest model (or XGBoost) is highly recommended due to its superior accuracy and robustness on this dataset. 

## ⚠️ Limitations & Future Improvements
- **Limitations**: 
  - The project utilizes `LabelEncoder` for categorical variables (`cut`, `color`, `clarity`). While often acceptable for tree-based models, this can introduce unintended ordinal relationships that may negatively impact linear models (like Linear Regression and Ridge).
  - The models were trained using their default hyperparameters without further optimization.
- **Future Improvements**:
  - **Hyperparameter Tuning**: Implement `GridSearchCV` or `RandomizedSearchCV` to fine-tune the parameters of the top-performing models (Random Forest and XGBoost) to squeeze out even more accuracy.
  - **Feature Engineering**: Create new meaningful features, such as the `volume` (x * y * z) of the diamond, which might have a stronger correlation with the price than individual dimensions.
  - **Categorical Encoding**: Experiment with One-Hot Encoding for categorical variables to evaluate if it improves the performance, particularly for non-tree-based algorithms.

## 🔗 Full Repository Link
[Insert your GitHub Repository Link here]

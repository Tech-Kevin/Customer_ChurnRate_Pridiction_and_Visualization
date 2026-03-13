# Customer Churn Rate Prediction Project

## 📊 Project Overview

This project focuses on predicting customer churn using machine learning techniques. The analysis involves a comprehensive dataset of 64,000 customer records with various features to determine the likelihood of customer conversion (churn).

## 🎯 Objective

The primary goal is to build a predictive model that can identify customers who are likely to churn, enabling businesses to implement targeted retention strategies and reduce customer loss.

## 📁 Dataset Information

### Dataset Size
- **Total Records**: 64,000 entries
- **Features**: 9 columns
- **Memory Usage**: 4.4+ MB

### Features Description

| Feature | Type | Description |
|---------|------|-------------|
| recency | int64 | Recency of customer activity |
| history | float64 | Customer purchase history value |
| used_discount | int64 | Whether customer used discount (0/1) |
| used_bogo | int64 | Whether customer used buy-one-get-one (0/1) |
| zip_code | object | Customer location (Urban/Rural/Suburban) |
| is_referral | int64 | Whether customer was referred (0/1) |
| channel | object | Customer interaction channel (Phone/Web) |
| offer | object | Type of offer provided |
| conversion | int64 | Target variable - churn status (0/1) |

## 🔧 Technical Implementation

### Data Preprocessing
- **Handling Missing Values**: No missing values detected in the dataset
- **Feature Engineering**: 
  - Categorical features (zip_code, channel, offer) were one-hot encoded
  - Numerical features were standardized using StandardScaler
- **Data Splitting**: 80% training, 20% testing split

### Model Development
- **Algorithm**: Logistic Regression with balanced class weights
- **Preprocessing Pipeline**: ColumnTransformer with OneHotEncoder and StandardScaler
- **Feature Count**: 14 features after preprocessing (including one-hot encoded variables)

## 📈 Model Performance

### Evaluation Metrics
- **Accuracy**: 0.6038 (60.38%)
- **Precision**: 0.2080 (20.80%)
- **Recall**: 0.6147 (61.47%)
- **F1-Score**: 0.3109 (31.09%)

### Key Findings
- The model shows moderate accuracy but struggles with precision
- Class imbalance is a significant challenge in this dataset
- The model has reasonable recall but low precision, indicating many false positives

## 📊 Data Analysis Insights

### Class Distribution
- **Severe Class Imbalance**: The target variable 'conversion' shows significant imbalance
- **Churn Rate**: Analysis reveals the proportion of customers who churn vs. those who don't

### Feature Analysis
- **Geographic Distribution**: Analysis by zip code shows varying churn rates across different locations
- **Channel Performance**: Different channels (Phone/Web) show different conversion patterns
- **Offer Effectiveness**: Various offer types impact churn rates differently
- **Correlation Analysis**: Heatmap reveals relationships between numerical features and churn

## 🎨 Visualizations

The project includes comprehensive visualizations:
- **Churn Distribution**: Bar chart showing churn vs. no churn
- **Feature Distributions**: Histograms for numerical features (recency, history)
- **Geographic Analysis**: Churn rates by zip code
- **Channel Analysis**: Conversion rates by interaction channel
- **Offer Analysis**: Churn rates by offer type
- **Correlation Heatmap**: Feature correlation matrix
- **Pie Chart**: Overall churn distribution

## 🚀 Future Improvements

### Model Enhancement
1. **Address Class Imbalance**:
   - Implement SMOTE (Synthetic Minority Over-sampling Technique)
   - Use different sampling strategies
   - Adjust class weights further

2. **Algorithm Exploration**:
   - Random Forest Classifier
   - Gradient Boosting Machines (XGBoost, LightGBM)
   - Support Vector Machines
   - Neural Networks

3. **Feature Engineering**:
   - Create interaction features
   - Feature selection techniques
   - Domain-specific feature creation

4. **Hyperparameter Tuning**:
   - Grid search or random search
   - Cross-validation strategies
   - Ensemble methods

## 🛠️ Technical Requirements

### Python Libraries Used
- **pandas**: Data manipulation and analysis
- **scikit-learn**: Machine learning algorithms and preprocessing
- **seaborn**: Statistical data visualization
- **matplotlib**: Plotting and visualization
- **numpy**: Numerical computing

### Installation
```bash
pip install pandas scikit-learn seaborn matplotlib numpy
```

## 📝 Usage

1. **Data Loading**: The notebook loads data from '/content/data.csv'
2. **Preprocessing**: Automatic feature encoding and scaling
3. **Model Training**: Logistic regression with balanced weights
4. **Evaluation**: Comprehensive metrics calculation
5. **Visualization**: Multiple plots for data insights

## 🤝 Contributing

Feel free to contribute to this project by:
- Improving the model performance
- Adding new features or visualizations
- Optimizing the code structure
- Enhancing the documentation

## 📄 License

This project is open source and available under the MIT License.

## 👨‍💻 Author
    
Customer Churn Prediction Analysis Project

---
*Last Updated: 13/02/2026*
*Dataset: Customer Churn Prediction Dataset*
*Model: Logistic Regression with Feature Engineering* 

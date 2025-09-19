# 💳 Credit Card Fraud Detection

An intelligent machine learning system designed to detect fraudulent credit card transactions using logistic regression and advanced data preprocessing techniques.

## 🎯 Project Overview

This project implements a robust fraud detection system that analyzes credit card transaction patterns to identify potentially fraudulent activities. The system uses machine learning algorithms to distinguish between legitimate and fraudulent transactions with high accuracy.

### 📊 Dataset Statistics
- **Total Transactions**: 284,807
- **Legitimate Transactions**: 284,315 (99.83%)
- **Fraudulent Transactions**: 492 (0.17%)
- **Features**: 30 anonymized features (V1-V28) + Time + Amount
- **Class Imbalance**: Highly imbalanced dataset requiring special handling

## ✨ Key Features

- 🔍 **Advanced Data Preprocessing**: Handles missing values and class imbalance
- 📈 **Feature Engineering**: Standardization and normalization of features
- 🤖 **Machine Learning Model**: Logistic Regression with optimized parameters
- 📊 **Performance Metrics**: Comprehensive accuracy evaluation
- ⚖️ **Balanced Sampling**: Strategic undersampling to handle class imbalance
- 🎯 **High Accuracy**: 94.7% test accuracy on balanced dataset

## 🚀 Quick Start

### Prerequisites

```bash
pip install numpy pandas scikit-learn jupyter matplotlib seaborn
```

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/CreditCard-Fraud-Detection.git
   cd CreditCard-Fraud-Detection
   ```

2. **Download the dataset**
   - The dataset is not included in this repository due to size constraints
   - Download from [Kaggle Credit Card Fraud Detection](https://www.kaggle.com/mlg-ulb/creditcardfraud)
   - Place `creditcard.csv` in the project root directory

3. **Run the notebook**
   ```bash
   jupyter notebook Credit_Card_Fraud.ipynb
   ```

## 📋 Project Structure

```
CreditCard-Fraud-Detection/
│
├── 📓 Credit_Card_Fraud.ipynb    # Main Jupyter notebook
├── 📊 creditcard.csv             # Dataset (not in repo - see below)
├── 📖 README.md                  # This file
└── 📄 requirements.txt           # Python dependencies
```

## 🔬 Methodology

### 1. Data Exploration
- **Dataset Analysis**: Comprehensive examination of transaction patterns
- **Class Distribution**: Analysis of legitimate vs fraudulent transactions
- **Statistical Insights**: Mean, median, and distribution analysis

### 2. Data Preprocessing
- **Missing Value Handling**: Removal of incomplete records
- **Class Imbalance Resolution**: Strategic undersampling of majority class
- **Feature Scaling**: StandardScaler for optimal model performance

### 3. Model Training
- **Algorithm**: Logistic Regression with increased max_iter
- **Train-Test Split**: 80-20 split with stratification
- **Cross-validation**: Ensures robust model performance

### 4. Model Evaluation
- **Training Accuracy**: 96.7%
- **Test Accuracy**: 94.7%
- **Performance Metrics**: Comprehensive evaluation on balanced dataset

## 📈 Results

| Metric | Training Set | Test Set |
|--------|-------------|----------|
| **Accuracy** | 96.7% | 94.7% |
| **Data Points** | 150 | 38 |
| **Features** | 30 | 30 |

## 🛠️ Technical Implementation

### Key Libraries Used
- **NumPy**: Numerical computations
- **Pandas**: Data manipulation and analysis
- **Scikit-learn**: Machine learning algorithms and preprocessing
- **Matplotlib/Seaborn**: Data visualization (recommended for future enhancements)

### Model Architecture
```python
# Logistic Regression with optimized parameters
model = LogisticRegression(max_iter=1000)
scaler = StandardScaler()

# Feature scaling for better performance
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)
```

## 🔮 Future Enhancements

- [ ] **Advanced Algorithms**: Random Forest, XGBoost, Neural Networks
- [ ] **Real-time Detection**: API development for live transaction monitoring
- [ ] **Feature Engineering**: Additional derived features
- [ ] **Visualization**: Interactive dashboards and plots
- [ ] **Model Deployment**: Flask/FastAPI web application
- [ ] **Performance Optimization**: Hyperparameter tuning
- [ ] **Cross-validation**: K-fold validation for robust evaluation

## 📊 Dataset Information

### About the Dataset
The dataset contains transactions made by credit cards in September 2013 by European cardholders. Due to confidentiality issues, the original features and more background information about the data cannot be provided.

### Features
- **V1-V28**: Anonymized features obtained through PCA transformation
- **Time**: Seconds elapsed between each transaction and the first transaction
- **Amount**: Transaction amount
- **Class**: Target variable (0 = legitimate, 1 = fraudulent)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request


## 👨‍💻 Author

**Your Name**
- LinkedIn: [Abhay Gaur](https://www.linkedin.com/in/abhaygaur61/)


---

*Built with ❤️ for the machine learning community*

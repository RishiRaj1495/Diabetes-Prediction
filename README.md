# Diabetes Prediction using Machine Learning with Python 🐍

A machine learning project that predicts diabetes using patient health data with Python and scikit-learn.

## 📋 Overview

This project implements a diabetes prediction model using **Support Vector Machine (SVM)** algorithm. The model analyzes various health parameters to predict whether a patient has diabetes or not. The implementation uses the Pima Indians Diabetes Dataset and achieves reliable prediction accuracy through data preprocessing and machine learning techniques[1].

## 🎯 Features

- **Data Analysis**: Comprehensive exploration of diabetes dataset with 768 patient records
- **Data Preprocessing**: StandardScaler normalization for optimal model performance
- **Machine Learning**: Linear SVM classifier implementation
- **Model Evaluation**: Accuracy assessment on both training and test datasets
- **Prediction System**: Ready-to-use prediction function for new patient data

## 📊 Dataset Information

The dataset contains **768 records** with the following features[1]:

| Feature | Description | Data Type |
|---------|-------------|-----------|
| Pregnancies | Number of pregnancies | Integer |
| Glucose | Glucose concentration | Float |
| BloodPressure | Diastolic blood pressure (mm Hg) | Float |
| SkinThickness | Triceps skin fold thickness (mm) | Float |
| Insulin | 2-Hour serum insulin (mu U/ml) | Float |
| BMI | Body mass index (weight in kg/(height in m)^2) | Float |
| DiabetesPedigreeFunction | Diabetes pedigree function | Float |
| Age | Age in years | Integer |
| Outcome | Target variable (0: Non-diabetic, 1: Diabetic) | Binary |

### Dataset Statistics
- **Total Samples**: 768
- **Non-diabetic Cases**: 500 (65.1%)
- **Diabetic Cases**: 268 (34.9%)

## 🛠️ Technologies Used

- **Python 3.x**
- **NumPy**: Numerical computations
- **Pandas**: Data manipulation and analysis
- **Scikit-learn**: Machine learning algorithms
  - StandardScaler for data normalization
  - SVM for classification
  - train_test_split for data splitting
  - accuracy_score for model evaluation

## 🚀 Installation

1. **Clone the repository**:
```bash
git clone https://github.com/yourusername/diabetes-prediction.git
cd diabetes-prediction
```

2. **Install required dependencies**:
```bash
pip install numpy pandas scikit-learn
```

3. **Download the dataset**:
   - Ensure `diabetes.csv` is in your project directory

## 💻 Usage

### Running the Jupyter Notebook

1. **Launch Jupyter Notebook**:
```bash
jupyter notebook DiabeticPredictor.ipynb
```

2. **Execute the cells sequentially** to:
   - Load and explore the dataset
   - Preprocess the data
   - Train the SVM model
   - Evaluate model performance
   - Make predictions on new data

### Making Predictions

The notebook includes a prediction system that takes patient data as input:

```python
# Example prediction
input_data = (5, 166, 72, 19, 175, 25.8, 0.587, 51)
prediction = model.predict([input_data_reshaped])
```

## 📈 Model Performance

The SVM model with linear kernel demonstrates strong performance[1]:
- **Data Preprocessing**: StandardScaler normalization applied
- **Train-Test Split**: 80-20 ratio with random_state=2 for reproducibility
- **Algorithm**: Support Vector Machine with linear kernel
- **Evaluation Metric**: Accuracy score

## 🔬 Implementation Details

### Data Preprocessing
1. **Data Loading**: CSV file loaded using pandas
2. **Exploratory Analysis**: Statistical summaries and data distribution analysis
3. **Feature-Target Separation**: Independent variables (X) and target variable (Y) separated
4. **Data Standardization**: StandardScaler applied to normalize feature values
5. **Train-Test Split**: Data divided into training and testing sets

### Model Training
1. **Algorithm Selection**: Linear SVM chosen for binary classification
2. **Model Training**: SVM trained on preprocessed training data
3. **Evaluation**: Accuracy calculated on both training and test sets

### Prediction System
- **Input Processing**: New patient data standardized using fitted scaler
- **Prediction**: Model outputs binary classification (0: Non-diabetic, 1: Diabetic)
- **Result Interpretation**: Clear output messages for prediction results

## 📁 Project Structure

```
diabetes-prediction/
├── DiabeticPredictor.ipynb    # Main Jupyter notebook
├── diabetes.csv               # Dataset file
├── README.md                  # Project documentation
└── requirements.txt           # Python dependencies
```

## 🤝 Contributing

1. **Fork the repository**
2. **Create your feature branch**: `git checkout -b feature/AmazingFeature`
3. **Commit your changes**: `git commit -m 'Add some AmazingFeature'`
4. **Push to the branch**: `git push origin feature/AmazingFeature`
5. **Open a Pull Request**

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Pima Indians Diabetes Dataset** for providing the healthcare data
- **Scikit-learn** community for excellent machine learning tools
- **Pandas** and **NumPy** teams for data manipulation capabilities

**Note**: This model is for educational and research purposes. Always consult healthcare professionals for medical diagnosis and treatment decisions.

[1] https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/82798808/ccfbbd40-4a8b-43b3-8be3-68b448bf1551/DiabeticPredictor.ipynb

# Cover Type Prediction 🌲🌲🌲

## Project Description
This project aims to **predict the forest cover type** based on various environmental features.  
We explore different classification models to determine the best fit for this **multi-class classification problem**. 🌳📊

---

## Data 📁
The dataset used in this project is the **Covertype Data Set**, obtained from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/covertype).  
It contains cartographic variables for **30x30 meter cells** of four wilderness areas located in the Roosevelt National Forest of northern Colorado. 🗺️📍

---

## Methodology 🛠️

1. **Data Loading and Inspection**  
   - Loaded from CSV  
   - Checked for missing values, data types, and statistics ✅  

2. **Categorical Feature Handling**  
   - *Wilderness Area* and *Soil Type* were identified as categorical  
   - Verified already **one-hot encoded** 👍  

3. **Feature Scaling**  
   - Applied **StandardScaler** to numerical features for zero mean & unit variance ⚖️  

4. **Outlier Handling**  
   - Detected using box plots  
   - Clipped to **1.5 IQR** from quartiles ✂️  

5. **Data Splitting**  
   - Train/test split applied for evaluation 📚  

6. **Model Training and Evaluation**  
   Trained and compared three models:  
   - 🌳 **Random Forest Classifier**  
   - 🌲 **Decision Tree Classifier**  
   - ⚡ **XGBoost Classifier**  

7. **Model Comparison**  
   - Evaluated using classification reports & accuracy scores  
   - Best performing model selected 🏆  

---

## Results 🎉
- **Random Forest Classifier** achieved the **highest accuracy** among the models tested.  
- Detailed **classification reports** and **confusion matrices** are included in the notebook. 📈  

---

## How to Run the Code 🏃‍♀️
1. Open the notebook in **Google Colab** 💻  
2. Run all cells **sequentially** to execute:  
   - Data preprocessing  
   - Model training  
   - Evaluation ▶️  

---

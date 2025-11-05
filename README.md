
# Fraud Transaction Detection

## 📌 Project Overview
This project detects fraudulent transactions from a financial transactions dataset using a **Random Forest Classifier**.  
The data is provided as daily `.pkl` files containing simulated transaction records, which are combined and processed before training the model.

---

## 🎯 Objective
To build a machine learning model that can classify whether a transaction is **fraudulent (1)** or **legitimate (0)** based on given transaction details.

---

## 📂 Dataset Description
The dataset consists of multiple `.pkl` files, each representing one day of transactions.  
Key columns include:
- **TRANSACTION_ID**: Unique ID for each transaction  
- **TX_DATETIME**: Date and time of transaction  
- **CUSTOMER_ID**: Unique customer identifier  
- **TERMINAL_ID**: Unique terminal identifier  
- **TX_AMOUNT**: Transaction amount  
- **TX_FRAUD**: Target variable (0 = Non-fraud, 1 = Fraud)  

---

## ⚙️ Steps Performed

1. **Data Loading**
   - Uploaded `dataset.zip` containing `.pkl` files.
   - Extracted all files and combined them into one DataFrame.

2. **Data Preprocessing**
   - Converted `TX_DATETIME` to datetime format.
   - Encoded `CUSTOMER_ID` and `TERMINAL_ID` as numeric codes.
   - Created new time-based features: `HOUR`, `DAY`, `WEEKDAY`.
   - Dropped unnecessary columns.

3. **Model Training**
   - Split data into training (70%) and testing (30%) sets.
   - Trained a **Random Forest Classifier**.

4. **Evaluation**
   - Generated a **Confusion Matrix** and **Classification Report**.
   - Achieved **perfect prediction** in test data:
     - 521,863 legitimate transactions correctly classified.
     - 4,384 fraudulent transactions correctly classified.
     - No false positives or false negatives.

---

## 📊 Results

**Confusion Matrix:**
| Actual \ Predicted | Non-Fraud | Fraud |
|--------------------|-----------|-------|
| Non-Fraud          | 521,863   | 0     |
| Fraud              | 0         | 4,384 |

**Metrics:**
- **Accuracy**: 100%
- **Precision**: 100%
- **Recall**: 100%
- **F1-Score**: 100%

---

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

---

## 🚀 How to Run
1. Upload `dataset.zip` to Google Colab.
2. Unzip and load all `.pkl` files.
3. Run preprocessing steps.
4. Train and evaluate the model.

---

## 📌 Future Improvements
Even though the model achieved perfect results on this dataset, potential enhancements could include:
- Testing on **different or real-world datasets** to validate robustness.
- Deploying the model as a **web or desktop application** for real-time use.
- Trying **other algorithms** like XGBoost or LightGBM for comparison.
- Using **cross-validation** for more reliable performance metrics.
- Adding **fraud pattern analysis** visualizations to understand trends.

---

---

## 👤 Author
Developed by **UMMUHABEEBA U S** 



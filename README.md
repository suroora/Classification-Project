# 🧠 ML Assignment 3 – Classification

## 📘 Objective
The objective of this project is to implement and compare multiple supervised learning algorithms using the Breast Cancer dataset from `sklearn` to classify tumors as **malignant** or **benign**.

---

## 📂 Dataset Information
- **Dataset Source:** `sklearn.datasets.load_breast_cancer`
- **Shape:** (569, 30)
- **Target Classes:** `['malignant', 'benign']`
- **Type:** Numeric (continuous features)

### Example Features
- `mean radius`, `mean texture`, `mean perimeter`, `mean area`, `mean smoothness`, etc.
- 30 continuous numerical features in total.

---

## 🧹 Preprocessing Steps and Justification

### 1️⃣ Checking Missing Values
- **Step:** Checked for missing data using `X.isnull().sum().sum()`
- **Result:** No missing values found.
- **Why:** Ensures the dataset is complete. Missing data could lead to biased or inaccurate model predictions.

### 2️⃣ Feature Scaling (Standardization)
- **Step:** Applied `StandardScaler()` to normalize features.
- **Why:** Features in different ranges (like `mean radius` ≈ 20 and `mean fractal dimension` ≈ 0.1) can bias models like **SVM** and **KNN**, which depend on distance-based metrics.
- **Result:** Each feature now has a mean of 0 and standard deviation of 1 — ensuring all contribute equally.

### 3️⃣ Train-Test Split
- **Step:** Used `train_test_split()` with `test_size=0.2`.
- **Result:** Training data: (455, 30) | Testing data: (114, 30)
- **Why:** To evaluate the model’s ability to generalize to unseen data while maintaining reproducibility (`random_state=42`).

---

## ⚙️ Classification Algorithms Implemented
1. **Logistic Regression**  
2. **Decision Tree Classifier**  
3. **Random Forest Classifier**  
4. **Support Vector Machine (SVM)**  
5. **k-Nearest Neighbors (KNN)**  

Each model was trained on the same training data and evaluated using accuracy and classification reports.

---

## 📊 Model Performance Comparison

| Model | Accuracy | Remarks |
|--------|-----------|----------|
| **Logistic Regression** | **0.9737** | Best-performing model. Handles linear data well. |
| **SVM** | **0.9737** | Tied for best. Performs excellently on scaled data. |
| **Random Forest** | 0.9649 | Very good performance, robust but slightly lower accuracy. |
| **Decision Tree** | 0.9474 | Prone to overfitting. |
| **KNN** | 0.9474 | Performs well but sensitive to scaling and choice of k. |

---

## 🏆 Best Model: Logistic Regression

### Classification Report
| Metric | Precision | Recall | F1-Score |
|---------|------------|--------|----------|
| Class 0 (malignant) | 0.98 | 0.95 | 0.96 |
| Class 1 (benign) | 0.97 | 0.99 | 0.98 |
| **Overall Accuracy** | **0.97** | |

### Explanation
- **Logistic Regression** achieved the highest accuracy because the dataset is **almost linearly separable**.  
- It balances simplicity, interpretability, and performance.  
- **SVM** performed equally well after scaling, while **Decision Tree** slightly overfitted.  
- **Random Forest** mitigated overfitting but did not surpass Logistic Regression.

---

## 🧩 Insights and Key Takeaways
- ✅ **No Missing Data:** Clean dataset; no imputation needed.  
- ✅ **Feature Scaling:** Crucial for fair model comparison.  
- ✅ **Train-Test Split:** Ensures unbiased evaluation.  
- ✅ **Linear Models Perform Best:** The Breast Cancer dataset’s relationships are mostly linear.  

---

## 🧾 Final Conclusion

- **Best Classifier:** Logistic Regression (Accuracy: 97%)  
- **Reason:** Simple, fast, interpretable, and performs best for linearly separable data.  
- **Runner-Up:** SVM — equally accurate but computationally heavier.  
- **Insight:** Linear models can match or outperform complex ensembles when data is well-scaled and clean.

---

## 🚀 How to Run the Project

### **1️⃣ Clone or Download the Repository**
```bash
git clone https://github.com/your-username/ML-Assignment3-Classification.git
cd ML-Assignment3-Classification
```

### **2️⃣ Install Required Packages**
```bash
pip install -r requirements.txt
```

### **3️⃣ Run the Jupyter Notebook**
```bash
jupyter notebook ML_Assignment3_Classification.ipynb
```

---

**Author:** Suroora Fathima  
**Language:** Python 3  
**Environment:** Jupyter Notebook  
**Dataset:** Breast Cancer (from sklearn)


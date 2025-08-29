# 🌳 Decision Tree Classification & Regression

This project demonstrates **Decision Trees** for both **classification** and **regression** tasks using two datasets:

* 🧬 **Breast Cancer Dataset** → Tumor classification (benign vs malignant)
* 🏡 **Boston Housing Dataset** → House price regression

The implementation covers **model training, evaluation, visualization of decision trees, and pruning** to prevent overfitting – all inside a single Jupyter Notebook.

---

## 📌 Features

* Apply **DecisionTreeClassifier** for binary classification
* Apply **DecisionTreeRegressor** for continuous prediction
* Perform **tree pruning** using `max_depth`
* Evaluate models using:

  * Accuracy & Classification Report (for classification)
  * RMSE – Root Mean Squared Error (for regression)
* Visualize decision trees using **plot\_tree**

---

## 📂 Project Structure

```
MLO-Decision-Tree-Classification-Regression/
│── data/
│    ├── BreastCancer.CSV                           # Breast Cancer dataset
│    └── Boston.CSV                                 # Boston Housing dataset
│── MLO-Decision-Tree-Classification-Regression.ipynb   # Main Jupyter Notebook
│── requirements.txt                                # Dependencies
│── README.md                                       # Documentation
```

---

## ⚙️ Installation

```bash
# Clone repository
git clone https://github.com/vipunsanjana/.git
cd MLO-Decision-Tree-Classification-Regression

# Install dependencies (Python 3.8+ recommended)
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook
```

---

## 🚀 Usage

Open the notebook:

```bash
jupyter notebook MLO-Decision-Tree-Classification-Regression.ipynb
```

The notebook will:

* Load **Breast Cancer** & **Boston Housing** datasets
* Train and evaluate **Decision Tree Classification** & **Regression** models
* Apply pruning (`max_depth`)
* Print metrics: accuracy, classification report, RMSE
* Visualize decision trees

---

## 📊 Example Output

### 🔹 Classification (Breast Cancer Dataset)

```
Accuracy: 0.94
```

### 🔹 Regression (Boston Dataset)

```
Root Mean Squared Error: 5.8
```

---

## 🛠️ Tech Stack

* Python 3.8+
* Jupyter Notebook
* pandas, numpy
* scikit-learn
* matplotlib

---

## 👨‍💻 Author

**Vipun Sanjana**
*Software Engineer | Full Stack | ML & DevOps*

---

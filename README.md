# Customer Segmentation using K-Means Clustering

## 📌 Project Overview
This project focuses on segmenting customers based on their purchasing behavior using K-Means clustering.  
The goal is to group similar customers together so that businesses can better understand and target them.

---

## 📊 Dataset
- **Dataset Name:** Mall Customers Dataset
- **Source:** Kaggle
- **Number of Records:** 200 customers
- **Features Used:**
  - Annual Income (k$)
  - Spending Score (1–100)

---

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 🔍 Steps Performed
1. Data loading and inspection
2. Exploratory Data Analysis (EDA)
3. Feature selection
4. Elbow Method to determine optimal clusters
5. K-Means clustering
6. Visualization of customer segments
7. Interpretation of results

---

## 📈 Results & Insights
The customers were successfully grouped into **5 distinct clusters**:
- Low income – low spending customers
- High income – high spending (premium) customers
- Average income – average spending customers
- High income – low spending (careful buyers)
- Low income – high spending customers

These insights can help businesses design targeted marketing strategies.

---

## 🚀 How to Run the Project
1. Clone the repository
2. Install required libraries:
   ```bash
   pip install -r requirements.txt

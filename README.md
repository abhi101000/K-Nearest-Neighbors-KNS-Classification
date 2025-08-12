# K-Nearest-Neighbors-KNS-Classification
# Task 6 – K-Nearest Neighbors (KNN) Classification

## Objective
Implement the KNN classification algorithm on the **Iris dataset**, experiment with different `K` values, evaluate performance, and visualize decision boundaries.

## Tools Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn

## Steps
1. **Data Loading** – Used the built-in Iris dataset from Scikit-learn.
2. **Data Normalization** – Standardized features for fair distance calculation.
3. **Model Training** – Tried `K` values from 1 to 20.
4. **Evaluation** – Used Accuracy, Confusion Matrix, and Classification Report.
5. **Visualization** – Plotted accuracy vs. K and decision boundaries.

## Results
- Best `K` found using test accuracy.
- Accuracy achieved: ~96% (may vary per run).
- Decision boundaries visualized for first two features.

## How to Run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
python knn_task6.py

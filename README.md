🌸 Task 6: K-Nearest Neighbors (KNN) Classification – Iris Dataset

📌 Objective
Build a KNN classification model to predict the species of Iris flowers based on their physical measurements, and determine the best value of **K** for maximum accuracy.

📂 Dataset
- **Name:** Iris Dataset (CSV format)
- **Features:** Sepal length, sepal width, petal length, petal width
- **Target:** `species` (Setosa, Versicolor, Virginica)
- **Source:** [Keggle Iris Dataset] (https://www.kaggle.com/datasets/uciml/iris)

🛠 Tools & Libraries
- Python
- Pandas, NumPy – Data handling
- Matplotlib, Seaborn – Visualization
- scikit-learn – KNN, scaling, evaluation

📊 Workflow
1. **Import Libraries** – Load all required Python packages.
2. **Load Dataset** – Read the CSV into a DataFrame.
3. **Data Preparation** – Separate features and target variable.
4. **Feature Scaling** – Normalize features using `StandardScaler`.
5. **Train-Test Split** – 80% training, 20% testing.
6. **Model Training (Loop)** – Train models for `K = 1 to 15` and record accuracy.
7. **Best K Selection** – Identify the `K` with the highest accuracy.
8. **Evaluation** – Generate a confusion matrix and classification report.
9. **Visualization** – Plot Accuracy vs K and confusion matrix heatmap.

📈 Results
- **Best K Value:** *Displayed after execution*
- **Highest Accuracy:** *Displayed after execution*
- **Confusion Matrix:** Visual representation of correct vs incorrect predictions
- **Classification Report:** Precision, recall, F1-score for each class

📌 Key Learnings
- KNN requires **feature scaling** for best results.
- Choosing the right `K` is critical for balancing overfitting and underfitting.
- Visualizing accuracy across different `K` values makes model selection easier.

📅 Completed On
August 13, 2025

🙌 Acknowledgment
This project is part of my **AI/ML Internship** to gain hands-on experience with classification algorithms using real-world datasets.

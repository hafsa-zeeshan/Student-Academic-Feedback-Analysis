# 🎓 Student Performance Prediction System

A Machine Learning project that predicts a student's final academic performance using historical academic data. This project applies data preprocessing, exploratory data analysis (EDA), and machine learning models to estimate a student's final grade and classify whether the student is likely to pass or fail.

---

## 📌 Project Overview

The goal of this project is to analyze factors affecting student performance and build predictive models that can help identify students who may need academic support.

The project uses the **Student Performance Dataset (student-por.csv)** and implements both regression and classification techniques.

---

## ✨ Features

- 📊 Data Cleaning & Preprocessing
- 📈 Exploratory Data Analysis (EDA)
- 🔥 Correlation Heatmap
- 📉 Data Visualization
- 🤖 Linear Regression for Grade Prediction
- ✅ Logistic Regression for Pass/Fail Prediction
- 📊 Model Evaluation
- 🎯 Confusion Matrix
- 💻 Interactive Tkinter GUI
- 💡 AI-Based Student Recommendation System

---

## 📂 Dataset

Dataset Used:

**student-por.csv**

The dataset contains information such as:

- Study Time
- Previous Grades (G1, G2)
- Absences
- Number of Failures
- Student Demographics
- Final Grade (G3)

---

## 🛠 Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Tkinter

---

## 📊 Machine Learning Models

### Linear Regression
Used to predict the student's final grade (G3).

### Logistic Regression
Used to classify whether a student will **Pass** or **Fail**.

---

## 📈 Exploratory Data Analysis

The project includes:

- Histogram of Final Grades
- Study Time vs Final Grade Scatter Plot
- Absences vs Final Grade Scatter Plot
- Correlation Heatmap
- Statistical Summary using `df.describe()`

---

## 💻 GUI

The project includes a Tkinter-based graphical user interface where users can:

- Enter student details
- Predict final grade
- Predict pass/fail status
- View risk level
- Receive personalized study recommendations

---

## 📁 Project Structure

```
Student-Performance-Prediction/
│
├── Student_Performance_Prediction.ipynb
├── student-por.csv
├── README.md
├── images/
│   ├── heatmap.png
│   ├── scatter_plot.png
│   ├── histogram.png
│   └── gui.png
```

---

## 🚀 How to Run

1. Clone the repository

```bash
git clone https://github.com/yourusername/Student-Performance-Prediction.git
```

2. Install required libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

3. Open the Jupyter Notebook

```bash
jupyter notebook
```

4. Run all notebook cells.

---

## 📷 Project Screenshots

You can add screenshots here:

- GUI Interface
- Correlation Heatmap
- Histogram
- Scatter Plots
- Confusion Matrix

Example:

```markdown
![GUI](images/gui.png)
```

---

## 📚 Learning Outcomes

Through this project, I learned:

- Data preprocessing
- Feature selection
- Label Encoding
- Exploratory Data Analysis
- Machine Learning workflows
- Linear Regression
- Logistic Regression
- Model evaluation using Accuracy, MAE, MSE, and Confusion Matrix
- Building a GUI using Tkinter

---

## 🔮 Future Improvements

- Add Random Forest and Decision Tree models
- Deploy as a web application using Flask
- Improve GUI design
- Use larger datasets
- Add real-time prediction support

---

## 👩‍💻 Authors

**Hafsa Zeeshan**  

**Course:** Programming for AI  
**University:** Air University Islamabad

---

## ⭐ If you like this project

Please consider giving this repository a ⭐ on GitHub!

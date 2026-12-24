# Student Pass/Fail Prediction Using Random Forest Classifier

## 📌 Project Overview

This project predicts student academic results using a Random Forest Classification algorithm.

It analyzes two important factors: study hours and attendance percentage to predict whether a student is likely to Pass or Fail.

The project also visualizes individual decision trees and provides an interactive web interface using Gradio.

## 🎯 Features

- Predict student Pass/Fail results.
- Analyze study hours and attendance.
- Implement Random Forest Classification.
- Visualize individual decision trees.
- Interactive Gradio interface.
- Real-time predictions using user inputs.

## 📊 Dataset Information

The project uses a sample dataset containing 6 student records and 3 columns.

| Column | Description |
|---|---|
| study_hours | Number of hours studied |
| attendance | Student attendance percentage |
| result | 0 = Fail, 1 = Pass |

## 🛠️ Technologies Used

- Python
- Pandas
- Scikit-learn
- Matplotlib
- Gradio

## ⚙️ Installation

Install the required libraries:

```bash
pip install pandas scikit-learn matplotlib gradio
```

## ▶️ How to Run

1. Clone or download this repository.
2. Open the project folder.
3. Install the required libraries.
4. Run the Python program:

```bash
python randomforestclassifier.py
```

5. Open the Gradio link displayed in the terminal.
6. Enter study hours and attendance percentage.
7. View the predicted Pass/Fail result.

## 🔍 Machine Learning Algorithm

**Random Forest Classifier**

Random Forest is an ensemble machine learning algorithm that combines multiple decision trees to generate predictions.

In this project:
- Number of decision trees: 3
- Splitting criterion: Gini
- Maximum tree depth: 2
- Bootstrap sampling: Enabled

## 📈 Output

The application predicts one of two results:

- Pass
- Fail

It also displays decision tree visualizations to help understand the classification process.

## 👨‍💻 Author

**Gnanasridhar N**

## 📄 License

This project is developed for educational and learning purposes.

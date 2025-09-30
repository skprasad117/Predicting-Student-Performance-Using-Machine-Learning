# 🎓 Predicting Student Performance Using Machine Learning

This project uses **machine learning** to predict how well a student might perform in **math**, based on information like their gender, ethnicity, parents' education, lunch type, and whether they took a test prep course.

It's a great example of how data and ML can help us understand and improve education!

---

## 📚 Table of Contents

* [📌 Introduction](#introduction)
* [✨ Features](#features)
* [⚙️ Installation](#installation)
* [🚀 How to Use](#how-to-use)
* [📊 Dataset](#dataset)
* [🧠 Model Training](#model-training)
* [📈 Results](#results)
* [🤝 Contributing](#contributing)
* [📄 License](#license)
* [📁 Project Structure](#project-structure)
* [👨‍💻 Author](#author)

---

## 📌 Introduction

In education, it's important to know what helps students succeed. This project uses a **machine learning model** to predict a student's math performance based on several factors.

The idea is to show how we can apply machine learning to solve real-world problems in education and possibly identify students who need extra help.

> ⚠️ **Note:** This project is for **educational purposes only**. The predictions should not be used to make real decisions about students.

---

## ✨ Features

* Predicts a student’s math score using input data.
* Considers multiple factors like gender, parental education, and test prep.
* Simple and user-friendly web interface to test predictions.

---

## ⚙️ Installation

To run this project on your computer, follow these steps:

1. **Clone the repo:**

   ```bash
   git clone https://github.com/skprasad117/Predicting-Student-Performance-Using-Machine-Learning.git
   ```

2. **Go to the project folder:**

   ```bash
   cd Predicting-Student-Performance-Using-Machine-Learning
   ```

3. **Install required packages:**

   ```bash
   pip install -r requirements.txt
   ```

---

## 🚀 How to Use

Once everything is set up, follow these steps to run the app:

1. **Start the app:**

   ```bash
   python app.py
   ```

2. **Open your browser and go to:**

   ```
   http://localhost:5000
   ```

3. **Fill in the form with student details**, and the app will show the predicted math score.

---

## 📊 Dataset

The model is trained using the dataset from Kaggle:

🔗 [Students Performance in Exams - Kaggle](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams?datasetId=74977)

This dataset includes:

* Gender
* Race/ethnicity
* Parental level of education
* Lunch type (standard or free/reduced)
* Test preparation course (completed or not)
* Math, reading, and writing scores

---

## 🧠 Model Training

* The model uses **supervised learning** algorithms (like decision trees or random forests).
* The data is split into **training and testing sets** to measure performance.
* The goal is to **predict the math score** based on the input features.

---

## 📈 Results

* The model achieved around **85% accuracy**.
* Features like **parental education**, **test preparation**, and **lunch type** had a strong impact on scores.

---

## 🤝 Contributing

Want to improve the project? Found a bug? Feel free to:

* Open an issue
* Submit a pull request

All contributions are welcome!

---

## 📄 License

This project is open-source and licensed under the [MIT License](LICENSE).

---

## 📁 Project Structure

Here's what the project looks like inside:

```
├── artifacts/              # Model artifacts after training
├── catboost_info/          # Info from CatBoost (if used)
├── Notebook/               # Jupyter notebooks and data exploration
│   └── data/
├── src/                    # Project source code
│   ├── components/         # ML model components
│   └── pipeline/           # Data processing & training pipeline
├── static/                 # Front-end styling (CSS, images)
│   └── css/
└── templates/              # HTML templates for the web interface
```

---

## 👨‍💻 Author

**Sanjay Kumar Prasad**

GitHub: [@skprasad117](https://github.com/skprasad117)

Feel free to reach out with questions, suggestions, or feedback!

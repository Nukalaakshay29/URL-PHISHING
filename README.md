# URL Phishing Detection using Deep Learning

## 📌 Overview
This project detects whether a website URL is **Legitimate** or **Phishing** using a Deep Neural Network (DNN). The model is trained on a dataset containing various URL and website-related features to classify URLs accurately.

---

## 🎯 Objective
To build a machine learning model that can identify phishing websites based on URL characteristics and improve cybersecurity by detecting malicious websites before users visit them.

---

## 🛠️ Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Scikit-learn
- TensorFlow / Keras
- Matplotlib
- Seaborn

---

## 📂 Dataset

The dataset contains:
- 11,054 URL samples
- 30 input features
- 1 target column (`class`)

The target values represent:
- **0** → Legitimate Website
- **1** → Phishing Website

---

## ⚙️ Project Workflow

1. Load the phishing dataset.
2. Perform data preprocessing.
3. Encode the target labels.
4. Split the dataset into training and testing sets.
5. Build a Deep Neural Network (DNN).
6. Train the model.
7. Evaluate model performance.
8. Predict whether a URL is phishing or legitimate.

---

## 📁 Project Structure

```
URL-PHISHING/
│
├── URL_PHISHING.ipynb
├── phishing.csv
├── README.md
└── requirements.txt
```

---

## 🚀 How to Run

1. Clone the repository.

```bash
git clone https://github.com/your-username/URL-PHISHING.git
```

2. Navigate to the project folder.

```bash
cd URL-PHISHING
```

3. Install dependencies.

```bash
pip install -r requirements.txt
```

4. Open the notebook.

```bash
jupyter notebook URL_PHISHING.ipynb
```

or upload it to Google Colab.

---

## 📊 Features Used

Some of the important features include:

- Using IP Address
- URL Length
- Shortened URL
- '@' Symbol
- Redirects
- Prefix/Suffix
- Subdomains
- HTTPS
- Domain Registration Length
- Favicon
- Non-Standard Port
- HTTPS Domain URL
- Request URL
- Anchor URL
- Links in Script Tags
- Server Form Handler
- Website Traffic
- PageRank
- Google Index
- DNS Record
- Age of Domain
- Stats Report

---

## 📈 Future Improvements

- Compare multiple ML algorithms.
- Deploy the model as a web application using Flask.
- Build a browser extension for real-time phishing detection.
- Improve model accuracy using feature selection and hyperparameter tuning.

---

## 👨‍💻 Author

**Nukala Akshay**

B.Tech Computer Science and Engineering (Cyber Security)

---

## ⭐ If you found this project useful, consider giving it a star!

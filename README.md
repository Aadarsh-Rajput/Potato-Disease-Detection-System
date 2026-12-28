<div align="center">

<img src="./banner.svg" width="100%" alt="Potato Disease Detection" />

<br />

<img src="https://img.shields.io/badge/Python-0e75b6?style=for-the-badge" alt="Python" /> <img src="https://img.shields.io/badge/FastAPI-0e75b6?style=for-the-badge" alt="FastAPI" /> <img src="https://img.shields.io/badge/TensorFlow-0e75b6?style=for-the-badge" alt="TensorFlow" /> <img src="https://img.shields.io/badge/OpenCV-0e75b6?style=for-the-badge" alt="OpenCV" />
<img src="https://img.shields.io/badge/License-MIT-e8830c?style=for-the-badge" alt="MIT License" />

</div>

An AI-powered web application that detects diseases in potato plant leaves using deep learning and computer vision. It helps farmers and agricultural researchers identify plant diseases early, reducing crop loss and improving productivity.

## 📌 Overview

Potato crops are highly vulnerable to diseases that affect yield and quality. Manual detection needs expert knowledge and takes time. This project classifies a potato leaf image into one of three classes:

- **Healthy**
- **Early Blight**
- **Late Blight**

For diseased leaves, the app also suggests recommended medication/treatment options.

## ✨ Features

- Upload a potato leaf image through a simple web page
- Deep learning model (`New_Model.h5`, TensorFlow/Keras) predicts the disease class
- Treatment/medication suggestions for Early Blight and Late Blight
- FastAPI backend serving the upload page and prediction API

## 🛠️ Technologies Used

- **Backend:** Python, FastAPI, Uvicorn
- **Machine Learning:** TensorFlow, Keras, NumPy, Pillow
- **Frontend:** HTML, CSS, JavaScript (served by FastAPI)

## 📂 Project Structure

```text
Potato-Disease-Detection-System/
├── FastApi2.py        # FastAPI app: upload page + prediction endpoint
├── New_Model.h5       # Trained TensorFlow/Keras model
├── requirements.txt
└── README.md
```

## ▶️ How to Run

```bash
git clone https://github.com/Aadarsh-Rajput/Potato-Disease-Detection-System.git
cd Potato-Disease-Detection-System
pip install -r requirements.txt
python FastApi2.py
```

Then open the local address shown in the terminal and upload a potato leaf image.


## 👨‍💻 Author

**Aadarsh Rajput** — [GitHub](https://github.com/Aadarsh-Rajput) · [LinkedIn](https://www.linkedin.com/in/aadarsh-rajput-00701a368)

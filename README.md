# PCOD Management using Ultrasound Image Analysis

A Machine Learning and Computer Vision based project for detecting possible **PCOD/PCOS patterns** from ultrasound images using preprocessing, cyst detection, feature extraction, and classification techniques.

---

## 📌 Overview

Polycystic Ovary Disease (PCOD/PCOS) is commonly diagnosed through ovarian ultrasound scans. This project automates the analysis process using image processing and machine learning techniques.

The system:
- Processes ultrasound images
- Detects cyst-like regions
- Extracts important image features
- Classifies affected and non-affected samples

---

## 🚀 Features

- 📷 Ultrasound image preprocessing
- 🎯 Cyst detection using contour analysis
- 📊 Feature extraction using GLCM texture analysis
- 🤖 Random Forest based classification
- 📈 Data visualization and analysis
- 🧠 Automated ML pipeline

---

## 🛠️ Tech Stack

- Python
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-image
- Scikit-learn
- Jupyter Notebook

---

## 📂 Project Workflow

### 1️⃣ Image Preprocessing
- Convert image to grayscale
- Apply CLAHE enhancement
- Resize and normalize images

### 2️⃣ Cyst Detection
- Thresholding
- Contour detection
- Area filtering

### 3️⃣ Feature Extraction
Extracted features include:
- Cyst count
- Mean cyst area
- Area ratio
- Texture contrast
- Statistical texture metrics

### 4️⃣ Machine Learning
- Data preparation
- Train-test split
- Random Forest training
- Model evaluation

---

## 📊 Visualizations

The notebook includes:
- Boxplots
- Scatter plots
- Feature comparison graphs
- Distribution analysis

---

## 📁 Dataset

The project works on ovarian ultrasound image datasets containing:
- PCOD/PCOS affected samples
- Normal samples

> Dataset used for educational and research purposes only.

---

## ▶️ Installation & Usage

### Clone Repository

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Notebook

```bash
jupyter notebook
```

Open:
```bash
pcod_management.ipynb
```

---

## 📦 Required Libraries

```txt
opencv-python
numpy
pandas
matplotlib
seaborn
scikit-image
scikit-learn
jupyter
```

---

## 🎯 Future Improvements

- Deep Learning based classification
- Real-time ultrasound prediction
- Improved segmentation
- Web application deployment
- Higher medical accuracy with larger datasets

---

## 👨‍💻 Author

**Yash Pahwa**

B.Tech CSE Student | Machine Learning Enthusiast

---

## 📜 License

This project is for educational and research purposes only.

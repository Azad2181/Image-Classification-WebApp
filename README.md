# Image Classification WebApp

## 🩺 Project Overview
This project is a **Medical Image Classification Web Application** developed using **Python** and a **fine-tuned VGG16 deep learning model**. The system is designed to automatically classify **bone fracture X-ray or CT Scan images** into two clinically relevant categories:

- **Oblique Fracture**  
- **Spiral Fracture**

## User Interface
<img width="1271" height="383" alt="Image" src="https://github.com/user-attachments/assets/cf7d3fc9-f392-4333-b830-c87424b870a8" />

The model is trained on a **custom healthcare dataset** using **transfer learning**, and the complete application is deployed on **AWS EC2**, with image storage and management handled by **AWS S3**.

The goal of this project is to support **clinical decision-making** by providing fast and reliable fracture-type classification from medical images.

---

## 🎯 Objectives
- Develop an accurate deep learning model for fracture classification
- Apply transfer learning using a pre-trained VGG16 network
- Build a production-ready medical image classification web app
- Deploy the system on scalable cloud infrastructure (AWS)

---

## 🚀 Key Features
- Automated classification of **Oblique vs Spiral fractures**
- Fine-tuned **VGG16 CNN architecture**
- Medical image preprocessing & normalization
- Web-based image upload and prediction interface
- Secure cloud deployment using **AWS EC2 & S3**
- Scalable and modular system design

---

## 🧠 Model Details
- **Base Model:** VGG16 (Pre-trained on ImageNet)
- **Domain:** Medical Imaging (fracture analysis)
- **Learning Technique:** Transfer Learning + Fine Tuning
- **Input Image Size:** 224 × 224 (RGB)
- **Optimizer:** Adam
- **Loss Function:** Categorical Crossentropy
- **Evaluation Metrics:** Accuracy, Precision, Recall, F1-Score

> ⚠️ *Disclaimer:* This system is intended for **research and educational purposes only** and should not be used as a standalone diagnostic tool. If you want to use this system for diagnosing diseases, you need to train it with more data.

---

## 🏗️ System Architecture
```
User → Web Interface → Backend API (Flask/Django)
                        ↓
                 VGG16 Model
                        ↓
              Prediction Output
                        ↓
               AWS S3 (Image Storage)
```

---

## 🛠️ Technology Stack

### Backend
- Python 3.x
- Keras
- Flask 
- NumPy, OpenCV, Pillow

### Frontend
- HTML5
- CSS3
- Bootstrap

### Cloud & Deployment
- AWS EC2 (Application Hosting)
- AWS S3 (Medical Image Storage)
- Gunicorn / Nginx

---

## 📂 Project Structure
```
medical-fracture-classification/
│
├── model/
│   ├── vgg16_fracture_model.h5
│
├── app/
│   ├── app.py
│   ├── preprocessing.py
│   ├── prediction.py
│
├── static/
│   ├── css/
│   ├── uploads/
│
├── templates/
│   ├── index.html
│   ├── result.html
│
├── requirements.txt
├── README.md
└── deploy.sh
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Azad2181/Image-Classification-WebApp.git
cd medical-fracture-classification
```

### 2️⃣ Create Virtual Environment
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\\Scripts\\activate     # Windows
```

### 3️⃣ Install Dependencies
```bash
pip install -r requirements.txt
```

### 4️⃣ Run the Application
```bash
python app/app.py
```

## ☁️ AWS Deployment

### EC2 Configuration
- Ubuntu Server
- Python 3.x installed
- Security Group allows HTTP/HTTPS

### S3 Integration
- Create S3 bucket for medical images
- Configure IAM role & permissions
- Upload and retrieve X-ray images securely

### Production Server
```bash
gunicorn app:app
```

---

## 📊 Model Training Pipeline
1. Medical Data Collection & Annotation
2. Image Cleaning & Augmentation
3. Feature Extraction using VGG16
4. Fine Tuning of Top CNN Layers
5. Model Evaluation & Validation
6. Model Serialization (.h5)

---

## 🔍 Future Enhancements
- Add Grad-CAM visualization for model explainability
- Extend classification to more fracture types
- Integrate REST API for hospital systems
- Dockerize application for portability
- Implement CI/CD pipeline

---

## 👨‍💻 Author
**Abul Kalam Azad**  
Data Science & AI Developer  
📍 Bangladesh

---

## 📜 License
This project is licensed under the **MIT License**.

---

## ⭐ Acknowledgements
- TensorFlow & Keras
- AWS Cloud Services

If you find this project useful, feel free to ⭐ the repository!



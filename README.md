🍎 FruitSense — AI Rotten Fruit Detection System
FruitSense is a full-stack AI application that detects whether a fruit is fresh or rotten using a trained Convolutional Neural Network (CNN). It provides a seamless web interface where users can upload images and receive real-time predictions with confidence scores.

📌 Overview
Food quality assessment is a critical problem in agriculture, retail, and supply chains. Manual inspection is time-consuming and error-prone. FruitSense solves this by leveraging deep learning to automate fruit classification.
This project combines:
🧠 Deep Learning (TensorFlow/Keras)
⚡ FastAPI (Backend API)
🎨 HTML/CSS/JS (Frontend UI)

✨ Key Features
AI-Based Classification
Detects fresh vs rotten fruits with high accuracy.
Real-Time Inference API
Built using FastAPI for fast and efficient predictions.
Integrated Frontend
Drag-and-drop UI served directly by the backend.
Confidence Scoring
Displays prediction probability and all class scores.
Unknown Detection
Low-confidence predictions are flagged as uncertain.
End-to-End System
Includes training pipeline, model, API, and UI.

🧠 Model Information
Architecture: Convolutional Neural Network (CNN)
Framework: TensorFlow / Keras
Input Size: 150 x 150 x 3
Classes:
freshapples 🍎
freshbanana 🍌
freshoranges 🍊
rottenapples
rottenbanana
rottenoranges
Dataset: Kaggle — Fruits Fresh and Rotten for Classification

🗂️ Project Structure
FruitSense/
│
├── server.py                 # FastAPI server (API + frontend hosting)
├── train.py                  # Model training script
├── fruit_model.keras         # Trained CNN model
├── model_meta.json           # Metadata (class mapping, accuracy)
├── fruit-classifier.html     # Web interface (UI)
└── README.md

⚙️ Installation
1. Clone Repository
git clone https://github.com/your-username/fruitsense.git
cd fruitsense
2. Install Dependencies
pip install fastapi uvicorn pillow numpy tensorflow kagglehub

▶️ Running the Application
python server.py
Server starts at:
http://localhost:8000
The browser opens automatically.

🖼️ Usage
Open the web interface
Upload or drag-and-drop a fruit image
Click "Analyse Fruit"
View:
Prediction (Fresh / Rotten)
Confidence score
Probability distribution

🔌 API Documentation
GET /
Serves the frontend UI.

POST /predict
Description:
Predicts the class of an uploaded image.

Request:
multipart/form-data
Key: file (image)

Response:

{
  "prediction": "freshapples",
  "confidence": 0.92,
  "probabilities": {
    "freshapples": 0.92,
    "rottenapples": 0.03
  },
  "unknown": false
}
GET /health

Description:
Checks API and model status.

Response:

{
  "status": "ok",
  "model": "fruit_model.keras",
  "classes": [...],
  "val_accuracy": 0.95
}

🏋️ Model Training
Run the training script:
python train.py

Training Pipeline Includes:
Data augmentation:
Rotation
Zoom
Horizontal flip
Brightness variation
Callbacks:
EarlyStopping
ReduceLROnPlateau
ModelCheckpoint

Output Files:
fruit_model.keras (trained model)
model_meta.json (class mapping + accuracy)

📊 Performance
Validation accuracy is stored in model_meta.json
Confidence threshold: 0.60
Predictions below threshold → marked as "Unknown"

🛠️ Tech Stack
Backend: FastAPI
AI/ML: TensorFlow, Keras
Frontend: HTML, CSS, JavaScript
Image Processing: Pillow, NumPy

⚠️ Limitations
Performance depends on image quality
Sensitive to lighting and background noise
Limited to trained fruit categories

🚀 Future Enhancements
Mobile app integration
Real-time camera detection
More fruit categories
Cloud deployment (AWS / GCP)
Edge deployment (Raspberry Pi)

👨‍💻 Author
Lakshay Verma

📜 License
This project is intended for educational and research purposes. You are free to modify and use it.

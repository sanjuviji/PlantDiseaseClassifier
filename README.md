
🌿 PlantDiseaseClassifier

A Deep Learning–Powered Plant Disease Detection Web App

PlantDiseaseClassifier is a web-based application that identifies plant diseases from leaf images using a TensorFlow deep learning model integrated with a Flask backend.
Users can upload a leaf image, and the system instantly predicts the disease category from 38+ possible plant conditions.

🚀 Features

Upload leaf images through a web interface

Automatically classifies plant diseases using a trained CNN model

Supports more than 38 disease labels across multiple plant species

Simple, clean UI using Flask templates

JSON-based label mapping for accurate predictions

Fast inference and lightweight deployment

🧠 Tech Stack

Backend: Python, Flask

AI/Model: TensorFlow / Keras, NumPy

Frontend: HTML, CSS (template-based)

Utilities: JSON, UUID for file handling
 

🔧 How It Works

User uploads a leaf image

The image is resized to 160×160

The TensorFlow model predicts the class

The predicted label is fetched from plant_disease.json

The result is displayed on the website

Prediction logic comes from the model_predict() function inside app.py 

▶️ Running the Project
1. Install dependencies
pip install flask tensorflow numpy

2. Run the Flask server
python app.py

3. Open in browser
http://127.0.0.1:5000/


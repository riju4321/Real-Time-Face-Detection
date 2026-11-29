# Real-Time-Face-Detection

# Face Recognition Access Control System

A real-time Face Recognition and Access Control System developed using **Python and OpenCV**. The project uses Haar Cascade for face detection and the LBPH (Local Binary Patterns Histograms) algorithm for face recognition.

Users can register their faces using a webcam, train a recognition model, and verify registered individuals in real time. The system displays **ACCESS GRANTED** for recognized users and **ACCESS DENIED** for unknown individuals.

## Features
- Real-time face detection using Haar Cascade.
- Face registration with webcam.
- Capture and store face images for registered users.
- Face recognition using LBPH algorithm.
- Image preprocessing for improved recognition.
- User information management using JSON.
- Automatic model training.
- Access granted/denied status display.

## Technologies Used
- Python
- OpenCV
- NumPy
- Haar Cascade Classifier
- LBPH Face Recognizer
- JSON

## Project Modules
- `register.py` – Registers users and captures face images.
- `train.py` – Trains the LBPH face recognition model.
- `recognize.py` – Performs real-time face recognition.
- `dataset/` – Stores registered users' face images.
- `trainer/` – Stores the trained recognition model.
- `names.json` – Stores registered user information.

## Purpose
This project demonstrates the practical implementation of computer vision and facial recognition techniques for a basic webcam-based access control system.

**Note:** This is an educational project and should not be used as the sole security mechanism for real-world access control.

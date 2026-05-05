# 🚗 Driver Drowsiness Detection using Deep Learning (CNN)

## 📌 Overview

This project focuses on detecting driver drowsiness in real-time using **Computer Vision** and **Deep Learning (CNN)**.
The system monitors eye closure and yawning patterns through a webcam and alerts the driver when signs of drowsiness are detected.

The goal is to enhance road safety by preventing accidents caused by driver fatigue.

---

## 🎯 Problem Statement

Driver drowsiness is a major cause of road accidents worldwide.
Manual monitoring is not feasible, so an automated system is required to:

* Detect fatigue in real-time
* Alert drivers before critical situations
* Improve road safety

---

## ⚙️ Approach

### 1. Data Collection & Preprocessing

* Dataset consists of images of:

  * Open eyes 👀
  * Closed eyes 😴
* Images resized and normalized
* Labels assigned for classification

---

### 2. Model Development

#### 🔹 Convolutional Neural Network (CNN)

* Built using deep learning techniques
* Learns spatial features from facial images
* Classifies eye state (Open / Closed)

---

### 3. Real-Time Detection

* Implemented using **OpenCV**
* Captures video stream from webcam
* Detects face and eyes frame-by-frame
* Feeds input to trained CNN model

---

### 4. Drowsiness Logic

* Eye closure is tracked continuously
* A **score counter** increases when eyes remain closed
* If score exceeds a threshold → **Alarm is triggered**

---

## 🧠 Model Workflow

1. Capture frame from webcam
2. Detect face and eyes
3. Preprocess eye region
4. Predict using CNN model
5. Update drowsiness score
6. Trigger alert if threshold crossed

---

## 🔔 Alert System

* Alarm sound is triggered when drowsiness is detected
* Helps driver regain attention immediately

---

## 🛠️ Tech Stack

* Python
* TensorFlow / Keras
* OpenCV
* NumPy

---

## ▶️ How to Run

### 1. Clone the repository

```bash id="p9kb0f"
git clone https://github.com/yourusername/driver-drowsiness-detection.git
cd driver-drowsiness-detection
```

### 2. Install dependencies

```bash id="u4n9dc"
pip install -r requirements.txt
```

### 3. Train the model (optional)

```bash id="e7v4o2"
python model.py
```

### 4. Run real-time detection

```bash id="c5w8zq"
python drowsiness_detection.py
```

---

## 📸 Features

* Real-time eye detection
* CNN-based classification
* Drowsiness score tracking
* Alarm alert system
* Lightweight and efficient

---

## 📊 Output Example

```id="mj2z9f"
Eye Status: Closed  
Drowsiness Score: 18  
⚠️ Alert: Wake up!
```

---

## 🚀 Key Highlights

* Real-time AI application
* Combines Computer Vision + Deep Learning
* Practical safety use case
* Efficient and responsive system

---

## 🔮 Future Improvements

* Improve accuracy with larger dataset
* Deploy on embedded systems (Raspberry Pi)
* Add mobile integration

---


# First_ML_Project

# ✋ Real-Time Hand Gesture Recognition System

A real-time **Hand Gesture Recognition System** built using Python, OpenCV, and Google's MediaPipe Gesture Recognizer. The application uses a webcam to detect hand movements, recognize predefined hand gestures, and display hand landmarks, gesture predictions, confidence scores, and hand tracking information in real time.

## 🚀 Project Overview

This project demonstrates how Computer Vision and Machine Learning can be used to recognize human hand gestures through a live webcam feed.

The system uses a pre-trained MediaPipe Gesture Recognition model to identify gestures and track up to two hands simultaneously.

It also provides visual feedback by displaying hand landmarks, bounding boxes, gesture labels, handedness, confidence scores, and real-time FPS.

## ✨ Features

- **Real-Time Hand Detection:** Detects hands through a live webcam feed.
- **Gesture Recognition:** Recognizes predefined hand gestures using a pre-trained MediaPipe model.
- **Multi-Hand Tracking:** Supports detection and recognition of up to two hands simultaneously.
- **Hand Landmark Visualization:** Displays 21 hand landmarks and their connections.
- **Gesture Classification:** Displays the predicted gesture for each detected hand.
- **Confidence Score:** Shows the prediction confidence percentage.
- **Handedness Detection:** Identifies whether the detected hand is Left or Right.
- **Bounding Box Visualization:** Draws bounding boxes around detected hands.
- **FPS Monitoring:** Displays real-time frames per second.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| OpenCV | Webcam access and image processing |
| MediaPipe | Hand detection and gesture recognition |
| Time | Timestamp generation and FPS calculation |
| OS | Model file path management |

## 📂 Project Structure

```text
Hand-Gesture-Recognition/
│
├── models/
│   └── gesture_recognizer.task
│
├── main.py
├── requirements.txt
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

### 2. Navigate to the Project Directory

```bash
cd Hand-Gesture-Recognition
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Mac/Linux:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Download the Pre-trained Model

Download the MediaPipe Gesture Recognizer model:

[Download Gesture Recognizer Model](https://storage.googleapis.com/mediapipe-models/gesture_recognizer/gesture_recognizer/float16/1/gesture_recognizer.task)

Place the downloaded file inside the `models/` directory.

Ensure the directory structure is:

```text
models/
└── gesture_recognizer.task
```

### 6. Run the Application

```bash
python main.py
```

Your webcam will open and start recognizing hand gestures in real time.

**Press `Q` to exit the application.**

## 🧠 How It Works

The project follows these steps:

1. **Webcam Initialization:** OpenCV captures live video from the webcam.
2. **Image Preprocessing:** Each frame is converted from BGR to RGB format.
3. **MediaPipe Processing:** The pre-trained Gesture Recognizer processes the frame.
4. **Hand Landmark Detection:** The system identifies 21 landmarks for each detected hand.
5. **Gesture Classification:** The model predicts the corresponding hand gesture.
6. **Hand Tracking:** The system identifies handedness and tracks up to two hands.
7. **Visualization:** OpenCV displays landmarks, bounding boxes, gesture labels, confidence scores, and FPS.

## 📊 Technical Implementation

Some important implementation details:

- **Running Mode:** VIDEO
- **Maximum Hands:** 2
- **Minimum Hand Detection Confidence:** 0.5
- **Minimum Hand Presence Confidence:** 0.5
- **Minimum Tracking Confidence:** 0.5
- **Input Resolution:** 1280 × 720
- **Hand Land

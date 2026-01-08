# 🎭 AI-Powered Presentation Air Clicker

An interactive computer vision tool that allows speakers to navigate slide decks (PowerPoint, Canva, Google Slides) using mid-air hand gestures. By leveraging MediaPipe for skeletal tracking and PyAutoGUI for OS-level automation, this tool eliminates the need for physical hardware clickers.

---

## 🛠️ Tech Stack

<p align="left">
  <img src="https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" alt="Python" />
  <img src="https://img.shields.io/badge/opencv-%23white.svg?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/MediaPipe-00bfff?style=for-the-badge&logo=google&logoColor=white" alt="MediaPipe" />
  <img src="https://img.shields.io/badge/PyAutoGUI-ff69b4?style=for-the-badge&logo=python&logoColor=white" alt="PyAutoGUI" />
</p>

- **Python 3.11**: Application backbone.
- **MediaPipe 0.10.14**: Real-time 21-point hand landmark detection.
- **OpenCV 4.10.0.84**: Camera processing and HUD (Heads-Up Display) rendering.
- **PyAutoGUI**: Simulates keyboard `UP` and `DOWN` arrow events to control active software.

---

## ✨ Features

- **Touchless Navigation**: Switch slides without touching your laptop.
- **Vertical Support**: Optimized for modern presentation tools using `Up` and `Down` arrow logic.
- **Top-Most HUD**: The camera preview window stays floating above your presentation for easy monitoring while recording.
- **Intelligent Debounce**: A 25-frame cooldown prevents accidental rapid slide skipping.
- **Visual Feedback**: Real-time status indicators in the HUD confirm when a gesture is recognized.

---

## 🎮 Hand Gestures

| Action | Gesture | Keyboard Mapping |
| :--- | :--- | :--- |
| **Next Slide** | **Pinch** (Index + Thumb) | `DOWN` Arrow |
| **Previous Slide** | **Full Palm** (High Five) | `UP` Arrow |
| **Laser Pointer** | **Hover** (Index Finger) | Visual Feedback Only |



---

## 🚀 Installation & Setup

### 1. Environment Requirements
```bash
pip install numpy==1.26.4 
pip install opencv-python==4.10.0.84 
pip install mediapipe==0.10.14
pip install pyautogui

 2. Running the Application

Open your presentation (PowerPoint, Canva, etc.).
Execute the script: python main.py.
Click on your presentation window to ensure it has system focus.
Use gestures in front of your webcam to navigate!
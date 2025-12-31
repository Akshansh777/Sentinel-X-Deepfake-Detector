Markdown

# Sentinel-X: Agentic Deepfake Defense 🛡️

![Status](https://img.shields.io/badge/Status-Prototype-blue)
![Platform](https://img.shields.io/badge/Platform-Edge%20%7C%20Mobile-green)
![Tech](https://img.shields.io/badge/AI-TensorFlow%20Lite-orange)

## 🚨 Problem Statement
**Deepfake Detection & Authenticity Verification (Agentic AI)**
Develop an agentic AI system capable of autonomously identifying, analyzing, and responding to deepfake audio/video content in real-time across operational, tactical, and open-source environments.

## ⚡ Solution: Sentinel-X
Sentinel-X is an **offline-first, edge-native autonomous agent** designed for field operatives. Unlike traditional passive detection tools, Sentinel-X follows an OODA loop (Observe-Orient-Decide-Act) to actively neutralize threats on low-power devices without cloud dependency.

### Key Capabilities
* **✔ Offline Inference:** Runs entirely on-device using quantized TFLite models.
* **✔ Low Latency:** Optimized for mobile NPUs/DSPs.
* **✔ Agentic Behavior:** Automatically locks interfaces or alerts command upon threat detection.
* **✔ Compression-Resilient:** Detects artifacts even in highly compressed video streams (WhatsApp/Signal).

## 🛠️ Tech Stack
* **Core Logic:** Python 3.9+
* **AI Inference:** TensorFlow Lite (Quantized int8)
* **Computer Vision:** OpenCV (cv2)
* **Audio Analysis:** TinyML / Librosa
* **Edge Optimization:** ONNX Runtime

## 🚀 Installation & Setup
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/akshansh777/Sentinel-X-Deepfake-Detector.git](https://github.com/akshansh777/Sentinel-X-Deepfake-Detector.git)
   cd Sentinel-X-Deepfake-Detector
Install Dependencies:

Bash

pip install -r requirements.txt
Run the Agent (Simulation Mode):

Bash

python main.py
📂 Architecture
Input Stream: Frame extraction from Camera/Mic.

Preprocessing: Face cropping & Mel-spectrogram generation.

Inference Engine: MobileNetV3 (Video) + TinyML (Audio).

Decision Agent: Threshold-based triggering (Confidence > 0.85).

Action: UI Alert / Screen Lock.

📅 Roadmap
[x] Concept & Architecture Design

[x] Initial Dataset Preparation (FaceForensics++)

[ ] Model Training & Quantization

[ ] Android App Wrapper (Flutter)

[ ] Field Testing


Built for the e-Raksha Hackathon 2026 | Team Sentinel

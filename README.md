# 🚗 Real-Time ADAS Perception Pipeline

> Real-time autonomous driving perception system with YOLOv8 object detection, MiDaS depth estimation, lane detection, collision risk assessment and Bird's Eye View visualization.

---

## 📌 Overview

This project implements a fully functional **Advanced Driver Assistance System (ADAS)** that processes live video streams (webcam, video file, or RTSP) in real time. It combines multiple AI models and computer vision techniques to detect objects, estimate depth, assess collision risk, detect lane departures, and visualize the scene from a Bird's Eye View — all rendered on a cinematic HUD overlay.

---

## 🎯 Key Features

| Feature | Description |
|---|---|
| 🔍 **Object Detection** | YOLOv8n detects 6 classes — pedestrians, cyclists, cars, motorcycles, buses, trucks |
| 🎯 **Multi-Object Tracking** | ByteTrack maintains persistent IDs with motion trail history |
| 📏 **Depth Estimation** | MiDaS monocular depth — estimates distance from 2m to 80m |
| ⚠️ **Collision Risk** | 4-level TTC-based risk classification (Safe / Caution / Warning / Critical) |
| 🛣️ **Lane Detection** | Hough transform + 2nd-degree polynomial fitting with departure alerts |
| 🗺️ **Bird's Eye View** | Top-down spatial map with distance rings and object positions |
| ☁️ **Point Cloud Panel** | Pseudo-LiDAR depth scatter visualization (1,800 points/frame) |
| 🖥️ **HUD Overlay** | Real-time dashboard with FPS, latency, risk status, and telemetry |

---

## 🧠 System Architecture

```
Video Input (webcam / file / RTSP)
         │
         ▼
┌─────────────────────────────────┐
│        Frame Preprocessing      │  Resize → 1280×720
└────────────────┬────────────────┘
                 │
       ┌─────────┼──────────┐
       ▼         ▼          ▼
  YOLOv8n    MiDaS Depth  Lane Detector
  + ByteTrack  Estimator   (Hough + Poly)
       │         │          │
       └─────────┼──────────┘
                 ▼
        Collision Risk Assessor
        (TTC + Distance History)
                 │
                 ▼
     Bird's Eye View + Point Cloud
                 │
                 ▼
          HUD Renderer → Output
```

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| **Language** | Python 3.8+ |
| **Deep Learning** | PyTorch, Ultralytics YOLOv8 |
| **Depth Model** | MiDaS (intel-isl/MiDaS) |
| **Computer Vision** | OpenCV, NumPy, SciPy |
| **Visualization** | Matplotlib, OpenCV HUD |
| **Hardware Support** | CUDA GPU (FP16) / CPU fallback |

---

## 📁 Project Structure

```
adas-perception-pipeline/
│
├── main.py                  # Main pipeline script
├── yolov8n.pt               # YOLOv8 nano model weights
├── requirements.txt         # Python dependencies
├── README.md
│
└── outputs/
    └── output_adas.mp4      # Processed output video
```

---

## ⚙️ Installation

**1. Clone the repository**
```bash
git clone https://github.com/uday6725/adas-perception-pipeline.git
cd adas-perception-pipeline
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Run on a video file**
```bash
python main.py video.mp4
```

**4. Run on webcam**
```bash
python main.py 0
```

**5. Run on RTSP stream**
```bash
python main.py rtsp://your-stream-url
```

---

## 📦 Requirements

```
ultralytics
opencv-python
numpy
torch
torchvision
pillow
scipy
matplotlib
supervision
tqdm
```

---

## 🎮 Controls

| Key | Action |
|---|---|
| `Q` | Quit |
| `P` | Pause / Resume |
| `S` | Save screenshot |

---

## 📊 Risk Classification

| Risk Level | Color | Condition |
|---|---|---|
| ✅ SAFE | Green | Distance > 25m, TTC > 6s |
| 🟡 CAUTION | Yellow | Distance < 25m |
| 🟠 WARNING | Orange | TTC < 6s or Distance < 15m |
| 🔴 CRITICAL | Red | Distance < 8m or TTC < 3s |

---

## 🗺️ Output Panels

```
┌──────────────────────────────────────────────────────┐
│  ADAS PERCEPTION PIPELINE    FPS  LAT  OBJ  FRAME    │  ← Top HUD Bar
├──────────────────────────────────────────────────────┤
│          │                              │  DEPTH MAP │
│  BEV     │    Main Video Feed           │            │
│  MAP     │    + Object Boxes            │____________│
│          │    + Lane Lines              │            │
│__________│    + Motion Trails           │            │
│  POINT   │                              │            │
│  CLOUD   │                              │            │
├──────────────────────────────────────────────────────┤
│  LANE STATUS    CRIT  WARN  SAFE   DEPTH  MODE       │  ← Bottom Bar
└──────────────────────────────────────────────────────┘
```

---

## 📈 Performance

| Mode | FPS (approx.) |
|---|---|
| GPU FP16 (RTX 3060) | 28–35 FPS |
| GPU FP32 | 20–25 FPS |
| CPU only | 5–8 FPS |

> Use `--no-depth` flag to disable MiDaS for faster CPU inference.

```bash
python main.py video.mp4 --no-depth
```

---

## 👤 Author

**Uday Annasaheb Thete**
- GitHub: [@uday6725](https://github.com/uday6725)
- LinkedIn: [udaythete](https://linkedin.com/in/udaythete)
- Email: uthete16@gmail.com

---

## 📄 License

This project is licensed under the MIT License.

---

> ⭐ If you found this project useful, please give it a star!

# AI Fitness Trainer 🏋️‍♂️

Real-time exercise form tracker using computer vision to count bicep curls with live feedback.

![Python](https://img.shields.io/badge/Python-3.11-blue.svg)
![OpenCV](https://img.shields.io/badge/OpenCV-4.5+-green.svg)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0.8+-orange.svg)

## 🎯 Overview

AI Fitness Trainer uses MediaPipe Pose estimation to track body landmarks in real-time and automatically count bicep curl repetitions. The system provides visual feedback with a progress bar, rep counter, and FPS display.

## 🎥 Demo

[![AI Trainer Demo](demo.png)](demo.png)

## ✨ Features

- **Real-time pose detection** using MediaPipe Pose
- **Automatic rep counting** based on joint angle calculations
- **Visual feedback UI** with progress bar and rep counter
- **Configurable angle thresholds** for different exercises
- **Live FPS monitoring** for performance tracking
- **Webcam support** with adjustable resolution (1280x720)

## 🛠️ Technologies

- **Python 3.9–3.12 (suggested environment)**
- **OpenCV** - Video capture and processing
- **MediaPipe** - Pose estimation and landmark detection
- **NumPy** - Numerical computations

## 📋 Requirements

See [requirements.txt](requirements.txt). The project uses the legacy MediaPipe Solutions API; Python 3.11 is a suggested starting environment. Platform wheel availability and webcam execution have not been independently tested.

## 🚀 Installation

1. Clone the repository:
```bash
git clone https://github.com/paramdeepnijjer-blip/AI-Trainer.git
cd AI-Trainer
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Run the application:
```bash
python AITrainerProject.py
```

## 💡 How It Works

### Pose Detection
The system uses MediaPipe Pose to detect 33 body landmarks in real-time. For bicep curl tracking, it focuses on three key points:
- **Point 12**: Right shoulder
- **Point 14**: Right elbow  
- **Point 16**: Right wrist

### Angle Calculation
The angle between shoulder-elbow-wrist is calculated to determine arm position:
- **160°** = Arm fully extended (down position)
- **45°** = Arm fully curled (up position)

### Rep Counting Logic
```python
if angle <= 45:  # Arm curled up
    count += 0.5
    direction = "up"  # illustrative pseudocode
    
if angle >= 160:  # Arm extended down
    count += 0.5
    direction = "down"
```
One complete rep = up + down = 1.0

## 🎮 Usage

### Basic Usage
```bash
python AITrainerProject.py
```

### Customization

**Change camera:**
```python
CAM_INDEX = 1  # Try 0, 1, or 2 depending on your setup
```

**Adjust angle thresholds:**
```python
ANGLE_DOWN = 160  # Arm extended
ANGLE_UP = 45     # Arm curled
```

**Flip video horizontally:**
```python
FLIP = True  # Mirror mode for easier use
```

**Adjust resolution:**
```python
W, H = 1280, 720  # Width x Height
```

## Performance and limitations

Live FPS is displayed by the application. No controlled latency or rep-count accuracy benchmark is included. Lighting, camera angle and occlusion can affect results. This is a computer vision demo, not a validated exercise safety assessment.

## Application interface

The application displays:
- Live video feed with pose landmarks
- Progress bar (0-100%) showing curl completion
- Rep counter with large, visible numbers
- Real-time FPS in top-left corner

## 🐛 Troubleshooting

**Camera not opening?**
```python
# Try different camera indices
CAM_INDEX = 0  # or 1, 2
```

**"PostModule not found" error?**
Make sure `PostModule.py` is in the same directory as `AITrainerProject.py`.

**Low FPS?**
```python
# Reduce resolution
W, H = 640, 480
```

**Pose not detecting?**
- Ensure good lighting
- Stand 6-8 feet from the camera
- Make sure your full upper body is visible

## 🔧 Configuration

Edit these variables in `AITrainerProject.py`:

| Variable | Default | Description |
|----------|---------|-------------|
| `CAM_INDEX` | 0 | Camera device index |
| `FLIP` | True | Horizontal flip for mirror mode |
| `W, H` | 1280, 720 | Video resolution |
| `ANGLE_DOWN` | 160 | Threshold for arm extended |
| `ANGLE_UP` | 45 | Threshold for arm curled |
| `P1, P2, P3` | 12, 14, 16 | Shoulder, elbow, wrist landmarks |

## 🎯 Future Enhancements

- [ ] Support for multiple exercises (squats, pushups, etc.)
- [ ] Form correction feedback (posture analysis)
- [ ] Workout session tracking and history
- [ ] Voice feedback for rep counting
- [ ] Mobile app version
- [ ] Multi-person tracking

## 📝 Project Structure

```
ai-fitness-trainer/
│
├── AITrainerProject.py      # Main application
├── PostModule.py             # Pose detection module
├── requirements.txt          # Dependencies
└── README.md                 # Documentation
```

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests

## License

No standalone license file is included.

## 👨‍💻 Author

**Paramdeep Nijjer**
- LinkedIn: [linkedin.com/in/paramdeepnijjer](https://linkedin.com/in/paramdeepnijjer)
- GitHub: [@paramdeepnijjer-blip](https://github.com/paramdeepnijjer-blip)

## 🙏 Acknowledgments

- [MediaPipe](https://google.github.io/mediapipe/) by Google for pose estimation
- [OpenCV](https://opencv.org/) for computer vision tools

---

⭐ Star this repo if you found it helpful!

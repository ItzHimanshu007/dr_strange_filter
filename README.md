<div align="center">

<img src="https://i.pinimg.com/originals/3f/35/90/3f3590a3809163db554425361295f121.jpg" width="100%" alt="Doctor Strange Filter Banner"/>

# 🪄 Doctor Strange Filter

### _Bring the Magic of the Multiverse to Your Fingertips_

[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-0.10+-00897B?style=for-the-badge&logo=google&logoColor=white)](https://mediapipe.dev)
[![License](https://img.shields.io/badge/License-MIT-gold?style=for-the-badge)](LICENSE)
[![Marvel](https://img.shields.io/badge/Inspired%20by-Marvel-E23636?style=for-the-badge&logo=marvel&logoColor=white)](https://www.marvel.com)

</div>

---

## ✨ What Is This?

A real-time **computer vision filter** that replicates the iconic **Doctor Strange magic circles** — the spinning golden mandalas that appear when he casts a spell. Using just your **webcam**, the filter detects your hand in real time and overlays animated, rotating mystic circles right on your palm. 

> _"Dormammu, I've come to bargain..."_ — and this time, with Python 🐍

---

## 🎬 Demo

<p align="center">
  <img src="https://user-images.githubusercontent.com/44752389/221366707-a1b93627-f246-428a-8397-864493b49d43.jpg" width="30%" />
  <img src="https://user-images.githubusercontent.com/44752389/221366732-49876999-5b7c-4af1-9264-9656ae03f62c.jpg" width="30%" /> 
  <img src="https://user-images.githubusercontent.com/44752389/221366735-d25b821a-c143-4cf5-bf80-eb7da7644f1c.jpg" width="30%" />
</p>

---

## 🧠 How It Works

```
📷 Webcam Feed
      │
      ▼
🖐️  Hand Detection (MediaPipe)
      │
      ├──► Palm partially open  →  Draw glowing finger lines
      │
      └──► Palm fully open     →  Overlay rotating magic circles ✨
```

1. **Hand Landmark Detection** — MediaPipe detects 21 hand keypoints per frame
2. **Openness Ratio** — Calculates the ratio of finger span to wrist distance
3. **Magic Circle Overlay** — When hand is open, two circles (inner + outer) are rendered and counter-rotated at the palm center
4. **Perspective & Rotation** — Uses OpenCV's `warpAffine` to spin circles in opposite directions for the iconic effect

---

## 📁 Project Structure

```
Doctor-Strange-Filter/
│
├── 📂 Models/
│   ├── 📂 inner_circles/          # Inner ring images (blue, orange, light_orange)
│   └── 📂 outer_circles/          # Outer ring images (orange, red, dark_red)
│
├── 🐍 main.py                     # Entry point — runs the filter
├── 🐍 functions.py                # Helper functions (overlay, distance, draw)
├── ⚙️  config.json                 # All settings (camera, colors, rotation speed)
├── 📦 requirements.txt            # Python dependencies
└── 📄 README.md
```

---

## ⚙️ Configuration (`config.json`)

You can tweak everything without touching the code:

```json
{
    "camera": {
        "width": 1280,
        "height": 720,
        "device_id": 0
    },
    "line_settings": {
        "color": [0, 140, 255],
        "thickness": 5
    },
    "overlay": {
        "inner_circle_path": "Models/inner_circles/orange.png",
        "outer_circle_path": "Models/outer_circles/orange.png",
        "rotation_degree_increment": 2,
        "shield_size_multiplier": 3.0
    },
    "keybindings": {
        "quit_key": "q"
    }
}
```

| Setting | Description |
|---|---|
| `device_id` | Camera index (0 = default webcam) |
| `inner/outer_circle_path` | Choose circle color variant |
| `rotation_degree_increment` | Higher = faster spin |
| `shield_size_multiplier` | Controls magic circle size |
| `quit_key` | Key to exit the app |

### 🎨 Available Circle Colors

| Folder | Available Colors |
|---|---|
| `inner_circles/` | `blue.png`, `orange.png`, `light_orange.png` |
| `outer_circles/` | `orange.png`, `red.png`, `dark_red.png` |

---

## 🚀 Getting Started

### Prerequisites
- Python **3.9+**
- A working **webcam**
- macOS / Windows / Linux

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/ItzHimanshu007/dr_strange_filter.git
cd dr_strange_filter

# 2. Create a virtual environment (recommended)
python -m venv .venv
source .venv/bin/activate        # macOS/Linux
# .venv\Scripts\activate         # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the filter
python main.py
```

### Controls
| Key | Action |
|---|---|
| `q` | Quit the application |

---

## 🖐️ Hand Gesture Guide

| Gesture | Effect |
|---|---|
| ✋ **Fully Open Palm** | Spinning Doctor Strange magic circles appear |
| 🤚 **Half-Open Hand** | Glowing lines connect your fingertips |
| 🤙 **Closed / No Hand** | Normal camera feed |

---

## 📦 Dependencies

| Package | Purpose |
|---|---|
| `opencv-python` | Camera capture & image rendering |
| `opencv-contrib-python` | Extended OpenCV modules |
| `mediapipe` | Real-time hand landmark detection |

---

## 🛠️ Troubleshooting

**Camera not opening?**
> Check `device_id` in `config.json` — try `1` or `2` if `0` doesn't work

**No window appears on macOS?**
> Run the script directly from your Terminal app (not an IDE)

**Camera permission denied?**
> Go to **System Settings → Privacy & Security → Camera** and enable Terminal

**Circles not showing?**
> Make sure your full palm is visible and well-lit — open your hand completely toward the camera

---

## 🤝 Contributing

Pull requests are welcome! If you have ideas for:
- New circle designs 🎨
- More gesture types 🖐️
- Performance improvements ⚡
- Multi-hand support 🙌

Feel free to open an issue or PR.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

Made with ❤️ and a touch of the Mystic Arts

⭐ **Star this repo** if you found it cool!

[![GitHub](https://img.shields.io/badge/GitHub-ItzHimanshu007-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ItzHimanshu007)

</div>

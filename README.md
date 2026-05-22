# 🖐️ OpenCV Finger Distance Detector

A real-time **computer vision project** that detects a hand using a webcam and calculates the live distance between two fingertips using **OpenCV** and **MediaPipe**.

This project tracks the **thumb tip** and **index finger tip**, draws landmarks on the hand, connects the two points with a line, and displays the distance between them in pixels.

---

## 📸 Demo

> Add your screenshot here after uploading it to GitHub.

```md
![Demo Screenshot](assets/demo.png)
```

---

## 🚀 Features

- Real-time webcam hand tracking
- Detects hand landmarks using MediaPipe
- Calculates distance between thumb and index finger
- Draws finger points and connecting line
- Displays live distance on screen
- Simple, beginner-friendly Python code
- Can be upgraded into gesture control, volume control, or virtual mouse

---

## 🧠 How It Works

The project uses **MediaPipe Hands**, which detects 21 important landmark points on a human hand.

For this project:

| Landmark | Meaning |
|---|---|
| `4` | Thumb tip |
| `8` | Index finger tip |

The distance is calculated using the Euclidean distance formula:

```python
distance = math.hypot(x2 - x1, y2 - y1)
```

This gives the distance between the two fingertip points in **pixels**.

---

## 🛠️ Tech Stack

- Python
- OpenCV
- MediaPipe
- Math module

---

## 📂 Project Structure

```txt
opencv-finger-distance-detector/
│
├── OpenCV_scale_v1.py
├── README.md
└── .gitignore
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/opencv-finger-distance-detector.git
```

```bash
cd opencv-finger-distance-detector
```

---

### 2. Install Required Libraries

Recommended Python version:

```txt
Python 3.11
```

Install dependencies:

```bash
pip install opencv-python mediapipe numpy
```

If you have multiple Python versions installed, use:

```bash
py -3.11 -m pip install opencv-python mediapipe numpy
```

---

## ▶️ Run the Project

```bash
python OpenCV_scale_v1.py
```

Or, if using Python 3.11 specifically:

```bash
py -3.11 OpenCV_scale_v1.py
```

Press **Q** to close the webcam window.

---

## 🧪 Example Output

The program displays:

```txt
Distance: 101 px
```

The value changes live as the distance between the fingers changes.

---

## 🔮 Future Improvements

- Convert pixel distance into centimeters
- Add volume control using finger distance
- Build a virtual mouse
- Add gesture recognition
- Add air drawing mode
- Track multiple fingers at once
- Improve UI with better overlays

---

## 💡 Possible Use Cases

- Gesture-controlled applications
- Touchless user interfaces
- AI/ML learning projects
- Human-computer interaction experiments
- Computer vision portfolio project

---

## 🧑‍💻 Author

**Divyanshu Kumar Das**

A student exploring computer vision, AI, robotics, cybersecurity, and creative technology projects.

---

## ⭐ Support

If you like this project, consider giving it a star on GitHub.

It keeps the developer motivation engine running. ⚡

---

## 📜 License

This project is open-source and free to use for learning and experimentation.


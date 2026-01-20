# 🖐️ Hand Gesture Recognition  System

A **real-time hand gesture recognition system** built using **Python, Flask, MediaPipe, OpenCV, and TensorFlow**, with a clean **HTML + CSS frontend** served directly by Flask. The application detects hand gestures via webcam, displays the recognized gesture on screen, and optionally **speaks the detected gesture using Text-to-Speech** for accessibility.

This project is especially useful for **people facing language barriers**, hearing/speech-impaired assistance, and as a **strong final-year academic project**.

---

## ✨ Features

* 🎥 **Real-time webcam hand tracking**
* ✋ **Single & multi-hand gesture support (up to 2 hands)**
* 🧠 **Custom-trained deep learning model** (`sign_model.h5`)
* 📡 **Live video streaming via Flask**
* 🖥️ **Frontend served directly by Flask (no React / no Node.js)**
* 🔊 **Voice output (Text-to-Speech) with ON/OFF control**
* ♿ **Helps overcome communication & language barriers**
* 🧩 Modular code (data collection, training, inference separated)

---

## 🗂️ Project Structure

```
project/
│
├── dataset/               # Collected hand landmark data
├── static/                # CSS files
│   └── style.css
├── templates/             # HTML templates
│   └── index.html
│
├── app.py                 # Main Flask application (backend + frontend)
├── collect_data.py        # Script to collect gesture training data
├── train_model.py         # Script to train the gesture recognition model
├── sign_model.h5          # Trained deep learning model
├── labels.txt             # Gesture labels
├── requirements.txt       # Python dependencies
├── README.md              # Project documentation
└── read.txt               # Notes / reference file
```

---

## ⚙️ Technologies Used

* **Python 3.8+**
* **Flask** – backend & frontend server
* **OpenCV** – webcam access & image processing
* **MediaPipe** – hand landmark detection
* **TensorFlow / Keras** – gesture classification model
* **HTML, CSS, JavaScript** – frontend UI
* **Browser SpeechSynthesis API** – voice output

---

## 🚀 How to Run the Project

### 1️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 2️⃣ Run the Application

```bash
python app.py
```

### 3️⃣ Open in Browser

```
http://localhost:5000
```

---

## 🖥️ How It Works

1. The webcam feed is captured using **OpenCV**.
2. **MediaPipe Hands** extracts hand landmarks in real time.
3. Landmark data is passed to a **trained TensorFlow model**.
4. The model predicts the gesture label.
5. Flask:

   * Streams live video at `/video`
   * Sends gesture text via `/gesture`
   * Serves UI via `/`
6. Frontend:

   * Displays live video
   * Shows detected gesture
   * Speaks the gesture when voice mode is enabled

---

## 🔊 Voice Feature (Accessibility)

* Voice is **OFF by default**
* Click the 🔊 button to enable speech
* Speaks **only when the gesture changes**
* Automatically ignores `No Hand`

This feature makes the system highly useful for **speech & hearing-impaired users**.

---

## 🧪 Training Your Own Gestures

1. Run data collection:

```bash
python collect_data.py
```

2. Train the model:

```bash
python train_model.py
```

3. Update:

   * `sign_model.h5`
   * `labels.txt`

4. Restart `app.py`

---

## 📌 Use Cases

* 🧏 Sign language assistance
* 🌍 Language barrier support
* 🎓 Final-year / capstone project
* ♿ Accessibility applications
* 🤖 Human–Computer Interaction (HCI)

---

## 🏆 Academic Value

* Demonstrates **AI + Computer Vision + Web Integration**
* No external APIs required
* Clean MVC-style separation
* Easy to explain & demo
* Highly appreciated by examiners

---

## 👨‍💻 Author

**Venky**
Hand Gesture Recognition System
"# Hand-Gesture-Recognition-System" 

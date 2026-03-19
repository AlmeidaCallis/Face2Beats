# 🎵 Face2Beats

Face2Beats is an AI-powered emotion-based music recommendation system that detects a user's mood in real time using facial expression recognition through a webcam. Based on the detected emotion, it recommends personalized songs across multiple languages without redirecting users to external platforms.

---

## 🚀 Features

- 🎭 Real-time facial emotion detection
- 🎶 Mood-based song recommendations
- 🌐 Multi-language song support (Hindi, Marathi & more)
- 📷 Live webcam integration using OpenCV
- ⚡ Fast and interactive web interface using Flask
- 🔒 No forced redirection to external music platforms

---

## 🧠 Tech Stack

- **Frontend:** HTML, CSS
- **Backend:** Flask (Python)
- **AI/ML:** TensorFlow, Keras
- **Computer Vision:** OpenCV
- **Libraries:** NumPy, Matplotlib

## 📂 Project Structure

```
Face2Beats/
│── app.py
│── requirements.txt
│── model/
│   └── emotion_model.h5
│── static/
│── templates/
│── assets/
│   └── screenshots/
│── .gitignore
│── README.md
```

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```
git clone https://github.com/yourusername/Face2Beats.git
cd Face2Beats
```

---

### 2. Create a virtual environment

```
python -m venv venv
venv\Scripts\activate   # Windows
```

---

### 3. Install dependencies

```
pip install -r requirements.txt
```

---

### 4. Run the application

```
python app.py
```

---

### 5. Open in browser

```
http://127.0.0.1:5000/
```

---

## 🎯 How It Works

1. The webcam captures the user's face in real time
2. The trained emotion detection model analyzes facial expressions
3. The system classifies the emotion (happy, sad, angry, etc.)
4. Based on the emotion, relevant songs are recommended
5. Users can select and explore songs directly within the app

---

## 📦 Requirements

- Python 3.10 / 3.11
- Webcam (for real-time detection)
- Stable internet connection (optional for music access)

---

## ⚠️ Important Notes

- The `.h5` model file may not be included due to size restrictions
- Add your trained model inside the `/model` directory
- Ensure proper lighting for accurate emotion detection

---

## 🌟 Future Enhancements

- 🎧 Integration with Spotify / YouTube APIs
- 📱 Mobile-friendly UI
- 🧠 Improved emotion accuracy using deep learning
- ☁️ Deployment on cloud platforms
- 🗣️ Voice-based emotion detection

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork the repository and submit pull requests.

---

## 📜 License

This project is open-source and available under the MIT License.

---

## 👨‍💻 Author

**Callis Almeida**
**Samaira Rumao**
**Princy Pereira**
**Raizel Marti**

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!

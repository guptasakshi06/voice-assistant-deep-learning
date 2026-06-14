# 🎙️ Alexa Voice Assistant using Deep Learning

A mini Alexa-style Voice Assistant built with **OpenAI Whisper**, **Streamlit**, **Scikit-Learn**, and **Text-to-Speech** technology.

The assistant listens to voice commands, converts speech into text, predicts the user's intent using a Deep Learning model, performs the appropriate action, and responds back using speech.

---

## 🚀 Features

* 🎤 Voice Recording from Microphone
* 🧠 Speech-to-Text using OpenAI Whisper
* 🤖 Intent Classification using Neural Networks (MLPClassifier)
* 🔊 Text-to-Speech Responses
* 🌐 Open Websites (Google, YouTube, etc.)
* 🎵 Play Music
* 📰 Fetch News
* 😂 Tell Jokes
* 📅 Date & Time Information
* 🔍 General Query Search
* 💻 Interactive Streamlit Interface

---

## 🏗️ Project Architecture

Speech Input → Whisper Speech Recognition → Intent Prediction Model → Action Engine → Text-to-Speech Response

---

## 🛠️ Technologies Used

* Python
* Streamlit
* OpenAI Whisper
* Scikit-Learn
* Pandas
* NumPy
* Pyttsx3
* SoundDevice
* SciPy
* FFmpeg

---

## 📂 Project Structure

```text
voice-assistant-deep-learning/
│
├── alexa.py
├── Alexa_Voice_Assistant_Sakshi_Gupta.ipynb
├── alexa_data.csv
├── requirements.txt
├── README.md
│
└── assets/
    ├── Project_arch.png
    ├── Speech_to_Text_detailed.png
    └── Action.png
```

---

## ⚙️ Installation

### 1. Clone Repository

```bash
git clone https://github.com/guptasakshi06/voice-assistant-deep-learning.git
cd voice-assistant-deep-learning
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Install FFmpeg

Whisper requires FFmpeg for audio processing.

Download FFmpeg from:

https://www.gyan.dev/ffmpeg/builds/

Add the FFmpeg `bin` folder to your system PATH.

---

## ▶️ Run the Application

```bash
streamlit run alexa.py
```

Open the local Streamlit URL shown in the terminal.

---

## 🧠 Machine Learning Pipeline

### Step 1: Speech Recognition

Voice input is converted into text using OpenAI Whisper.

### Step 2: Text Vectorization

Text commands are transformed into numerical features using TF-IDF Vectorization.

### Step 3: Intent Classification

A Multi-Layer Perceptron (MLP) Neural Network predicts the user's intent.

```python
MLPClassifier(
    hidden_layer_sizes=(50, 25),
    max_iter=500,
    random_state=42
)
```

### Step 4: Action Execution

Based on the predicted intent, the assistant performs actions such as:

* Open Google
* Open YouTube
* Play Music
* Search the Web
* Tell Jokes
* Show News
* Tell Current Date and Time

### Step 5: Text-to-Speech

Responses are converted into speech using Pyttsx3.

---

## 🎯 Example Commands

| Voice Command         | Action                 |
| --------------------- | ---------------------- |
| Open Google           | Opens Google           |
| Open YouTube          | Opens YouTube          |
| Play Music            | Opens Music Search     |
| Tell me a joke        | Speaks a random joke   |
| What's the news today | Opens Google News      |
| What time is it       | Announces current time |

---



## 🔮 Future Improvements

* Real-time Voice Assistant
* Weather API Integration
* Smart Home Automation
* Reminder & Alarm System
* ChatGPT Integration
* Spotify Integration
* Multi-language Support

---

## 👩‍💻 Author

**Sakshi Gupta**



# 🌍 Word Bridge App

A multilingual translation application built with Python and Gradio that enables users to translate text between multiple languages, convert translated text into speech, perform speech-to-text conversion from uploaded audio files, and save translation history.

## 🚀 Features

* 🌐 Translate text between multiple languages
* 🎤 Speech-to-Text conversion from uploaded audio files
* 🔊 Text-to-Speech for translated text
* 📊 Word and character count for input text
* 💾 Save translations for future reference
* 🧹 Clear input and output fields instantly
* 🎨 User-friendly Gradio interface

---

## 🛠️ Technologies Used

* Python
* Gradio
* SpeechRecognition
* Deep Translator
* Google Text-to-Speech (gTTS)
* PyDub

---

## 📋 Supported Languages

The application currently supports:

* English
* Spanish
* French
* German
* Italian
* Portuguese
* Russian
* Chinese (Simplified)
* Chinese (Traditional)
* Japanese
* Korean
* Hindi
* Telugu
* Tamil
* Arabic

---

## 📦 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/word-bridge-app.git
cd word-bridge-app
```

### 2. Install Required Dependencies

```bash
pip install gradio
pip install SpeechRecognition
pip install deep-translator
pip install gtts
pip install pydub
```

Or install all at once:

```bash
pip install gradio SpeechRecognition deep-translator gtts pydub
```

---

## ▶️ Running the Application

Run the following command:

```bash
python app.py
```

The application will launch locally and generate a public Gradio share link.

---

## 📖 How to Use

### Text Translation

1. Enter text in the input box.
2. Select the source language.
3. Select the target language.
4. Click **Translate**.

### Text-to-Speech

1. Translate the text.
2. Click **Listen to Translation**.
3. Play the generated audio output.

### Speech-to-Text

1. Upload an audio file.
2. Click **Upload Audio for Translation**.
3. The recognized text will appear in the input field.

### Save Translation

1. Translate any text.
2. Click **Save Translation**.
3. The translation will be stored in `saved_translations.txt`.

---

## 📁 Project Structure

```text
Word-Bridge-App/
│
├── app.py
├── saved_translations.txt
├── output.mp3
├── README.md
└── requirements.txt
```

---

## 🔮 Future Enhancements

* Real-time voice translation
* Translation history dashboard
* Dark mode support
* Language auto-detection
* Download translated audio
* Cloud database integration

---

## 🤝 Contributing

Contributions are welcome. Feel free to fork the repository, create a new branch, and submit a pull request.

---

## 📄 License

This project is licensed under the MIT License.

---

 

# easySI
python3.8

The first project of a sophomore student: an easy simultaneous interpretation program
How to use:
Download the three language models from Vosk:
https://alphacephei.com/vosk/models/vosk-model-en-us-0.42-gigaspeech.zip
https://alphacephei.com/vosk/models/vosk-model-cn-0.22.zip
https://alphacephei.com/vosk/models/vosk-model-ru-0.42.zip
After downloading, create a "model" folder in your directory and extract the corresponding folders from each zip file into the "model" folder. Then, run the required language's Python script to use it.
Remember to use Voicemeeter to route the computer's audio output to input for recognition; otherwise, only microphone audio will be recognized!



Final Tree Diagram
easySI
│
├── requirements.txt
├── model
│   ├── vosk-model-en-us-0.42-gigaspeech/
│   ├── vosk-model-cn-0.22/
│   └── vosk-model-ru-0.42/
├── gui_cn.py
├── gui_en.py
└── gui_ru.py

This project was completed with the joint effort of my poor skills and GPT. A graphical user interface (GUI) was my final step. Originally, I intended to make the project portable so that it could be run on other people's computers, but I gave up when encountering an error (name 'DBAPIConnection' is not defined) during the use of PyInstaller. This project was treated as a learning exercise and an opportunity to get familiar with GitHub's upload functionality.

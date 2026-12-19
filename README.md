# Real-Time Gesture Recognition with MediaPipe

[![CI](https://github.com/AliTajikPrjacc/RealTime-Gesture-Recognition-using-Mediapipe/actions/workflows/ci.yml/badge.svg)](https://github.com/AliTajikPrjacc/RealTime-Gesture-Recognition-using-Mediapipe/actions/workflows/ci.yml)

Fine-tuning Google's MediaPipe Gesture Recognizer to recognise **21 hand gestures** live from a webcam, with a demo that maps gestures to computer audio controls.

## Key results
Accomplished an improvement from **83% to 88% test accuracy** for 21-gesture recognition, as measured by held-out test performance, by fine-tuning MediaPipe Gesture Recognizer models and building live webcam inference.
- Live webcam inference with MediaPipe Tasks (`LIVE_STREAM` mode) and hand-landmark tracking

## Tech stack
Python · MediaPipe · OpenCV · Jupyter · pycaw (audio control demo) · Spotipy

## Project structure
```
RealTime-Gesture-Recognition-using-Mediapipe/
├── finetuning_handrecognition_model.ipynb  # training / fine-tuning notebook
├── gesture_recognizer.py                   # live webcam recognition
├── audio_controls.py                       # gesture-to-audio-control demo
├── hands_landmark.py                       # rule-based landmark experiment
├── baseline_model.task / custom_model_*.task
└── requirements.txt
```

## How to run
```bash
git clone https://github.com/AliTajikPrjacc/RealTime-Gesture-Recognition-using-Mediapipe.git
cd RealTime-Gesture-Recognition-using-Mediapipe
pip install -r requirements.txt
python gesture_recognizer.py
```
Show gestures to the webcam; press **ESC** to close. The training dataset (a combination of two gesture datasets) is linked from the notebook.

## Notes
`hands_landmark.py` is an experimental rule-based variant using MediaPipe hand landmarks without a trained model. Keep any local API keys in a `.env` file that is never committed (see `.gitignore`).

---

**Author:** Ali Usman Tajik — software engineer (full-stack, AI/ML, DevSecOps), Mardan, Pakistan.  
**Contact:** aliktajik@gmail.com · [LinkedIn](https://www.linkedin.com/in/ali-tajik-b6a3ba3aa) · [GitHub](https://github.com/AliTajikPrjacc)

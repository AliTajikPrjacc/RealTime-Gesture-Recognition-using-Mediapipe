
## Description
- This is a project that showcases finetuning a model and performing gesture recognition of 21 different gestures using Mediapipe from Google.
- The [notebook] shows how I trained the baseline model that achieved 83% accuracy and two finetuned models that achieved 88% accuracy all on the test set.
- The file [gesture_recognizer.py]contains the code base to put the models to use using a live webcam feed. Scroll below to the usage section.
- The file [audio_controls.py]contains the code to control the computer's audio functions.
- The file [hands_landmark.py] is an experimental code snippet that uses hand landmarks from Mediapipe to recognize gestures and if statement to execute a print function whenever the gesture is detected(it doesnt use a pretrained model.
  
## Dataset
- The dataset is a combination of two datasets and you can get it [here](https://drive.google.com/file/d/1ILwgfolCd6Z6ar0WiDld_h-lYKYicWNk/view?usp=sharing). <br>

## Installation
- Clone the repository: `git clone https://github.com/AliTajikPrjacc/RealTime-Gesture-Recognition-using-Mediapipe.git`
- Install dependencies: `pip install -r requirements.txt`

## Usage
- Run the application by running the command `py gesture_recognizer.py` in the terminal.
- Test out with different gestures.
- To close the application press the ESC key.<br>

**About me:** I'm Ali Usman Tajik, a software engineer focused on AI/ML and DevSecOps, based in Mardan, Pakistan. I'm open to junior full-stack, AI/ML and DevOps roles (remote worldwide, or onsite with visa sponsorship). Contact: aliktajik@gmail.com

"# RealTime-Gesture-Recognition-using-Mediapipe" 

🎥 Object Detection Web App

A modern real-time object detection web application built with TensorFlow.js and the COCO-SSD model, capable of detecting objects from both webcam video and uploaded images. The app also includes voice feedback that announces detected objects aloud.

🚀 Features

✅ Real-Time Detection — Detect multiple objects using your webcam in real time.
✅ Image Upload Detection — Upload an image and automatically identify objects within it.
✅ Voice Feedback — The app speaks the name of detected objects aloud.
✅ Sleek UI Design — A glowing, animated interface with gradient effects and smooth transitions.
✅ Cross-Device Support — Works on desktop and mobile browsers.

🧠 Tech Stack

HTML5
CSS3	
JavaScript (ES6)	
TensorFlow.js	-  Running the machine learning model in-browser
COCO-SSD Model	-  Pre-trained object detection model
Web Speech API	-  For text-to-speech (voice output)
WebRTC (getUserMedia) - For accessing the webcam feed

🧠 Model Details

Model Used: COCO-SSD (Single Shot Multibox Detector)
Framework: TensorFlow.js
Classes: Detects 80 common objects such as person, dog, car, bottle, etc.

🔊 Voice Feature

Uses the Web Speech API to provide audible feedback.
Announces detected object names only if:
The object is confidently detected (> 60% confidence)
It’s not the same as the last spoken object (prevents repetition)

🛡️ Permissions

The application requires:
Camera access for real-time detection.
File access (only when uploading an image).


![alt text](image.png)

![alt text](image-1.png)
# ⚽ Task 6 — OpenCV & YOLO

<p align="center">
  <img src="https://viso.ai/wp-content/uploads/2024/10/OPENCV.png" alt="OpenCV logo" width="500"/>
</p>

A concise OpenCV project: develop a computer-vision system to detect football players and the football in the provided video. The system should process the video frame by frame and draw bounding boxes around all detected players and the ball.

---

## 🎯 openCV task Objectives

- [OpenCV Task pdf](data/openCV%20task.pdf) → Contains objectives and hints for openCV task
- [football clip](data/footballvideo.mp4) → the video on which you need to perform your task

---

## ⚙️ Implementation Requirements

- Implement the detection logic yourself using OpenCV primitives.
- Allowed libraries:
  - `cv2` (OpenCV)
  - `numpy`
  - Do not use end-to-end black-box trackers or pre-made commercial tracking pipelines (e.g., YOLO, Faster R-CNN for detection, or DeepSORT for multi-object tracking

### Suggested OpenCV Techniques

| Technique | Purpose |
|---|---|
| BGR to HSV conversion | Identify jersey and ball colors |
| HSV masking | Isolate objects based on color |
| Grayscale conversion | Simplify image processing |
| Gaussian blur | Reduce image noise |
| Thresholding | Separate objects from the background |
| Erosion and dilation | Remove noise and improve masks |
| Contour detection | Identify object boundaries |
| Bounding rectangles | Draw boxes around detected objects |
| Background subtraction | Identify moving players |

---

**OpenCV Tutorial:**

- [OpenCV Python Tutorial](https://youtu.be/oXlwWbU8l2o?si=fjuMKfss1f8XVmgw)
- [Geeks for Geeks documentation](https://www.geeksforgeeks.org/python/opencv-python-tutorial/)

---

## Important Notes

- The primary objective is to detect and draw bounding boxes around the football and all visible players.
- Team classification and player counting are additional requirements.
- The implementation must use traditional OpenCV techniques rather than pre-trained deep-learning detection models.
- Detection accuracy should be prioritized, especially when players overlap or the football moves rapidly.

---

---

# ✊✋✌️ Task — YOLO (Rock-Paper-Scissors Detection & Scorekeeper)

A concise YOLO project: develop a computer-vision system to detect hands and classify Rock, Paper, and Scissors gestures in real time from a webcam or video feed. The system should process frames continuously, draw bounding boxes around detected hands, and maintain a live game score.

---

## 🎯 Objectives

- Detect hands throughout the webcam or video feed.
- Classify each detected gesture into `Rock`, `Paper`, or `Scissors`.
- Draw bounding boxes around detected hands.
- Distinguish valid hand gestures from background objects and non-gesture frames.
- Track round outcomes and maintain a live score (Player vs. AI or 2-Player).
- Process the video frame by frame and display the detection and score results.

---

## Features to Implement

### ✊✋✌️ Gesture Detection

- Detect hands in each frame using a custom-trained YOLO model.
- Filter detections using confidence and IoU thresholds to reduce false positives.
- Handle variations in lighting, hand orientation, and left/right hands.
- Draw a bounding box around each detected hand.
- Display the gesture label (`Rock`, `Paper`, or `Scissors`) and confidence score above the bounding box.

### 🧮 Scorekeeping & Round Logic

- Buffer recent frame predictions (majority voting) to prevent single-frame flickering.
- Implement a round state machine and cooldown timer so one gesture is not double-counted.
- Determine the winner for each round using standard Rock-Paper-Scissors rules.
- Support Player vs. AI scoring (or left-to-right hand sorting for 2-Player mode).
- Allow resetting the score on demand (e.g., pressing `r`).

### 📊 Detection Visualization

- Display the live score (e.g., `You`, `AI`, `Ties`) on each frame.
- Display the latest round outcome and current round status (`READY` / `COOLDOWN`).
- Update bounding boxes smoothly as hands move.
- Display the processed live webcam feed with all detection and score overlays.

---

## ⚙️ Implementation Requirements

- Implement the training and inference pipeline in Python using Ultralytics YOLO.
- Allowed libraries:
  - `ultralytics` (YOLO)
  - `cv2` (OpenCV)
  - `numpy`
  - Python standard library modules (`time`, `random`, `collections`)

### Suggested YOLO & CV Techniques

| Technique | Purpose |
|---|---|
| Dataset preparation (`data.yaml`) | Define `rock`, `paper`, `scissors` classes and train/val splits |
| Custom YOLO training (`yolo train`) | Fine-tune a lightweight model (e.g., `yolo26n.pt`) on hand gestures |
| Confidence & IoU filtering | Suppress duplicate or low-confidence detections |
| Temporal smoothing (`deque` / majority vote) | Stabilize gesture predictions across frames |
| Round state machine & cooldown | Prevent score double-counting on continuous frames |
| OpenCV overlays (`cv2.rectangle`, `cv2.putText`) | Draw bounding boxes, gesture labels, and the scoreboard |

---

## 📝 Deliverables

1) A working Python script or notebook that:

- Reads the provided football video.
- Detects the football and visible players.
- Draws bounding boxes around:
  - Football (yellow bounding box).
  - Team A players (green bounding boxes).
  - Team B players (blue bounding boxes).
- Displays labels for each detected object.
- Displays the number of detected players from each team.
- Displays or saves the processed video.

2) A working Python script or notebook (along with trained weights or training instructions) that:

- Loads a YOLO model trained on `rock`, `paper`, and `scissors`.
- Reads live frames from a webcam (or a provided test video).
- Draws bounding boxes around detected hands with distinct colors or labels for:
  - `Rock`
  - `Paper`
  - `Scissors`
- Displays labels and confidence scores for each detected gesture.
- Evaluates round outcomes and updates the scoreboard in real time.
- Displays or saves the processed video feed.

---

## 📚 Resources

- [Ultralytics YOLO Documentation](https://docs.ultralytics.com/)
- [OpenCV Python Tutorial](https://youtu.be/oXlwWbU8l2o?si=fjuMKfss1f8XVmgw)

---

## ⚠️ Important Notes

- Pretrained COCO models do not include `rock`, `paper`, or `scissors` classes, so fine-tuning on a custom or public hand-gesture dataset is required.
- Include diverse backgrounds, lighting conditions, hand angles, and negative (no-hand) samples in the dataset to improve generalization.
- Prioritize stable gesture locking and accurate scorekeeping over raw frame rate.
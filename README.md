# ⚽ Task 6 — OpenCV (Football Player & Ball Detection)

<p align="center">
  <img src="https://viso.ai/wp-content/uploads/2024/10/OPENCV.png" alt="OpenCV logo" width="500"/>
</p>

A concise OpenCV project: develop a computer-vision system to detect football players and the football in the provided video. The system should process the video frame by frame and draw bounding boxes around all detected players and the ball.

---

## 🎯 openCV task Objectives

- [OpenCV Task pdf](data/openCV%20task.pdf) → Contains objectives and hints for openCV task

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

## 📝 Deliverables

A working Python script or notebook that:

- Reads the provided football video.
- Detects the football and visible players.
- Draws bounding boxes around:
  - Football (yellow bounding box).
  - Team A players (green bounding boxes).
  - Team B players (blue bounding boxes).
- Displays labels for each detected object.
- Displays the number of detected players from each team.
- Displays or saves the processed video.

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
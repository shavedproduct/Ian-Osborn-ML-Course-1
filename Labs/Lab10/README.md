# 📹 Lab 10: Video Object Tracking

**Author:** Ian Osborn  
**Course:** ITAI Machine Learning  
**Notebook File:** [`ITAI1378_Lab10_Osborn.ipynb`](./ITAI1378_Lab10_Osborn.ipynb)  

---

## 🎯 Purpose & Objectives

The primary objective of Lab 10 is to implement and evaluate real-time multi-object detection and tracking on video feeds using modern deep learning architectures (YOLOv8) combined with tracking algorithms (ByteTrack and BoT-SORT).

---

## 🔬 Methodology & Implementation

1. **Object Detection:**
   * Utilized Ultralytics `YOLOv8n` (Nano model) pre-trained on the COCO dataset for high-speed object detection.
   * Extracted bounding boxes, class predictions, and confidence scores across video frames.

2. **Multi-Object Tracking:**
   * Integrated **ByteTrack** for associating low-score detection bounding boxes to preserve object tracks through occlusions.
   * Tested **BoT-SORT** to compare trajectory smoothing and re-identification performance.

3. **Zone Counting & Visualization:**
   * Defined line-crossing zones and polygon box zones using `supervision` and `OpenCV` to count object entries/exits in real time.

---

## 📊 Key Results & Insights

* **Detection Speed:** YOLOv8 Nano provided fast frame-per-second (FPS) processing suitable for real-time video streams.
* **Tracker Comparison:** ByteTrack proved more resilient against temporary occlusions, whereas BoT-SORT showed smoother trajectory vectors in high-density pedestrian videos.

---

## 🧠 Challenges Faced & Solutions

* **Challenge:** High computational overhead when processing raw 1080p video streams.
* **Solution:** Rescaled video processing resolution to 640x360 for detection inference while maintaining overlay drawing on full resolution.

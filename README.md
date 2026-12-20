# flower-detection-yolov8

# Flower Detection with YOLOv8
CSC 126 Final Project

Group members: Demart D. Cogtas, Eleanore Barata

Dataset: Flowers by prathyush (Roboflow Universe), CC BY 4.0
https://universe.roboflow.com/prathyush/flowers-m5kiq
Our version 1: split 207/59/30, Auto-Orient, resize 640x640,
flip, rotation +/-15 degrees, brightness +/-20%, 3x augmentation on train.

Model: YOLOv8s, 30 epochs, image size 640, batch 16.
Test results: precision 0.732, recall 0.620, mAP50 0.658, mAP50-95 0.360.

Files:
- flower_detection.ipynb: training, evaluation and inference
- flower_detection.py: the same code as a Python script

Video: https://youtu.be/w6e2qRnqnSU?si=CSe_85u9uul68aze

Note: replace YOUR_API_KEY with your own Roboflow API key to run the notebook.

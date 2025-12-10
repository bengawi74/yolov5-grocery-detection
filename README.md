A complete object detection project using YOLOv5 to identify grocery items from images.
This project includes dataset preparation, model training, evaluation (precision, recall, mAP), and visualized predictions—built as part of my Applied AI Solutions Development program at George Brown College.
---

## Project Goals

- Build a small object detection model using YOLOv5  
- Organize the grocery dataset into train/validation/test splits  
- Train the model and read the metrics from YOLOv5 training output  
- Explain precision, recall, AP, and mAP@0.5 vs mAP@0.5:0.95 in simple terms  
- Visualize training curves and sample detections  

---

## Repository Structure

```text
yolov5-grocery-detection/
├── notebooks/
│   ├── Anwar_YOLOv5.ipynb
│   └── anwar_yolov5_1.ipynb
├── config/
│   └── mock_config.yaml
├── data/
│   └── README.md
├── results/
│   └── (add plots here, example: confusion_matrix.png)
└── README.md

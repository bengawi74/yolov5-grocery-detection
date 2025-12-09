# YOLOv5 Grocery Object Detection – Math/ML Project

This project is part of my Applied AI Solutions Development program at George Brown College.  
I used YOLOv5 to detect grocery items in images and focused mainly on understanding and explaining evaluation metrics such as precision, recall, and mAP.

The notebooks in this repository show how I set up the dataset, trained the model, and analyzed the results.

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

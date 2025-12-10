A complete object detection project using YOLOv5 to identify grocery items from images.
This project includes dataset preparation, model training, evaluation (precision, recall, mAP), and visualized predictions—built as part of my Applied AI Solutions Development program at George Brown College.
---
## Project Goals

- Build a YOLOv5 object detection model for grocery products (cans, bottles, boxes, etc.)
- Organize the dataset into train / validation / test splits
- Train the model and track metrics: precision, recall, mAP@0.5, and mAP@0.5:0.95
- Plot training curves (loss, precision, recall, mAP) from YOLOv5 results
- Visualize sample predictions with bounding boxes on grocery images
- Summarize what the model learned and where it can be improved

---

## Repository Structure
.
├── config/                 # YAML configuration files (training, dataset paths)
├── data/                   # Dataset folders (train/val/test images + labels)
├── notebooks/              # Jupyter notebooks for EDA, training, and evaluation
├── README.md               # Project documentation


## Installation & Requirements

To run this project locally, install the required libraries and set up YOLOv5.

### 1. Clone the repository
```bash
git clone https://github.com/bengawi74/yolov5-grocery-detection.git
cd yolov5-grocery-detection

python3 -m venv venv
source venv/bin/activate    # macOS/Linux
python3 -m venv venv
source venv/bin/activate    # macOS/Linux
pip install -r requirements.txt
pip install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cpu
pip install matplotlib numpy pandas tqdm

data/
 ├── images/
 │   ├── train/
 │   ├── val/
 │   └── test/
 └── labels/
     ├── train/
     ├── val/
     └── test/

## How to Run the Project

### 1. Train the YOLOv5 model
Run the YOLOv5 training script with your dataset:

```bash
python yolov5/train.py \
  --img 640 \
  --batch 16 \
  --epochs 50 \
  --data config/grocery.yaml \
  --weights yolov5s.pt \
  --project runs/train \
  --name grocery_training

python yolov5/val.py \
  --weights runs/train/grocery_training/weights/best.pt \
  --data config/grocery.yaml \
  --img 640

python yolov5/detect.py \
  --weights runs/train/grocery_training/weights/best.pt \
  --source inference/ \
  --img 640 \
  --conf 0.25

runs/detect/exp/

## Results

This project produced a working YOLOv5 model that can detect multiple grocery items per image.

Example metrics from the final trained model:

- Precision: ~0.xx  
- Recall: ~0.xx  
- mAP@0.5: ~0.xx  
- mAP@0.5:0.95: ~0.xx  

(These values can be updated based on the final training run.)

The training curves (`results.png`), confusion matrix, and sample prediction images are included in the YOLOv5 `runs/` directory and can be viewed to better understand the model’s performance.

---

## Learning Outcomes

From this project I practiced:

- Preparing a custom dataset for YOLOv5 (images + label files, train/val/test splits)
- Configuring YOLOv5 using YAML files (data and training configs)
- Training and evaluating an object detection model using standard metrics (precision, recall, mAP)
- Running inference on new images and interpreting bounding box predictions
- Using virtual environments and a `requirements.txt` file to make the project reproducible




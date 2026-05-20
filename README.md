# Pollen Foraging Vision Tracker 🐝

[![YOLO26](https://img.shields.io/badge/YOLO-26-blue.svg)](https://ultralytics.com)
[![Python 3.12](https://img.shields.io/badge/Python-3.12-yellow.svg)](https://www.python.org/)

This project uses computer vision to automatically track bees returning to a hive. Tracking bee traffic helps us understand colony health and local biodiversity without having to open the hive and disturb the bees. 

This was built during my computer vision internship at iHub-Data, IIIT Hyderabad.

**Inference Demo:**
> ![Inference Demo](final_bee_tracker_real.gif)

## How It Works
I built a custom dataset from high-speed Flow Hive footage and trained a YOLO model to track the bees.

* **Data Prep:** Extracted video frames at 2 FPS to eliminate motion blur. 
* **Labeling:** Hand-labeled 140 images (100 train, 40 val) with tight bounding boxes using Label Studio.
* **Optimization:** Downscaled all images to `384px` wide to speed up training, while keeping the normalized bounding box coordinates intact.
* **Training:** Trained a custom YOLO26 Nano model for 30 epochs on a local CPU. 
* **Results:** Reached a validation mAP50 of `0.654` on the initial proof-of-concept run.

## How to Run It

**1. Clone the repo and set up the environment:**

```bash
git clone [https://github.com/rashmikanna/IIIT-iHub-CV-Internship.git](https://github.com/rashmikanna/IIIT-iHub-CV-Internship.git)
cd IIIT-iHub-CV-Internship 
python3 -m venv env 
source env/bin/activate
pip install ultralytics
```

**2. Run inference on a test folder:**
```bash
yolo task=detect mode=predict model=runs/detect/train-3/weights/best.pt source=custom_dataset/images/test/ save=True
```
**3. Stitch the output back into a video:**
```bash
ffmpeg -framerate 2 -pattern_type glob -i 'runs/detect/predict/*.jpg' -c:v libx264 -pix_fmt yuv420p output_tracking.mp4
```
## What's Next
This current version is a proof-of-concept. Because it was trained on only 100 images for 30 epochs, it struggles slightly with dense swarms.

To make this production-ready, I plan to:

Scale the dataset to 2,000+ hand-labeled images.

Move training to a GPU instance to run more epochs.

Extract the [x, y, w, h] coordinates from the outputs to build an automated, real-time bee counter.
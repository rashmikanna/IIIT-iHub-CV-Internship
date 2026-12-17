# Pollen Foraging CV Tracker 

[![YOLO26](https://img.shields.io/badge/YOLO-26-blue.svg)](https://ultralytics.com)
[![Python 3.12](https://img.shields.io/badge/Python-3.12-yellow.svg)](https://www.python.org/)

This project uses computer vision to detect bees in video, as a first step towards automatically tracking pollen foraging at the hive. Watching bee traffic helps us understand colony health and local biodiversity without having to open the hive and disturb the bees.

This was built during my computer vision internship at iHub-Data, IIIT Hyderabad.

**Inference Demo:**
> ![Inference Demo](final_bee_tracker_real.gif)

## Why Pollen?

Pollen is a colony's main source of protein, and foragers carry it home in visible loads on their hind legs. How much comes in depends on what is flowering nearby, the weather and what the colony needs. Counting pollen-carrying bees could give a simple signal of foraging success and, over time, of changes in the local environment.

## How It Works
I built a custom dataset from high-speed Flow Hive footage and trained a YOLO model to track the bees.

* **Data Prep:** Extracted video frames at 2 FPS to eliminate motion blur. 
* **Labeling:** Hand-labeled 140 images (100 train, 40 val) with tight bounding boxes using Label Studio.
* **Optimization:** Downscaled all images to `384px` wide to speed up training, while keeping the normalized bounding box coordinates intact.
* **Training:** Trained a custom YOLO26 Nano model for 30 epochs on a local CPU. 
* **Results:** Reached a validation mAP50 of `0.654` on the initial proof-of-concept run.

## What I Learned
* Pretrained models don't cover insects. The stock YOLO26 model spotted the moving bees but called them people or trucks, which is why I built a custom dataset.
* Dense clusters are hard to cover. The model finds large, isolated bees but misses most of them in crowded scenes.

## What's Next

This current version is a proof-of-concept that detects bees. Version 2 is in progress, and I plan to:

Train on a larger dataset with both bee and pollen labels, using a GPU.
Test on footage the model has never seen.
Track individual bees and count the ones returning with pollen.

## Credits

Source footage © 2015 honeyflow.com, film by Mirabai Nicholson-McKellar. Used here for learning.

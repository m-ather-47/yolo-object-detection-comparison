# YOLO Object Detection Comparison

This notebook compares object detection using YOLOv7, YOLOv8, and YOLOv9 models in Google Colab.

## File
- `yolo-object-detection-comparison.ipynb`

## Description
The notebook:
- prepares input images for detection
- runs YOLOv8 inference with `ultralytics`
- clones and executes YOLOv7 and YOLOv9 repositories
- saves detection results for each model
- provides comparison output folders for YOLOv7, YOLOv8, and YOLOv9

## How to run
1. Open the notebook in Google Colab.
2. Upload images when prompted.
3. Run each section in order.

## Requirements
- `ultralytics`
- `torch`
- `opencv-python`
- `numpy`
- `matplotlib`

## Notes
- The notebook is intended for Colab and uses `/content` paths.
- The YOLOv7 and YOLOv9 steps install dependencies and may take time.
- Ensure GPU runtime is enabled for best performance.

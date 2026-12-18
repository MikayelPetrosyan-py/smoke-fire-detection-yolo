# Smoke and Fire Detection with YOLO11n

A computer-vision project that detects **smoke** and **fire** in images with a fine-tuned YOLO11n model. The notebook documents dataset checks, YOLO-format annotation cleanup, training, and visual comparison of predictions with ground-truth boxes.

[Հայերեն տարբերակը](README.hy.md)

## Detection examples

![YOLO smoke and fire prediction examples](assets/prediction-grid.png)

| Ground truth and model prediction | More test examples |
|---|---|
| ![Ground truth compared with prediction](assets/ground-truth-vs-prediction.png) | ![Nine ground-truth and prediction comparisons](assets/multiple-ground-truth-vs-predictions.png) |

## Dataset

The dataset contains two classes, smoke and fire, across 21,527 images. Its train, validation, and test splits contain 14,122, 3,099, and 4,306 images, respectively.

| Split | Images |
|---|---:|
| Train | 14,122 |
| Validation | 3,099 |
| Test | 4,306 |
| **Total** | **21,527** |

Dataset images are intentionally excluded from this GitHub repository because the local dataset is about 3 GB. Place the files in the following structure:

~~~text
data/
├── train/
│   ├── images/
│   └── labels/
├── val/
│   ├── images/
│   └── labels/
└── test/
    ├── images/
    └── labels/
~~~

The notebook checks image/label pairing, class IDs, normalized box coordinates, empty-label files, corrupted images, and duplicate images across splits. It fixes small bounding-box overflows after creating label backups. The original notebook run reported no missing labels, missing images, invalid labels, corrupted images, or cross-split duplicate groups.

## Model and training

The notebook initializes a pretrained **YOLO11n** detector and contains a CPU quick-trial cell configured for up to 10 epochs on 1% of the training data. The project includes the best.pt checkpoint found beside the notebook.

A separate local run-configuration file records a 20-epoch, full-data CPU run at image size 416 and batch size 8. The corresponding run directory did not contain a metrics CSV or a final checkpoint, so this repository makes no numerical precision, recall, or mAP claim. The screenshots are qualitative examples, not a benchmark.

## Run the notebook

1. Create and activate a Python environment.
2. Install dependencies with pip install -r requirements.txt.
3. Place the dataset in the data/ folder using the structure shown above. Each split should contain images/ and labels/ folders.
4. Start Jupyter from the repository root and open smoke_fire_detection.ipynb.

The notebook creates a machine-specific data_local.yaml from the local data/ directory. The checked-in data.yaml is a portable dataset configuration.

To use the saved model in Python:

~~~python
from ultralytics import YOLO

model = YOLO("weights/best.pt")
results = model.predict("path/to/image.jpg", conf=0.25)
~~~

## Repository contents

- smoke_fire_detection.ipynb — dataset inspection, annotation validation/cleanup, YOLO11n training trial, and prediction comparisons.
- weights/best.pt — trained checkpoint supplied with the local project.
- assets/ — prediction and ground-truth comparison images.
- data.yaml — portable YOLO dataset configuration.

This project is a computer-vision demonstration and is not a certified fire alarm or a substitute for emergency-response systems. Follow the dataset and model terms when reusing them.

# Airport Runway Structure Detection in Aerial Images

## 📌 Project Overview

This project focuses on detecting airport runway structures, taxiways, and other straight, parallel structures in aerial images using Computer Vision and OpenCV.

The project implements a classical image processing pipeline to enhance image quality, detect edges, identify straight line segments, filter approximately parallel lines, and mark potential infrastructure regions using bounding boxes.

The project uses traditional Computer Vision techniques without deep learning or model training.

## 🎯 Objectives

- Load aerial images from the Aerial Image Dataset (AID).
- Improve image contrast and reduce noise.
- Detect edges and straight line segments.
- Identify approximately parallel lines.
- Generate bounding boxes around candidate structures.
- Analyze line orientations using a histogram.

## 📂 Dataset

**Aerial Image Dataset (AID)**

- Dataset Name: Aerial Image Dataset
- Hugging Face ID: `blanchon/AID`
- Loading Method: Streaming Mode
- Sample Images: 4

The dataset is loaded using Hugging Face Datasets in streaming mode, allowing images to be accessed when needed.

## 🛠️ Technologies Used

- Python
- OpenCV
- NumPy
- Matplotlib
- Pillow
- Hugging Face Datasets

## ⚙️ Algorithms Used

| Algorithm | Purpose |
|---|---|
| Grayscale Conversion | Converts RGB images into grayscale |
| CLAHE | Enhances local image contrast |
| Bilateral Filtering | Reduces noise while preserving edges |
| Canny Edge Detection | Detects edges in aerial images |
| Hough Line Transform | Detects straight line segments |
| Parallel Line Filtering | Identifies approximately parallel lines |
| Bounding Box | Marks candidate infrastructure regions |
| Histogram | Analyzes line orientations |

## 🔄 Project Workflow

1. Load the AID dataset using streaming mode.
2. Display sample aerial images.
3. Convert the selected image into grayscale.
4. Apply CLAHE for contrast enhancement.
5. Apply bilateral filtering for noise reduction.
6. Perform Canny edge detection.
7. Detect straight lines using Probabilistic Hough Transform.
8. Compare line angles to identify parallel lines.
9. Generate a bounding box around candidate structures.
10. Plot a histogram of detected line orientations.

## 📊 Parameters Used

| Technique | Parameters |
|---|---|
| CLAHE | clipLimit = 3.0, tileGridSize = (8, 8) |
| Bilateral Filter | d = 9, sigmaColor = 75, sigmaSpace = 75 |
| Canny | Thresholds = 50, 150 |
| HoughLinesP | rho = 1, theta = pi/180 |
| Hough Threshold | 80 |
| Minimum Line Length | 100 |
| Maximum Line Gap | 20 |
| Parallel Line Threshold | 5 degrees |
| Bounding Box Margin | 10 pixels |

## 📈 Results

The pipeline was tested on an airport aerial image from the AID dataset.

The following results were obtained:

- **Lines detected:** 148
- **Parallel line segments retained:** 16,712
- **Main line direction:** Approximately 5° to 7.5°

The notebook generates visual outputs showing:

- Original aerial image
- Grayscale image
- CLAHE enhanced image
- Bilateral filtered image
- Canny edge map
- Hough line detection
- Parallel line candidates
- Final bounding box
- Line orientation histogram

## ⚠️ Limitations

- The parallel line filtering method may count the same line multiple times.
- Some detected lines may belong to taxiways and apron structures.
- The bounding box may cover a large portion of the image instead of isolating only the runway.
- Only one airport image was used for the reported results.
- Detection accuracy could not be measured because labelled test data was not used.

## 🚀 Future Improvements

- Remove duplicate and overlapping line segments.
- Improve parallel line filtering.
- Use line length and spacing for better detection.
- Improve bounding box accuracy.
- Test the pipeline on more airport images.

## 📁 Repository Structure

```text
Airport-Runway-Structure-Detection/
│
├── airport_runway_detection.ipynb
├── project_report_airport_runway_detection.docx
└── README.md

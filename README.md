# Car Detection Using OpenCV Haar Cascade Classifier

## Project Overview
This project implements a real-time car detection system using Python and OpenCV. It uses a Haar Cascade Classifier to detect cars in a video file and highlights detected vehicles using rectangular bounding boxes.

The system processes video frames individually, converts them into grayscale images, and identifies cars using the pre-trained Haar Cascade model.

## Objectives
- Detect cars in video footage.
- Implement Haar Cascade Classifier using OpenCV.
- Process video frames using computer vision techniques.
- Draw bounding boxes around detected cars.
- Display detected vehicles in real time.

## Technologies Used
- Python
- OpenCV (cv2)
- Haar Cascade Classifier
- Computer Vision

## Project Structure

```text
Car-Detection-OpenCV/
│
├── haarcascade_car.xml
├── car_detection.py
├── cars.avi
└── README.md
```

## Installation

### 1. Install Python
Download Python from:
https://www.python.org/downloads/

### 2. Install OpenCV

Open your terminal or command prompt and run:

```bash
pip install opencv-python
```

### 3. Download Haar Cascade XML
Download the car detection XML classifier and save it in your project folder.

### 4. Add Video File
Place your car video (`cars.avi`) inside the project folder.

## How to Run

1. Clone or download this project.
2. Open the project folder in VS Code.
3. Update the XML classifier and video file paths in the Python script.
4. Run the following command:

```bash
python car_detection.py
```

5. The video window will display detected cars with yellow bounding boxes.
6. Press ESC to exit the application.

## Working Methodology

1. **Load Classifier:** Load the pre-trained Haar Cascade XML file.
2. **Read Video:** Capture video frames using `cv2.VideoCapture()`.
3. **Grayscale Conversion:** Convert each frame into grayscale using `cv2.cvtColor()`.
4. **Car Detection:** Use `detectMultiScale()` to identify cars.
5. **Bounding Boxes:** Draw rectangles around detected cars using `cv2.rectangle()`.
6. **Display Output:** Display the processed video using `cv2.imshow()`.

## Important OpenCV Functions

| Function | Description |
|---|---|
| `cv2.CascadeClassifier()` | Loads the Haar Cascade model |
| `cv2.VideoCapture()` | Reads video files |
| `cv2.cvtColor()` | Converts frames to grayscale |
| `detectMultiScale()` | Detects cars |
| `cv2.rectangle()` | Draws bounding boxes |
| `cv2.imshow()` | Displays video |
| `cv2.waitKey()` | Controls frame display and keyboard input |
| `cap.release()` | Releases video resources |

## Output
The application displays a video with yellow rectangular bounding boxes around detected cars.

## Applications
- Vehicle detection systems
- Traffic monitoring
- Road surveillance
- Intelligent transportation systems
- Computer vision applications

## Future Improvements
- Count the total number of detected cars.
- Implement real-time webcam-based vehicle detection.
- Improve detection accuracy.
- Integrate vehicle tracking.
- Use YOLO for advanced vehicle detection.


## Conclusion
This project demonstrates how computer vision and Haar Cascade Classifiers can be used for vehicle detection in video footage using Python and OpenCV.

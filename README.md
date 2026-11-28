# 🛡️ AI-Powered Smart Surveillance and Object Detection System

### Intelligent Video Monitoring | Computer Vision | Real-Time Object Analysis

An AI-driven surveillance project that combines Computer Vision and Deep Learning techniques to analyze images and videos. The system integrates image enhancement, object detection, face detection, motion analysis, object tracking and Optical Character Recognition (OCR) into a unified interactive dashboard.

The goal is to demonstrate how multiple computer vision techniques can work together to support intelligent visual monitoring and automated scene analysis.

---

## 🚀 Project Overview

Traditional surveillance systems primarily record video footage and require manual monitoring. This project explores a more intelligent approach by applying AI-based techniques to extract meaningful information from images and video streams.

Users can upload an image or video and analyze it through different computer vision modules. The system generates visual outputs, detected object information and analysis reports through an interactive Gradio interface.

## ✨ Key Features

- **Image Processing:** Image loading, resizing, grayscale conversion and CLAHE-based enhancement.
- **Image Segmentation:** Canny edge detection, binary thresholding and contour-based segmentation.
- **Feature Extraction:** Histogram of Oriented Gradients (HOG) feature extraction and visualization.
- **Face Detection:** Face detection using the Viola-Jones approach with Haar Cascade.
- **AI Object Detection:** Object detection using the pretrained YOLOv8 model.
- **Motion Detection:** Moving-region detection using MOG2 background subtraction.
- **Optical Flow:** Motion vector visualization using the Farneback algorithm.
- **Object Tracking:** Object tracking with persistent IDs using YOLOv8 and ByteTrack.
- **Text Recognition:** Image and sampled video-frame text extraction using Tesseract OCR.
- **Interactive Dashboard:** Image and video analysis through a Gradio-based interface.

## 🧠 System Modules

| Module | Functionality | Technology |
|---|---|---|
| 01 | Image Processing | OpenCV, CLAHE |
| 02 | Image Segmentation | Canny, Thresholding, Contours |
| 03 | Feature Extraction | HOG, Scikit-image |
| 04 | Face Detection | Haar Cascade |
| 05 | Object Detection | YOLOv8 |
| 06 | Motion Detection | MOG2, Farneback Optical Flow |
| 07 | Object Tracking | YOLOv8, ByteTrack |
| 08 | Optical Character Recognition | Tesseract OCR |
| 09 | Interactive Dashboard | Gradio |

## 🛠️ Technology Stack

**Programming Language**
- Python

**Computer Vision & AI**
- OpenCV
- YOLOv8 (Ultralytics)
- Scikit-image
- Scikit-learn

**Image Processing & Data Handling**
- NumPy
- Matplotlib
- Pandas

**Text Recognition**
- Pytesseract
- Tesseract OCR Engine

**Dashboard**
- Gradio

**Development Environment**
- Google Colab
- Jupyter Notebook
- Git & GitHub

## ⚙️ Project Workflow

1. Upload an image or surveillance video.
2. Process and enhance the input using image-processing techniques.
3. Perform segmentation and extract visual features.
4. Detect faces and objects using trained/pretrained detection models.
5. Analyze video motion using background subtraction and optical flow.
6. Track detected objects across video frames.
7. Extract readable text using OCR.
8. Display processed results and analysis reports in the interactive dashboard.

## 📂 Repository Structure

```text
AI-Powered-Smart-Surveillance/
│
├── AI_Powered_Smart_Surveillance_GitHub.ipynb
│
├── README.md
│
└── AI_Smart_Surveillance/
    ├── images/
    ├── videos/
    ├── outputs/
    └── models/
```

*The project folders are created by the notebook when the relevant setup cell is executed.*

## 💻 Installation & Setup

### Option 1: Run using Google Colab (Recommended)

1. Clone or download this repository.
2. Open Google Colab.
3. Upload `AI_Powered_Smart_Surveillance_GitHub.ipynb`.
4. Select **Runtime → Run all**.
5. Upload the required image or video whenever prompted.
6. Wait for the modules to execute and the Gradio dashboard to launch.

### Option 2: Run Locally

**Step 1: Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/AI-Powered-Smart-Surveillance.git
```

**Step 2: Navigate to the project**

```bash
cd AI-Powered-Smart-Surveillance
```

**Step 3: Create a virtual environment**

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

**Step 4: Install Python dependencies**

```bash
pip install opencv-python numpy matplotlib pandas scikit-learn ultralytics pytesseract scikit-image gradio
```

**Step 5: Install Tesseract OCR**

Tesseract is a separate system dependency.

- Windows: Install it using the [Tesseract OCR Windows installer](https://github.com/UB-Mannheim/tesseract/wiki).
- Ubuntu:

```bash
sudo apt-get install tesseract-ocr
```

**Step 6: Launch the notebook**

```bash
jupyter notebook
```

Open the project notebook and execute its cells in sequence.

*Note: The notebook currently uses Google Colab upload utilities. For local execution, replace `google.colab.files.upload()` with a local file path or an appropriate file picker. Also configure the Tesseract executable path if it is not available in your system PATH.*

## 📊 Expected Outputs

The project generates visual and textual outputs, including:

- Enhanced and grayscale images
- Canny edge maps and segmented images
- HOG feature visualizations
- Face detection results
- YOLO object detection with bounding boxes and confidence scores
- Motion masks and optical flow visualizations
- Object tracking videos and tracking summaries
- Extracted text from images and video frames
- Image and video surveillance analysis reports

## 🔍 Important Implementation Details

- YOLOv8 uses the pretrained `yolov8n.pt` model.
- Object tracking uses the ByteTrack tracker.
- Face detection uses OpenCV's pretrained Haar Cascade classifier.
- Motion detection uses the MOG2 background subtraction algorithm.
- Farneback Optical Flow demonstrates movement between consecutive frames.
- OCR on video is performed on sampled frames rather than every frame.
- The Gradio dashboard provides separate Image Surveillance and Video Surveillance tabs.

## ⚠️ Limitations

- Detection accuracy depends on image quality, lighting, object visibility and model performance.
- Haar Cascade face detection may miss faces in difficult angles or conditions.
- OCR performance depends on text clarity, resolution and image quality.
- YOLOv8 pretrained weights may need to be downloaded during the first execution.
- Processing speed depends on available CPU/GPU resources.
- This project is an academic prototype and should not be treated as a complete production-grade security system.

## 🔮 Future Enhancements

- Real-time CCTV camera integration.
- Advanced face recognition with appropriate privacy safeguards.
- Person and vehicle-specific detection and analytics.
- Restricted-area intrusion alerts.
- Email or mobile notifications for suspicious activity.
- Database integration for surveillance event history.
- Cloud-based deployment and scalable monitoring.
- Advanced anomaly detection using deep learning.

## 🎯 Project Objective

To explore the practical integration of Artificial Intelligence, Deep Learning and Computer Vision for building an intelligent surveillance prototype capable of extracting useful information from visual data.

## 👩‍💻 Author

**Nitu Rawat**

B.Tech – Computer Science and Engineering (Artificial Intelligence & Machine Learning)

**GitHub:** [github.com/nitu-rawat](https://github.com/nitu-rawat)

**LinkedIn:** [linkedin.com/in/nitu-rawat-a17417299](https://linkedin.com/in/nitu-rawat-a17417299)

---

⭐ If you find this project interesting, consider giving the repository a star!

*Built with Python, Computer Vision and AI.*

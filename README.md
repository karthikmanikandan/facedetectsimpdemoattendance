# facedetectsimpdemoattendance

# Face Recognition Attendance System

A **Python-based Face Recognition Attendance System** that automatically records student attendance using a webcam. The system captures face images, trains a recognition model, and marks attendance when a known face is detected.

---

# Features

* Capture student face images
* Train a face recognition model
* Detect and recognize faces in real time
* Automatically mark attendance
* Store student details and attendance records
* Simple Python implementation using OpenCV

---

# Project Structure

```
FaceRecognitionAttendance/
│
├── Attendance/                # Stores attendance records
├── StudentDetails/            # Student information files
├── TrainingImage/             # Captured face images
├── TrainingImageLabel/        # Trained model files
│
├── Capture_Image.py           # Capture images from webcam
├── Train_Image.py             # Train the face recognition model
├── Recognize.py               # Recognize faces and mark attendance
├── Homepage.py                # Main interface of the system
├── check_camera.py            # Camera test script
│
├── haarcascade_frontalface_default.xml   # Face detection model
├── Trainner.yml               # Trained recognition model
```

---

# Technologies Used

* Python
* OpenCV
* NumPy
* PIL (Python Imaging Library)

---

# Installation

## 1 Install Python

Make sure Python 3.8 or above is installed.

Check using:

```
python --version
```

---

## 2 Install Required Libraries

Run:

```
pip install opencv-python
pip install numpy
pip install pillow
```

---

# How the System Works

The system works in **three main steps**:

### 1 Capture Images

Run:

```
python Capture_Image.py
```

This captures multiple face images of a student and stores them in:

```
TrainingImage/
```

---

### 2 Train the Model

Run:

```
python Train_Image.py
```

This trains the face recognition model and generates:

```
Trainner.yml
```

---

### 3 Recognize Faces and Mark Attendance

Run:

```
python Recognize.py
```

The system will:

* Detect faces
* Match them with trained images
* Record attendance automatically

Attendance will be stored in:

```
Attendance/
```

---

# Camera Test

If your webcam is not working, run:

```
python check_camera.py
```

This verifies if the camera is accessible.

---

# Requirements

* Python 3.x
* Webcam
* OpenCV
* NumPy
* PIL

---

# Example Workflow

1. Add a new student
2. Capture student face images
3. Train the model
4. Start face recognition
5. Attendance is automatically recorded

---

# Limitations

* Works best with good lighting
* Accuracy depends on image quality
* Requires multiple images per person

---

# Future Improvements

* GUI using Tkinter or PyQt
* Database integration (MySQL / SQLite)
* Cloud attendance storage
* Mask detection support
* Deep learning face recognition (FaceNet)

---

# Author

Developed by **Karthik Manikandan**

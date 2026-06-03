# Attendify-AI

Smart Classroom Attendance System using Digital Image Processing and Face Recognition

---

## Overview

Attendify-AI is a Python-based automated attendance system that uses Digital Image Processing (DIP) and Face Recognition techniques to identify students from a classroom image and generate attendance automatically.

The system allows users to register individual student images and then upload a group or classroom photograph. Detected faces are compared against the registered database, marking matched students as Present and unmatched ones as Absent.

---

## Features

- Student registration using individual face images
- Automatic face detection from classroom or group photos
- Digital Image Processing pipeline for image enhancement
- Face recognition using the DeepFace framework
- Automated attendance generation
- Attendance export in CSV format
- Visual comparison of different DIP preprocessing techniques

---

## Technologies Used

- Python 3
- OpenCV
- DeepFace
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook

---

## System Workflow

1. Register student images
2. Upload a classroom or group image
3. Apply DIP preprocessing techniques
4. Detect and recognize faces
5. Compare detected faces with registered students
6. Generate and export the attendance report

---

## Project Structure

```
Attendify-AI/
│
├── registered_students/
├── Project/
├── final.ipynb
├── GROUP.jpg
├── .gitignore
└── README.md
```

---

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/Qasimali-019/Attendify-AI.git
cd Attendify-AI
```

### 2. Create and activate a virtual environment (recommended)

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux/macOS**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install the required dependencies

```bash
pip install opencv-python numpy matplotlib pandas deepface jupyter tensorflow
```

### 4. Prepare the dataset

- Place individual student images inside the `registered_students/` folder
- Upload or replace the classroom or group image (e.g., `GROUP.jpg`)

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `final.ipynb` and run all cells sequentially.

### 6. View Results

The system will:

- Register student faces
- Process the classroom image using Digital Image Processing techniques
- Detect and recognize faces
- Mark attendance automatically
- Generate and export the attendance report as a CSV file

---

## Future Improvements

- Real-time attendance using webcam
- Database integration (SQLite or MySQL)
- Web application using Flask or Django
- Advanced face recognition models such as ArcFace or FaceNet

---

## Author

**Qasim Ali**

Smart Attendance System using Digital Image Processing and Face Recognition

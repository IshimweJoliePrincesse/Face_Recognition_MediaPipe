# Face Recognition & OCR System

This project implements a **Face Recognition** system using **MediaPipe + LBPH** and an **OCR module** using **Tesseract**.  
It provides real-time face detection, face recognition, and printed text extraction.

---

## 📌 Features

### ✔ Face Recognition
- Uses **MediaPipe** for face detection  
- Uses **LBPH (Local Binary Pattern Histogram)** for recognition  
- Detects and recognizes known faces  
- Supports training on custom face datasets  

### ✔ OCR (Optical Character Recognition)
- Uses **Tesseract OCR**  
- Extracts printed text from an input image or frame  

---

## 📁 Project Structure

```
project_folder/
│── my_env/                # Python virtual environment (auto-generated)
│── predict.py             # Main script (face recognition + OCR)
│── train.py               # Script to train LBPH model
│── models/
│     └── face_model.xml   # Generated LBPH model
│── images/
│     └── sample.jpg       # Image for OCR testing
│── README.md              # This file
```

---

## 🚀 How to Run the Project

### 1️⃣ Activate the Virtual Environment

**Windows**
```
my_env\Scripts\activate
```

**Linux / macOS**
```
source my_env/bin/activate
```

---

### 2️⃣ Install Required Libraries

```
pip install opencv-python mediapipe pytesseract
```

Install Tesseract engine:

- **Windows:** Download from https://github.com/tesseract-ocr/tesseract  
- **Linux:**  
  ```
  sudo apt install tesseract-ocr
  ```

---

### 3️⃣ Run Face Recognition

```
python predict.py
```

---

### 4️⃣ Train Model (If adding new faces)

Place training images inside:

```
training_images/<person_name>/
```

Then run:

```
python train.py
```

---

## 📝 Notes

- This system works best in good lighting.
- LBPH is effective for small datasets.
- Tesseract works best with high‑resolution printed text.

---

## 👤 Author

** Jolie Princesse Ishimwe**  
A project combining **Computer Vision** and **Machine Learning**.


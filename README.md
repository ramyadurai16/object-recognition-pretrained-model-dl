# 🎯 Real-Time Object Detection using MobileNet SSD (OpenCV + Python)

This project implements a **real-time object detection system** using the pre-trained **MobileNet SSD** deep learning model with **OpenCV’s DNN module**.  
The application captures live video from the webcam and detects 20+ everyday objects including **person, bottle, car, dog, cat, mobile, TV**, and more.

---

## 🚀 Features

- Real-time object detection from webcam feed  
- Uses MobileNetSSD pre-trained model (Caffe)  
- Detects 20+ common object classes  
- Draws bounding boxes with confidence scores  
- Lightweight and fast inference  
- Adjustable confidence threshold  
- Clean, simple, and production-ready Python code  

---

## 🧠 Object Classes Supported

The model detects the following objects:

`person, aeroplane, bicycle, bird, boat, bag, bottle, bus, car, cat, chair, cow, diningtable, dog, horse, motorbike, pottedplant, sheep, sofa, train, tvmonitor, mobile, book, insects`

---

## 🛠️ Tech Stack

- **Python**
- **OpenCV (cv2)**
- **NumPy**
- **Imutils**
- **MobileNet SSD (Caffe model)**

---

## 📁 Project Structure

📦 Files Included

main.py – Main object detection code
MobileNetSSD_deploy.prototxt.txt – Model architecture
MobileNetSSD_deploy.caffemodel – Pretrained weights


---

## ▶️ How It Works

1. The MobileNet SSD model architecture (`prototxt`) and weights (`caffemodel`) are loaded.
2. Webcam feed is captured.
3. Frames are resized and passed to the DNN model.
4. Detected objects are labeled with:
   - Object name
   - Confidence percentage
   - Bounding box

---

## 📌 Installation

Install dependencies:

``bash
pip install opencv-python numpy imutils


## ▶️ Run the Program

python main.py
   - Press ESC to close the webcam window.

## 📷 Example Output

   - Person detected
   - Bottle detected
   - Mobile detected
   - Dog / Cat detected
   - Vehicles (car/bus/train) detected
All with bounding boxes + confidence percentage.

## 🎯 Skills Demonstrated

  - Real-time computer vision
  - Deep learning model integration
  - OpenCV DNN pipeline
  - Image preprocessing & blob creation
  - Object localization & detection
  - Python scripting and debugging

## 🙌 Acknowledgements

  - MobileNet SSD pre-trained model (Caffe)
  - OpenCV DNN community

Face Mask Detection using YOLOv8

Overview



This project is a real-time Face Mask Detection system built using YOLOv8, Python, and OpenCV. The model detects whether a person is wearing a face mask from images and webcam video streams.



Features

Face mask detection using YOLOv8

Image-based prediction

Real-time webcam detection

Fast and accurate object detection

Easy-to-use Python implementation

Technologies Used

Python

YOLOv8

OpenCV

FastAPI

Git \& GitHub

Project Structure

mask\_detection/

│

├── best.pt              # Trained YOLOv8 model

├── main.py              # FastAPI application

├── predict.py           # Image prediction script

├── webcam.py            # Real-time webcam detection

├── test.jpg             # Sample test image

└── README.md

Installation

Clone the Repository

git clone https://github.com/YOUR\_USERNAME/mask\_detection.git

cd mask\_detection

Install Dependencies

pip install ultralytics opencv-python fastapi uvicorn pillow

Usage

Image Detection

python predict.py

Webcam Detection

python webcam.py

Run FastAPI Server

uvicorn main:app --reload



Open:



http://127.0.0.1:8000

Sample Output



The model identifies:



Mask

No Mask



and displays bounding boxes with confidence scores.



Learning Outcomes

Object Detection using YOLOv8

Computer Vision with OpenCV

Model Inference and Deployment

REST API development using FastAPI

Version Control using Git and GitHub

Author



Devika Santhosh Kumar



GitHub: https://github.com/devika-santhosh-kumar


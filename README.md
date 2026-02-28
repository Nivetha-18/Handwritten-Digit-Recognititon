# Handwritten-Digit-Recognititon
Handwritten Digit Recognition using Machine Learning
A Python-based handwritten digit recognition system built using OpenCV and EasyOCR.
This project processes handwritten images, extracts numeric characters (0–9), and displays the recognized digits line by line after applying image preprocessing techniques.

# Features
Image preprocessing using OpenCV
Detects only numeric digits (0–9)
Line-by-line digit grouping
Fast OCR processing using EasyOCR
Noise reduction using Gaussian Blur
Adaptive thresholding for improved accuracy

# Prerequisites
Make sure the following are installed:
Python 3.8+
pip (Python package manager)
Required Python libraries:
opencv-python
easyocr
numpy

Installation & Setup
Clone or Download the Repository
git clone https://github.com/your-username/Handwritten-Digit-Recognition.git
cd Handwritten-Digit-Recognition

Create Virtual Environment (Recommended)
python -m venv venv
Activate it:
On Windows:
venv\Scripts\activate
Install Dependencies
pip install opencv-python easyocr numpy

# Project Structure
Handwritten-Digit-Recognition/
│
├── main.py              # Main source code
├── image2.jpg           # Input handwritten image
└── README.md            # Project documentation

# How It Works
1. Image Loading
The input image is loaded using OpenCV.
2. Image Preprocessing
The image undergoes:
Grayscale conversion
Gaussian blur (noise removal)
Adaptive thresholding
3. OCR Initialization
EasyOCR is initialized with:
reader = easyocr.Reader(['en'], gpu=False)
Only digits are allowed using:
allowlist='0123456789'
4. Sorting and Grouping
OCR results are sorted based on Y-axis position
Digits are grouped into lines
Output is printed neatly

# Usage
Place your handwritten digit image inside the project folder.
Update the image path in main.py:
image_path = r"your_image_path_here"
Run the program:
python main.py

# Sample Output
Recognized Digits (Line by Line):
123
456
789
# Limitations
Performance depends on handwriting clarity
Low-quality or noisy images reduce accuracy
Overlapping digits may not be detected correctly

# Future Improvements
CNN-based deep learning model integration
Real-time webcam detection
GUI interface using Tkinter or Streamlit
Display bounding boxes on detected digits

# Author
Nivetha C R

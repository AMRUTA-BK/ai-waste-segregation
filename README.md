# AI Waste Segregation System

An AI-powered smart waste management system that detects and classifies waste using the YOLOv8 deep learning model trained on the TACO dataset.

The project also integrates IoT-based smart bin monitoring using ultrasonic sensors to monitor bin levels and provide overflow alerts.

## Waste Categories

- Organic Waste
- Recyclable Waste
- Other / Landfill Waste

## Features

- Real-time waste detection using YOLOv8
- Streamlit-based interactive web application
- Smart bin overflow monitoring system
- Ultrasonic sensor integration using Arduino
- AI-assisted waste segregation

## Tech Stack

### Software
- Python
- YOLOv8
- Streamlit
- OpenCV

### Hardware
- Arduino Uno
- HC-SR04 Ultrasonic Sensor

## Project Structure

```text
AI_WASTE_PROJECT/
│
├── app.py
├── prepare_data.py
├── requirements.txt
├── README.md
├── best.pt
├── taco_yolov8/
├── images/
└── downloads/

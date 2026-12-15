# Smart Parking System

An intelligent parking management prototype combining computer vision, embedded systems, and mobile application development to monitor parking spaces and improve parking management.

## Project Overview

This project focuses on the design and implementation of a Smart Parking prototype capable of detecting available and occupied parking spaces using a camera and an object detection model.

The system integrates a Raspberry Pi 4, a camera, an ultrasonic sensor, and an Android mobile application to provide parking-space monitoring and reservation features.

## Key Features

- **Parking Space Detection:** Uses a custom-trained YOLOv8 model to detect occupied and available parking spaces.
- **Real-Time Monitoring:** Captures and processes images using a Raspberry Pi 4 camera.
- **Mobile Application:** Provides user and administrator interfaces for parking management.
- **Reservation Management:** Allows users to view parking availability and make reservations.
- **QR Code Generation:** Generates QR codes associated with reservations.
- **Improper Parking Detection:** Uses an HC-SR04 ultrasonic sensor and a buzzer to detect improper vehicle positioning.
- **Wireless Communication:** Uses an HC-06 Bluetooth module for communication between the embedded system and the mobile application.

## System Architecture

The prototype combines four main components:

1. **Raspberry Pi 4:** Main processing unit.
2. **Camera and YOLOv8:** Parking-space image capture and detection.
3. **Ultrasonic Sensor:** Detection of improper parking.
4. **Android Application:** User interaction, reservations, and administration.

## Technologies Used

| Category | Technologies |
|---|---|
| Embedded System | Raspberry Pi 4 |
| Computer Vision | Python, OpenCV, YOLOv8 |
| Object Detection Training | Google Colab |
| Mobile Development | Android Studio, Java |
| Communication | Bluetooth HC-06 |
| Sensors | HC-SR04 Ultrasonic Sensor |
| Dataset Annotation | LabelImg |
| Design and Modeling | UML, 3D Modeling |

## Project Documentation

The complete academic project (French version) report is available here:

[📄 View the Smart Parking Project Report](docs/Smart_Parking_Report.pdf)

## System Overview

![Overall System Operation](images/system_overview.png)

## Computer Vision – YOLOv8 Parking Detection

The prototype uses a custom-trained YOLOv8 model to identify occupied and available parking spaces.

![YOLOv8 Detection 1](images/yolov8_detection_1.png)

![YOLOv8 Detection 2](images/yolov8_detection_2.png)

## Mobile Application

The Android application provides user and administrator interfaces for parking management.

![Mobile Application Workflow](images/mobile_app_workflow.png)

### User Interface

![Home Page](images/home_page.png)

![User Login](images/user_login.png)

![Parking Space Visualization](images/parking_space_visualization.png)

### Reservation and Payment

![Payment Methods](images/payment_methods.png)

![Reservation Invoice](images/reservation_invoice.png)

### Administrator Interface

![Administrator Login](images/admin_login.png)

![Reservation History](images/reservation_history.png)

## Hardware Implementation

![Electronic Assembly](images/electronic_assembly.png)

## Project Contributors

- **Mohamed Raslen Chebbi**
- **Dhia Sakly**

**Academic Institution:** ENICarthage

**Academic Year:** 2024–2025

## Project Status

Academic prototype developed and tested as part of an engineering project.

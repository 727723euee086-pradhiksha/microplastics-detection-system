# 🔬 IoT-Based Microplastics Detection System

### An Integrated Approach Using Electrical Impedance Analysis and Image Processing

## 📌 Project Overview

The **Microplastics Detection System** is an IoT-based solution designed to identify and analyse microplastic particles present in water samples using two complementary techniques: Electrical Impedance Analysis and Image Processing.

The system combines sensor interfacing, embedded programming, Python-based image processing, and cloud monitoring through ThingSpeak to support microplastic analysis and water quality monitoring.

## 🎯 Objectives

- To detect and analyse particles present in water samples.
- To measure electrical impedance using an impedance sensing circuit.
- To capture microscope images for particle identification.
- To convert captured images into grayscale for image analysis.
- To calculate the maximum and minimum particle diameters.
- To estimate particle concentration in the water sample.
- To upload the analysed data to the ThingSpeak IoT cloud platform.

## ⚙️ Technologies Used

| Technology | Application |
|---|---|
| Python | Main programming and image analysis |
| OpenCV | Image processing and particle detection |
| NumPy | Numerical operations |
| Arduino / ESP32 | Embedded sensor interfacing |
| Electrical Impedance Analysis | Electrical measurement |
| USB Microscope | Particle image capture |
| ThingSpeak | Cloud data monitoring |

## 🔬 Working Principle

### 1. Electrical Impedance Analysis

An impedance measurement circuit is used to measure the electrical response of the water sample. The measured impedance is transmitted from the microcontroller to the laptop through serial communication.

### 2. Microscope Image Acquisition

A microscope camera captures the water sample image. When the user presses the **Q key**, the Python program captures the current microscope frame.

### 3. Image Processing

The captured image undergoes the following processing steps:

- Image acquisition
- Grayscale conversion
- Noise reduction
- Image thresholding
- Particle detection
- Particle dimension estimation

### 4. Particle Analysis

The detected particles are analysed to determine:

- Maximum particle diameter (µm)
- Minimum particle diameter (µm)
- Total number of detected particles
- Estimated particle concentration (particles/L)

### 5. IoT Cloud Monitoring

The calculated parameters and impedance readings are uploaded to the ThingSpeak cloud platform for remote monitoring and visualisation.

## 📊 Parameters Monitored

| Parameter | Description |
|---|---|
| Maximum Diameter | Largest detected particle dimension |
| Minimum Diameter | Smallest detected particle dimension |
| Particle Count | Total number of detected particles |
| Concentration | Estimated particles per litre |
| Electrical Impedance | Measured impedance of the sample |

## 🖥️ Software Requirements

- Python 3
- OpenCV
- NumPy
- PySerial
- Requests
- ThingSpeak Account

## 🚀 Installation

Install the required Python libraries using:

```bash
pip install opencv-python numpy pyserial requests
```

## ▶️ Execution

Run the Python program using:

```bash
python microplastics_detection.py
```

Press **Q** to capture and analyse a microscope image.

Press **ESC** to exit the application.

## ☁️ Cloud Integration

ThingSpeak is used to store and visualise the analysed parameters.

The following data fields are configured:

1. Maximum Particle Diameter
2. Minimum Particle Diameter
3. Particle Count
4. Particle Concentration
5. Electrical Impedance

## 🌍 Applications

- Drinking water quality research
- Environmental pollution monitoring
- Microplastic contamination studies
- Water sample analysis
- IoT-based environmental monitoring

## 🔮 Future Scope

- Improved particle classification using machine learning.
- Automated identification of different plastic types.
- Real-time monitoring and data visualisation.
- Improved detection accuracy through advanced image processing.
- Integration with portable water quality monitoring devices.

## ⚠️ Limitations and Measurement Notes

Image processing identifies visible particle-like objects; additional analytical methods are required to confirm their polymer composition.

Accurate particle diameter measurements require microscope calibration. Concentration estimates depend on known sample volume and representative sampling.

## 👩‍💻 Project Category

**Domain:** Internet of Things (IoT), Embedded Systems, Image Processing and Environmental Monitoring.

**Project Title:** IoT-Based Microplastics Detection System Using Electrical Impedance Analysis and Image Processing.

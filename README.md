# AIoT Smart Parking Management System

This AIoT project provides an automated smart parking management system that integrates computer vision technologies to recognize vehicles and drivers. The system uses cameras to monitor and automatically process both entry and exit flows.

## System Workflow

*   **Entry Flow:** When a vehicle arrives, the camera detects it, captures the driver's face, and performs License Plate Recognition (OCR). The system extracts the face embedding and stores all relevant data (license plate text) into the database.
*   **Exit Flow:** The camera captures the exiting driver's face and license plate. The system retrieves the corresponding data from the database and compares the facial features using **Cosine Similarity**. 
    *   If the similarity score is `> 0.7` and the license plate matches: Access is granted, and the vehicle can exit.
    *   If the data does not match: The system triggers an "incorrect information" alert and requests a rescan.

## System Requirements

*   Python `3.11`
*   YOLOv5
*   Required dependencies (listed in `requirements.txt`)

## 🛠️ Installation Guide

### 1. Environment Setup

Create a virtual environment and install the required libraries:
```bash
pip install -r requirements.txt
```

### 2. Prepare Model Weights

Download the necessary AI model weights and place them in the correct directories:

*   **YOLOv5:** Download `yolov5su.pt` (search online or get it from the official YOLOv5 repository).
*   **License Plate Detection Weight:** [Download Link](https://drive.google.com/drive/u/0/folders/18UhhcOFV1Ew-98G3BAfpE8v2D9B-qmJh)
*   **License Plate OCR Weight:** [Download Link](https://drive.google.com/drive/u/0/folders/11hXqQFjcrLv5xR5ePFQD8uAIo9oBaplR)

### 3. Firebase Configuration

The system uses Firebase for data storage (Database) and image storage (Storage).

1.  Create a new project on Firebase. Set up Realtime Database (or Firestore) and Firebase Storage.
2.  Generate and download the Service Account Key `.json` file from your Firebase Console.
3.  Open the file `Data_Processing/basic_processing.py` and read the comments to learn how to properly pass the local path to your `.json` configuration file.

##  Usage

To run the system, open two separate terminals to execute the entry and exit control flows simultaneously.

**1. Start the Entry Flow Server:**
Execute the following command to handle incoming vehicles:
```bash
python server_in.py
```

**2. Start the Exit Flow Server:**
Execute the following command to handle outgoing vehicles:
```bash
python server_out.py
```
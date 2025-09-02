# Automatic Attendance System Project Overview

## Tech Stack

### Frontend (Mobile Application)
1. Flutter Framework
   - Material Design 3
   - Dart programming language
   - Key packages:
     - camera: For face capture
     - http: For API communication
     - google_fonts: For typography
     - fl_chart: For attendance analytics
     - shared_preferences: For local storage
     - permission_handler: For device permissions
     - animations & lottie: For UI animations

### Backend (Face Recognition Server)
1. Python
   - Flask: Web framework for RESTful API
   - OpenCV: For face detection and recognition
   - NumPy: For numerical computations
   - Pillow: For image processing
   - Flask-CORS: For cross-origin resource sharing

## System Pipeline

1. Data Collection & Training
   - Dataset organization in folders by student ID
   - Each student folder contains multiple face images
   - LBPH (Local Binary Pattern Histogram) face recognizer training
   - Model persistence to disk for reuse

2. Face Recognition Process
   a. Image Capture
      - Flutter app accesses device camera
      - Captures student's face image
      - Handles proper lighting and positioning

   b. Image Processing
      - Base64 encoding of captured image
      - Secure transmission to Python server
      - Server-side image preprocessing
      - Face detection and feature extraction

   c. Recognition & Verification
      - LBPH algorithm comparison
      - Student identification
      - Confidence score calculation
      - Result transmission back to app

3. Attendance Management
   - Real-time attendance marking
   - Multiple verification methods (Face/Manual)
   - Attendance history tracking
   - Subject-wise attendance statistics
   - Analytics and reporting

4. Features
   - Face-based attendance
   - Manual check-in option
   - Attendance history view
   - Analytics dashboard
   - Subject-wise tracking
   - Dark/Light theme support
   - Settings management
   - Real-time status updates

5. Security & Performance
   - Local model training and storage
   - Secure API communication
   - Image data encryption
   - Efficient face recognition
   - Error handling and recovery
   - Network status monitoring

6. Integration Points
   - Flask REST API endpoints
   - Mobile app services
   - Local storage sync
   - Camera integration
   - Permission management
   - Error reporting system

## API Endpoints
- GET /health: Server status check
- POST /train: Model training
- POST /recognize: Face recognition
- GET /students: Student list
- GET /model-info: Model details

This modern attendance system combines mobile technology with machine learning to provide an efficient, user-friendly solution for tracking student attendance using facial recognition.

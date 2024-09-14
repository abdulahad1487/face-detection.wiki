# Crowd Monitoring and Analyses
Mustafa Tariq (223124219)
S Abdul Ahad Bin Abrar Aslam Shah (223735551)
## Project Overview
This project focuses on developing a face detection and characteristics extraction model using deep learning techniques. The model is capable of processing video frames, detecting faces, extracting facial landmarks, and computing face embeddings for recognition purposes. The project integrates YOLOv3 for face detection and Dlib for facial landmark prediction and embedding extraction.
Code Overview
The code is structured to process a video file, detect faces in each frame, extract facial characteristics, and generate a JSON-like object containing the details of detected faces. The key components of the code are:

### 1. Loading YOLO Model:
• The load_yolo_model function initializes the YOLOv3 model with the given weights and configuration files. This model is used for face detection.
load_yolo_model(weights_path, config_path)
o Purpose: Loads the YOLO model using the specified weights and configuration files.
o Parameters:
➢ weights_path: Path to the YOLO weights file.
➢ config_path: Path to the YOLO configuration file.
o Returns: The YOLO network and output layers.
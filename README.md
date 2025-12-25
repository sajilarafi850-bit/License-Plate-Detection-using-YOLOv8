Ukrainian License Plate Detection using YOLOv8
This repository features a Computer Vision project focused on the automated detection and localization of vehicle license plates using the YOLOv8 architecture.

Dataset Information:

The model was trained using the Ukrainian-LP-dataset-10k.
Size: Approximately 10,000 images.
Content: Diverse images of vehicles with Ukrainian license plates under various environmental conditions.
Note: Due to the large size of the dataset, it was hosted on Google Drive for training. While the raw dataset is not included in this repository to save space, all performance metrics and detection visualizations are preserved within the Jupyter Notebook.

Key Features:

Model: YOLOv8 (by Ultralytics).
High Efficiency: Optimized for fast inference, making it suitable for real-time traffic monitoring.
Precision: Fine-tuned specifically to recognize the fonts and layouts of Ukrainian vehicle plates.

Tech Stack:

Language: Python
Deep Learning: Ultralytics YOLOv8
Environment: Google Colab (with GPU acceleration)
Libraries: OpenCV (Image Processing), Matplotlib (Visualization), NumPy

Project Workflow:

Environment Setup: Installed ultralytics and configured the Google Colab environment.
Data Integration: Connected the notebook to the Google Drive path /content/drive/MyDrive/Ukrainian-LP-dataset-10k.
Training: Fine-tuned the pre-trained YOLOv8 weights on the specific Ukrainian dataset.
Analysis: Generated performance graphs (Loss, mAP) and tested the model on sample images to verify detection accuracy.

How to Use:
Clone this repository to your local machine or open it in Google Colab.
Install the required dependencies:
Open the ipnyb file to view the code and training results.

Note: To re-train the model, you must provide your own copy of the Ukrainian-LP-dataset-10k and update the path in the notebook.

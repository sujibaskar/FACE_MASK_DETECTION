Face Mask Detection using Transfer Learning
 Project Overview
This project detects whether a person is wearing a face mask or not wearing a mask using Deep Learning.
It uses:
CNN (Convolutional Neural Network)
Transfer Learning
Data Augmentation
Binary Classification
The model is trained on images of people with mask and without mask.

 Concepts Used
Transfer Learning (MobileNetV2)
Binary Classification
Image Preprocessing
Data Augmentation
Model Training and Prediction
Folder Structure
FaceMask/
│
├── Face_detection.ipynb
├── mask_model.h5
├── README.md
├── dataset/
│     ├── with_mask/
│     └── without_mask/
└── test_image.jpg


 Dataset
The dataset contains two folders:
with_mask → Images of people wearing masks
without_mask → Images of people not wearing masks
Images are resized to 224x224 pixels.

 How It Works
Step 1: Load Dataset
Images are loaded using ImageDataGenerator.
Step 2: Data Augmentation
Training images are augmented using:
Rotation
Zoom
Horizontal Flip
Width & Height Shift
This helps reduce overfitting.
Step 3: Transfer Learning
MobileNetV2 (pre-trained on ImageNet) is used as the base model.
Base model is frozen.
A new Dense layer with sigmoid activation is added.
Step 4: Model Training
The model is trained for 5 epochs using:
Optimizer: Adam
Loss: Binary Crossentropy
Metric: Accuracy
Step 5: Model Saving
The trained model is saved as:
mask_model.h5

Step 6: Image Prediction
A test image is:
Loaded
Resized
Normalized
Passed to the model for prediction
If output > 0.5 → Mask 
Else → No Mask 

 How to Run the Project
1️. Install Requirements
pip install tensorflow numpy matplotlib

2️ .Open Jupyter Notebook
Run:
jupyter notebook

Open Face_detection.ipynb.
3️ .Train the Model
Run all cells to train and save the model.
4 .Test on Image
Place test_image.jpg in the same folder and run the prediction cell.

 Output
The model prints:
Mask 
OR
No Mask 

 Future Improvements
Add Real-time detection using webcam
Deploy using Flask
Improve accuracy with fine-tuning
Convert to mobile app

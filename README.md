Automated Object Detection and Speech Synthesis for Hindi-Speaking Visually Impaired Users
Problem Statement
Current object detection systems mainly support English and Arabic-speaking visually impaired users. However, there is limited support for Hindi-speaking visually impaired people. This project aims to bridge that gap by providing object detection with Hindi voice feedback, improving accessibility and independence.

Objectives
Develop a deep learning-based model for automated object recognition with high accuracy.

Design and implement a Hindi speech synthesis system.

Integrate object detection and speech synthesis into a single multimodal framework.

Provide real-time voice feedback for visually impaired users.

Proposed Solution
This project is a deep learning-based assistive system that:

Detects and recognizes objects in real time using a camera.

Converts detected object names into Hindi speech output.

Provides audio guidance for visually impaired users.

Innovation
Focuses on Hindi-speaking visually impaired users.

Combines object detection and speech synthesis in one system.

Uses real-world image datasets for training.

Offers practical support through a simple and user-friendly prototype.

Dataset
COCO Dataset
The COCO dataset contains 80 object categories such as:

Person

Bicycle

Car

Dog

Cat

And many more

For this project, 21 object classes were selected.

Dataset Split
Training Set: ~118,000 images

Validation Set: ~5,000 images

Test Set: Not used (COCO test annotations are not publicly available)

Technical Approach
Input
Capture image/video from camera

Pre-processing
Resize images

Normalize image data

Enhance image quality

Detection and Segmentation
YOLOv8 for object detection

Mask R-CNN for object segmentation

Text Processing
Convert detected object labels into Hindi text

Speech Synthesis
Generate natural Hindi speech using Text-to-Speech (TTS)

Output
Provide real-time Hindi voice feedback to users

Literature Survey
Object Recognition System for the Visually Impaired: A Deep Learning Approach using Arabic Annotation

Object Detection with Voice Feedback

Third Eye: Object Recognition and Speech Generation for Visually Impaired

Object Detection and Recognition in Real Time Using Deep Learning for Visually Impaired People

Object Detection System for the Blind with Voice Guidance

Technologies Used
Python

Jupyter Notebook

YOLOv8

Mask R-CNN

OpenCV

Text-to-Speech (TTS)

Deep Learning

Project File
Automated_Object_Detection_and_Speech_Synthesis.ipynb

Future Scope
Support additional Indian languages.

Deploy on mobile devices and smart wearables.

Improve detection accuracy for complex environments.

Author
Divya Khairnar

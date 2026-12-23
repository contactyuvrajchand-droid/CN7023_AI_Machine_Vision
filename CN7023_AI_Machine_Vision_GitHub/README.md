# Artificial Intelligence & Machine Vision — Lab Portfolio

**Student:** Yuvraj Chand  
**Module:** CN7023 — Artificial Intelligence & Machine Vision  
**Repository purpose:** A collection of practical lab material, supporting course-completion certificates, and the submitted machine-vision coursework report.

This repository records practical work and learning across MATLAB, computer vision, neural-network classification, deep learning and object detection. The large object-detection implementation and dataset are not included in this upload; the project-code folder is intentionally provided for adding them manually.

## Repository structure

```text
CN7023_AI_Machine_Vision_GitHub/
├── README.md
├── .gitignore
├── Labs/
│   ├── Week-03-Coursework-Planning/
│   │   └── Week 3 Lab Tutorial.pdf
│   └── Week-04-Iris-Classification/
│       └── Week 4 - Iris Classification.pdf
├── Certificates/
│   ├── MATLAB Onramp.pdf
│   ├── Deep Learning Onramp.pdf
│   ├── Computer Vision Onramp.pdf
│   ├── Object Detection with Deep Learning.pdf
│   └── Explore Convolutional Neural Networks.pdf
└── Coursework-Project/
    ├── code/       # Add the project source files here manually
    └── report/
        └── 241498_Yuvraj_CHAND_3294044_Yuvraj_2906441_372610203.pdf
```

The coursework report has been copied into `Coursework-Project/report/` without editing its contents.

## Practical work and learning

### 1. MATLAB foundations — MATLAB Onramp

The MATLAB Onramp completion certificate documents completion of the introductory MATLAB course. This provided the starting point for using MATLAB as the practical environment for the module.

**Learning context represented in this portfolio:**
- Getting started with the MATLAB environment.
- Building familiarity with MATLAB syntax and working with data.
- Preparing to use MATLAB for later numerical, visualisation and machine-learning exercises.

The certificate is included as evidence of course completion; the repository does not claim to contain the full online course exercises.

### 2. Deep learning foundations — Deep Learning Onramp

The Deep Learning Onramp certificate records completion of the self-paced MathWorks course.

This learning formed part of the preparation for neural-network-based practical work, including understanding how data is used to train a model and how model outputs and performance can be examined.

### 3. Computer vision foundations — Computer Vision Onramp

The Computer Vision Onramp certificate records completion of the self-paced MathWorks course.

Computer vision focuses on extracting information from images and video. This foundation is relevant to image representation, visual data processing and the later object-detection coursework.

### 4. Convolutional neural networks

The Explore Convolutional Neural Networks certificate records completion of the MathWorks self-paced course.

CNNs are neural-network architectures commonly used to learn visual features from image data. This topic is relevant to image classification and object-detection systems, where learned visual representations help distinguish objects and their characteristics.

### 5. Object detection with deep learning

The Object Detection with Deep Learning certificate records completion of the corresponding MathWorks course.

Object detection goes beyond assigning a label to an entire image: it predicts both an object category and its location, commonly represented by a bounding box. This distinction is central to the knife-detection coursework documented below.

### 6. Week 3 — coursework planning and dataset selection

The Week 3 tutorial records the initial planning for the machine-vision coursework. The selected topic was knife detection using the **OD-WeaponDetection: Knife Detection** dataset from Dataset Ninja.

The tutorial records:
- Dataset size of approximately 632 MB.
- Variable image dimensions.
- One object class: `Knife`.
- 2,155 knife labels.
- A requirement to review relevant literature and identify suitable methods for the selected visual-data problem.

This activity connected the module's computer-vision concepts to a defined problem, dataset and proposed solution.

### 7. Week 4 — Iris classification using MATLAB

The Iris practical uses the Iris dataset and MATLAB to build a three-class classifier.

The supplied practical code covers:
- Loading and plotting the Iris dataset.
- Visualising sepal length and sepal width for Setosa, Versicolor and Virginica.
- Randomly shuffling the dataset.
- Preparing input features and class targets.
- Encoding the three target classes using one-hot-style target vectors.
- Creating and configuring a feed-forward neural network with one hidden layer containing three neurons.
- Training the network with the `traingd` algorithm.
- Inspecting training performance and confusion matrices.

The practical illustrates a supervised-learning workflow: prepare labelled data, train a neural network, and inspect its predictions. It also introduces the importance of separating training and testing data when assessing generalisation.

**Implementation note:** The PDF includes both manually defined test variables and a later test section that uses `tr.testInd` with the training arrays. If this exercise is recreated, check the intended data split and indexing carefully rather than assuming those two approaches are interchangeable.

## Main coursework project — Real-time knife detection

The submitted coursework report is stored unchanged at:

`Coursework-Project/report/241498_Yuvraj_CHAND_3294044_Yuvraj_2906441_372610203.pdf`

The report documents a MATLAB object-detection system using a pretrained **YOLOX-Tiny** detector fine-tuned for one class, `knife`.

### Problem and objective

The project explores whether a computer-vision model can identify and localise knives in still images and live webcam frames. Its intended role is to support human review and situational awareness. It is a proof of concept, not an autonomous security or intervention system.

### Dataset and preparation

The report describes the public OD-WeaponDetection Knife Detection collection. It records approximately 632 MB and 2,155 source labels. The local experiment retained 1,948 JPG images with usable JSON rectangle annotations.

The annotation-processing workflow:
1. Matched image files to their corresponding JSON annotation files.
2. Extracted rectangle coordinates and converted them to MATLAB bounding-box format.
3. Paired image data with box-label data using MATLAB datastores.
4. Used a reproducible shuffle and split the images into training, validation and testing partitions.

| Partition | Images | Share |
|---|---:|---:|
| Training | 1,363 | 70% |
| Validation | 292 | 15% |
| Testing | 293 | 15% |
| **Total** | **1,948** | **100%** |

The report records 300 annotated knife objects in the held-out test set.

### Model and training

The selected model was YOLOX-Tiny, configured for the single `knife` class. The report explains that the detector uses a backbone, feature pyramid and decoupled detection head. Transfer learning was used to adapt pretrained visual features to the custom dataset.

Reported training settings:
- Input size: 416 × 416 × 3.
- Optimiser: Adam.
- Initial learning rate: 0.0001.
- Maximum epochs: 20.
- Mini-batch size: 8.
- Shuffle: every epoch.
- Validation frequency: every 100 iterations.

The image-preprocessing workflow also handled grayscale images, alpha channels and image data-type consistency.

### Evaluation and result

The report evaluates the held-out test partition using object-detection metrics and an IoU threshold of 0.50.

**Reported result: AP@0.50 = 0.8989 (89.89%)**, across 293 test images containing 300 annotated knife objects.

This is average precision for object detection, not ordinary image-classification accuracy. The measure considers both the predicted class and the overlap between predicted and ground-truth bounding boxes.

The report also includes a precision–recall curve, training-progress output and a qualitative detection example.

### Real-time demonstration

The report describes webcam inference using the trained detector. To improve responsiveness, the implementation:
- Processes every third frame.
- Runs detection on a reduced 224 × 224 copy.
- Uses a score threshold of 0.75.
- Rescales detected boxes to the 640 × 480 display frame.

These are speed-versus-detail choices; skipping frames can miss brief events.

### Limitations and possible improvements

The report identifies limitations including dataset diversity, knife-like objects, small or distant objects, occlusion, blur, lighting, input resolution, confidence threshold selection and possible overfitting.

Suggested future work includes:
- Adding hard-negative examples such as tools and kitchen utensils.
- Applying data augmentation.
- Comparing 416 × 416 and 640 × 640 input sizes.
- Selecting checkpoints using validation performance.
- Reporting precision, recall, F1 and stricter localisation metrics.
- Testing on independent CCTV-style footage.
- Considering temporal smoothing or tracking for webcam output.

## Adding the large project code

The object-detection source code and dataset were too large to attach with the supporting documents. Add the source files manually to:

`Coursework-Project/code/`

A possible organisation is:

```text
Coursework-Project/
├── code/
│   ├── README.md
│   ├── prepare_dataset.m
│   ├── train_detector.m
│   ├── evaluate_detector.m
│   ├── detect_image.m
│   └── webcam_detection.m
└── report/
    └── 241498_Yuvraj_CHAND_3294044_Yuvraj_2906441_372610203.pdf
```

These filenames are only an example. Keep the actual filenames and code structure from your project; do not rename files unless you also update references in the code.

If the dataset or trained model files are too large for GitHub, keep them outside the repository or use Git LFS where appropriate. Do not commit private keys, access tokens or unrelated personal data.

## Tools and concepts represented

- MATLAB
- Supervised learning
- Feed-forward neural networks
- Convolutional neural networks
- Computer vision
- Image classification
- Object detection and bounding boxes
- Transfer learning
- YOLOX-Tiny
- Dataset annotation and preprocessing
- Training, validation and held-out testing
- Confusion matrices, precision–recall curves and AP@0.50
- Webcam-based inference

## Repository note

This repository is a learning portfolio assembled from the lab PDFs, course-completion certificates and submitted coursework report provided for this collection. Descriptions above summarise those materials; the source code for the large knife-detection project is to be added separately by the repository owner.

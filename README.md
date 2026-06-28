### Application of Support Vector Machines for Image Recognition

### SkillCraft Tech Internships - Machine Learning

#### Track: Machine Learning

#### Task: 03 - Build an Image Recognition Model Using Support Vector Machine

---

#### Project Overview

This project will involve the use of Support Vector Machines to distinguish between dog images and cat images using traditional computer vision techniques.

For this project, we will not make use of deep learning models. Rather, we will use Histogram of Oriented Gradients (HOG) feature extraction to capture the edge and texture information of the dog and cat images, and then we will use Linear Support Vector Machines to classify them.

Also, we will make a comparison of Raw Pixel Features with HOG Features to illustrate how significant feature engineering is when using traditional machine learning techniques.

---

#### Objectives

- To build a classification model of images that recognizes cats vs dogs using Support Vector Machines.
- To preprocess and standardize the input image data.
- To extract HOG features from the input images.
- To compare Raw Pixel Features with HOG Features.
- To evaluate the model’s performance through various performance measures.
- To visualize the model’s prediction & classification performance.

---

#### Dataset

**Dogs vs. Cats (Kaggle)**

**Original dataset size: 25,000 images.**

**To train SVM effectively, we created a balanced sub-set of the training images using 2,000 images:**

- 1,000 images of cats 
- 1,000 images of dogs.

**The final dataset was broken down as follows:**

* Training Set: 1,600 images 

* Testing Set: 400 images

---

#### Technologies Used for this Project

* Python 
* Google Colab 
* OpenCV 
* Numpy 
* Matplotlib 
* Scikit-image 
* Scikit-learn

# 📊Machine Learning Algorithms

## Support Vector Machine(SVM) 

A **Linear Support Vector Machine(SVM)** model was trained utilizing HOG feature vectors that were extracted(scaled) from grayscale images. 

The complete workflow can be summarized as follows:

1. Image Preparation
2. HOG Feature Extraction
3. Feature Scaling
4. Model Training
5. Model Evaluation
6. Visualization of Prediction

### Project Components

#### 1. Library Importing

All necessary libraries for image processing, visualization, feature extraction, and machine learning were imported. 

#### 2. Dataset Preparation

- Loaded the Dogs vs Cats dataset.
- Generated a balanced subset of 2,000 images.

#### 3. Data Visualization

A sample of random images from both sets were visualized to check for visual differences.

#### 4. Image Preprocessing 

Image resizing, grayscale conversion, and standardization were performed on all images in the dataset.

#### 5. Feature Extraction

**Histogram of Oriented Gradients(HOG)** descriptors are extracted from each image.

#### 6. Feature Scaling 

**StandardScalers** were used to standardize the feature vectors before the training of the model.

### 7. Model Training

A **Linear Support Vector Machine** classifier has been trained to classify dogs/cats utilizing the HOG features that have been extracted.

### 8. Model Evaluation

Four kinds of evaluations were performed:

- Accuracy score
- Classification report
- Confusion matrix
- Prediction visualization

### 9. Feature Comparison

A comparison of:

- Raw pixel features
- HOG features

shows the importance of feature engineering when applying traditional machine learning modeling strategies.

---

# 📊 Project Results

| Metric | Value |
|---------|-------|
| Dataset | Dogs vs Cats |
| Images Used | 2,000 |
| Images for Training | 1,600 |
| Images for Testing | 400 |
| Feature Extraction | HOG |
| Classifier | Linear SVM |
| Test Accuracy | **66.50%** |

---

# 📈 Visualizations

Visualizations of this project include:

- Sample images
- HOG feature visualizations
- Dataset distribution
- Accuracy chart
- Confusion matrix
- Prediction results
- Raw pixels versus HOG feature comparison

---

# 🔍 Key Insights

HOG features provide more structural information than raw pixel values when comparing images for classification.

The performance of traditional machine learning models can be improved through feature engineering.

Linear SVM is an interpretable/classification method that has a computationally efficient way to perform binary image classification.

Traditional computer vision features still have value for image classification applications that do not require the use of deep learning architectures.

The project presented a complete traditional computer vision pipeline featuring HOG and SVM to classify images in binary format. The second aspect of this project was to compare raw pixel features and HOG features to show the impact that properly engineered features have on model performance.

The project also illustrates how classical machine learning techniques can be used to effectively solve image classification problems despite deep learning methods typically achieving better classification accuracy because this method achieved successful data classification results.

---------------------------------------------

### Repository Layout

```plaintext
SCT_ML_3/
│
├── README.md
├── CatsDogsSVMClassification.ipynb
│
├── Sample Images.png
├── HOG Features.png
├── Dataset Distribution.png
├── Accuracy Chart.png
├── Confusion Matrix.png
├── Prediction Results.png
├── HOG vs. Raw Comparison.png
```

---------------------------------------------

### Author

**N S Aishwarya**

**Internship:** SkillCraft Technology - Machine Learning

**Task #:** 03

---------------------------------------------

### Acknowledgements

This project was completed as part of my SkillCraft Technology Machine Learning Internship to demonstrate how traditional machine learning techniques can be applied to implement image classification based on engineering features using Support Vector Machines.

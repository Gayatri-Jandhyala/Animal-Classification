# Animal-Classification
End-to-end animal image classification project using TensorFlow and MobileNetV2.

## Animal Image Classification using Deep Learning

## Project Overview
This project builds a deep learning-based image classification system that can identify animals from images.  
The model classifies images into **15 animal categories** using **Transfer Learning with MobileNetV2**.

---

## Objective
To develop an accurate and efficient image classification model capable of identifying animals from real-world images.

---

## Classes in Dataset
- Bear
- Bird
- Cat
- Cow
- Deer
- Dog
- Dolphin
- Elephant
- Giraffe
- Horse
- Kangaroo
- Lion
- Panda
- Tiger
- Zebra

---

## Dataset Structure
```text
    dataset/
    ├── Bear/
    ├── Bird/
    ├── Cat/
    └── ...
```


Each folder represents one class and contains RGB images of size **224 × 224**.

## Note:

- Dataset is not included in the repository due to size constraints.
- Please place the dataset inside the dataset/ folder before running the notebook.
---

## Approach
- Used **Convolutional Neural Networks (CNNs)**
- Applied **Transfer Learning** using **MobileNetV2**
- Implemented **Data Augmentation** to reduce overfitting
- Evaluated performance using validation accuracy

---

## Tech Stack
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Jupyter Notebook

---

## How to Run the Project

### step-1:Clone the repository
```bash
git clone https://github.com/Gayatri-Jandhyala/Animal-Classification.git
cd Animal-Classification
```
---
### step-2:Install dependencies
```bash
pip install -r requirements.txt

```

### step-3:Run Jupyter Notebook
```bash
jupyter notebook
```
Open: notebooks/Animal_Image_Classification.ipynb


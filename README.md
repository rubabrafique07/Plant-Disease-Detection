# Plant Disease Detection 🌿

Detect plant leaf diseases using Convolutional Neural Networks (CNN) and a Gradio GUI interface.  
This project allows users to upload images of plant leaves and get predictions about the disease and its confidence. It also includes training, evaluation, and visualization of model performance.

## Motivation
Plant diseases significantly affect crop yield and food security. Early and accurate detection of leaf diseases can help farmers take timely action, reduce losses, and improve productivity. This project demonstrates a practical AI solution for automated plant disease detection.

## Dataset
- Dataset: [PlantVillage Dataset](https://www.kaggle.com/datasets/adilmubashirchaudhry/plant-village-dataset)  
- Contains thousands of labeled images of healthy and diseased leaves for different plants.  
- Download manually from Kaggle and extract to: `data/train_val_test/`  

**Note:** Dataset and Kaggle API key are **not included** in this repo.

## Project Structure
Plant-Disease-Detection/
├─ notebooks/ # Jupyter or Colab notebook
│ └─ plant_detection.ipynb
├─ data/ # Dataset (ignored in GitHub)
├─ models/ # Pre-trained models (ignored in GitHub)
├─ requirements.txt 
├─ README.md 
├─ .gitignore 

## Model Overview
- Uses a **Convolutional Neural Network (CNN)** with multiple Conv2D and MaxPooling layers.  
- Final dense layers with `softmax` output for multi-class classification.  
- **Data augmentation** is applied to improve generalization: rotation, zoom, flips, brightness changes.  
- **Class weights** are calculated to handle class imbalance.  
- Model trained on PlantVillage images and evaluated on a separate test set.  

## Training the Model

1. Install dependencies:

```bash
pip install -r requirements.txt

## Results

### Accuracy and Loss
![Accuracy and Loss](images/loss_accuracy.png)

### Confusion Matrix
![Confusion Matrix](images/confusion_matrix.png)

### Gradio GUI
![GUI Demo](images/gui.png)

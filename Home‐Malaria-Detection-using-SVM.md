Welcome to the Malaria-Detection-using-SVM wiki!

# Malaria Detection using SVM

Malaria Detection using SVM is a machine learning project designed to classify malaria-infected and uninfected cell images using Support Vector Machine (SVM) algorithms. The system uses grayscale image preprocessing and Histogram of Oriented Gradients (HOG) feature extraction to train and test an SVM model with the goal of achieving high accuracy in medical image classification.
Overview

Malaria is a life-threatening disease caused by parasites that are transmitted to humans through the bites of infected female Anopheles mosquitoes. Microscopic examination of blood smear images is the standard diagnostic approach. However, manual diagnosis is time-consuming and prone to human error. This project automates the classification of red blood cell images using supervised machine learning techniques, specifically the Support Vector Machine (SVM), to identify whether a cell is infected (Parasite) or not (Uninfected).
Dataset

The project uses the open-source dataset cell_images.zip, provided by the National Library of Medicine. The dataset is structured as follows:

    Train/

        Parasite/

        Uninfected/

    Test/

        Parasite/

        Uninfected/

Each subfolder contains thousands of cell images in .png format, categorized into two classes: Parasite (infected cells) and Uninfected (healthy cells).

## Methodology

1. Image Preprocessing

    All images are resized to a fixed resolution (typically 64x64 or 128x128 pixels).

    Converted to grayscale to reduce dimensionality.

    Normalized using StandardScaler for better convergence.

2. Feature Extraction

    Histogram of Oriented Gradients (HOG) is used to extract robust features from each image.

    HOG captures the gradient structure and edge information of the image, which is essential for differentiating between infected and uninfected cells.

3. Model Training

    A Support Vector Machine (SVM) classifier is trained using the HOG features.

    Kernel used: Linear or RBF depending on experimental tuning.

    Hyperparameters are optimized using grid search or cross-validation.

4. Model Evaluation

    The trained SVM model is tested on unseen images from the "Test" folder.

    Achieves high accuracy (>95%) in classifying malaria-infected cells.

5. Image Prediction

The system can accept any new image, extract its HOG features, scale them using the same StandardScaler, and predict the output as either:

    Parasite

    Uninfected

Technologies Used

    Python

    OpenCV

    scikit-image (for HOG)

    scikit-learn (for SVM, model evaluation)

    Google Colab / Jupyter Notebook

## Accuracy

    The model achieved a classification accuracy of approximately 96% on the test dataset.

    Confusion matrix, precision, recall, and F1-score are used for performance evaluation.

### Advantages

    Non-invasive, fast, and efficient prediction of malaria-infected cells.

    Reduces the workload of clinical pathologists.

    Can be deployed in real-time systems for point-of-care diagnostics.

### Limitations

    Dependent on image quality and resolution.

    Only binary classification: does not detect the stage of infection or type of parasite.

    Requires further validation on real-world clinical data.

### Future Work

    Integration with deep learning methods like CNN for improved accuracy.

    Real-time web or mobile deployment for remote diagnostics.

    Expanding the dataset for multiclass classification (e.g., different Plasmodium species).

### Developer

Md. Faroque Miah Shah, a machine learning enthusiast and content developer, built this project to demonstrate how classical ML techniques like SVM can still be effective in medical diagnostics when paired with good feature engineering.
See Also

    Support Vector Machines

    Histogram of Oriented Gradients

    Malaria

    Medical image computing

## References

    National Library of Medicine – Cell Images Dataset

    Dalal, N., & Triggs, B. (2005). Histograms of Oriented Gradients for Human Detection.

    Cortes, C., & Vapnik, V. (1995). Support-vector networks. Machine Learning.

    scikit-learn documentation.

    scikit-image documentation.

**Author**
Md Faroque Miah Shah
Machine Learning Researcher | Python Developer
[GitHub](https://github.com/devfaroque) • [LinkedIn](https://linkedin.com/in/devfaroque)
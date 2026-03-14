# Image Noise Distribution Matching

This project aims to determine whether a pair of noise images belong to the same distribution. Two models were implemented:

1. **K-Nearest Neighbors (KNN) Classifier**: Uses handcrafted features extracted from the images.
2. **Siamese Convolutional Neural Network (CNN)**: Evaluated both with and without additional handcrafted features.

## Models and Features

### K-Nearest Neighbors (KNN)
- **Features**: 11 handcrafted features capturing statistical properties of the images, such as mean, median, standard deviation, skewness, kurtosis, entropy, and percentiles.
- **Training**: The model was optimized for the number of neighbors and the Minkowski distance parameter.
- **Performance**: Achieved a validation accuracy of 63.78% with the best configuration.

### Siamese CNN
- **Architecture**: Processes image pairs through a shared CNN to extract embeddings, which are then compared to predict similarity.
- **Variants**:
  - Without additional features: Uses only image embeddings.
  - With additional features: Combines image embeddings with handcrafted features.
- **Training**: Optimized using Binary Cross Entropy with Logits Loss and the Adam optimizer.
- **Performance**: Achieved a validation accuracy of 75.83% (without features) and 80.44% (with features).

## How to Run
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Open the Jupyter notebook:
   ```bash
   jupyter notebook project.ipynb
   ```
3. Follow the steps in the notebook to train and evaluate the models.

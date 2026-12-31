# CNN Gender Detection

A deep-learning project that uses a **Convolutional Neural Network (CNN)** built with TensorFlow/Keras to classify face images into two classes: **Female** and **Male**.

## Project objective

The objective is to train a CNN model using labelled female and male face images and predict the class of an input image.

## Dataset

The notebook reads images from two folders:

```text
Gender Detection/
├── female/
└── male/
```

- Female images are assigned label **0**.
- Male images are assigned label **1**.
- Images are loaded with OpenCV and resized to **120 × 120 pixels**.
- Pixel values are scaled by dividing by **255**.

**Important:** The image dataset is not included in this repository. Download a suitable dataset and arrange the image files in the two folders above. Check the dataset licence and usage conditions before downloading or redistributing images.

## Technologies and libraries

- Python
- TensorFlow / Keras
- OpenCV (cv2)
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Model workflow

1. Import the required Python libraries.
2. Read female and male image filenames from their respective folders.
3. Load the images using OpenCV and resize them to 120 × 120 pixels.
4. Create image labels (female = 0, male = 1).
5. Convert the image data and labels into NumPy arrays.
6. Normalize pixel values to the range 0–1.
7. Split the data into training and testing sets using an **80:20** split (random_state = 2).
8. Build and train the CNN model.
9. Evaluate the model on the test set.
10. Run predictions on sample training and testing images.

## CNN architecture

The notebook defines the following model:

- Input: 120 × 120 × 3 (RGB image shape)
- Three convolutional blocks, each using:
  - 32 filters
  - 3 × 3 kernel
  - ReLU activation
  - 2 × 2 max-pooling
- Flatten layer
- Dense layers: 64, 128 and 64 neurons (ReLU activation)
- Output layer: 2 neurons with Softmax activation

### Model compilation and training

- Optimizer: Adam
- Loss: Sparse Categorical Crossentropy
- Metric: Accuracy
- Training: 10 epochs

The notebook evaluates the trained model with the test dataset and demonstrates predictions using the highest of the two output probabilities. The actual test accuracy depends on the dataset and training run; no fixed accuracy is claimed here.

## Project structure

```text
CNN-Gender-Detection/
├── README.md
├── notebooks/
│   └── CNN_Gender_Detection.ipynb
└── dataset/
    └── README.md
```

## How to run

1. Clone or download this repository.
2. Download a suitable gender-classification image dataset and create the female and male folders shown above.
3. Open notebooks/CNN_Gender_Detection.ipynb in Jupyter Notebook or Google Colab.
4. Update path_female and path_male in the notebook to the actual locations of your folders. The current notebook uses local Windows paths:

```python
path_female = "D:/Gender Detection/female/"
path_male = "D:/Gender Detection/male/"
```

5. Install any missing dependencies, then run the notebook cells in order.

Example installation command:

```bash
pip install opencv-python numpy pandas matplotlib seaborn tensorflow scikit-learn
```

## Notes and limitations

- The notebook currently uses local Windows dataset paths, so they must be changed when running on another computer or in Colab.
- The project is a two-class image classification demonstration. Its predictions should not be treated as a reliable determination of a person's gender identity.
- Dataset images are not stored in this repository.

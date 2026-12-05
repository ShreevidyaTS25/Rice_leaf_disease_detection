# Rice Leaf Disease Detection

This project looks at a photo of a rice leaf and predicts which disease it has.

## Diseases
- Brown spot
- Leaf smut
- Bacterial leaf blight

## Dataset
119 rice leaf images (about 40 per disease).

## Procedure
1. Loaded the images and explored them
2. Resized all images to 224 x 224 and scaled the pixel values
3. Split the data into train, validation and test sets
4. Used data augmentation (rotate, zoom, flip) to get more training variety
5. Trained 3 models: a simple CNN, MobileNetV2 and ResNet50
6. Compared the models on the test set

## Results

| Model | Accuracy |
|-------|----------|
| MobileNetV2 | 100% |
| ResNet50 | 95.8% |
| CNN | 70.8% |

MobileNetV2 was the best model.

Note: the test set is small (24 images), so these scores may change on more data.

## Tools used
Python, TensorFlow/Keras, NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn

## How to run
1. Install the libraries: `pip install numpy pandas matplotlib seaborn pillow scikit-learn tensorflow`
2. Download the dataset and change the `path` in the notebook to your data folder
3. Open `riceleaf.ipynb` and run all cells

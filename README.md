# Dog vs Cat Image Classification using CNN

A binary image-classification project using a convolutional neural network to distinguish between dog and cat images.

## Notebooks

- [Original notebook](%F0%9F%90%B6%F0%9F%90%B1%20Dog%20vs%20Cat%20Image%20Classification%20using%20Deep%20Learning.ipynb): original CNN experiment and single-image prediction workflow.
- [Improved notebook](Dog_Cat_CNN_Improved.ipynb): corrected and reproducible workflow with separate training augmentation, validation split, deterministic test preprocessing, early stopping, test metrics, model saving, and optional single-image prediction.

## Dataset folder structure

Download and extract a labeled dog/cat image dataset with this structure:

```text
cnn_dataset/
  training_set/
    cats/
    dogs/
  test_set/
    cats/
    dogs/
```

Update `DATA_ROOT` in the improved notebook if the dataset folder is stored elsewhere. The folder names define class labels; inspect the printed class mapping before interpreting predictions.

## Workflow

1. Load training and test images from folders.
2. Apply augmentation only to the training subset.
3. Reserve a validation subset for early stopping.
4. Train a CNN with convolution, pooling, dropout, and sigmoid output layers.
5. Evaluate on the separate test directory with a classification report and confusion matrix.
6. Save the model as `dog_cat_cnn.keras`.

## Tools

Python, TensorFlow/Keras, NumPy, Matplotlib, scikit-learn.

## Run

Open `Dog_Cat_CNN_Improved.ipynb` in Jupyter or Google Colab, set `DATA_ROOT`, install the dependencies, and run all cells. A GPU is helpful but not required for a small experiment.

## Notes

The class-index mapping depends on directory names and must be checked. No accuracy value is claimed here because the improved notebook has not been run against the user's dataset in this environment. Confidence scores are not guarantees of correctness.

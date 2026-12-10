# Dog vs Cat Image Classification using CNN

A binary image-classification project using a convolutional neural network to distinguish dog and cat images.

## Notebooks
- [Original CNN experiment](%F0%9F%90%B6%F0%9F%90%B1%20Dog%20vs%20Cat%20Image%20Classification%20using%20Deep%20Learning.ipynb)
- [Improved training workflow](Dog_Cat_CNN_Improved.ipynb): training-only augmentation, separate validation/test preprocessing, early stopping, held-out test metrics, model saving, and optional single-image prediction.

## Dataset structure
Provide the dataset in this format:
```text
cnn_dataset/
  training_set/
    cats/
    dogs/
  test_set/
    cats/
    dogs/
```
Update `DATA_ROOT` in the notebook if the folder is elsewhere. Check the printed class-index mapping before interpreting predictions.

## Run
Open the improved notebook in Jupyter or Colab, set `DATA_ROOT`, install TensorFlow and the listed libraries, and run all cells. A GPU is helpful but not required.

## Limitations
No accuracy value is claimed until the notebook has been run against the intended image dataset. Confidence scores are not guarantees of correctness.

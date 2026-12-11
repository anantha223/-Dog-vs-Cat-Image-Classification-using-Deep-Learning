# Dog vs Cat Image Classification using CNN

A deep-learning project that classifies an image as either a cat or a dog using a Convolutional Neural Network (CNN) built with TensorFlow and Keras.

## Project highlights

- Builds a CNN with convolution, max-pooling, dropout, and sigmoid output layers.
- Applies image augmentation to training data only.
- Uses a separate validation split for model selection and a held-out test directory for final evaluation.
- Uses early stopping and model checkpointing to help control overfitting.
- Reports precision, recall, F1-score, and a confusion matrix.
- Saves the trained model in Keras `.keras` format and includes an optional single-image prediction example.

## Repository notebooks

| Notebook | Purpose |
|---|---|
| [Improved CNN workflow](Dog_Cat_CNN_Improved.ipynb) | Recommended notebook: data preparation, training, evaluation, and model saving |
| [Original CNN experiment](%F0%9F%90%B6%F0%9F%90%B1%20Dog%20vs%20Cat%20Image%20Classification%20using%20Deep%20Learning.ipynb) | Earlier experiment |

## Tech stack

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- scikit-learn
- Pillow (image validation and loading)

## Dataset

The improved notebook uses the Microsoft Cats vs Dogs image dataset. The notebook includes steps to download and extract the archive, inspect and remove unreadable image files, and create training and test folders.

Expected folder structure after preparation:

```text
cnn_dataset/
  training_set/
    cats/
    dogs/
  test_set/
    cats/
    dogs/
```

The notebook currently uses the Google Colab paths `/content/cnn_dataset/training_set` and `/content/cnn_dataset/test_set`. If you run it locally, update `TRAIN_DIR` and `TEST_DIR` to match your folders. The dataset is not committed to this repository because of its size.

## Run the project

1. Open [the improved notebook](Dog_Cat_CNN_Improved.ipynb) in Google Colab or Jupyter.
2. Run the dataset download, extraction, image-checking, and split-preparation cells.
3. Confirm that the training, validation, and test generators find the expected images and inspect `class_indices`.
4. Run the generator, model-training, and evaluation cells in order.
5. Review the classification report and confusion matrix. The notebook saves the model as `dog_cat_cnn.keras`.

A GPU can reduce training time, but is not essential.

## Final evaluation results

The corrected notebook was run in Google Colab. On the held-out test set of 5,000 images (2,500 cats and 2,500 dogs), the model achieved **87.9% accuracy**.

### Classification report

| Metric | Cats | Dogs |
|---|---:|---:|
| Precision | 0.90 | 0.86 |
| Recall | 0.86 | 0.90 |
| F1-score | 0.88 | 0.88 |
| Support | 2,500 | 2,500 |

- Macro average F1-score: 0.88
- Weighted average F1-score: 0.88

### Confusion matrix

Rows represent actual classes and columns represent predicted classes.

| Actual / Predicted | Cats | Dogs |
|---|---:|---:|
| Cats | 2,146 | 354 |
| Dogs | 251 | 2,249 |

The model correctly classified 4,395 of the 5,000 test images. Accuracy is calculated from the confusion matrix (4,395 / 5,000 = 87.9%); the classification report displays the rounded value as 0.88. These results are from the user's Colab run and may vary with a different training run or data split.

## Limitations

- Performance depends on image quality, dataset composition, and the train/validation/test split.
- A model confidence score is not a guarantee that a prediction is correct.
- This is an educational image-classification project, not a general-purpose vision system.
- Inspect misclassified examples and rerun the corrected workflow before presenting final performance claims.

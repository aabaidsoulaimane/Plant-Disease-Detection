# Plant Disease Detection

A deep learning project that classifies healthy and diseased plant leaves using the PlantVillage dataset.

## Research question

How does a compact CNN trained from scratch compare with an ImageNet-pretrained ResNet18 on plant disease classification? How does training-time data augmentation affect their performance?

## Dataset

We use the color images from [PlantVillage on Hugging Face](https://huggingface.co/datasets/mohanty/PlantVillage). Images are labeled by crop and condition. We will verify the class names and counts from the dataset loader.

The supplied test split will be reserved for final evaluation. We will create a validation split from the training data, grouping by `leaf_id` to avoid putting images of the same leaf in both training and validation.

## Approach

We plan to:

1. Prepare and inspect the images and labels.
2. Train a compact CNN from scratch.
3. Fine-tune a pretrained ResNet18.
4. Compare both models with and without training-time augmentation.
5. Evaluate the models using accuracy, macro F1, per-class precision and recall, and confusion matrices.
6. Create a simple demonstration that predicts a class for an uploaded leaf image.

## Team workflow

- **P1:** Data preprocessing and the CNN forward pass
- **P2:** CNN backpropagation and optimization
- **P3:** ResNet18 transfer learning and training
- **P4:** Evaluation and image prediction demo

The team will review training sessions and results together.

## Repository structure

```text
notebooks/      Colab notebooks
src/            Reusable project code
results/        Metrics, plots, and experiment logs
models/         Saved model checkpoints
report/         Project report
presentation/   Presentation slides

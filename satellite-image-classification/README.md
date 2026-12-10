# Satellite Image Classification

This project sorts satellite images into 4 groups: **cloudy, desert, green area and water**.
Two methods are compared: a CNN built from scratch, and a ready-made ResNet50 model that is adapted to this task.

## Results

All results are measured on 564 test images that were not used for training.

| Notebook | Model | Accuracy |
|---|---|---|
| `01_custom_cnn` | CNN, first version | 91% |
| `01_custom_cnn` | CNN, second version (smaller, with image flipping) | 96% |
| `02_resnet50_transfer` | ResNet50, all layers trained (run 1) | 70.7% |
| `02_resnet50_transfer` | ResNet50, all layers trained (run 2) | 94.7% |
| `02_resnet50_transfer` | **ResNet50, only the last layer trained** | **99.1%** |
| `experiments/` | CNN with stronger image changes | 92.6% |
| `experiments/` | ResNet50, only the last layer trained, 20 epochs | 98.8% |

**Main finding:** the dataset is small (about 5,600 images). Training all layers of ResNet50 gave
unstable results that changed a lot from epoch to epoch. Keeping the original layers fixed and training
only the last layer gave the best accuracy and was about 5 times faster.

## Data

The dataset has 5,631 images in 4 folders:
Kaggle "Satellite Image Classification" dataset.

```
notebooks/data/
  cloudy/   desert/   green_area/   water/
```

The images are divided into training, validation and test sets, at about 70%, 20% and 10%.

## How to run

1. Clone the repository.
2. Install dependencies:

```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```

A GPU is recommended. The results here were produced on an RTX 3060 laptop GPU.
One ResNet50 epoch takes about 40 seconds with only the last layer trained, and 150-220 seconds with all layers trained.
Saved model files (`*.pth`) are not included in the repository.

## Files

```
notebooks/
  data/                       # Satellite image dataset
  experiments/                # Additional experiments
  01_custom_cnn.ipynb         # CNN built from scratch, 2 versions
  02_resnet50_transfer.ipynb  # ResNet50 transfer learning, 3 versions
requirements.txt
```

## Notes

Each model was trained once on a single data split, so a new run may give results that differ by a point or two.
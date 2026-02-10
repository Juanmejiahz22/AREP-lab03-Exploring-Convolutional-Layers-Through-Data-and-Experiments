# Exploring Convolutional Layers

**Author**: Juan José Mejía Celis

## Overview

Testing how CNNs work vs dense networks on image data. Running experiments to see what architectural choices actually matter and why.

## Dataset

Fashion-MNIST - 28x28 grayscale clothing images, 10 classes.
- 60K training, 10K test
- Balanced
- Quick to train

Good for testing spatial assumptions.

## Approach

Data exploration, then build baseline dense network (~102K params) and CNN (~93K params). Test different kernel sizes to see tradeoffs.

## Results

| Model | Accuracy | Params |
|-------|----------|--------|
| Dense | ~87-88% | 102K |
| CNN 3x3 | ~90-91% | 93K |
| CNN 5x5 | ~89-90% | 120K |
| CNN 7x7 | ~88-89% | 165K |

CNNs win with fewer params. Small 3x3 kernels optimal - stack them for same receptive field as large ones but with better efficiency.

**Why CNNs work:**
- Keep spatial structure
- Weight sharing
- Local connectivity
- Translation invariance
- Feature hierarchy

**When NOT to use:**
- Tabular data
- Graphs
- Position-dependent tasks
- Long text dependencies

## Usage

```bash
pip install -r requirements.txt
jupyter notebook "Exploring Convolutional Layers.ipynb"
```

Dataset loads automatically. Run cells sequentially.

## SageMaker

Includes deployment code for AWS. Needs credentials and IAM role.
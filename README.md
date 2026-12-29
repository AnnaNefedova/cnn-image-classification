# Handwritten Digit Classification with CNNs

An experimental machine learning project by **Anna Nefedova**, HSE University, investigating how convolutional neural network architecture and training settings affect handwritten digit recognition.

**Best recorded result: 98.68% test accuracy · 98.67% macro-F1.**

[Open the Jupyter notebook](cnn_mnist.ipynb) · [Recorded experiment results](recorded_results.csv)

**[Visual report — experiment charts and digit predictions](RESULTS.md)** · [Training notebook](cnn_mnist.ipynb)

## Selected visual results

![Accuracy comparison across four groups of CNN experiments](figures/recorded-experiments.png)

Each panel compares the original recorded settings for one experimental factor. Adam gave the best observed test score. The full table below includes macro-F1 and training loss for every comparison.

![Original recorded MNIST digit predictions](figures/recorded-predictions.png)

Examples of the original baseline model's recorded predictions. The preview is illustrative, not a new training result. [See all visual results and the recorded learning curve.](RESULTS.md)

## Objective

Build a convolutional neural network (CNN) for the MNIST dataset, implement a reusable training and evaluation loop, and compare four factors under controlled baseline settings: number of epochs, optimizer, convolutional architecture, and batch size.

## Methodology

- **Data:** MNIST, 60,000 training images and 10,000 test images, 28 × 28 grayscale pixels, ten digit classes.
- **Baseline CNN:** Conv2d (17 filters, 3 × 3) → MaxPool → Conv2d (33 filters, 3 × 3) → MaxPool → Flatten → Linear (825 → 10).
- **Training:** cross-entropy loss, mini-batch gradient descent, learning rate 0.001, seed 42.
- **Evaluation:** accuracy and macro-averaged F1; comparative plots and learning curves.
- **Experiments:** 2/5/10 epochs, SGD vs. Adam, one vs. two convolutional layers, 3 × 3 vs. 5 × 5 kernels, batch sizes 16/32/64.

## Recorded results

| Experiment | Setting | Accuracy | Macro-F1 | Final training loss |
|---|---|---:|---:|---:|
| Epochs | 2 | 90.95% | 90.84% | 0.3767 |
| Epochs | 5 | 94.46% | 94.40% | 0.2246 |
| Epochs | 10 | 96.54% | 96.52% | 0.1364 |
| Optimizer | SGD | 94.46% | 94.40% | 0.2246 |
| Optimizer | Adam | 98.68% | 98.67% | 0.0395 |
| Architecture | Two conv, 3x3 | 94.46% | 94.40% | 0.2246 |
| Architecture | One conv, 3x3 | 91.95% | 91.83% | 0.3077 |
| Architecture | Two conv, 5x5 | 94.99% | 94.95% | 0.2040 |
| Batch size | 16 | 94.46% | 94.40% | 0.2246 |
| Batch size | 32 | 92.05% | 91.95% | 0.3080 |
| Batch size | 64 | 89.31% | 89.15% | 0.4243 |

Adam produced the highest observed result with the base architecture, 5 epochs, a batch size of 16 and learning rate 0.001. The original baseline achieved 94.46% accuracy, while ten epochs of SGD reached 96.54%.

All values above are transcribed from the original coursework's saved outputs; they were not independently reproduced during portfolio preparation. The notebook includes the full experiment code, shape calculations, comparison plots, a prediction preview and a confusion-matrix diagnostic for fresh runs.

## Technical stack

Python · PyTorch · torchvision · NumPy · scikit-learn · Matplotlib · Jupyter

## View the project

Start with the images in this README or open the [visual report](RESULTS.md) to browse all figures. The notebook is the reproducible code-and-analysis artifact; GitHub normally renders it as a notebook. If the notebook opens as raw JSON or its preview fails, use the standalone visual report or open the notebook in Jupyter.

## Run locally

1. Clone this repository and open its folder in a terminal.
2. Install dependencies and launch Jupyter:

   ```bash
   python -m pip install -r requirements.txt
   jupyter notebook cnn_mnist.ipynb
   ```

3. Run the notebook from the repository root. MNIST is downloaded automatically by torchvision on first run. CPU training is supported; CUDA is used automatically when available. The full experiment sweep can take time.

## Repository contents

- [RESULTS.md](RESULTS.md) — full visual report and interpretation.
- [figures/](figures/) — standalone PNG figures.

- `cnn_mnist.ipynb` — documented experiment notebook, original recorded-result visualization and runnable training workflow.
- `recorded_results.csv` — original saved metrics for all 11 comparisons.
- `requirements.txt` — Python dependencies.
- `.gitignore` — excludes local data and generated artifacts.

## Limitations

This is a coursework study, not a production model. The original comparisons repeatedly used the official test set, so the selected configuration's reported test score is not an independent final estimate. Results reflect a single seed and a fixed training budget; a separate validation set, multiple seeds and controlled update counts would strengthen the analysis. Evaluation batching, explicit shuffle seeding, device support and additional diagnostics were introduced during portfolio preparation. Re-running may produce different scores.

MNIST is loaded from torchvision rather than redistributed here.

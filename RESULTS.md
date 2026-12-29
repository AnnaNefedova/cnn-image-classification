# CNN research — visual results

[← Project overview](README.md)

Visual report of the original MNIST coursework experiments. The comparison and loss figures below are generated from the saved coursework metrics; the prediction strip is extracted from the original notebook. No newly trained CNN results are reported.

## 1. Comparison of experimental settings

![Recorded accuracy across epochs, optimizers, architectures and batch sizes](figures/recorded-experiments.png)

Adam achieved the highest recorded accuracy (98.68%) at five epochs. For the SGD baseline, ten epochs gave 96.54%. Comparisons change one setting at a time within the specified training protocol; batch size also changes the number of updates per epoch.

## 2. Baseline learning curve

![Recorded cross entropy over five baseline epochs](figures/recorded-baseline-loss.png)

Recorded training cross-entropy decreased from 1.2666 to 0.2246 over five epochs.

## 3. Examples of digit recognition

![Original saved preview of ten handwritten digits and predicted and true labels](figures/recorded-predictions.png)

This is the original coursework's baseline prediction preview on ten MNIST test images. It illustrates individual predictions, not a separate accuracy estimate. MNIST data are from the standard dataset of handwritten digits (LeCun et al.), accessed through torchvision.

## Interpretation and reproducibility

See [cnn_mnist.ipynb](cnn_mnist.ipynb) for architecture derivation and runnable training code and [recorded_results.csv](recorded_results.csv) for the reported accuracy and macro-F1. These original metrics have not been independently reproduced during portfolio preparation. Future work: a separate validation set, matched training budgets and repeated seeds.

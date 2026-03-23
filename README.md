# Bayesian Neural Network for Diabetes Prediction

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/105glD6AxHp8yPEsRscuOKGMaSnzPPnP4?usp=sharing)

A BNN built from scratch in PyTorch that predicts diabetes **with uncertainty estimates**,
using Variational Inference and the reparameterization trick.

## Tech Stack
Python, PyTorch, Pandas, NumPy, Matplotlib, Scikit-learn

## Dataset
Pima Indians Diabetes Dataset — 768 patient records, 8 features (UCI Repository)

## How to Run
Click the **Open in Colab** badge above.

## Results
| Model | Accuracy |
|---|---|
| Standard NN (Baseline) | ~72% |
| Bayesian NN | ~65% |

Model correctly flags uncertain predictions — misclassified samples concentrate
in the high-uncertainty regime.



# Tucker Decomposition - COVID-19 Systems Serology

Practical work on Tucker tensor decomposition with TensorLy, applied to a COVID-19 serology dataset (Zohar et al., Cell, 2020, reformatted as a tensor by Tan et al., Molecular Systems Biology, 2021).

The data is a three-way tensor of 438 patients x 6 SARS-CoV-2 antigens x 11 antibody types and Fc receptors. Each patient is labelled by disease outcome (Negative, Mild, Moderate, Severe, Deceased).

## Contents

- `TP_Tucker_COVID.pdf`: assignment
- `TP_Tucker_COVID.ipynb`: notebook with the code, figures and comments

## What the notebook covers

1. Loading and inspecting the dataset
2. Implementation of the mode-n product and of the Tucker reconstruction with numpy
3. Tucker decomposition over a grid of multilinear ranks
4. Why some ranks give the same error
5. Choice of the rank and stability with random initialisations
6. Analysis of the antigen and receptor factors and of the core tensor

## Running it

The notebook runs in Jupyter or Google Colab. It needs `tensorly`, `numpy`, `pandas` and `matplotlib`. The first cell installs TensorLy.

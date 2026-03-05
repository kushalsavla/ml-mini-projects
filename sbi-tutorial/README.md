# sbi-tutorial

A small simulation-based inference example using PyTorch and the sbi library.

The goal is to infer the mean of a 1D Gaussian from simulated observations. Uses a Normal(0, 5) prior, trains a neural posterior estimator (SNPE), and plots the prior vs learned posterior. True mean is 2.0 and the posterior concentrates near it.

To run:
pip install torch sbi matplotlib
jupyter notebook sbi_tutorial.ipynb

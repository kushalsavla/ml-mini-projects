# tiny-diffusion-model

A minimal 1D denoising diffusion model built with PyTorch, trained on a toy mixture-of-Gaussians dataset.

Implements the forward noising process and reverse denoising, then compares real vs generated samples via histograms. Runs entirely on CPU.

To run:
pip install torch numpy matplotlib
jupyter notebook tiny_diffusion_model.ipynb

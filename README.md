# ml-mini-projects

Two small self-contained ML projects built to get hands-on with **diffusion models** and **simulation-based inference (SBI)**. Both run on CPU — no GPU needed.

---

## Projects

### 1. `tiny-diffusion-model` — 1D Diffusion Model on Toy Data

Implements a minimal denoising diffusion probabilistic model (DDPM) from scratch in PyTorch, trained on 1D toy data (a mixture of Gaussians).

**What it covers:**
- Forward diffusion process: adding Gaussian noise over T timesteps
- Reverse process: training a small MLP to predict and remove noise
- Sampling new points by iteratively denoising from pure noise
- Visualising the learned distribution vs the true data distribution

**Key result:** The model successfully learns to recover the original bimodal distribution from noise, with samples visually matching the true data.

**Stack:** Python, PyTorch, Matplotlib

---

### 2. `sbi-tutorial` — Inferring a Gaussian Mean with SBI

Demonstrates likelihood-free Bayesian inference using the `sbi` library. The task: infer the mean of a Gaussian from observed data, without writing down the likelihood explicitly.

**What it covers:**
- Defining a prior and a simulator
- Generating (parameter, observation) pairs and training a neural posterior estimator (NPE)
- Sampling from the posterior and comparing to the analytical posterior
- Visualising posterior coverage with `pairplot`

**Key result:** The learned posterior closely matches the analytical solution, validating the SBI approach on a tractable example.

**Stack:** Python, sbi, PyTorch, Matplotlib

---

## Why these projects?

I built these as focused learning exercises before applying to research groups working on probabilistic ML and robot learning. Diffusion models and SBI are increasingly central to modern approaches in model-based RL, world models, and Bayesian robotics — these projects gave me a concrete foundation in both.

---

## Running

Each project is a standalone Jupyter notebook. Clone the repo, install dependencies, and run:

```bash
git clone https://github.com/kushalsavla/ml-mini-projects.git
cd ml-mini-projects
pip install torch matplotlib sbi
jupyter notebook
```

No GPU required. Tested on Python 3.10+.

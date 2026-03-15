# ml-mini-projects

Two small self-contained projects I built to get hands-on with diffusion models 
and simulation-based inference. Both run on CPU, no GPU needed.

---

## tiny-diffusion-model

A minimal DDPM implemented from scratch in PyTorch, trained on 1D toy data 
(mixture of Gaussians). Covers the full forward noising process, reverse 
denoising with a small MLP, and sampling. The model recovers the original 
bimodal distribution from noise, with samples matching the true data.

Stack: Python, PyTorch, Matplotlib

---

## sbi-lotka-volterra

Applies simulation-based inference to the Lotka-Volterra predator-prey system. 
The goal is to infer 4 ODE parameters (α, β, γ, δ) from noisy population 
observations, without writing down the likelihood. Uses a Neural Posterior 
Estimator (NPE) trained on 2000 simulations. The posterior concentrates near 
the true parameters and posterior predictive trajectories bracket the observed 
data well.

The same approach applies to pharmacokinetics, systems biology, and robot 
parameter estimation — anywhere you have a simulator but no tractable likelihood.

Stack: Python, PyTorch, sbi, scipy, Matplotlib

---

## Running

```bash
git clone https://github.com/kushalsavla/ml-mini-projects.git
cd ml-mini-projects
pip install torch matplotlib sbi scipy
jupyter notebook

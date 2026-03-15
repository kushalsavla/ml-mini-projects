# sbi-lotka-volterra

Simulation-based inference applied to the Lotka-Volterra predator-prey system using PyTorch and the sbi library.

The goal is to infer 4 ODE parameters (α, β, γ, δ) from noisy population time series, without writing down the likelihood. A uniform prior is defined over the parameters, a scipy ODE simulator generates (parameter, observation) pairs, and a Neural Posterior Estimator (NPE) is trained on 2000 simulations. The posterior pairplot shows recovery of the true parameters, and posterior predictive trajectories bracket the observed data.

The same framework applies to any simulatable system with an intractable likelihood — pharmacokinetics, systems biology, robot parameter estimation.

```bash
pip install torch sbi matplotlib scipy
jupyter notebook sbi_lotka_volterra.ipynb
```

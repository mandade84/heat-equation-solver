# heat-equation-solver
Heat Equation Solver

A computational physics project exploring analytical and numerical solutions of the 1D heat equation, with applications to Physics-Informed Neural Networks (PINNs).

Project Overview

This project includes:

* Analytical Solution: Implementation of the exact heat equation solution.
* Numerical Solution: Implementation of the FTCS finite difference method.
* PINN: Solving the heat equation using a physics-informed neural network in PyTorch.
* Hessian Analysis: Computing Hessian-vector products, directional curvature, and visualizing the loss landscape.

Governing Equation

The 1D heat equation is:

u_t = alpha * u_xx

with initial condition:

u(x, 0) = exp(-x^2), alpha = 1.

Project Structure

heat-equation-solver/
├── notebooks/
│   ├── 01_analytical_solution.ipynb
│   ├── 02_numerical_solution.ipynb
│   ├── 03_pinn_heat_equation.ipynb
│   └── 04_pinn_hessian_analysis.ipynb
├── README.md
└── .gitignore

Results

The PINN achieves a mean absolute error (MAE) of approximately 0.00205 against the analytical solution on the evaluated test set.

Technologies

Python, PyTorch, NumPy, Matplotlib, Jupyter Notebook

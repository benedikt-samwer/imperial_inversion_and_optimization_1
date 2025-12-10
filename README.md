# Inversion and Optimisation Assessment

**Imperial College London**

**MSc Applied Computational Science and Engineering (ACSE)**

**Module:** Inversion and Optimisation (2024/25)

**Grade:** A

---

## Overview

This repository contains the coursework solutions for the "Inversion and Optimisation" module. The assessment explores the mathematical foundations and practical implementation of optimization algorithms, culminating in a Full Waveform Inversion (FWI) problem using the **Devito** finite-difference framework.

The project is divided into two main parts:
1.  **Gradient-Based Optimisation:** Implementation and analysis of fundamental optimization algorithms (Newton's Method, Gradient Descent) on a multivariable scalar function.
2.  **Full Waveform Inversion (FWI):** Application of adjoint-state methods to reconstruct a subsurface velocity model from seismic shot data.

## Technologies Used
- **Python**
- **Devito:** Domain-specific language for automated finite-difference computations.
- **NumPy & SymPy:** For numerical linear algebra and symbolic mathematics.
- **Matplotlib:** For visualization of convergence trajectories and wavefields.

---

## Part 1: Gradient-Based Optimisation

In this section, I implemented and analyzed optimization strategies to minimize a non-linear scalar function $f(x, y, z)$. The goal was to understand the convergence properties of different solvers and the influence of the Hessian matrix on stability and speed.

### Key Implementations
*   **Newton's Method:**
    *   Derivation and hand-coded implementation of the gradient $\nabla f$ and Hessian $H$.
    *   Achieved quadratic convergence by solving the linear system $H \Delta \mathbf{x} = -\nabla f$ at each step.
*   **Gradient Descent:**
    *   Implemented standard steepest descent with fixed step sizes.
    *   Analyzed the stability limit relative to the eigenvalues of the Hessian ($\alpha < 2/\lambda_{\text{max}}$).
    *   **Backtracking Line Search:** Implemented an adaptive step-size strategy (Armijo condition) to ensure convergence without manual tuning.

### Analysis
*   Visualized optimization trajectories in 3D space to compare the direct path of Newton's method vs. the "zigzagging" behavior of Gradient Descent.
*   Demonstrated the relationship between the condition number of the Hessian and the convergence rate of Gradient Descent.

---

## Part 2: Full Waveform Inversion (FWI)

The core of the assessment involved implementing a Full Waveform Inversion workflow to recover a high-resolution velocity model from synthetic seismic data.

### Problem Setup
*   **Input:** A smoothed initial velocity model and 9 synthetic shot records (seismic data) generated from a "true" model.
*   **Goal:** Iteratively update the velocity model to minimize the misfit between the observed data and the data simulated by the current model.

### Implementation Details
*   **Model Management:**
    *   Subsampled the provided high-resolution data to a computationally manageable grid (approx. 101x101) for inversion.
    *   Defined the **Devito** `Model` object with appropriate boundary conditions (damping layers) to prevent boundary reflections.
*   **Forward & Adjoint Modeling:**
    *   Implemented the acoustic wave equation solver using Devito.
    *   Constructed the gradient of the objective function using the **adjoint-state method**, correlating the forward wavefield with the back-propagated residual wavefield.
*   **Optimization Loop:**
    *   Built an iterative optimization loop that computes the gradient and updates the velocity model.
    *   Incorporated data interpolation to match the simulation time steps with the observed data recording times.

### Experiments & Findings
*   **Space Order:** Investigated the effect of the finite-difference space order (e.g., 2nd vs. 4th order). Higher orders provided better dispersion handling but increased computational cost.
*   **Convergence:** Analyzed the reduction in the objective function (data misfit) over iterations.
*   **Result:** Successfully recovered key features of the subsurface structure, demonstrating the capability of FWI to resolve details not present in the initial smoothed model.

---

## Repository Structure

*   `part1.ipynb`: Solution for the Gradient-Based Optimisation tasks, including the derivation of derivatives and convergence plots.
*   `part2.ipynb`: Complete FWI workflow, from data loading and subsampling to the final inversion loop and analysis.
*   `data/`: Contains the synthetic seismic data (`shot_*.npy`), smoothed velocity model (`smoothed_vp.npy`), and time vectors.
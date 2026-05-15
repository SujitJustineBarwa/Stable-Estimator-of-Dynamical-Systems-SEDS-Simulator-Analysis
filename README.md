# Stable Estimator of Dynamical Systems (SEDS): Simulator & Analysis

This repository contains my presentation and a custom simulator implementing the core concepts from the paper *"Learning Stable Nonlinear Dynamical Systems With Gaussian Mixture Models"* (Khansari-Zadeh & Billard, 2011).

## 📌 Overview
The project explores how to learn discrete robot motions from demonstrations by modeling them as a nonlinear time-invariant dynamical system, $\dot{\xi} = f(\xi)$. The simulator ensures global asymptotic stability at the target using a Gaussian Mixture Model (GMM).

**Contents:**
*   **Presentation:** A detailed breakdown of the SEDS learning method, Lyapunov stability conditions, and experimental results.
*   **Simulator:** An interactive environment to visualize the trajectory convergence and GMM-based motion planning.

## 📂 Repository Structure
├── simulator/         # Source code for the dynamical system and GMM
├── presentation/      # PPT and PDF formats of the paper analysis
├── assets/            # Simulator recordings and screenshots
└── README.md

## 🚀 Quick Start
Provide a few quick commands so anyone can run your simulator.

1. Clone the repository:
   ```bash
   git clone [https://github.com/yourusername/seds-simulator.git](https://github.com/yourusername/seds-simulator.git)
   cd seds-simulator
   ```

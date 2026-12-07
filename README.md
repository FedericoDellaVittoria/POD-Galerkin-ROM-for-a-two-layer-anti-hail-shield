# POD-Galerkin ROM for a Two-Layer Anti-Hail Shield

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FedericoDellaVittoria/POD-Galerkin-ROM-for-a-two-layer-anti-hail-shield/blob/main/notebooks/Assignment1_ex1.ipynb)

A finite element Full Order Model (FOM) of the shield provides the snapshots. A Reduced Order Model (ROM) is built from them with the POD-Galerkin method. The ROM is then used to find the softest top layer that keeps hail-induced deformations below a critical value for every impact angle.

## The problem

The shield is made of two layers of thermoplastic polyurethane (TPU):
- a **soft top layer** that absorbs the impact;
- a **stiffer bottom layer** that spreads the load.

A 6 cm × 6 cm portion of the shield is studied in a 2D section (the xz-plane), rescaled to the unit square. The top layer occupies $z > 0.5$. The deformation follows the equations of linear elasticity:

$$-\nabla\cdot\left[\lambda\,(\nabla\cdot\mathbf{u})\,\mathbf{I} + \nu\left(\nabla\mathbf{u} + \nabla\mathbf{u}^\top\right)\right] = \mathbf{f} \quad \text{in } \Omega$$

The boundary conditions are:
- **Bottom edge:** clamped, $\mathbf{u} = \mathbf{0}$.
- **Top edge:** the hailstone applies $\mathbf{g} = m\,[\sin\theta,\ -\cos\theta]^\top$ over $|x - 0.5| \le \delta$. Here $\delta = 0.1$, which matches a 1.2 cm marble-sized hailstone.
- **Remaining edges:** traction-free.

The body force $\mathbf{f} = [0,\ -1]^\top$ models the shield's own weight.

The problem depends on three parameters, $\boldsymbol{\mu} = [r,\ m,\ \theta]$

## What the notebook does

1. **Full Order Model.** FEniCS solver with vector-valued piecewise linear elements on a 40 × 40 mesh of the unit square, for $N_h = 3362$ DOFs. The Lamé coefficients are piecewise constant on the two layers.
2. **Dataset.** 100 FOM simulations in total:
   - 50 training samples drawn with Latin hypercube sampling;
   - 50 test samples drawn independently from a uniform distribution.
3. **POD.** SVD of the training snapshot matrix ($3362 \times 50$). The singular values decay quickly, so 6 basis functions are kept. With them the average projection error on the training set is about 0.02%.
4. **Offline stage.** The problem is affine in the parameters, so the system matrix and the load vector can be split as

   $$\mathbf{A}(\boldsymbol{\mu}) = \mathbf{A}_0 + (r - 1)\,\mathbf{A}_1, \qquad \mathbf{F}(\boldsymbol{\mu}) = \mathbf{F}_g + m\sin\theta\,\mathbf{F}_x - m\cos\theta\,\mathbf{F}_z$$

   Each term is assembled once and projected onto the POD basis ($\mathbf{V}^\top \mathbf{A}_i \mathbf{V}$, $\mathbf{V}^\top \mathbf{F}_i$).
5. **Online stage.** For any new $\boldsymbol{\mu}$, the RB solver combines the precomputed reduced operators and solves a 6 × 6 linear system. This makes real-time queries possible.
6. **Design study.** The hailstone mass is fixed at $m_0 = 1.5$. The ROM is queried on a grid of 11 values of $r$ by 11 values of $\theta$. For each query the maximum vertical displacement $\max_\Omega |u_z|$ is compared with the critical value $\Delta_{critic} = 0.5$. This gives $r^*(\theta)$, the smallest admissible stiffness of the top layer for each impact angle.

## Repository structure

- notebooks/Assignment1_ex1.ipynb - Complete implementation (Google Colab)

**Main dependencies:**
- Python
- FEniCS (legacy, with `ufl_legacy`)
- dlroms
- NumPy, SciPy, Matplotlib

## Author

Federico Della Vittoria

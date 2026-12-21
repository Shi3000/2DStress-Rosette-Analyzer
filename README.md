# 2DStress-Rosette-Analyzer

An interactive web application for 2D plane stress transformation and strain rosette analysis. It computes principal stresses, principal orientations, maximum in-plane shear stresses, and transformed stresses on inclined planes. It also includes a draggable Mohr's circle and a built-in validation suite.

## Open the Web Application

[**Launch the 2D Stress & Strain Rosette Analyzer**](https://shi3000.github.io/2DStress-Rosette-Analyzer/)

The application is hosted through GitHub Pages, so no cloning or local setup is required.

- **Live application:** https://shi3000.github.io/2DStress-Rosette-Analyzer/
- **Source repository:** https://github.com/Shi3000/2DStress-Rosette-Analyzer

---

## Features

1. **Two-Dimensional Stress Analysis**
   - Accepts normal stresses ($\sigma_x$, $\sigma_y$), in-plane shear stress ($\tau_{xy}$), and an arbitrary plane orientation angle ($\theta$).
   - Computes principal stresses ($\sigma_1$, $\sigma_2$), principal angle ($\theta_{p1}$), maximum in-plane shear stress ($\tau_{\max}$), and transformed stresses ($\sigma_{x'}$, $\sigma_{y'}$, $\tau_{x'y'}$).
   - Includes an interactive, high-DPI **Mohr's Circle** synchronized with a rotated 2D stress element.

2. **Strain Rosette Analysis**
   - Supports **Rectangular** ($0^\circ$, $45^\circ$, $90^\circ$) and **Delta** ($0^\circ$, $60^\circ$, $120^\circ$) rosette configurations.
   - Accepts three gauge readings ($\varepsilon_a$, $\varepsilon_b$, $\varepsilon_c$), Young's modulus ($E$), and Poisson's ratio ($\nu$).
   - Computes Cartesian strain components, principal strains, principal direction, maximum in-plane shear strain, and principal stresses.

3. **Automated Validation Suite**
   - Built-in verification comparing live solver outputs with independent hand calculations across four benchmark cases.

---

## Running Locally

No build tools, dependencies, or backend server are required:

```bash
git clone https://github.com/Shi3000/2DStress-Rosette-Analyzer.git
cd 2DStress-Rosette-Analyzer
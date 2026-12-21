# 2DStress-Rosette-Analyzer
An interactive web application for 2D plane stress transformation and strain rosette analysis. It computes principal stresses, principal orientations, maximum in-plans shear stresses and transformed stresses on inclined planes. it's also paired with a draggable Morh's circle. It also analyzes rosettes alongside a built-in validation suite.

# 2D Stress & Strain Rosette Analyzer

An interactive, client-side web application for two-dimensional plane stress transformation, Mohr's Circle visualization, and rectangular/delta strain rosette analysis under isotropic linear elasticity.

- **Live Application:** `https://<Shi3000>.github.io/<2D Stress- Rosette-Analyzer>/`
- **Repository:** `https://github.com/<Shi3000>/<2D-Stress-Rosette-Analyzer>`

---

## Features

1. **Two-Dimensional Stress Analysis**
   - Accepts normal stresses ($\sigma_x$, $\sigma_y$), in-plane shear stress ($\tau_{xy}$), and an arbitrary plane orientation angle ($\theta$).
   - Computes principal stresses ($\sigma_1$, $\sigma_2$), principal angle ($\theta_{p1}$), maximum in-plane shear stress ($\tau_{\max}$), and transformed stresses ($\sigma_{x'}$, $\sigma_{y'}$, $\tau_{x'y'}$).
   - Interactive high-DPI **Mohr's Circle** (supports mouse and touch dragging) synchronized in real time with a **rotated 2D stress element**.

2. **Strain Rosette Analysis**
   - Supports both **Rectangular ($0^\circ, 45^\circ, 90^\circ$)** and **Delta ($0^\circ, 60^\circ, 120^\circ$)** rosette configurations.
   - Accepts three gauge readings ($\varepsilon_a, \varepsilon_b, \varepsilon_c$ in $\mu\varepsilon$), Young's modulus ($E$ in GPa), and Poisson's ratio ($\nu$).
   - Computes Cartesian strain components ($\varepsilon_x, \varepsilon_y, \gamma_{xy}$), principal strains ($\varepsilon_1, \varepsilon_2$), principal direction ($\theta_{p1}$), maximum in-plane engineering shear strain ($\gamma_{\max}$), and principal stresses ($\sigma_1, \sigma_2$).
   - Displays a rosette gauge schematic alongside the corresponding **Strain Mohr's Circle**.

3. **Automated Validation Suite**
   - Built-in verification tab comparing live solver outputs against independent hand calculations across four benchmark cases.

---

## Sign Conventions & Units

The application follows the standard **Hibbeler Mechanics of Materials** convention:

| Quantity | Positive Convention | Units |
| :--- | :--- | :--- |
| Normal stress ($\sigma_x, \sigma_y$) | Tension (outward from face) | $\text{MPa}$ |
| Shear stress ($\tau_{xy}$) | Upward on $+x$ face / rightward on $+y$ face | $\text{MPa}$ |
| Plane angle ($\theta$) | Counter-clockwise (CCW) from $+x$ axis | Degrees ($^\circ$) |
| Mohr's Circle shear axis ($\tau$) | Positive **downward** (so $+2\theta$ rotates CCW, matching $+\theta$ on the physical element) | $\text{MPa}$ |
| Normal & shear strain ($\varepsilon, \gamma$) | Positive elongation / decrease in right angle | $\mu\varepsilon$ ($10^{-6}$) |
| Young's modulus ($E$) | Isotropic elastic stiffness | $\text{GPa}$ |

---

## Engineering Assumptions

- **Plane Stress:** Out-of-plane stress components are zero ($\sigma_z = \tau_{xz} = \tau_{yz} = 0$).
- **Linear Elasticity:** Stress is linearly proportional to strain (Hooke's Law applies within the elastic limit).
- **Isotropic & Homogeneous Material:** Material properties ($E, \nu$) are identical in all directions and at all points.
- **Small-Strain Theory:** Deformations and rotations are sufficiently small that linear strain-displacement and transformation equations hold.

---

## Governing Equations

### 1. 2D Stress Transformation

Average normal stress and Mohr's Circle radius:

$$\sigma_{\text{avg}} = \frac{\sigma_x + \sigma_y}{2}, \qquad R = \sqrt{\left(\frac{\sigma_x - \sigma_y}{2}\right)^2 + \tau_{xy}^2}$$

Principal stresses and maximum in-plane shear stress:

$$\sigma_{1,2} = \sigma_{\text{avg}} \pm R, \qquad \tau_{\max} = R$$

Principal orientation angle (computed using the two-argument arctangent `atan2` to eliminate $90^\circ$ quadrant ambiguity when $\sigma_x < \sigma_y$):

$$\theta_{p1} = \frac{1}{2}\,\operatorname{atan2}\!\left(2\tau_{xy},\; \sigma_x - \sigma_y\right)$$

Transformed stresses on an inclined plane rotated by angle $\theta$ (CCW):

$$\sigma_{x'} = \sigma_{\text{avg}} + \frac{\sigma_x - \sigma_y}{2}\cos(2\theta) + \tau_{xy}\sin(2\theta)$$

$$\sigma_{y'} = \sigma_{\text{avg}} - \frac{\sigma_x - \sigma_y}{2}\cos(2\theta) - \tau_{xy}\sin(2\theta)$$

$$\tau_{x'y'} = -\frac{\sigma_x - \sigma_y}{2}\sin(2\theta) + \tau_{xy}\cos(2\theta)$$

---

### 2. Strain Rosette Reduction

**Rectangular Rosette ($0^\circ, 45^\circ, 90^\circ$):**

$$\varepsilon_x = \varepsilon_a, \qquad \varepsilon_y = \varepsilon_c, \qquad \gamma_{xy} = 2\varepsilon_b - (\varepsilon_a + \varepsilon_c)$$

**Delta Rosette ($0^\circ, 60^\circ, 120^\circ$):**

$$\varepsilon_x = \varepsilon_a, \qquad \varepsilon_y = \frac{2(\varepsilon_b + \varepsilon_c) - \varepsilon_a}{3}, \qquad \gamma_{xy} = \frac{2}{\sqrt{3}}(\varepsilon_b - \varepsilon_c)$$

**Principal Strains & Maximum In-Plane Shear Strain:**

$$\varepsilon_{1,2} = \frac{\varepsilon_x + \varepsilon_y}{2} \pm \sqrt{\left(\frac{\varepsilon_x - \varepsilon_y}{2}\right)^2 + \left(\frac{\gamma_{xy}}{2}\right)^2}$$

$$\gamma_{\max} = \varepsilon_1 - \varepsilon_2, \qquad \theta_{p1} = \frac{1}{2}\,\operatorname{atan2}\!\left(\gamma_{xy},\; \varepsilon_x - \varepsilon_y\right)$$

---

### 3. Plane-Stress Constitutive Relations (Hooke's Law)

With $E$ in $\text{GPa}$ and strains in $\mu\varepsilon$, multiplying $E_{\text{GPa}} \cdot \varepsilon_{\mu\varepsilon} \cdot 10^{-3}$ yields stresses directly in $\text{MPa}$:

$$\sigma_1 = \frac{E}{1 - \nu^2}(\varepsilon_1 + \nu\varepsilon_2), \qquad \sigma_2 = \frac{E}{1 - \nu^2}(\varepsilon_2 + \nu\varepsilon_1)$$

---

## Validation Against Independent Hand Calculations

All four validation cases match independent hand calculations to within $< 0.01\%$ relative error.

### Case 1: 2D Stress — Classic 3–4–5 Biaxial State
- **Inputs:** $\sigma_x = 80\text{ MPa}$, $\sigma_y = 20\text{ MPa}$, $\tau_{xy} = 40\text{ MPa}$, $\theta = 30^\circ$

| Parameter | Hand Calculation | App Output | Absolute Error |
| :--- | :---: | :---: | :---: |
| $\sigma_1$ (MPa) | $100.00$ | $100.00$ | $0.00$ |
| $\sigma_2$ (MPa) | $0.00$ | $0.00$ | $0.00$ |
| $\tau_{\max}$ (MPa) | $50.00$ | $50.00$ | $0.00$ |
| $\theta_{p1}$ ($^\circ$) | $26.57^\circ$ | $26.57^\circ$ | $0.00^\circ$ |
| $\sigma_{x'}$ at $30^\circ$ (MPa) | $99.64$ | $99.64$ | $0.00$ |
| $\sigma_{y'}$ at $30^\circ$ (MPa) | $0.36$ | $0.36$ | $0.00$ |
| $\tau_{x'y'}$ at $30^\circ$ (MPa) | $-5.98$ | $-5.98$ | $0.00$ |

### Case 2: 2D Stress — Mixed Tension/Compression & Negative Shear ($\sigma_x < \sigma_y$)
*Explicitly verifies `atan2` quadrant resolution where standard `atan` returns the $\sigma_2$ axis instead of $\sigma_1$.*
- **Inputs:** $\sigma_x = -40\text{ MPa}$, $\sigma_y = 60\text{ MPa}$, $\tau_{xy} = -30\text{ MPa}$, $\theta = 45^\circ$

| Parameter | Hand Calculation | App Output | Absolute Error |
| :--- | :---: | :---: | :---: |
| $\sigma_1$ (MPa) | $68.31$ | $68.31$ | $0.00$ |
| $\sigma_2$ (MPa) | $-48.31$ | $-48.31$ | $0.00$ |
| $\tau_{\max}$ (MPa) | $58.31$ | $58.31$ | $0.00$ |
| $\theta_{p1}$ ($^\circ$) | $-74.52^\circ$ | $-74.52^\circ$ | $0.00^\circ$ |
| $\sigma_{x'}$ at $45^\circ$ (MPa) | $-20.00$ | $-20.00$ | $0.00$ |
| $\sigma_{y'}$ at $45^\circ$ (MPa) | $40.00$ | $40.00$ | $0.00$ |
| $\tau_{x'y'}$ at $45^\circ$ (MPa) | $50.00$ | $50.00$ | $0.00$ |

### Case 3: Rectangular Strain Rosette ($0^\circ, 45^\circ, 90^\circ$) — Structural Steel
- **Inputs:** $\varepsilon_a = 400\,\mu\varepsilon$, $\varepsilon_b = 200\,\mu\varepsilon$, $\varepsilon_c = -100\,\mu\varepsilon$, $E = 200\text{ GPa}$, $\nu = 0.30$

| Parameter | Hand Calculation | App Output | Absolute Error |
| :--- | :---: | :---: | :---: |
| $\varepsilon_x$ ($\mu\varepsilon$) | $400.00$ | $400.00$ | $0.00$ |
| $\varepsilon_y$ ($\mu\varepsilon$) | $-100.00$ | $-100.00$ | $0.00$ |
| $\gamma_{xy}$ ($\mu\varepsilon$) | $100.00$ | $100.00$ | $0.00$ |
| $\varepsilon_1$ ($\mu\varepsilon$) | $404.95$ | $404.95$ | $0.00$ |
| $\varepsilon_2$ ($\mu\varepsilon$) | $-104.95$ | $-104.95$ | $0.00$ |
| $\gamma_{\max}$ ($\mu\varepsilon$) | $509.90$ | $509.90$ | $0.00$ |
| $\theta_{p1}$ ($^\circ$) | $5.65^\circ$ | $5.65^\circ$ | $0.00^\circ$ |
| $\sigma_1$ (MPa) | $82.08$ | $82.08$ | $0.00$ |
| $\sigma_2$ (MPa) | $3.63$ | $3.63$ | $0.00$ |

### Case 4: Delta Strain Rosette ($0^\circ, 60^\circ, 120^\circ$) — Aluminum Alloy
- **Inputs:** $\varepsilon_a = 300\,\mu\varepsilon$, $\varepsilon_b = 150\,\mu\varepsilon$, $\varepsilon_c = -150\,\mu\varepsilon$, $E = 70\text{ GPa}$, $\nu = 0.33$

| Parameter | Hand Calculation | App Output | Absolute Error |
| :--- | :---: | :---: | :---: |
| $\varepsilon_x$ ($\mu\varepsilon$) | $300.00$ | $300.00$ | $0.00$ |
| $\varepsilon_y$ ($\mu\varepsilon$) | $-100.00$ | $-100.00$ | $0.00$ |
| $\gamma_{xy}$ ($\mu\varepsilon$) | $346.41$ | $346.41$ | $0.00$ |
| $\varepsilon_1$ ($\mu\varepsilon$) | $364.58$ | $364.58$ | $0.00$ |
| $\varepsilon_2$ ($\mu\varepsilon$) | $-164.58$ | $-164.58$ | $0.00$ |
| $\gamma_{\max}$ ($\mu\varepsilon$) | $529.15$ | $529.15$ | $0.00$ |
| $\theta_{p1}$ ($^\circ$) | $20.45^\circ$ | $20.45^\circ$ | $0.00^\circ$ |
| $\sigma_1$ (MPa) | $24.37$ | $24.37$ | $0.00$ |
| $\sigma_2$ (MPa) | $-3.48$ | $-3.48$ | $0.00$ |

---

## Running Locally

No build tools, dependencies, or backend server are required:

```bash
git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
cd <your-repo-name>
# Open index.html directly in any modern browser
```

## Architecture

- **`index.html`**: Self-contained HTML5, CSS3, and vanilla JavaScript application.
  - **Mathematical Engine:** Pure functions (`compute2DStress`, `computeStrainRosette`) decoupled from DOM rendering for auditability and automated validation.
  - **Visualization Layer:** HTML5 `<canvas>` renderers scaled by `window.devicePixelRatio` with interactive pointer/touch listeners for Mohr's Circle manipulation.


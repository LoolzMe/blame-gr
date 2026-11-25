# Relativistic Self-Assembling Fractal Megastructures (`blame-gr`)

A $3+1$ General Relativistic, N-body, and 3D Cellular Automaton simulation of a solar-system-spanning, self-assembling architectural megastructure inspired by the runaway Dyson-sphere labyrinth of Tsutomu Nihei’s ***BLAME!***.

---

## Core Physical Premise: Why No "Gravity Generators" Are Needed

A solid 3D city ($D=3$) of architectural room density $\rho_0 \sim 100\text{ kg/m}^3$ expanding across the Solar System would experience linearly growing surface gravity ($g(r) \propto r$) and collapse into a supermassive black hole inside the Asteroid Belt ($R_{\max} \approx 2.41\text{ AU}$). Conversely, inside a hollow spherical shell, Newton's Shell Theorem yields zero interior gravity ($g = 0$).

This project proves and simulates how purely local 3D Cellular Automaton (CA) construction rules resolve both paradoxes simultaneously without sci-fi gravity generators:

1. **Scale-Invariant Plumb-Bob Gravity ($D \approx 2$):** When the Builders trap multi-scale rooms, shafts, and caverns such that the enclosed structural mass scales with fractal Hausdorff dimension $D \approx 2$ ($M(r) = \rho_0 \ell_0^{3-D} r^D$), the radial gravitational acceleration $g(r) = GM(r)/r^2 \propto r^{D-2}$ becomes **scale-invariant ($g(r) \approx \text{const}$)** across every concentric floor from Earth ($1\text{ AU}$) to Saturn ($9.58\text{ AU}$), while the global relativistic compaction $\chi(r) = 2GM(r)/(c^2 r)$ remains safely below the black hole threshold out to extragalactic scales.
2. **"Bigger on the Inside" ($\psi^6$) & Asynchronous Time Dilation ($\alpha$):** Solving the $3+1$ Arnowitt-Deser-Misner (ADM) Einstein field equations under Isenberg's waveless Conformally Flat Condition ($\gamma_{ij} = \psi^4\delta_{ij}$) and maximal slicing ($K = 0$) produces macroscopic proper volume inflation ($dV_{\mathrm{proper}} = \psi^6 d^3x$), exponential core time dilation ($\alpha(\mathbf{x})$), and Lense-Thirring frame-dragging ($\boldsymbol{\beta}(\mathbf{x})$).
3. **100% Emergent Concentric Megastructure Shells:** Using a single binary material state $S(\mathbf{x},t) \in \{0,1\}$, vertical Ulam-Warburton fractal pillars accumulate dead-weight compressive stress $\sigma_{uu}$ along the local relativistic plumb-bob triad $\{\hat{\mathbf{e}}_1, \hat{\mathbf{e}}_2, \hat{\mathbf{u}}\}$ until they reach Euler's column buckling threshold $\sigma_{\mathrm{crit,buckle}} = \frac{\pi^2 E}{12}(\psi^2\Delta x / h_{\mathrm{pillar}})^2$. At buckling, the structure flares laterally into a closed 2D equipotential dome shell supported by tangential membrane hoop stress ($\sigma_{\theta\theta}$), resetting the unsupported pillar height above the dome to $h_{\mathrm{pillar}} = 0$ and repeating the cycle.
4. **Planetary Cannibalization (The Hollow "Jupiter Room") & Primordial Black Hole Dynamics:** As the wavefront reaches Earth, Mars, Jupiter, and Saturn, the Builders wrap a spherical Megastructure containment dome around each planet's Hill-sphere cavity ($R_{\mathrm{cavity},p}$) and strip-mine its core mass to $0\%$ to fuel outer construction—leaving behind permanent, planet-sized hollow spherical rooms embedded inside the City.

---

## Repository Structure

* **`theoretical-derivation.pdf`** *(Theory Paper)*: Complete mathematical formulation covering the $3+1$ Conformally Flat ADM field equations, exact isotropic Schwarzschild and fractal interior limits, the generalized Boyer–von Zeipel effective potential $\Phi_{\mathrm{rel}}(\mathbf{x})$ under inhomogeneous differential rotation $\omega(r,t)$, Real-Space Renormalization Group (RG) density scaling, the 26-neighbor oriented Moore CA, and Weak-$H^{-1}$ to Strong-$H^1$ Sobolev convergence proofs.
* **`simulation-implementation-guide.pdf` / `.tex`** *(Numerical & Reproduction Manual)*: Pedagogical one-to-one guide mapping every equation in `theoretical-derivation.pdf` to the GPU code in `sim-gr-gpu.ipynb`, including derivations of numerical regularizers and a dedicated section on **"What Works vs. What Fails"** on discrete 3D fractal lattices.
* **`sim-gr-gpu.ipynb`** *(GPU Simulation & 4D Visualization Notebook)*: Self-contained Jupyter Notebook implementing the 5-stage physics engine via `CuPy` and custom `CUDA C++` shared-memory kernels (`cp.RawModule`), automated physical verification checks, interactive 3D WebGL CAD cutaway explorer, 2D MRI slice inspector, and 3D Bellman-Ford geodesic traversal calculator.
* **`megastructure_4d_explorer.html`** *(Generated Output)*: Standalone, hardware-accelerated 60 FPS 3D WebGL CAD cutaway viewer exported automatically by Cell 5.

---

## Prerequisites & Installation

### 1. Hardware Requirements
* **GPU:** An NVIDIA CUDA-capable GPU.
  * The default **$128^3$ grid** ($2.1\times 10^6$ voxels, $\Delta x = 0.1875\text{ AU}$) requires **$\sim 1.5\text{ GB}$ VRAM** and completes $1000$ relativistic ADM + 3D CA steps in **$\sim 60\text{--}90\text{ seconds}$**.
  * The high-resolution **$256^3$ grid** ($1.68\times 10^7$ voxels) requires **$\sim 6\text{--}8\text{ GB}$ VRAM**.

### 2. Python Environment Setup (Linux / WSL2 / Windows)
Create a clean Python $3.10+$ virtual environment and install `CuPy` along with the pip-packaged NVIDIA CUDA runtime and NVRTC headers (Cell 1 automatically detects these headers and configures `CUDA_PATH` and `CPATH` for `cp.RawModule` compilation):

```bash
# 1. Create and activate a virtual environment
python3 -m venv gr-env
source gr-env/bin/activate

# 2. Upgrade pip and install CuPy (for CUDA 12.x) + NVIDIA NVRTC headers
pip install --upgrade pip
pip install cupy-cuda12x nvidia-cuda-runtime-cu12 nvidia-cuda-nvrtc-cu12

# 3. Install scientific computing & interactive 4D visualization packages
pip install numpy matplotlib plotly ipywidgets jupyterlab
```
*(Note: If your system driver uses CUDA 11.x, replace `cupy-cuda12x nvidia-cuda-runtime-cu12 nvidia-cuda-nvrtc-cu12` with `cupy-cuda11x`.)*

---

## How to Run the Simulation (`sim-gr-gpu.ipynb`)

Launch JupyterLab or open `sim-gr-gpu.ipynb` in VS Code / Cursor using the `gr-env` kernel:

```bash
jupyter lab sim-gr-gpu.ipynb
```

Execute the cells sequentially from **Cell 1** to **Cell 7**:

### **Cell 1 — GPU Setup, Code Units, 3D FFT Grids & Planetary Initialization**
* Auto-configures `CUDA_PATH`/`CPATH`, verifies GPU VRAM, and allocates all 3D state arrays in coalesced `(nz, ny, nx)` layout.
* Initializes the $r_{\mathrm{seed}} = 0.75\text{ AU}$ inner Dyson seed shell, the central solar Schwarzschild monopole ($\psi, \alpha$), the 4 in-box planets (**Earth**, **Mars**, **Jupiter**, **Saturn**), and the off-grid **Primordial Black Hole (Planet 9)** at $a_9 = 300.0\text{ AU}$.

### **Cell 2 — CUDA C++ RawKernels ($3\times 18\times 18$ Shared Tiling) & 5-Stage Physics Engine**
* Compiles three fused CUDA C++ kernels via `cp.RawModule`:
  1. `kernel_adm_sources_and_killing`: Evaluates ADM matter sources ($E_{\mathrm{ADM}}, J^i, S_{\mathrm{stress}}$) and the clamped non-periodic Conformal Killing extrinsic curvature invariant $K_{ij}K^{ij}$.
  2. `kernel_stress_relax_shared`: Performs 26-neighbor Moore shared-memory relaxation of the path-independent vertical elevation differential $\Delta h = -\psi^2(\mathbf{d}_m\cdot\hat{\mathbf{u}})$, uniaxial pillar compression $\sigma_{uu}$, dome membrane hoop stress $\sigma_{\theta\theta}$, and automatic upward reset on buckled domes.
  3. `kernel_ca_moore26_shared`: Evaluates the local gravity triad $\{\hat{\mathbf{e}}_1, \hat{\mathbf{e}}_2, \hat{\mathbf{u}}\}$, the 26-neighbor directional projections ($N_{\mathrm{down}}, N_{\mathrm{lat}}, N_{\mathrm{up}}$), and the three single-state boolean construction modes ($\mathcal{C}_{\mathrm{pillar}} \lor \mathcal{C}_{\mathrm{box}} \lor \mathcal{C}_{\mathrm{shell}}$).

### **Cell 3 — Stage A: Running the Simulation & Recording the 4D Archive**
* Runs $N_{\mathrm{steps}} = 1000$ adaptive CFL time steps, coupling the outer Builder velocity $v_{\mathrm{build},0}(t)$ to the Dyson energy-to-matter harvest and planetary strip-mining stockpile $M_{\mathrm{pool}}(t)$.
* Prints live telemetry every 20 steps (`t [yr]`, `Built Voxels`, `D_frac`, `max(psi^6)`, `min(alpha)`, `Jupiter Mass %`, `PBH r [AU]`) and records 3D snapshots into RAM for 4D time-scrubbing.

### **Cell 4 — Automated Physical Verification Suite (7 Mandatory Checks)**
* Evaluates and prints a `PASS ✅ / WARN ⚠️` table for the 7 physical invariants:
  1. **Check 1:** Hamiltonian PDE Relative $L_2$ Residual ($\mathcal{R}_{\mathrm{Ham}} < 5\times 10^{-3}$, typically $\sim 3\times 10^{-7}$).
  2. **Check 2:** Global Canonical Angular Momentum Conservation ($\Delta L_{z,\mathrm{rel}} < 10^{-11}$, typically $\sim 10^{-16}$).
  3. **Check 3:** Subluminal Light-Cylinder Causality Margin ($\mathcal{M}_{\mathrm{causal}} > 0$).
  4. **Check 4:** Von Neumann Picard Contraction Factor ($|G_{\mathrm{Picard}}| < 1.0$).
  5. **Check 5:** Phase Front CFL Stability Bound ($\mathrm{CFL}_{\mathrm{CA}} \le 0.50$).
  6. **Check 6:** Multi-Scale 3D Box-Counting Fractal Dimension ($D \in [1.95, 2.45], R^2 > 0.98$).
  7. **Check 7:** Unclamped Concentric Shell-Cavern Stratification Contrast ($\ge 3$ peaks, $\Delta\bar{S} > 0.25$).
* Renders a 4-panel diagnostic figure of radial shell stratification $\bar{S}(r)$, GR volume inflation $\psi^6$ & time dilation $1/\alpha$, Primordial Black Hole adiabatic infall $r_9(t)$, and conservation residuals.

### **Cell 5 — Visualizer A: Interactive 3D WebGL CAD Cutaway & Cavity Explorer**
* Renders an interactive 3D CAD cutaway featuring:
  * **100%-resolution orthogonal cross-section slabs ($Z=0, X=0, Y=0$)** exposing concentric Megastructure rings and cyan fractal caverns.
  * **3D curved onion-dome shells** in the rear upper octant (with foreground pillar fog stripped out).
  * **True 3D wireframe spheres** of physical radius $R_{\mathrm{cavity},p}$ showing the hollowed-out **Earth, Mars, Jupiter, and Saturn Rooms**.
* Includes a **bottom Time-Slice Scrubber Bar**, **Play/Pause animation buttons**, **top Layer Filter buttons**, and exports a standalone `megastructure_4d_explorer.html` file you can open in any browser.

### **Cell 6 — Visualizer B: Multi-Slider 2D MRI Slice & Relativistic Field Inspector**
* Provides interactive `ipywidgets` sliders for **Time Slice**, **Z-Elevation Plane**, and a **Field Selector Dropdown** to inspect:
  1. Architectural Strata (Concentric Megastructure Shells vs. Porous Fractal Pillars),
  2. GR Conformal Spatial Stretching $\psi(\mathbf{x})^2$ (*"Bigger on the Inside"*),
  3. GR Gravitational Time-Dilation Lapse $\alpha(\mathbf{x})$,
  4. Continuum Mechanical Hoop + Pillar Buckling Stress ($\sigma_{\theta\theta} + \sigma_{uu}$),
  alongside the live radial differential rotation curve $\omega(r,t)$.

### **Cell 7 — 3D Bellman-Ford Geodesic Labyrinth & Relativistic Traversal Calculator**
* Runs $147$ GPU Bellman-Ford shortest-path relaxation sweeps across the 26-neighbor connected subgraph of built voxels ($S(\mathbf{x}) = 1$) from the inner Dyson seed shell ($0.75\text{ AU}$) to the outer frontier ($\sim 11.8\text{ AU}$).
* Outputs a traversal table comparing **Bare Euclidean Distance**, **GR Stretched Proper Distance ($\int \psi^2 dr$)**, **Shapiro Time-Dilated Distance ($\int (\psi^2/\alpha) dr$)**, **3D Connected Macro-Corridor Path ($L_{\mathrm{walk,macro}}$)**, and **Full $10\text{ m}$-Room Fractal Maze Path ($L_{\mathrm{walk,full}}$)**, computing how many thousands of years it takes Killy to walk across the City on his wristwatch vs. outer coordinate time.

---

## Key Tunable Parameters

You can explore different physical regimes by modifying these parameters in **Cell 1** and **Cell 3**:

| Parameter | Location | Default | Effect of Tuning |
| :--- | :--- | :--- | :--- |
| `N` | Cell 1 | `128` | Set to `256` on an $\ge 8\text{ GB}$ GPU for a $16.8\text{M}$-voxel high-resolution grid ($\Delta x = 0.09375\text{ AU}$). |
| `c_eff` | Cell 1 | `15.0` | Effective relativistic speed of light in the ADM PDEs. Lowering to `12.0` increases spatial volume inflation $\psi^6$ and core time dilation $1/\alpha$; raising to `30.0` approaches the weak-field Newtonian limit. |
| `PBH_Planet9` (`a_au`) | Cell 1 | `300.0` | At `300.0` AU, Planet 9 acts as an off-grid analytic puncture slowly inspiraling via Jeans' adiabatic invariant. Setting `a_au = 14.50` places its perihelion near the box edge so it plows through the outer shells, loses angular momentum to structural drag, and spirals into the Sun to form a central **Hawking Star**. |
| `h_crit` | Cell 2 (Kernel 2) | `1.05f` / `1.65f` | Critical proper Euler buckling column height (in stretched proper AU, $dl_{\mathrm{proper}} = \psi^2 dr$). Controls the radial wavelength between emergent concentric Megastructure shells. |
| `KEPLERIAN_DUST_FRACTION` | Cell 3 | `0.85` | Sets initial shell co-rotation $\omega(r,0) = \kappa_{\mathrm{Kep}}\Omega_{\mathrm{Kep}}(r)$. Near `0.85–1.0` produces stationary spherical planetary cavities; near `0.0` produces high-shear differential rotation. |
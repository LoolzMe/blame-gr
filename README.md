# blame-gr

3+1 general relativistic, N-body, and 3D cellular automaton simulation of a self-assembling fractal megastructure at solar-system scales, inspired by *BLAME!*.

## Model

A uniform 3D structure ($`D = 3`$) of density $`\rho_0 \sim 10^2\text{ kg/m}^3`$ expanding across the Solar System reaches its Schwarzschild radius at $`R_{\max} = \sqrt{3c^2/(8\pi G\rho_0)} \approx 8.5\text{ AU}`$ (and around $`2.7\text{ AU}`$ for denser $`\rho_0 \sim 10^3\text{ kg/m}^3`$), with interior gravity growing linearly as $`g(r) \propto r`$. If local construction rules instead trap multi-scale voids with Hausdorff dimension $`D \approx 2`$, then $`M(r) = m_0(r/\ell_0)^D`$, radial gravity becomes scale-invariant ($`g(r) \propto r^{D-2} = \text{const}`$), and the compaction $`\chi(r) = 2GM(r)/(c^2 r)`$ stays well below unity across planetary scales while still producing strong gravitational time dilation and spatial volume inflation.

The simulation couples four subsystems in astronomical code units ($`\text{AU}`$, $`\text{yr}`$, $`M_\odot`$, $`G = 4\pi^2`$) with a compressed effective speed of light $`c_{\text{eff}} = 15\text{ AU/yr}`$ so relativistic curvature is visible across $`12\text{ AU}`$:

1. **Spacetime geometry:** 3+1 Arnowitt-Deser-Misner (ADM) equations under Isenberg's Conformally Flat Condition ($`\gamma_{ij} = \psi^4\delta_{ij}`$) and maximal slicing ($`K = 0`$), solved via 3D FFTs in an adaptive damped Picard loop (checking the nonlinear Hamiltonian residual $`\mathcal{R}_{\text{Ham}} < 10^{-3}`$). Coarse-grained macro-voxel density scales via real-space RG as $`\rho_{\text{city}} = \rho_0(\psi^2\Delta x/\ell_0)^{D-3}S`$.
2. **Co-rotating frame and gravity:** The connected lattice rotates as a single rigid monolith with global spin $`\Omega(t)`$ determined by canonical angular momentum conservation. Effective gravity follows from the exact helical Killing potential:

   $$
   \Phi_{\text{rel}}(\mathbf{x},t) = \frac{c^2}{2}\ln\left(\alpha^2 - \psi^4\frac{|\boldsymbol{\omega}\times\mathbf{x} + \boldsymbol{\beta}|^2}{c^2}\right)
   $$

   with coordinate acceleration $`\mathbf{g}_{\text{eff}} = -\nabla\Phi_{\text{rel}}`$ and proper acceleration magnitude $`g_{\text{proper}} = \psi^{-2}|\nabla\Phi_{\text{rel}}|`$.
3. **Single-state 3D cellular automaton ($`S \in \{0,1\}`$):** Using the local gravity triad $`\{\hat{\mathbf{e}}_1, \hat{\mathbf{e}}_2, \hat{\mathbf{u}}\}`$ and a 26-neighbor Moore partition ($`N_{\text{down}}, N_{\text{lat}}, N_{\text{up}}`$), construction advances through a local proper-time phase $`\partial_t\theta \propto (v_{\text{build}}/\psi^2\Delta x)\exp(\Phi_{\text{rel}}/c^2)`$. The base build speed varies dynamically with a material stockpile $`M_{\text{pool}}(t)`$ (fed by inner Dyson harvesting and strip-mined planetary mass) via $`v_{\text{build}}(t) = v_{\text{build},0}\tanh(M_{\text{pool}}/0.08)`$, with lateral dome zipping running $`1.6\times`$ faster than vertical pillar climbing. Slender pillars accumulate dead-weight compression $`\sigma_{uu} = \int \rho_{\text{city}} g_{\text{proper}}\,dh`$ until hitting Euler buckling $`\sigma_{\text{crit}} = \frac{\pi^2 E}{12}(\psi^2\Delta x/h)^2`$, at which point the structure cantilevers laterally into a closed equipotential dome supported by hoop compression $`\sigma_{\theta\theta} \le \sigma_Y`$ and resets $`h = 0`$ above it.
4. **Planetary capture and outer bodies:** Includes Earth, Mars, Jupiter, and Saturn inside the $`12\text{ AU}`$ box, plus Uranus, Neptune, and an outer primordial black hole (`PBH_Planet9`, $`a_9 = 300\text{ AU}`$) modeled via off-grid analytic punctures that inspiral as the enclosed mass grows (Mercury and Venus are omitted since they lie inside or at the $`r_{\text{seed}} = 0.75\text{ AU}`$ inner Dyson cavity). Captured planets are pinned into co-rotation and strip-mined to $`0\%`$ mass, leaving permanent hollow spherical chambers.

Full derivations and the code-level approximations are written up in `theoretical-derivation.pdf`.

## Main Variables and Parameters

### Tunable parameters

| Variable | Cell | Default | Meaning |
| :--- | :--- | :--- | :--- |
| `N` | Cell 1 | `128` | Grid resolution per axis (`128` gives $`\Delta x = 0.1875\text{ AU}`$; `256` gives $`0.09375\text{ AU}`$). |
| `L` | Cell 1 | `12.0` | Half-width of the cubic domain in $`\text{AU}`$ (box spans $`[-L, L]^3`$). |
| `dt` | Cell 1 | `0.022 / 3` | Maximum coordinate time step cap in $`\text{yr}`$ (shrunk dynamically by CFL). |
| `c_eff` | Cell 1 | `15.0` | Effective speed of light in $`\text{AU/yr}`$; lower values increase $`\psi^6`$ and $`1/\alpha`$. |
| `rho_0`, `l0_micro` | Cell 1 | `0.0048`, `0.045` | Micro-box density ($`M_\odot/\text{AU}^3`$) and reference scale ($`\text{AU}`$), entering as $`\rho_0\ell_0^{3-D}`$. |
| `v_build_0` | Cell 1 | `0.85 / 2` | Base proper Builder construction speed in $`\text{AU/yr}`$ before stockpile throttling. |
| `E_young` | Cell 1 | `0.45` | Effective Young's modulus; sets concentric shell spacing via $`h_{\text{crit}} \propto E^{1/3}`$. |
| `sigma_Y` | Cell 1 | `0.25` | Biaxial compressive yield cap on dome hoop stress $`\sigma_{\theta\theta}`$. |
| `r_seed` | Cell 1 | `0.75` | Radius of the initial 1-voxel-thick inner Dyson seed shell in $`\text{AU}`$. |
| `planet_specs` | Cell 1 | 7 bodies | `(name, a_au, mass, spin_ratio, color, is_bh, phi0)` for Earth through Neptune + Planet 9. |
| `M_dot_dyson`, `M_pool` | Cell 3 | `0.45`, `0.05` | Inner Dyson mass-harvest rate ($`M_\odot/\text{yr}`$) and initial material stockpile. |
| `Omega_city` | Cell 3 | `0.35` | Initial rigid spin rate of the inner seed shell in $`\text{rad/yr}`$. |
| `n_total_steps`, `save_every` | Cell 3 | `6000`, `10` | Total steps and 4D archive recording stride (increase `save_every` to save RAM). |

### Core state variables

| Variable | Type / Shape | Meaning |
| :--- | :--- | :--- |
| `S` | `int8 (N, N, N)` | Binary structural state (`0` = void, `1` = built voxel). |
| `theta` | `float32 (N, N, N)` | Continuous local proper-time construction progress phase in $`[0, 1]`$. |
| `psi`, `alpha` | `float32 (N, N, N)` | Conformal spatial factor $`\psi`$ (volume stretch $`\psi^6`$) and time-dilation lapse $`\alpha`$. |
| `beta_x`, `beta_y`, `beta_z` | `float32 (N, N, N)` | Shift vector $`\boldsymbol{\beta}`$ encoding Lense-Thirring frame-dragging. |
| `Phi_rel` | `float32 (N, N, N)` | Co-rotating helical Killing potential $`\Phi_{\text{rel}}`$. |
| `h_pillar` | `float32 (N, N, N)` | Proper unsupported pillar height accumulated above the last closed dome. |
| `sigma_uu`, `sigma_hoop` | `float32 (N, N, N)` | Uniaxial pillar dead-weight compression and dome membrane hoop stress. |
| `E_ADM`, `S_stress`, `Jx/y/z`, `Kij_Kij` | `float32 (N, N, N)` | ADM matter source fields and extrinsic curvature invariant $`K_{ij}K^{ij}`$. |
| `D_renorm` | `float` | Live 3D box-counting fractal dimension updated every 10 steps. |
| `L_z_city`, `Phi_rot` | `float` | Canonical city angular momentum and cumulative co-rotating frame angle. |

## Outputs and Diagnostics

### Verification checks

Radial shell-filling contrast $`\bar{S}(r)`$, proper volume stretching $`\psi^6`$ and core time dilation $`1/\alpha`$, off-grid PBH infall $`r_9(t)`$, and relative conservation/constraint residuals ($`\Delta L_{z,\text{tot}}`$ and $`\mathcal{R}_{\text{Ham}}`$):

![Verification diagnostics](checks.png)

### Relativistic fields and structural stress

Equatorial and meridional slices of the conformal spatial stretching $`\psi^2`$, time-dilation lapse $`\alpha`$, and continuum mechanical stress ($`\sigma_{\theta\theta} + \sigma_{uu}`$):

![Conformal spatial stretching](volume-stretching.png)

![Gravitational time dilation](time-dilation.png)

![Mechanical hoop and buckling stress](stress.png)

### 3D geodesic traversal

Shortest connected walkable path through built voxels ($`S = 1`$) weighted by local proper edge length $`\psi^2\Delta x`$ via GPU Bellman-Ford relaxation, compared against the Euclidean span, $`\int \psi^2\,dr`$, and the Shapiro time-dilated integral $`\int (\psi^2/\alpha)\,dr`$:

![Geodesic walking distance map](killy_walking_path.png)

### Videos and 3D viewer

* `megastructure_all.mp4`, `megastructure_rooms_pillars.mp4`, `megastructure_shells.mp4`: top-down equatorial evolution videos compositing 5 layers around $`z = 0`$ (`z = mid` at 100% brightness, `mid +/- 1` at 48%, `mid +/- 2` at 22%). Bright yellow/gold rings are closed Megastructure shells, bright cyan cells are fractal pillars, dimmer olive/teal pixels are curved shells and pillars one or two layers off the equator, and solid green circles mark hollowed planetary rooms.
* `megastructure_4d_explorer.html`: standalone WebGL 3D cross-section viewer with a time slider and layer toggles.

## Repository Files

* `theoretical-derivation.pdf`: analytical formulation (3+1 CFC ADM equations, isotropic Schwarzschild and $`D=2`$ interior limits, helical Killing potential, fractal RG scaling, CA buckling rules, spectral solver, stability bounds, and code adjustments).
* `sim-gr-gpu.ipynb`: main CuPy + raw CUDA C++ GPU simulation notebook (Cells 1 to 8, plus save/load cells).
* `sim-gr-cpu.ipynb`: CPU reference notebook.
* `log_sim.txt`: simulation telemetry log.
* `checks.png`, `volume-stretching.png`, `time-dilation.png`, `stress.png`, `killy_walking_path.png`: diagnostic plots exported from Cells 4, 6, and 7.
* `megastructure_all.mp4`, `megastructure_rooms_pillars.mp4`, `megastructure_shells.mp4`, `megastructure_4d_explorer.html`: exported animations and interactive viewer from Cells 5 and 8.
* `megastructure_solution.npz`, `megastructure_solution_meta.pkl`: local checkpoint files generated by the save cell (untracked).

## Setup and Usage

Requires an NVIDIA CUDA GPU (`N = 128` uses ~1.5 GB VRAM; `N = 256` uses ~6 to 8 GB VRAM).

```bash
python3 -m venv gr-env
source gr-env/bin/activate
pip install --upgrade pip
pip install cupy-cuda12x nvidia-cuda-runtime-cu12 nvidia-cuda-nvrtc-cu12
pip install numpy scipy matplotlib plotly ipywidgets imageio-ffmpeg jupyterlab
```

*(For CUDA 11.x drivers, replace the `cu12` / `cuda12x` packages with `cupy-cuda11x`.)*

Run `sim-gr-gpu.ipynb` sequentially with the `gr-env` kernel:

* **Cell 1:** CUDA header auto-detection, grid/FFT setup, initial Schwarzschild fields, and planetary initialization.
* **Cell 2:** Compiles the 3 shared-memory CUDA C++ kernels (`kernel_adm_sources_and_killing`, `kernel_stress_relax_shared`, `kernel_ca_moore26_shared`) and defines `step_full_simulation`.
* **Cell 3:** Main time loop, stockpile speed throttling, rigid spin update, and 4D archive recording.
* **Cell 4:** Runs the 7 physical checks and plots `checks.png`.
* **Cell 5:** Builds and exports `megastructure_4d_explorer.html`.
* **Cell 6:** Interactive `ipywidgets` slice inspector for architecture, $`\psi^2`$, $`\alpha`$, and stress.
* **Cell 7:** GPU Bellman-Ford geodesic shortest-path and traversal-time calculation.
* **Save / Load cells:** Serialize and reload the 4D archive and final 3D GPU state (`megastructure_solution.npz` + `megastructure_solution_meta.pkl`).
* **Cell 8:** Renders the 5-layer top-down MP4 evolution videos.

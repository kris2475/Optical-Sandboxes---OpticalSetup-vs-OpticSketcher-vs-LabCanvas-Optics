# Optical Sandboxes: OpticalSetup vs. OpticSketcher

A comparison and reference repository for exploring two free, browser-based optical sandboxes **[OpticalSetup](https://opticalsetup.com)** and **[OpticSketcher](https://opticsketcher.com)** used for rapid layout sketching, ray-tracing checks, and early concept validation before moving to full-scale CAD or heavyweight subscription simulation suites like **3DOptix**.

## Quick Comparison

| Feature / Aspect | **OpticalSetup** (`opticalsetup.com`) | **OpticSketcher** (`opticsketcher.com`) |
| :--- | :--- | :--- |
| **Workspace** | 2D optical workbench with direct manipulation and tuning handles | Sketch canvas with 2D grid, 3D spatial view, and mobile access |
| **Physics & Simulation** | Live ray tracing (refraction, reflection, dispersion) across 60+ elements; detectors for power, spectra, polarization, and pulse timing | Real-time ray tracing, dispersion, polarization (Stokes/Mueller, waveplates, Faraday rotation, Poincaré spheres), plus **Fields** (Gaussian beams, diffraction, interference fringes) |
| **Analysis & Readouts** | Detector outputs with documented model limits in the wiki | Spot diagrams, spectra, time traces, Poincaré spheres, and parameter sweeps/optimization (for signed-in users) |
| **Exports & Sharing** | Vector SVG, PNG, looping GIF animations, JSON save/open, and self-contained share links | SVG, PNG, 3D GLB exports, and live share links |
| **Offline & License** | GNU GPL v3 or later; installable as a PWA/app for offline use | Free browser/cloud tool supporting 2D/3D exploration |

---

## OpticalSetup

A sandbox and reference repository for exploring geometric optics, beam paths, and component layouts using **[OpticalSetup](https://opticalsetup.com)**.

<p align="center">
  <img src="Opticalsetup/Screenshot 2026-12-10 154141.png" width="750" alt="OpticalSetup Workbench Overview">
  <br>
  <em>Figure 1: OpticalSetup workbench showing the component layout and initial ray-tracing configuration.</em>
</p>

### Why OpticalSetup?

I use [OpticalSetup](https://opticalsetup.com) as an **interactive physics whiteboard** to rapidly test and iterate on early-stage optical concepts before committing time and effort to full-scale CAD or heavyweight simulation suites like **3DOptix**.

- **Fast Idea Validation:** Quickly drop in lenses, mirrors, prisms, and light sources to verify focal lengths, beam collimation, and basic geometry on the fly.
- **Low-Friction Sandbox:** Ideal for sketching out "back-of-an-envelope" optical trains without getting bogged down in mechanical mounting tolerances or complex 3D environment setup.
- **Pre-Simulation Sanity Check:** Serves as a stepping stone to catch obvious layout flaws and refine parameters before building detailed models in 3DOptix or similar platforms.

### Interactive Layout Demo

<p align="center">
  <img src="Opticalsetup/Recording2026-12-10152024-ezgif.com-optimize (1).gif" width="750" alt="OpticalSetup Interactive Simulation">
  <br>
  <em>Figure 2: Real-time ray-tracing behaviour while adjusting optical elements on the workbench.</em>
</p>

---

## OpticSketcher

A quick visual sandbox for sketching optical layouts and checking ray paths, polarization, and wave/field behaviour using **[OpticSketcher](https://opticsketcher.com)**.

<p align="center">
  <img src="Opticsketcher/Screenshot 2026-12-16 100200.png" width="750" alt="OpticSketcher Workbench Overview">
  <br>
  <em>Figure 3: OpticSketcher workspace showing component placement and live optical response.</em>
</p>

### Why OpticSketcher?

- **Rapid Sketch-to-Sim:** Place and adjust optical elements directly on the canvas to check beam paths, angles, and layout geometry without heavy CAD setup.
- **2D, 3D & Wave/Field Checks:** Useful for inspecting setups in 2D or 3D and exploring ray tracing alongside polarization and field/interference effects.
- **Easy Sharing & Exports:** Helpful for exporting clean figures and sharing setups while iterating on early designs.

### Interactive Layout Demo

<p align="center">
  <img src="Opticsketcher/Recording2026-12-16095608-ezgif.com-optimize.gif" width="750" alt="OpticSketcher Interactive Simulation">
  <br>
  <em>Figure 4: Real-time updates while adjusting optical elements in OpticSketcher.</em>
</p>

---

## Repository Structure

```text
├── README.md
├── Opticalsetup1/
│   ├── Screenshot 2026-12-10 154141.png
│   └── Recording2026-12-10152024-ezgif.com-optimize (1).gif
└── Opticsketcher/
    ├── Screenshot 2026-12-16 100200.png
    └── Recording2026-12-16095608-ezgif.com-optimize.gif

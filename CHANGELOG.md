# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to semantic versioning.

## [0.2.0] - 2026-02-23

### Added
- Implemented high-precision **PML (Perfectly Matched Layers)** boundary conditions with independent directional damping profiles (`sigma_x` and `sigma_y`).
- Cached the maximum speed of sound (`cached_c_max`) to avoid expensive, unnecessary recalculations at every time step or stability check.

### Changed
- Replaced the basic sponge layer (`set_absorbing_boundary`) with the PML method `set_pml_boundary`.
- Updated the `step` calculation loop to apply semi-implicit PML attenuation to velocity and pressure.
- Updated the documentation (`README.md`) to reflect version 0.2 features.

## [0.1.0] - First Stable Release
- 2D FDTD acoustic solver on an `f32` staggered grid.
- Heterogeneous medium support (`rho`, `c` per cell).
- Point sources (Ricker, sine, impulse) and receivers.
- Optional parallelization with `rayon` and real-time rendering with `minifb`.
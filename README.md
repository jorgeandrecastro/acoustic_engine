# acoustic-engine

Two-dimensional acoustic solver using the finite-difference time-domain (FDTD) method on a staggered grid in `f32`.

[![Crates.io](https://img.shields.io/crates/v/acoustic-engine.svg)](https://crates.io/crates/acoustic-engine)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/License-MIT%20or%20Apache--2.0-blue.svg)](https://opensource.org/licenses/MIT)
[![docs.rs](https://docs.rs/acoustic-engine/badge.svg)](https://docs.rs/acoustic-engine)

## Features

- Wave propagation in a heterogeneous medium (`rho`, `c` per cell)
- Ultra-absorbing boundary conditions using **PML (Perfectly Matched Layers)** or rigid walls
- Time sources: Ricker wavelet, sine wave, impulse
- Receivers: record `p(t)` at a point
- Stable time step calculated using the CFL condition
- Optional parallelization with the `rayon` feature
- No dependencies by default

## Example

```rust
use acoustic_engine::{AcousticSolver2D, Waveform};

let mut s = AcousticSolver2D::new(300, 300, 0.5, 0.5, 1.2, 340.0); // air
s.set_pml_boundary(25, 15.0);
s.set_medium_rect(200, 100, 210, 200, 1200.0, 340.0); // dense wall
s.add_source(100, 150, Waveform::Ricker { freq: 100.0 }, 1.0);
let mic = s.add_receiver(250, 150);

let dt = s.stable_dt(0.9);
for _ in 0..1000 { s.step(dt); }
let signal: &[f32] = s.receiver(mic);
```

## Included Examples

```
cargo run --release --example impulse
cargo run --release --example receiver                 # writes receiver.csv
cargo run --release --example bench --features rayon
cargo run --release --example viewer --features rayon  # real-time window
```

## Accuracy Guidelines

- Keep at least ~10 cells per minimum wavelength (`dx <= c / (10·f_max)`),
  otherwise numerical dispersion deforms the wave.
- Always use `dt <= max_stable_dt()` (`stable_dt(0.9)` recommended).
- To modify the medium, use `set_medium` / `set_medium_rect` (they keep
  `1/rho` up to date).

## Tests

```
cargo test
cargo test --features rayon
```

The tests verify the CFL formula, wave symmetry, causality, stability
below/above the CFL limit, PML boundary effectiveness, and the effect of a heterogeneous medium.


## Changelog

- v0.2.0: Integration of directional PML (Perfectly Matched Layers) boundary conditions and caching of the maximum speed (cached_c_max) to optimize performance.

- v0.1.0: First stable release (2D FDTD solver, heterogeneous medium support, sources/receivers, Rayon support, and minifb visualization).

## 🛡️ License

Licensed under either of:

    MIT license (http://opensource.org/licenses/MIT)

    Apache License, Version 2.0 (http://www.apache.org/licenses/LICENSE-2.0)

at your option.

## 🦅 About

Developed by Jorge Andre Castro.

# Changelog

All notable changes to **nano-pong** are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); the project is
MIT-licensed (see [LICENSE](LICENSE)).

## [1.2.0] — 2026-12-12

### Added — void-cell-sheet

- **C₆₀ fullerene geometry** — the void cells can render as the truncated
  icosahedron (12 pentagon + 20 hexagon mirror panels, 60 carbon-vertex
  glints, grout seams along the 90 fullerene bonds — the soccer-ball look).
- **Spikey** — the rhombic hexecontahedron (60 congruent golden rhombi,
  nonconvex; the Wolfram mascot, ported from the dome-mapper foldable
  geometry).
- **Rhombic triacontahedron** — the convex little brother (30 golden rhombi,
  Catalan dual of the icosidodecahedron). Now the DEFAULT geometry.
- **Rayleigh scattering palette** — λ⁻⁴ wavelength dependence from deep
  indigo through sky blue to sunset red (the sky from noon to dusk).
- **Chromatic abrasion palette** — thin-film stress birefringence fringes
  at glass mirror edges (alternating yellow/magenta/cyan bands toward the
  poles).
- **Black/white equator palette** — hard monochrome hemisphere bisection
  along the magnetic equator.
- **Startup face** — a series of vortex laser pulses traces two eyes and a
  smile onto the dragon-shaped bilayer on load.
- **EM field reset button (E)** — zeroes flux needles, quaternion spectra,
  magnetic axes, trails and laser pulses without touching the lattice.
- **Auto-pulse follows the cursor** — the periodic pulse train fires at the
  live mouse position.

### Changed — void-cell-sheet

- **Spheroid size shows the inter-layer GAP** (physical distance between
  the layers), not the moiré registry (stacking type) — and no longer
  grows with thermal/flux activity (the rotation shows that).
- **Inverted facet edge bands** — the seam core carries the photographic
  negative of the reflected texture (white edges on black, blue where
  yellow, dark where bright); line width halved twice.
- **Bipolar flux needles** — protrude from both poles, width halved.
- **Material/palette separation** — the surface select is now "material"
  (purely rendering style), the magpal select is "palette" (color gradient);
  the mag axis checkbox is gone (shade mode 7 drives it exclusively).
  Spectral prism is the default palette.
- **Closer default camera**, tilted initial view (~60°), landscape framing.
- **Default translucency 0.5** (glass), energy-preserving premultiplied
  blending with back-to-front depth sort.
- **Seam × / mirror × / glass sliders** — adjustable facet edge width,
  reflection strength and translucency.

### Fixed — void-cell-sheet

- **Glass no longer darkens** — premultiplied alpha keeps the surface at
  full brightness while the background bleeds through.
- **Depth-culled neighbors** — translucent cells no longer depth-cull the
  balls behind them (depth writes disabled when glass is open, plus a
  counting-sort back-to-front instance stream).

## [1.1.0] — 2026-12-06

### Added

- **GPU field-line tracer** — the traced 3D field lines are now computed in a
  compute pass (one invocation per line, 1600 adaptive steps plus the closure
  segment), replacing the JavaScript CPU tracer. Segments and colors are
  written directly into the render buffers via per-line slot regions
  (kill-filled), so drawing needs no readback. The traced field is the
  **identical 13-dipole arithmetic of the kick pass's F = J × B exchange**
  (nm coordinates, r² clamped at 0.01 nm², same accumulation) — the lines show
  exactly the field that acts on the bonds. In the superconducting state the
  13 **mirror dipoles** below the sheet are included (tracer only: the
  equivalent-field picture of the Meissner screening currents the force path
  computes locally; no image dipole ever acts on the ball). The whole trace
  state is kept in nm — in SI meters, r⁵ would drop below the smallest normal
  f32 within ~26 nm of the ball. `FL_INFO` diagnostics arrive via async
  readback (~2 Hz). *(e17802b)*

### Fixed

- **The hot line — runaway numerical self-heating of the soft shear branch.**
  A complete write-up follows; this was the most subtle defect found in the
  simulation so far.

  **Symptom.** In the temperature shading a razor-thin horizontal band of ~8
  lattice rows glows at **100–115 K (single atoms up to 474 K)** while the
  cryostat bath sits at 1 K. The band spans the full sheet width, exists in
  **both layers** (each at its own row: layer A at row 67/600 at the 1M-atom
  default, layer B at row 78/628), and its position is deterministic per
  build (row 83/370 at the 500k budget). The line is also a heat-transport
  barrier: the region behind it stays warm (2–4 K) while the cryostat
  freezes the region above it far below the bath (down to 0.02 K) — the
  closed-loop controller compensates the hot line *globally* by throttling
  the Langevin noise for the whole sheet.

  **Motion.** Purely in-plane (rms vₓ 274 / v_y 332 / v_z 9.8 m/s at the
  stripe, against ≈ 10 m/s in undisturbed rows), with nearest neighbours in
  **anti-phase** (lag-1 velocity correlation −0.5·rms²): the sublattice
  **shear mode** — the soft transverse-optical branch of a central-force
  honeycomb, where horizontal bonds contribute no linear restoring force at
  all for transverse sublattice sliding (stretch only enters at second
  order) and only the diagonal bonds (~k/4) hold the lattice together.

  **Ruled out** (each toggle leaves the stripe untouched at 90–101 K): the π
  electrons and superconducting currents, the Fe ball and its Lorentz
  exchange, the field-line tracer, the interlayer coupling (slider to 0) and
  the bending rigidity (slider to 0). The stripe exists identically in
  1.0.0 (`fdd4916`) — **not** a regression of the GPU tracer. It scales with
  the damping (0 → 239 K and growing; 100 → 11.7 K): a driven phenomenon,
  not an integration blow-up of the springs (ω·dt ≈ 0.34, well inside the
  stability limit).

  **Root cause.** `simStep` updated the positions **in place** while reading
  the neighbour positions from the same `read_write` storage buffer within a
  single dispatch — a GPU-wide **Gauss–Seidel race**. Depending on pure
  scheduling, atom *i* saw atom *j*'s already-updated position (or not), so
  the force pair F_ij = −F_ji no longer cancelled within a substep. The
  residual imbalance scales with the neighbours' **relative velocity** — and
  the anti-phase shear mode maximizes exactly that. Net effect: a systematic
  energy pump per substep into the softest short-wavelength branch, piling
  up at the antinode of its standing wave between the clamped rim and the
  sheet body — one hot line, at a position set by the sheet's mode structure.
  The fluctuation–dissipation cryostat can only trim the Langevin gain
  *globally* (the 1.0.0 code even documented the load: *"the numerical energy
  the asynchronous (Gauss–Seidel-racy) neighbor reads in the force pass
  inject each substep"* and recommended high damping as the workaround), so
  the mode grew exponentially — measured: rms velocity 64 → 291 m/s over
  ~2.5 minutes (e-folding ≈ 100 s), saturating around 100–115 K — while the
  controller froze the rest of the sheet to hold the *average* at the
  setpoint.

  **Fix.** **Jacobi (double-buffered) position update:** the force pass now
  reads `posR`, a frozen snapshot of the substep start, and writes `posW` —
  the other of two ping-pong buffers (`posBuf` ↔ `posSnapBufA`, and
  `posBuf2` ↔ `posSnapBufB` for layer B). No invocation can observe a
  half-updated neighbour; **Newton's third law holds exactly at every
  substep**. The bend-Laplacian pre-pass follows whichever buffer currently
  holds the positions; for odd substep counts a final copy lands the
  positions back in `posBuf` so every other pass (render, kick, electrons,
  field lines, thermometer) keeps reading one canonical store. Cost: one
  extra position buffer per layer and a bind-group switch per substep —
  no measurable frame-time change.

  **Verification.** The same 2.5-minute soak that previously drove row 67
  to 100–115 K now shows the hottest row **wandering** (383 → 390 → 442 →
  472 …) at bath level, **0.8–2.0 K**, with the sheet average settling at
  the setpoint. Substep counts 1, 3 and 8 (the odd-count copy path) and a
  full rebuild to the 500k budget are clean; 0 console errors; the Fe
  ball still levitates at ~7–9 nm with SC intact and 15/15 field lines
  closed.

### Diagnostics

- `await __gsim.tRead()` — async GPU readback of the **per-atom kinetic
  temperatures** (the shading source) for both layers, with the lattice
  dimensions; atom index = ((r·K + k)·2 + sub). This is the instrument
  that found the hot line (row-profile statistics over ~700k atoms) and
  the one to use for thermal regressions.

## [1.0.0] — 2026-11-29

Initial release.

- Twisted-bilayer honeycomb lattice (mass points, spring bonds, Kirchhoff
  bending), 100k–2M atoms across both layers, clamped to one shared frame;
  twist slider over a full 120° C₃ period, magic angle 1.1° default.
- π electrons via tight-binding (t = 2.7 eV, exactly unitary Trotter scheme
  on the three bond-colour classes, Peierls phases, silent Fermi sea), EM
  pulses with OAM ℓ, Ring/Vortex/Skyrmion presets, interlayer tunneling on
  mutual-nearest pairs.
- Superconductivity gated **per bond** by the local kinetic temperature;
  closed-loop cryostat (Temp slider 1–9 K); EM pulse heating and Anti-Stokes
  cool pulse / continuous cool power (logarithmic, four decades).
- Icosahedral Fe₁₃ magnet: quaternion rotation, compass torque, rolling
  and friction, optical tweezer, Néel relaxation — and **emergent
  levitation** from the sum of locally-gated Meissner current–field
  exchanges.
- Traced 3D flux loops (N→S gradient, Z-transparency), temperature/strain/
  density/current/rainbow shading for atoms and bonds, kernel-on-edges
  visualization, Pong mode.

[v1.2.0]: https://github.com/Flexi23/nano-pong/compare/v1.1.0...v1.2.0
[v1.1.0]: https://github.com/Flexi23/nano-pong/compare/v1.0.0...v1.1.0
[v1.0.0]: https://github.com/Flexi23/nano-pong/releases/tag/v1.0.0

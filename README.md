# nano-pong

### Pong on a magic-angle graphene bilayer — single-file WebGPU simulation

**[▶ Live demo — flexi23.github.io/nano-pong](https://flexi23.github.io/nano-pong/)**

![Graphene bilayer simulation — twisted lattice, π currents, magnetic Fe₁₃ ball and its closed flux loops](preview.png)

**The twist is the game.** nano-pong is Pong at the nanometer scale — two
force-field paddles, one magnetic ball — played on a **twisted graphene
bilayer at the magic angle 1.1°**. That twist is not scenery: it is the
prerequisite the whole game principle stands on.

**twist ≈ 1.1° → superconductivity below 2 K (Cao et al. 2018) → Meissner screening currents → the ball levitates**

The ball is a 13-atom iron cluster (Fe₁₃). Below T_c the superconducting
sheet carries it on a cushion of Meissner screening currents: it settles
~7–9 nm above the graphene in a zero-impact equilibrium, and a cooling
sheet catches a falling ball instead of letting it crash through. Fire EM
pulses to push the lattice past T_c and the cushion collapses — the ball
drops onto the carbon, and its impacts keep the sheet hot — until the
cryostat cools the substrate back through the transition and levitation
re-engages. That thermal tug-of-war runs underneath every rally, and the
twist slider is its master switch: stray more than ±0.3° from 1.1° and
the stats bar plainly answers **SC? 1.1°** — no superconductivity, no
levitation, no cushion to play on.

Because the game stands on the twist, **the bilayer is always present** —
there is no monolayer mode. Both honeycomb layers share one common mounting
frame; only the lattices are rotated against each other, the second layer
generated oversized and clamped at the window so the frame stays covered
at every angle.

Underneath runs the full machine, physically simulated: ≈ 700,000 carbon
mass points (over a million spring bonds) in honeycomb lattices across
both layers, π electrons evolving via tight-binding over a silent Fermi
sea, superconductivity decided per bond by the local kinetic
temperature, and the magnetic Fe₁₃ ball that rolls, tumbles and
levitates on the reactive substrate. Everything lives in one file: open
`index.html` in a WebGPU-capable browser (Chrome/Edge 113+, current
Firefox).

## Pong mode

The game itself: a physically based Pong on the reactive substrate. The
ball is the **icosahedral Fe₁₃ ball** (13 atoms with cohesion springs —
it wobbles on impacts and **spins when hit off-center**), the paddles are
repulsive force-field bars (left cyan W/S, right magenta ↑/↓) that add
"english" from the hit offset, and every touch of the ball **kicks the
carbon lattice** (a compute pass gives nearby atoms an impulse — bounces
leave real ripples and light up the strain colors). The ball is
magnetic: firing EM pulses (vortex/skyrmion presets) under it yanks it
around — emergent power moves. The superconducting substrate is part of
the match, too: while the sheet beneath the ball stays below T_c it
rides the Meissner cushion, and a rally that heats it past 2 K drops it
onto the carbon — the twist angle decides whether there is a cushion at
all (see *Superconductivity*). Scoring: crossing the goal line serves
toward the conceding side; a minimum rally speed is maintained.

## Scale — what the bond budget amounts to

| Quantity | Value |
|---|---|
| C–C bond length | 0.142 nm |
| Lattice constant | 0.246 nm |
| Areal density | 38.2 atoms/nm² |
| **Size selector** | the BOND budget (both layers together) |
| Bonds (default) | 1,040,466 — hence the "1,000,000" label |
| Atoms (default) | 695,216 total (layer A: 336k, layer B: 359k incl. frame oversize) |
| Sheet size | **≈ 119 nm × 74 nm** (layer A; B slightly larger, trimmed to the window) |

The size selector's number is close to the **bond count** the bilayer
carries at that setting (≈ 1.5 × the atoms): layer A gets the budget's
half, layer B is sized geometrically to cover the frame window at the
current twist angle (roughly the other half — more at large twist
angles). The stats panel shows the exact live total.

## Physics model

- Mass points (12 u) in an armchair-oriented honeycomb lattice; neighbors
  are derived analytically in the compute shader — no bond list needed for
  force calculation.
- Harmonic bond springs, k = 260 N/m (matching a 2D modulus of ≈ 340 N/m,
  i.e. E ≈ 1 TPa), semi-implicit Euler integration, dt = 1.5 fs
  (stability limit ≈ 10 fs). The position update is **Jacobi**
  (double-buffered): forces are computed from the frozen snapshot of the
  substep start, so Newton's third law holds exactly at every substep —
  the in-place Gauss–Seidel update this replaces raced the neighbour
  reads and self-heated a shear mode (see CHANGELOG 1.1.0).
- **True bending rigidity (Kirchhoff plate):** the out-of-plane force is
  the **bilaplacian** F = −D·∇⁴w, computed from a per-atom Laplacian
  pre-pass — the flexural phonons get the real **quadratic dispersion
  ω ∝ k²** of graphene's ZA branch (not the linear membrane wave).
- **Per-atom kinetic thermometer:** the temperature of every atom is
  measured from the mean kinetic energy of itself and its 3 honeycomb
  neighbors — T_i = m·Σ|v|²/(4·3·k_B), the microscopic definition (mean
  KE per degree of freedom). No grid, no interpolation: a direct
  neighbor-relation kernel over the live velocities.
- **Closed-loop cryostat:** the Temp slider is the setpoint, the
  thermometer (two-stage parallel reduction over the mobile atoms of
  both layers) is the sensor, and the Langevin noise amplitude is the
  actuator. The feedforward is the exact fluctuation–dissipation match
  (noise amplitude ↔ per-substep damping ↔ substep count); the feedback
  trims the gain once per readback so the *measured* temperature settles
  exactly at the slider — like a real cryostat's controller, this
  absorbs any systematic heat load. The historical load — the numerical
  energy the asynchronous (Gauss–Seidel-racy) neighbour reads in the
  force pass used to inject each substep — is **gone since 1.1.0**: the
  position update is Jacobi (double-buffered), forces are computed from
  a frozen per-substep snapshot and Newton's third law holds exactly at
  every substep. That race used to pump the soft shear branch into a
  runaway hot line (100+ K in an 8-row band while the bath sat at 1 K —
  full story in the [CHANGELOG](CHANGELOG.md)). The Damping slider IS
  the cooling power: pulse hot spots drain through it at 2γ per substep.
- **EM pulses heat the lattice:** the femtosecond pulse is absorbed by
  the π electrons, which thermalize with the lattice (electron–phonon
  coupling). A Gaussian radial velocity impulse lands at the pulse focus
  on **both** layers — sized to raise the measured average temperature by
  ~2.2 K at lamp 30. The thermometer reads the spike, the springs spread
  it (real phonon heat transport), the cryostat drains it. This is the
  heat source for the superconductivity transition: fire pulses to push
  the sheet past T_c = 2 K, then watch the bath cool it back through the
  transition.
- **Shading (two selects — atoms and bonds are colored INDEPENDENTLY, atoms
  default: temperature, bonds default: rainbow):** both selects offer the
  SAME seven modes. **Temperature** paints every atom by its kinetic
  temperature (bonds by their endpoint mean): deep blue = cold (below T_c,
  superconducting), cyan at T_c, green → yellow → red as it heats (pulse
  hot spots glow red and fade as the cryostat cools them). **Displacement**
  is the mechanical inferno map (distance from the rest site), **strain**
  the blue/red bond-stretch view (compressed/stretched), **density (π)**
  the |ψ|² charge glow of the tight-binding electrons, **currents** the
  red/blue bond-current direction on top of the hue wheel, and **rainbow
  (B)** the orientation of the magnetic field of the bond currents (the
  smoothed current density J; B_dir = J × ẑ) as a hue wheel, brightness by
  |J| — the field the π electrons generate, not the ball's dipole. Both
  selects also have **off** — the visibility of atoms and bonds lives
  right there (the lattice is otherwise always rendered).
- **Continuous anti-Stokes cooling** (the *Cool power* slider): the
  sheet under a steady red-detuned beam — the Doppler-cooling limit of
  the pulse mechanism below, applied every substep. This channel is
  PURE cooling power without the bath's Langevin noise (photon shot
  noise is negligible). The slider is **logarithmic over four decades**:
  100 drains ~13 % of the thermal energy per frame, 80 (the default)
  ~2 %, 50 ~0.13 %, down toward 1 at ~0.001 % — so the cooling power
  can be dialed far below any previous floor (0 = off); the displayed
  value is the actual per-frame drain. Together with the bath coupling
  (the Damping slider) this is the answer to the settling-ball
  problem: the decelerated fall converts kinetic energy into lattice
  heat faster than a passive bath can drain it, and a resting ball
  keeps rubbing heat in — with the cooling power up, the impact heat
  is removed on the fly, the local hot spot under the ball never kills
  the superconducting order, and the Meissner spring catches the ball
  instead of letting it crash through. Verified: from a resting, 7 K
  contact state, bath 1 K + strong cooling recovers to SC within ~4 s
  and the ball rises off the sheet.
- **Anti-Stokes cool pulses** (the *Cool pulse* button): a red-detuned
  flash (ω < ω₀) drives anti-Stokes scattering — each absorption event
  annihilates a phonon and the blue-shifted re-emitted photon carries the
  energy out of the sheet. The lattice feels optical molasses: a broad,
  velocity-proportional damping across the whole sheet. The **Cool gain**
  slider (0–85, default 26) sets the velocity damping factor k — the
  thermal energy drops to (1−k)², i.e. −45% per flash at the default,
  down to a gentle −4% at k = 2. Occasional cool pulses actively pull
  the measured temperature down — through T_c and into the
  superconducting state — even while heating pulses, a resting
  (non-levitating) ball, or a warm bath push it up. The balance of both
  pulse types is a two-knob thermostat.
- **Gravity is back as a fixed constant** — Earth's 9.81 m/s², expressed
  in the ball's virtual clock (~4·10¹⁰× slow motion: a real 13-atom
  cluster falls 1.3 nm in 16 µs, here in ~0.5 s). Not adjustable — the
  one downward force in the model; its weight presses through the
  contact footprint into the membrane, and the SC levitation balances
  it at the image-dipole equilibrium.
- Rim atoms (outermost dimer column and two outer rows) are pinned to their
  rest positions — the virtual mounting frame.

## The twisted bilayer

The bilayer is not an add-on — it is the device. Two independently
simulated honeycomb layers share one common mounting frame; only the
lattices are twisted against each other, and the twist angle is the
model's master parameter — it sets the moiré pattern, the interlayer
tunneling and, at the magic angle, superconductivity itself. The second
layer is generated **oversized** — sized so
that the rotated sheet fully covers the frame window at the current twist
angle — and is **clamped at the window boundary**. Rendering trims it to
the window, like a real stacked-flake device. The twist slider spans
**[0°, 120°] — one full C₃ period** of the honeycomb: every physically
distinct bilayer configuration appears exactly once. The **default is the
magic angle 1.1°** (superconductivity below 2 K, see *Superconductivity*);
the golden angle 137.5° ≡ 17.5° (mod 120°) is reachable in the upper part
of the range. Changing the slider re-places the second layer (debounced):
rest positions, bonds and the interlayer links are rebuilt as
part of the placement.

## Interlayer tunneling & EM drive

**Interlayer tunneling:** the mutual-nearest atom pairs between the twisted
layers are **baked into the model at placement time** (CPU nearest-site
search in each layer's own lattice frame — O(1) per atom, no spatial hash,
no GPU link passes). The pairs exchange amplitude with t_⊥ = 0.4 eV at AA
stacking, decaying with the live 3D separation; the 1:1 matching makes the
update race-free without atomics.

**EM drive / femtosecond pulses:** clicking with the e⁻ tool (the default
tool) fires a femtosecond excitation pulse at the click position (spatial
Gaussian from the radius slider, ~2 fs temporal envelope, carrier
e^{i(k·r+ℓφ−ωt)}). The wavevector is set by "Pulse |k|" (magnitude) and
"Pulse dir" (travel direction, with live group-velocity display) — the
pulse frequency auto-tracks the band resonance E(k) so packets always
launch efficiently; fine-detune manually via "Pulse ℏω" afterwards. The
**OAM charge ℓ** adds orbital angular momentum: the seed becomes a ring
packet with phase winding ℓ (donut envelope (r/σ)^|ℓ|·exp(−r²/2σ²)), and
the phase drive becomes a rotating azimuthal gate cos(ℓφ−ωt). With the
"Coulomb" slider raised, such rings balance quantum dispersion against
Coulomb self-repulsion — long-lived, rotating soliton-like charge rings.
One-click presets: **Ring** (self-trapped soliton), **Vortex** (spinning,
drive-pumped) and **Skyrmion** (ℓ + k — a ring that travels with the band
group velocity while its phase texture rotates). On load, **one skyrmion
pulse fires at the sheet center** — the traveling ring crosses the
bilayer from the very first frames, and its plasmon tweezer takes the
levitating ball for a ride. The radius slider goes
down to 0.4 nm — the ring radius is R = σ√|ℓ| (shown live at the slider);
the physical floor is R ≈ 1 nm, where the azimuthal wavelength 2πR/ℓ is
only ~7 bonds. Density colors use a soft saturation curve with adaptive
gain. Bond coloring without electrons
shows mechanical strain (blue/red = compressed/stretched), not
temperature. A small permanent debug handle exposes pulse/norm state,
the ball, the measured temperature (`heatRead`), the field-line
diagnostics (`FL_INFO`) and the active lattice-heating impulse as
`window.__gsim`.

## Temperature

One slider (**Temp**, 1–9 K — single-digit Kelvin, the cryostat range
that matters for the SC transition) is the **cryostat bath** — the cold
finger the sheet is coupled to. It sets:

- **Graphene phonons** — the Langevin noise amplitude is matched to the
  damping (fluctuation–dissipation feedforward) and trimmed by the
  closed-loop controller so the measured lattice temperature *is* the
  slider value: at 9 K the sheet shimmers with thermal motion, at 1 K
  it is essentially still. The **Damping** slider is the coupling
  strength to the bath — the cooling power. Heat transfer happens
  through the real dynamics: the per-atom kinetic thermometer measures,
  the springs conduct, the damping drains.
- **Néel relaxation of the ball** — superparamagnetism: the moment
  thermally reverses along its easy axis (μ̂ → −μ̂, i.e. north and south
  swap) with the Arrhenius rate exp(−T_B/T). Within the 1–9 K slider
  range the ball is always BLOCKED (T_B = 90 K substrate-pinned) and the
  compass works; every flip would invert the whole picture: pole colors,
  atom hues and the B-field rainbow pattern.
- **Brownian agitation of the ball** ∝ √T (on a virtual scale — a real
  Fe₁₃ at 300 K would move at ~59 m/s, far beyond the damped dynamics).

The **measured average temperature** of the free (mobile) atoms of both
layers is computed every 10th frame by a two-stage parallel reduction
(workgroup partials → strided tail) and shown as **T** in the stats bar.
The superconducting state is gated on this *measured* temperature, not on
the slider — so you can watch the transition dynamically: fire EM pulses
(each deposits ~2.2 K at lamp 30 via electron–phonon coupling) to heat
the sheet past T_c, see the indicator flip to **SC? T** while the
field-line bundle loses its Meissner repulsion (the mirror-image system
switches off and the lines plunge through the sheet), then watch the
cryostat cool it back through the transition as SC re-engages.

**Honest note on the barrier:** the bare anisotropy barrier of a free
Fe₁₃ is tiny — E = K·V ≈ 0.001–0.02 k_BT at 300 K (E/k_B ≈ 2–6 K) — it
would not block even at 4 K (τ ≈ 10⁻¹⁰·e^1.4 s). Real blocking of such a
small cluster requires substrate pinning; the model therefore uses an
effective pinned barrier of **T_B = E/k_B = 90 K**, the documented
mechanism (defect pinning on graphene) that makes small clusters
magnetically stable in experiment. For true long-term permanence at room
temperature an iron ball would need ~3–6 nm (≈ 10⁴–10⁵ atoms) — four
orders of magnitude more volume.

## Superconductivity & eddy-current induction

**Magic-angle superconductivity.** Pristine monolayer graphene is not
superconducting — but a **twisted bilayer at the magic angle 1.1°** is
(Cao et al. 2018, T_c ≈ 1.7 K). The default twist IS the magic angle;
with layer 2 always on, the **measured** lattice temperature (from the
per-atom kinetic thermometer) must be below 2 K — the stats panel shows
**SC**, or **SC? T** while still hot. In the superconducting state:

- **Persistent currents — locally, PER BOND.** The superconducting order
  parameter follows the **per-atom kinetic temperature**: each endpoint
  of every bond evaluates T_i (the neighbor-relation thermometer) and
  is superconducting when T_i < T_c = 2 K (smooth band 1.5–2.5 K): no
  amplitude decay, no sea-bath relaxation — persistent currents. Hot
  endpoints stay resistive while the cold rest of the sheet keeps its
  supercurrents. Fire a vortex and drop an EM pulse on it: the currents
  die only inside the hot spot and re-freeze as it cools — a local,
  temperature-gated order parameter computed by a kernel on the
  honeycomb edges. (Verified: a ring at 1 K persists indefinitely; at
  9 K the same ring fully dissolves back into the sea.)
- **Quantum levitation — the emergent Lorentz exchange.** The ball's
  support is NOT a global switch: it is the sum of the local current–
  field exchanges over every atom. Each atom's smoothed bond-current J
  crosses the ball's 13-dipole field (F = J × B, applied to the lattice
  as the local Newton pair), and every atom below its OWN T_c (from the
  kinetic thermometer) additionally carries the **Meissner surface
  current** J_s = K·(ẑ × B∥) — the screening sheet current that cancels
  the normal flux. Its Lorentz force density is −K·|B∥|²: universally
  downward on the sheet (the magnetic B² pressure) and **repulsive on
  the ball** — orientation-independent. The ball's support force is the
  accumulated surface-current share: a hot spot under the ball loses its
  screening current atom by atom (the local temperature gate) and the
  support fades with it; cool the spot and the levitation returns.
- **Magnetic viscosity — the settling equilibrium.** A moving, supported
  ball pumps its bounce energy into the sheet: the modulated Meissner
  pressure launches phonons and the cryostat drains them (in a real
  type-II superconductor the analog is the flux-flow viscosity). The
  vertical drag scales with the support force — strongly damped near the
  sheet, free flight far above — and the close-range spring is clamped
  at 1.8 g, so a recovering ball cannot be catapulted. The result is a
  genuine stable equilibrium: from a hot, resting contact state the
  cooling brings SC back, the ball climbs out damped and settles at
  ~7–8 nm with sub-nanometer wobble, zero impacts, T pinned at the
  setpoint — no more crash–heat–crash limit cycles.

**Eddy-current induction and supercurrents.** The ball's dipole vector
potential enters the tight-binding hopping as **Peierls phases** —
φ_ij = (q/ħ)·A·dl per bond (A ∝ μ × d / |d|³ from the 13 dipoles). A moving
ball makes these phases time-dependent: Faraday induction drives currents
in the Fermi sea — visible in the bond-current view as swirls trailing
the ball. In the normal state the sea bath relaxes them back into the
silent sea over ~700 steps; in the **superconducting state the relaxation
switches off**: the induced screening currents PERSIST as supercurrents
(zero resistance) — the microscopic realization of the Meissner effect.
Watch a levitating ball in SC with the shading set to "currents": the swirl induced
during the ascent stays frozen beneath it, holding it up. The coupling
scales with the "Fe μ" slider.

**Pulse absorption & ultrafast demagnetization.** A femtosecond pulse
fired at the ball is absorbed by the metallic cluster: its spin
temperature spikes (up to ~700 K at full overlap, scaled by the pulse
amplitude) and cools over ~ps. During the spike the Néel rate explodes —
the magnetization transiently demagnetizes (Beaurepaire-style ultrafast
demagnetization; the superparamagnetic version of heat-assisted magnetic
recording) and re-blocks as the cluster cools. Fire a pulse at the ball
at 4 K and watch the compass collapse and recover.

**Optical tweezer.** Pulses move the ball even with the needle fully
horizontal (μ_z = 0 kills the magnetic gradient force): the gradient of
the **plasmon near-field intensity** — the kernel-smoothed |ψ|² around
the ball — pulls the polarizable cluster toward density maxima. Fire a
vortex next to the ball and it gets drawn onto the ring; fire a
**skyrmion** (a traveling packet) and the ball rides along — a tractor
beam. The channel is tilt-independent and scales with the "Fe force"
slider.

**Traced 3D field lines.** With "Field lines 3D (N→S)" enabled (default
on), a bundle of integral curves is path-integrated **on the GPU** (one
compute invocation per line, retraced every other frame) through the
**full 3D field** of the ball: **two cone rings around the magnetic
axis** near
the north pole (10° and 22° polar angle), azimuthally offset by half a
step between the rings, the FL count slider setting the total number
of lines (default 15 = 8+7). All seeds sit
at the **FL radius** (1–8 nm, the seed distance = the loop size). Each
line follows B̂ with a fine adaptive step (the 13-dipole sum with the
**identical arithmetic as the bond→ball Lorentz exchange F = J × B**,
forward on the north side, backward on the south side) until
it re-enters the ball, then **closes with a straight segment through the
ball interior — one complete flux loop per seed**.
The shading is a **north–south gradient: RED on the north-pole side,
WHITE on the south-pole side** — each segment is colored by its polar
position along the magnetic axis (cos θ = (p−C)·μ̂/r), so every loop
glows red where it leaves the north pole and pales to white as it
enters the south pole (the white end keeps a readable brightness floor);
the interior closing segment is dim red-violet. On top there is a
**Z-transparency**: the lines are opaque near the graphene and fade
with altitude (floor at 20 %) — a depth cue
along Z that also makes the bundle breathe with the ball's bounce.
The traced field is the **13-dipole sum with the identical arithmetic
the composite bond forces on the ball act along** (F = J × B in the
Lorentz exchange) — plus, in the superconducting state, the **13 mirror
dipoles** below the sheet: the equivalent-field picture of the same
screening currents the force path computes locally (tracer only — the
force itself stays emergent, no image dipole ever acts on the ball).
The bundle bends over the graphene instead of crossing it — the
idealized Meissner boundary B⊥ = 0; lose SC (heat
past T_c) and the lines plunge through the sheet. Line brightness falls
with distance from the ball, so the bundle density expresses the field
strength; the lines are drawn as
fine as the carbon bonds.

## Bond B-field (the rainbow shading)

The **rainbow (B)** shading option — available for BOTH the atoms and
the bonds in their shading selects — colors the lattice by the
**orientation of the magnetic field of the bond currents**: the
temporally smoothed current density J (the jSmooth pass computes the
per-atom Σ j·û over its 3 bonds, exponentially averaged so coherent
flows persist while the fast band dynamics averages out). The field
above the sheet circulates around J:

B_dir = J × ẑ

Hue = the in-plane direction of the current-generated field; brightness
scales with |J|. NOT the ball's dipole field — this is what the π
electrons themselves generate: the Fermi sea contributes nothing net
without flux, so the view lights up only where real currents flow
(vortices, packets, the ball's induced eddies). On the bonds the
rainbow additionally carries the **current-direction overlay** (the
"currents" shading): the bond current j_ij ∝ Im(conj(ψi)·ψj) tints
each bond red along i→j and blue against — mixed on top of the
magnetic hue wheel with strength |j|. Fire a vortex and switch both
selects to rainbow: the spinning current ring, its circulating field
pattern and the current directions appear identically on atoms and
bonds.

The **Fe atoms themselves are colored by their magnetic orientation**
with the same hue wheel: hue = in-plane azimuth of μ̂, lightness = μ̂z.
μ ∥ +z renders white, an in-plane magnetization renders in its full hue
(north = the hue of +y), μ ∥ −z would render dark. Atoms and bond view
speak the same color language: an atom's color tells you which field
direction it sends into the sheet.

## Design principle — kernels on edges, not grids

All field quantities shown on the lattice are evaluated **exactly where
they are displayed: on the bonds, the graph edges of the honeycomb**, by
kernel functions. Nothing is rasterized onto a coarse grid and sampled
back for the bond visualizations:

- **Charge density** — each bond carries ρ = (|ψᵢ|² + |ψⱼ|²)/2 straight
  from its two endpoint amplitudes.
- **Bond currents** — the tight-binding current operator j_ij ∝
  Im(conj(ψᵢ)·ψⱼ) is evaluated per edge.
- **Bond B-field** — the ball's dipole kernel is summed at every bond
  midpoint, in nanometer units (in SI meters, r⁵ would drop below the
  smallest normal f32 within ~26 nm of the ball; GPUs flush such
  denormals to zero and the division turns inf/NaN).
- **Fe ball force** — the Biot–Savart kernel of all live bond currents
  is summed at the ball position and a 7-point stencil (F = μ∇B_z).

The single deliberate exception is the **electrostatics solver** behind
the EM overlay (density heatmap, E-field arrows) and the Coulomb term in
the electron dynamics: a direct long-range sum over a million atoms is
not tractable per frame, so excited charge is splatted with a B-spline
*kernel* onto a potential grid and relaxed with Jacobi iterations. That
grid is a Poisson *solver* for physics input — it is never sampled for
the bond visualizations.

## Magnetic Fe ball

A 13-atom iron cluster in the **realistic icosahedral Fe₁₃ geometry** — one
center atom plus twelve atoms at the icosahedron vertices
(golden-ratio coordinates): the 30 shell edges are the bulk Fe–Fe distance
(0.24 nm) and the 12 radial bonds come out slightly shorter (0.228 nm), the
radial compression real icosahedral clusters have. It drops onto the sheet
and behaves as a rigid, wobbling body (stiff cohesion springs), rendered as
shaded billboard atoms wrapped in a **wireframe cage of all 42 bonds,
enlarged to the convex hull of the atom spheres** — as fine as the carbon
bonds and **pole-colored**: the north half of the cage renders warm red,
the south half cool blue, and the equatorial band carries the μ̂ hue, so
the compass needle's polarity is readable at a glance.
All atoms are **uniformly magnetized along a horizontal axis — a compass
needle** ("Fe μ" scales the strength; "Fe μ tilt N" tilts the axis from +z
toward north (+y), default 90° = fully horizontal; the atoms are colored
by μ̂ as described under *Bond B-field*).

**Rotation & rolling — the ball is a compass that can tip.** The cluster
carries a full 3D orientation (quaternion) and angular velocity. The
**full magnetic torque τ = μ̂ × B acts always** — resting or levitating:
the strong vertical field of a vortex tips the needle, the ball tumbles
and ROLLS over its icosahedron edges (the contact forces resist
mechanically, but nothing forbids tipping). The **roll impulse**
button is a NORTH-POLE DIVE: the tipping axis is horizontal and
perpendicular to μ̂'s in-plane projection (ẑ × μ̂), so the rotation
pulls the north pole straight down toward the sheet — the kick (at the
spin clamp) carries enough angular momentum for **about three full
Überschläge** before the image torque and the spin damping ring it
back out. Glancing lattice collisions
apply their impulse at the contact point (Δω = (r × J)/I), and **kinetic
friction on the substrate converts sliding into rolling**: the
contact-point slip (v + ω × r) is damped at every touching atom, which
spins the ball up as it decelerates. Because the atom colors and the
whole B-field view follow the rotated μ̂, the rolling ball visibly
drags its magnetic rainbow footprint around with it.

Physics chain: a GPU pass sums the Biot–Savart field of **all live bond
currents** at the ball position — B_z on a 7-point stencil (for
F = μ_z∇B_z; an in-plane magnetization does not couple to the B_z
gradient) plus the full in-plane B at the center (for the compass torque);
from the async readback the CPU integrates the ball with collision
physics — elastic bounces off the carbon lattice sites (analytic
nearest-site search in the outermost layer's frame), the adsorption
surface and the frame walls.

**Gravity is a fixed constant** — Earth's 9.81 m/s² in the ball's
virtual clock: the ball falls onto the sheet and settles, its weight
presses through the contact footprint, and in the SC state the
image-dipole force balances it at the levitation equilibrium.

**Reactive substrate:** ball impacts transfer **mass momentum** — the
impulse the ball loses at its bounce, J = m_ball·(1+e)·|v_z| with the
ball at ~60 carbon masses, is delivered to the contact atoms over the
contact frames (geometric decay), so ripples scale with the actual fall
momentum and a resting ball transfers nothing (capped for lattice
stability at extreme falls). The rolling friction's **Newton pair**
drags the substrate along under a rolling ball (a phonon-friction wake
in the strain colors). Rendered as
shaded billboard atoms with Fe–Fe bonds and a fading trail.

## EM overlay

The |ψ|² charge density of both layers is reconstructed as a **smooth
kernel-density field**: every excited atom splats |ψᵢ|² with a separable
quadratic B-spline kernel (B₂⊗B₂, 3×3-cell support) onto a ~512-cell-wide
grid — ρ(x) = Σᵢ |ψᵢ|² K(x−rᵢ) with K = kₓ⊗k_y — instead of hard
nearest-cell binning. A Poisson relaxation (80 Jacobi iterations per
frame, ping-pong buffers, warm-started) yields the in-plane potential Φ
with a grounded boundary; E = −∇Φ is visualized as auto-normalized field
arrows on a plane above the stack, together with the smooth density
heatmap.

**Bond currents:** with electrons active, the bonds are colored by the
tight-binding current operator j_ij ∝ Im(conj(ψᵢ)·ψⱼ) evaluated directly
from the bond neighbor relation (red/blue = direction along the stored
bond orientation, brightness = local density). The lattice continuity
equation holds exactly per bond rotation, so these are the physical
particle currents on the lattice — wave interference and circulating
currents around standing-wave nodes become visible at atomic resolution.


**π electrons (tight-binding) with the Fermi sea.** Each carbon atom
carries one complex p_z amplitude per layer — including the **silent
Fermi sea**: a uniform π filling seeded on every atom and maintained by
the sea-bath relaxation. The sea carries no net current without flux,
but the ball's Peierls phases drive its **screening currents** — the
eddy response now works even on empty graphene — and excitations
dissolve back into the sea instead of decaying into nothing. The state
evolves under a nearest-neighbor tight-binding Hamiltonian (hopping
t = 2.7 eV) integrated with an exactly unitary Trotter scheme on the
honeycomb's three edge-color classes: each bond is owned by its
sublattice-A atom, which reads both old amplitudes and writes both new
ones — race-free, no atomics, and the product of the three color passes
is a product of 2×2 rotations (norm-preserving).

Hopping follows the live bond strain, t_ij = t·exp(−β(L_ij/d − 1)),
β = 3 — deform or poke the sheet and the wave packet experiences a
pseudo-magnetic field. Inject Gaussian packets with the e⁻ tool or the
"Launch packet" button; the cyan glow shows |ψ|². A tiny decay
(~0.1 %/step) keeps old packets from accumulating forever; interlayer
tunneling is not modeled. Electron time step: 0.15 fs (θ = t·dt/ℏ ≈ 0.62).

## Controls

- **Size (bonds)** — rebuild the bilayer at 250k … 2M bonds (both layers;
  ≈ 175k … 1.4M atoms — the bond budget is what the GPU pays for)
- **Twist angle** — second-layer rotation, 0° … 120° (1.1° = magic angle)
- **Time scale / Damping / Bending / Temp** — physics parameters; the
  cryostat holds the measured lattice temperature at the setpoint
- **Cool power** — continuous Anti-Stokes cooling, logarithmic over four
  decades (0 = off)
- **Tool** — Camera (left-drag orbit), Push (press a dent into the sheet),
  Drag (pull the sheet toward the pointer), e⁻ (inject a wave packet)
- **Electron panel** — pulse presets (Ring / Vortex / Skyrmion), EM and
  cool pulses, pulse ℏω, |k|, direction and OAM ℓ
- **Magnet panel** — Fe ball on/off, force, μ, μ tilt, **Roll impulse**
  (north-pole dive with enough angular momentum for ~3 Überschläge)
- **Display** — atom and bond shading selects (both with `off`), field
  lines on/off, FL radius and FL count
- Right-drag rotates, middle-drag pans, wheel zooms, Space pauses, R resets

## Rendering

Instanced rendering, everything on the GPU: atoms as camera-facing point
quads, bonds as screen-space thickened line quads, both colored by their
own shading select (temperature by default; displacement, π density,
strain, currents and the current-field rainbow are available), a dark
mounting frame around the sheet, a live scale bar in nm/µm, the traced
3D flux loops of the Fe ball and its icosahedral wireframe. Only uniforms
travel per frame — positions never leave the GPU.

## Files

- `index.html` — everything (HTML, CSS, WGSL shaders, JS)
- `preview.png` — the screenshot above
- `CHANGELOG.md` — release notes; includes the full write-up of the
  hot-line numerics defect fixed in 1.1.0

## Credits

Designed and implemented end-to-end by **GLM 5.3**: the lattice and
tight-binding physics, every WGSL compute and render kernel, the Fe₁₃
magnet, the UI and this document were written by the model in a single
vibe-coding session.

## License

MIT — see [LICENSE](LICENSE).

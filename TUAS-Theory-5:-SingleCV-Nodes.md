# SingleCVNode vs Array Nodes

## Overview

TUAS has two distinct ways of representing a thermal control volume, and understanding the difference is essential for working with the code:

- **`SingleCVNode`** — a fully lumped node that tracks its own enthalpy, advances explicitly, and can connect directly to anything
- **Internal array nodes** — index positions within a `FluidArray` or `SolidColumn`'s temperature array, with no independent Rust struct, advanced implicitly as part of a whole-array matrix solve

Both are ultimately used to represent the same physics (lumped energy balance over a finite volume), but they differ in how they store state, how they are advanced in time, and what they can connect to.

---

## `SingleCVNode` — The Standalone Lumped Node

`SingleCVNode` is defined in `src/lib/single_control_vol/mod.rs`. It represents a single lumped control volume whose entire volume is described by one temperature and one enthalpy.

### State

| Field | Type | Role |
|---|---|---|
| `current_timestep_control_volume_specific_enthalpy` | `AvailableEnergy` (J/kg) | Primary state variable — enthalpy at current timestep |
| `next_timestep_specific_enthalpy` | `AvailableEnergy` | Enthalpy after `advance_timestep`, before rollover |
| `rate_enthalpy_change_vector` | `Vec<Power>` | Power inputs accumulated during the connection phase |
| `mass_control_volume` | `Mass` | Used to convert specific enthalpy to total enthalpy |
| `temperature` | `ThermodynamicTemperature` | Cached temperature, set from enthalpy after each advance |
| `volume` | `Volume` | Geometric volume |

### Constructors

Several geometry-aware constructors exist, each computing `volume` and `mass` from dimensions and material density at the initial temperature:

- `new_sphere(diameter, ...)`
- `new_cylinder(z, diameter, ...)`
- `new_cylindrical_shell(z, id, od, ...)`
- `new_block(z, width, thickness, ...)`
- `new_odd_shaped_pipe(z, cross_sectional_area, ...)`
- `new_one_dimension_volume(length, ...)` — unit cross-section, for 1D slab problems

### Timestep Advance — Fully Explicit (Forward Euler)

`SingleCVNode::advance_timestep` in `calculation.rs` is a direct explicit integration:

```
h_new = h_old + (Σ power) * Δt / mass
```

In code:

```rust
let enthalpy_next_timestep = total_enthalpy_rate_change * timestep
    + self.current_timestep_control_volume_specific_enthalpy
    * self.mass_control_volume;

let specific_enthalpy_next_timestep =
    enthalpy_next_timestep / self.mass_control_volume;
```

No matrix is constructed and no system is solved. All power inputs in `rate_enthalpy_change_vector` were pushed there during the connection phase at the **previous** timestep temperatures — this is entirely explicit. After advancing, `clear_vectors()` empties `rate_enthalpy_change_vector`, `max_timestep_vector`, and `volumetric_flowrate_vector` ready for the next timestep.

### Connections

A `SingleCVNode` connects to adjacent entities during the connection phase by pushing power into its `rate_enthalpy_change_vector`. This is done via `link_heat_transfer_entity` / `link_to_front` / `link_to_back`, which internally dispatch on `HeatTransferInteractionType` to compute the appropriate heat transfer rate and push it into the vector.

A standalone `SingleCVNode` can connect to:
- Other `SingleCVNode`s (conduction, convection, advection)
- Boundary conditions (`BCType`)
- The `back_single_cv` / `front_single_cv` of an array (axial connections)

---

## Why Array CVs Exist

In principle, any 1D pipe or heat structure could be modelled by chaining together a sequence of standalone `SingleCVNode`s, each linked axially to its neighbours via `HeatTransferInteractionType`. This would give a fully general finite volume mesh of arbitrary topology.

The problem is performance. Each `SingleCVNode` advances **explicitly** and independently — there is no coupling between nodes within the same timestep. For stability, the timestep must therefore satisfy the CFL condition for every link in the mesh. More critically, each node carries its own Rust struct, its own `rate_enthalpy_change_vector`, and requires its own property lookups at advance time. For a pipe discretised into 20 nodes, that is 20 separate explicit advances, 20 property evaluations, and 20 × N connection calls per timestep.

The `FluidArray` and `SolidColumn` types replace this with a single implicit matrix solve over all N nodes simultaneously. The coupling between nodes is baked into the coefficient matrix, which removes the CFL constraint on axial conduction and advection within the array, and the property evaluations collapse to one bulk lookup per array per timestep for the axial conductance. The trade-off is that the array must be uniform in geometry and material — it cannot represent a pipe that changes cross-section mid-way. For the structured components in CIET and FHR loops, this is an acceptable restriction.

---

## Internal Array Nodes — Implicit, No Independent Struct

Within a `FluidArray` or `SolidColumn`, the internal nodes are **not** individual Rust structs. They are positions within:

```rust
temperature_array_current_timestep: Array1<ThermodynamicTemperature>
volume_fraction_array: Array1<f64>
```

There is no per-node enthalpy stored. Instead, `rho_cp` is evaluated fresh from each node's temperature at the start of every `advance_timestep` call, and the energy balance is assembled directly into the coefficient matrix and source vector.

### Timestep Advance — Semi-Implicit Matrix Solve

All N nodes are advanced simultaneously by solving $\mathbf{M} \mathbf{T}^{t+\Delta t} = \mathbf{S}$. See the [1D Array Discretisation](1D-Array-Control-Volumes-Discretisation-Scheme) page for the full derivation. The key point is that no internal node has an independent `advance_timestep` — the entire array is one unit of computation.

### Connections

Internal array nodes **cannot be connected individually**. Lateral connections are made at the array level and applied uniformly (or with a user-specified power distribution) across all nodes at once via:

- `lateral_link_new_temperature_vector_avg_conductance` — lateral conduction/convection
- `lateral_link_new_power_vector` — distributed volumetric heat source

---

## The `back_single_cv` / `front_single_cv` — Boundary Nodes

Every `FluidArray` and `SolidColumn` has a `back_single_cv: SingleCVNode` and `front_single_cv: SingleCVNode` as public fields. These play a dual role:

### Role 1 — Axial Connection Interface

The back and front CVs are the only way to connect an array axially to the outside world. When `link_to_front` / `link_to_back` is called on an adjacent component, the heat transfer rate is pushed into `back_single_cv.rate_enthalpy_change_vector` or `front_single_cv.rate_enthalpy_change_vector`, exactly as if they were standalone `SingleCVNode`s.

### Role 2 — Boundary Conditions for the Interior Solve

During `advance_timestep`, the accumulated powers from the back and front `rate_enthalpy_change_vector`s are summed into scalars:

```rust
let total_enthalpy_rate_change_back_node: Power = 
    back_single_cv.rate_enthalpy_change_vector.iter().sum();

let total_enthalpy_rate_change_front_node: Power = 
    front_single_cv.rate_enthalpy_change_vector.iter().sum();
```

These scalars are added to `S[0]` and `S[N-1]` in the source vector, injecting the axial boundary conditions into the matrix system as known right-hand-side quantities (explicit).

### Crucially: Their `advance_timestep` Is Never Called

The back and front `SingleCVNode`s are **not** independently advanced. After the matrix solve returns, the array solver directly overwrites their enthalpies and temperatures with the first and last elements of the new temperature array:

```rust
self.back_single_cv.current_timestep_control_volume_specific_enthalpy
    = try_get_h(material, new_temperature_array[0], pressure);

self.front_single_cv.current_timestep_control_volume_specific_enthalpy
    = try_get_h(material, new_temperature_array[N-1], pressure);

self.back_single_cv.temperature = new_temperature_array[0];
self.front_single_cv.temperature = new_temperature_array[N-1];
```

Their `clear_vectors()` is then called by the array's `clear_vectors()`. The `SingleCVNode.advance_timestep` is bypassed entirely — the back and front CVs act purely as a communication channel between the array's implicit interior and the explicit exterior connections.

---

## Summary of Differences

| | `SingleCVNode` (standalone) | Internal array node | `back_single_cv` / `front_single_cv` |
|---|---|---|---|
| Rust struct | `SingleCVNode` | index into `Array1<T>` | `SingleCVNode` |
| State variable | specific enthalpy (J/kg) | temperature (K) | specific enthalpy (J/kg) |
| Time scheme | Explicit (Forward Euler) | Implicit (matrix solve) | Updated by array solver |
| `advance_timestep` called? | Yes (by user) | No (array advances together) | No (overwritten by array solver) |
| Connects to others via | `rate_enthalpy_change_vector` | array-level lateral API | `rate_enthalpy_change_vector` |
| Lateral connections | Direct, per-node | Via `lateral_link_*`, uniform across array | N/A |
| Axial connections | Direct | Via back/front CVs only | Direct (as SingleCVNode) |

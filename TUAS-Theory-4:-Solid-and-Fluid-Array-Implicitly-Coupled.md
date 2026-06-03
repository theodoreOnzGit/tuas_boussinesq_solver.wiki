# 1D Array Control Volumes — Discretisation Scheme

## Overview

TUAS represents pipes and heat structures as **1D array control volumes** — a sequence of N equally-spaced nodes that are solved simultaneously each timestep using an implicit matrix solve. There are two types:

- `FluidArray` — for fluid-carrying pipes, includes advection and an optional axial conduction correction at low Péclet number
- `SolidColumn` — for solid structures (pipe walls, insulation), includes axial and lateral conduction only

Both are defined in `src/lib/array_control_vol_and_fluid_component_collections/`.

---

## Node Layout

Every array has a fixed spatial structure:

```
back_single_cv — [node 0] — [node 1] — ... — [node N-1] — front_single_cv
     ↑                                                           ↑
  SingleCVNode                                              SingleCVNode
  (axial BC)                                               (axial BC)
```

The total number of nodes is `inner_nodes + 2` — the user specifies `inner_nodes`, and the back and front `SingleCVNode` each count as one node. Each node spans an equal length `Δx = total_length / N`.

The `SingleCVNode` at each end serves as the axial boundary — it connects this array to an adjacent component (another array, a single CV, or a boundary condition). Its `rate_enthalpy_change_vector` accumulates heat flows from all axial interactions during the connection phase.

---

## Data Stored Per Array

| Field | Type | Role |
|---|---|---|
| `temperature_array_current_timestep` | `Array1<ThermodynamicTemperature>` | Temperature at each node, updated each timestep |
| `volume_fraction_array` | `Array1<f64>` | Volume fraction of each node (uniform by default, sums to 1) |
| `lateral_adjacent_array_temperature_vector` | `Vec<Array1<T>>` | Old-timestep temperatures of each laterally connected array |
| `lateral_adjacent_array_conductance_vector` | `Vec<Array1<H>>` | Conductance per node to each laterally connected array |
| `q_vector` / `q_fraction_vector` | `Vec<Power>` / `Vec<Array1<f64>>` | Volumetric power sources with axial distribution |
| `mass_flowrate` | `MassRate` | (FluidArray only) axial mass flow |
| `nusselt_correlation` | `NusseltCorrelation` | (FluidArray only) for computing fluid-wall HTC |

---

## The Two-Phase Timestep Protocol

Each timestep consists of two phases:

### Phase 1 — Connection (fill the lateral vectors)

Before `advance_timestep` is called, the preprocessing code of the parent component calls:

```rust
// lateral conduction/convection link (e.g. fluid-to-wall)
fluid_array.lateral_link_new_temperature_vector_avg_conductance(
    conductance_H,       // W/K, uniform over all nodes
    wall_temp_vector,    // old-timestep temperatures of the wall array
)?;

// volumetric heat source (e.g. heater power)
fluid_array.lateral_link_new_power_vector(
    total_power_Q,       // W
    power_fraction_arr,  // fraction of Q deposited at each node
)?;
```

Both calls simply **push** into the lateral connection vectors. No computation happens yet. Multiple lateral connections can be accumulated — e.g. a pipe shell connected to both its fluid interior and ambient exterior.

The back and front `SingleCVNode` objects accumulate axial enthalpy flows in their `rate_enthalpy_change_vector` through the same mechanism (via `link_heat_transfer_entity` / `link_to_front` / `link_to_back`).

### Phase 2 — Advance timestep (build and solve M·T = S)

`advance_timestep` constructs an `N×N` coefficient matrix **M** and source vector **S**, then calls `solve_conductance_matrix_power_vector` which strips `uom` units and calls `ndarray_linalg::Solve` (OpenBLAS on Linux, Intel MKL on Windows).

---

## The Discretised Energy Balance

For a node $i$ at old-timestep temperature $T_i^t$, the energy balance is:

$$\underbrace{\phi_i \rho c_p V \frac{T_i^{t+\Delta t}}{\Delta t}}_{\text{thermal inertia}} + \underbrace{\sum_j H_{ij} T_i^{t+\Delta t}}_{\text{lateral outflow}} = \underbrace{\phi_i \rho c_p V \frac{T_i^{t}}{\Delta t}}_{\text{old enthalpy}} + \underbrace{\sum_j H_{ij} T_{j}^{t}}_{\text{lateral inflow (explicit)}} + \underbrace{\dot{Q}_i}_{\text{sources}} + \underbrace{[\text{advection terms}]}_{\text{FluidArray only}}$$

where:
- $\phi_i$ is the volume fraction at node $i$
- $V = A_{xs} \cdot L_{total}$ is the total array volume
- $H_{ij}$ is the conductance from node $i$ to laterally-connected array $j$
- Lateral temperatures $T_j^t$ are taken from the **old timestep** (explicit)

This maps directly to the matrix row for node $i$:

```
M[i,i] = φ_i · ρcₚ · V / Δt  +  Σ H_lateral[i]
S[i]   = φ_i · ρcₚ · V / Δt · T_old[i]
        + Σ (H_lateral[i] · T_lateral_old[i])
        + Q_lateral[i]
        + enthalpy from back/front SingleCVNode   ← explicit
        + advection terms                          ← FluidArray only, explicit
```

The matrix is **diagonal-dominant** — off-diagonal entries are only added for axial conduction (see below).

---

## Advection Terms (FluidArray only)

For forward flow ($\dot{m} \geq 0$, fluid travelling back → front), node $i$ receives enthalpy from node $i-1$ and loses enthalpy to node $i+1$:

$$\dot{Q}_{adv,i} = \dot{m} \left[ h(T_{i-1}^t) - h(T_i^t) \right]$$

For reverse flow ($\dot{m} < 0$), fluid travels front → back, so node $i$ receives from node $i+1$.

Both upstream enthalpies use **old-timestep temperatures** — this is the explicit part of the semi-implicit scheme. The outflow enthalpy is also evaluated at the old timestep and moved to the RHS source vector rather than the coefficient matrix diagonal.

The back and front nodes are special cases: their inflow/outflow is handled through the `SingleCVNode.rate_enthalpy_change_vector`, which has already been accumulated during Phase 1 from axial connections to adjacent components.

---

## Axial Conduction

**FluidArray:** axial conduction is only added when the Péclet number $Pe = Re \cdot Pr < 100$. Below this threshold, off-diagonal conductance terms are added to the coefficient matrix:

```
M[i, i]   += 2 · H_axial       (bulk nodes)
M[i, i±1] -= H_axial

M[0, 0]   += H_axial            (first node)
M[0, 1]   -= H_axial

M[N-1, N-1] += H_axial          (last node)
M[N-1, N-2] -= H_axial
```

where $H_{axial} = \lambda \cdot A_{xs} / \Delta x$, computed once per timestep using the bulk temperature.

**SolidColumn:** axial conduction is **always included** — `neglect_axial_conduction` is hardcoded to `false`. The identical off-diagonal stencil is always applied.

---

## The Linear Solve

After M and S are fully assembled, the solve is delegated to:

```rust
// standalone_fluid_nodes/mod.rs
pub fn solve_conductance_matrix_power_vector(
    thermal_conductance_matrix: Array2<ThermalConductance>,
    power_vector: Array1<Power>)
-> Result<Array1<ThermodynamicTemperature>, LinalgError>
```

This strips the `uom` unit wrappers to plain `f64` arrays, calls `M.solve(&S)` from `ndarray_linalg::Solve`, then re-wraps the result as Kelvin temperatures. The solve is a **dense** direct solve — not tridiagonal — because multiple lateral connections make the matrix non-tridiagonal in the general case. OpenBLAS/MKL handles the factorisation.

---

## Post-Solve Cleanup

After the solve returns, `advance_timestep`:

1. Updates `back_single_cv` and `front_single_cv` enthalpies and temperatures from the first and last elements of the new temperature array
2. Calls `set_temperature_array` to store the new temperatures
3. Calls `clear_vectors()` which empties all four lateral connection vectors and clears the back/front `rate_enthalpy_change_vector`s — **ready for the next timestep's Phase 1**

---

## Summary: What Is Implicit vs Explicit

| Term | Treatment | Notes |
|---|---|---|
| Thermal inertia $\rho c_p V T / \Delta t$ | **Implicit** | $T^{t+\Delta t}$ in M diagonal; $T^t$ in S |
| Lateral conduction/convection $H T$ | **Implicit** (node) / **Explicit** (neighbour) | $H$ in M diagonal; $T_{lateral}^t$ in S |
| Axial conduction within this array | **Implicit** | Off-diagonal entries in M |
| Lateral power source $\dot{Q}$ | **Explicit** | Added directly to S |
| Advection (FluidArray) | **Explicit** | $h$ evaluated at $T^t$ |
| Axial connections to adjacent arrays | **Explicit** | Via `SingleCVNode.rate_enthalpy_change_vector` |

The result is that each array is an independent implicit system, solvable without knowledge of any adjacent array's new temperature. This is what makes operator splitting and parallel thread execution across components possible.

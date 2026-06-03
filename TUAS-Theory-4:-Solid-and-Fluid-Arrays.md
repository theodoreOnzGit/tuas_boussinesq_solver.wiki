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

Note that `lateral_link_new_temperature_vector_avg_conductance` accepts a **single scalar conductance** which is broadcast uniformly to all nodes:

```rust
conductance_arr.fill(average_thermal_conductance);
```

Rather than computing a per-node conductance from each node's local temperature and geometry, the parent component's preprocessing code computes one representative conductance (typically evaluated at the bulk temperature) and applies it across the entire array. This avoids $N$ repeated property evaluations per lateral connection per timestep, at the cost of a small spatial averaging error — acceptable for components where the temperature variation along the array is modest relative to the radial temperature difference driving the lateral heat transfer.

The back and front `SingleCVNode` objects accumulate axial enthalpy flows in their `rate_enthalpy_change_vector` through the same mechanism (via `link_heat_transfer_entity` / `link_to_front` / `link_to_back`).

### Phase 2 — Advance timestep (build and solve M·T = S)

`advance_timestep` constructs an `N×N` coefficient matrix **M** and source vector **S**, then calls `solve_conductance_matrix_power_vector` which strips `uom` units and calls `ndarray_linalg::Solve` (OpenBLAS on Linux, Intel MKL on Windows).

---

## From Continuous to Discrete: Derivation

This section shows how the continuous energy balance is transformed into the matrix system $\mathbf{M} \mathbf{T}^{t+\Delta t} = \mathbf{S}$ that the code solves each timestep.

### Step 1 — The Continuous Energy Balance

For a fluid pipe, the 1D energy balance in continuous form is (from Theory Page 2):

$$\rho c_p A_{xs} \frac{\partial T}{\partial t} = -\dot{m} c_p \frac{\partial T}{\partial x} + \sum_j q_j P_{heated,j}$$

where $\dot{m} = \rho A_{xs} u$ is the mass flowrate. For a solid structure, the advection term is absent and axial conduction replaces it:

$$\rho c_p A_{xs} \frac{\partial T}{\partial t} = \lambda A_{xs} \frac{\partial^2 T}{\partial x^2} + \sum_j q_j P_{heated,j}$$

### Step 2 — Integrate Over a Control Volume (Finite Volume)

Each node $i$ represents a control volume of volume $V_i = \phi_i \cdot A_{xs} \cdot L_{total}$, where $\phi_i$ is its volume fraction (uniform by default: $\phi_i = 1/N$). Integrating the energy balance over this volume gives a lumped ODE for node temperature $T_i$:

$$\phi_i \rho c_p V_{total} \frac{dT_i}{dt} = \underbrace{-\dot{m} [h(T_i) - h(T_{upstream})]}_{\text{net advective enthalpy flux}} + \underbrace{\sum_j H_{ij}(T_j - T_i)}_{\text{lateral heat exchange}} + \underbrace{\dot{Q}_{sources,i}}_{\text{power sources}}$$

where $T_{upstream}$ is $T_{i-1}$ for forward flow or $T_{i+1}$ for reverse flow — this is the **first-order upwind scheme** applied to the advection term, which ensures numerical stability by evaluating the flux using the upstream node.

For a solid node the advection term is absent, and the lateral heat exchange term includes axial neighbours:

$$\phi_i \rho c_p V_{total} \frac{dT_i}{dt} = \underbrace{H_{axial}(T_{i+1} - T_i) + H_{axial}(T_{i-1} - T_i)}_{\text{axial conduction}} + \underbrace{\sum_j H_{ij}(T_j - T_i)}_{\text{lateral heat exchange}} + \underbrace{\dot{Q}_{sources,i}}_{\text{power sources}}$$

### Step 3 — Apply Backward Euler in Time (Semi-Implicit)

Discretise the time derivative with backward Euler over timestep $\Delta t$:

$$\phi_i \rho c_p V_{total} \frac{T_i^{t+\Delta t} - T_i^t}{\Delta t} = -\dot{m} [h(T_i^?) - h(T_{upstream}^?)] + \sum_j H_{ij}(T_j^? - T_i^?) + \dot{Q}_{sources,i}$$

The superscript $?$ marks where the **semi-implicit** choice is made:

| Term | Choice | Reason |
|---|---|---|
| $T_i$ in $H_{ij} T_i$ (node itself) | $t+\Delta t$ (implicit) | Stabilises the lateral exchange |
| $T_j$ in $H_{ij} T_j$ (lateral neighbour) | $t$ (explicit) | Neighbour's new temperature is unknown — it belongs to a different array solved independently |
| Axial neighbours within this array | $t+\Delta t$ (implicit) | Same array, solved together in the matrix |
| Advection enthalpies $h(T_i)$, $h(T_{upstream})$ | $t$ (explicit) | Enthalpy is nonlinear in $T$; explicit treatment avoids a nonlinear solve |

Substituting these choices for a fluid bulk node $i$:

$$\phi_i \rho c_p V_{total} \frac{T_i^{t+\Delta t} - T_i^t}{\Delta t} = -\dot{m} [h(T_i^t) - h(T_{upstream}^t)] + \sum_j H_{ij}(T_j^t - T_i^{t+\Delta t}) + \dot{Q}_{sources,i}$$

### Step 4 — Rearrange to $\mathbf{M} \mathbf{T}^{t+\Delta t} = \mathbf{S}$

Collect all terms containing $T_i^{t+\Delta t}$ on the left and all known quantities on the right:

$$\underbrace{\left( \frac{\phi_i \rho c_p V_{total}}{\Delta t} + \sum_j H_{ij} \right)}_{M_{ii}} T_i^{t+\Delta t} = \underbrace{\frac{\phi_i \rho c_p V_{total}}{\Delta t} T_i^t + \sum_j H_{ij} T_j^t + \dot{Q}_{sources,i} + \dot{m}[h(T_{upstream}^t) - h(T_i^t)]}_{S_i}$$

For a `SolidColumn` bulk node, the axial neighbours also appear in the matrix (implicit), adding off-diagonal entries in row $i$:

$$M_{i,i} = \frac{\phi_i \rho c_p V_{total}}{\Delta t} + \sum_j H_{ij} + 2 H_{axial}$$

$$M_{i,i-1} = -H_{axial}, \quad M_{i,i+1} = -H_{axial}$$

For a `FluidArray`, the same off-diagonal axial conduction terms are added only when $Pe = Re \cdot Pr < 100$.

This yields the full $N \times N$ system assembled node-by-node in `calculation.rs` and solved by `solve_conductance_matrix_power_vector`.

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

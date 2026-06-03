# Pre-built Components

## HeatTransferEntities Can Model Anything

With `HeatTransferEntity` and `HeatTransferInteractionType`, TUAS gives you complete freedom to construct any thermal-hydraulic system from first principles (so long as it is single phase as the name implies). A pipe is a `FluidArray` linked laterally to a `SolidColumn` (the pipe wall), which is linked to a constant-temperature ambient BC. A shell-and-tube heat exchanger is a tube-side `FluidArray` linked to a shell-side `FluidArray` through a wall `SolidColumn` and a convection resistance. In principle, an entire reactor core can be built this way — solid arrays representing fuel rods, fluid arrays representing coolant channels, all laterally coupled node-by-node.

---

## The Problem: Manual Construction Is Tedious

To show concretely how much work this involves, consider a simple 1D representation of the CIET heater — a heated tube carrying Therminol VP-1, with two radial layers of stainless steel shell. For 8 axial nodes, the manual approach requires:

**Step 1 — Construct three separate node vectors (24 `SingleCVNode`s):**

```rust
// 8 fluid nodes
let fluid_node_vec: Vec<HeatTransferEntity> = (0..number_of_nodes).map(|_| {
    SingleCVNode::new_odd_shaped_pipe(node_length, flow_area, therminol, T_init, P).unwrap().into()
}).collect();

// 8 inner steel shell nodes
let steel_inner_vec: Vec<HeatTransferEntity> = (0..number_of_nodes).map(|_| {
    SingleCVNode::new_cylindrical_shell(node_length, id, midpoint, steel, T_init, P).unwrap().into()
}).collect();

// 8 outer steel shell nodes
let steel_outer_vec: Vec<HeatTransferEntity> = (0..number_of_nodes).map(|_| {
    SingleCVNode::new_cylindrical_shell(node_length, midpoint, od, steel, T_init, P).unwrap().into()
}).collect();
```

**Step 2 — Every timestep, loop over all 8 nodes to compute and apply three sets of interactions:**

Fluid → inner steel (convection + conduction), requiring the Nusselt number to be evaluated at each node's temperature:

```rust
for (index, fluid_node) in fluid_vec.iter_mut().enumerate() {
    let therminol_temp = HeatTransferEntity::temperature(fluid_node).unwrap();
    let heat_trf_coeff = heat_transfer_coefficient_ciet_v2(mass_flowrate, therminol_temp, pressure);
    let steel_inner_temp = HeatTransferEntity::temperature(&mut steel_inner_vec[index]).unwrap();

    let interaction = HeatTransferInteractionType::CylindricalConductionConvectionLiquidInside(
        (steel, radial_thickness, steel_inner_temp, pressure),
        (heat_trf_coeff, inner_diameter, node_length),
    );
    link_heat_transfer_entity(fluid_node, &mut steel_inner_vec[index], interaction).unwrap();
}
```

Inner steel → outer steel (dual cylindrical conduction), requiring radial thickness and midpoint diameter computed per-loop:

```rust
for (index, inner_shell) in steel_inner_vec.iter_mut().enumerate() {
    let interaction = HeatTransferInteractionType::DualCylindricalThermalConductance(
        (steel, inner_radial_thickness),
        (steel, outer_radial_thickness),
        (id_midpoint, od_midpoint, node_length),
    );
    link_heat_transfer_entity(inner_shell, &mut steel_outer_vec[index], interaction).unwrap();
}
```

Outer steel → ambient BC (convection + conduction), plus heater power injection into each steel node. Then axial advection links between fluid nodes. Then `advance_timestep` called on every node individually.

This is the full content of `src/lib/single_control_vol/tests/conjugate_heat_transfer_tests/ciet_heater_v2_single_cv.rs` — several hundred lines for a single heated pipe section with 8 nodes and 2 radial layers. Scaling this to a full loop with a heat exchanger, structural supports, and natural circulation driving forces would require thousands of lines of boilerplate that must be replicated for every new simulation.

---

## Pre-built Components

To avoid this, TUAS provides pre-built components in `src/lib/pre_built_components/`. Each component encapsulates the node construction, lateral linking, and timestep advance for a common pipe or heat exchanger geometry. The user provides geometric parameters and materials; the component handles the rest.

### Pipe Components

**`NonInsulatedFluidComponent`**
A fluid pipe with a steel shell exposed directly to ambient. Internally wraps a `FluidArray` and a `SolidColumn`, already laterally linked. Constructors:
- `new_bare_pipe(...)` — standard circular pipe with Darcy friction factor
- `new_custom_component(...)` — custom cross-section with a power-law loss correlation `f = a + b·Re^c`
- `new_dewet_model_heater_v2_no_twisted_tape(...)` — pre-configured CIET heater v2 geometry (see below)

**`InsulatedFluidComponent`**
A fluid pipe with a steel shell and one layer of insulation. Internally wraps a `FluidArray`, a shell `SolidColumn`, and an insulation `SolidColumn`. Constructors:
- `new_insulated_pipe(...)` — standard pipe with surface roughness and insulation thickness
- `new_custom_component(...)` — power-law loss correlation variant

**`NonInsulatedPorousMediaFluidComponent`** and **`InsulatedPorousMediaFluidComponent`**
Pipes with a porous insert (packed bed, annular inner tube, static mixer). Used to model the CIET heater v2 (with twisted tape insert) and MX-10 static mixer.

**`NonInsulatedParallelFluidComponent`**
A bundle of parallel tubes with a uniform hydraulic diameter. Used to model the tube side of a heat exchanger exposed to a boundary condition (e.g. TCHX air-cooled tubes).

### Heat Exchanger

**`SimpleShellAndTubeHeatExchanger`**
A 1D shell-and-tube heat exchanger with co-current or counter-current flow. Wraps a tube-side `FluidArray`, a tube wall `SolidColumn`, and a shell-side `FluidArray`. The user supplies Nusselt correlations for both sides. Validated against Du et al. (2018) molten salt STHE data.

### Solid Structures

**`OneDSolidStructure`**
A standalone `SolidColumn` wrapped as a pre-built component — useful for modelling structural supports, fins, or any solid heat path.

---

## CIET-specific Components

A second group of pre-built components models the specific hardware of the Compact Integral Effects Test (CIET) facility at UC Berkeley, built to the geometric and loss parameters from the SAM and RELAP5-3D models documented in:

> Zweibaum, N. (2015). *Experimental validation of passive safety system models: Application to design and optimization of fluoride-salt-cooled, high-temperature reactors.* UC Berkeley.
>
> Zou, L., Hu, R., & Charpentier, A. (2019). *SAM code validation using the CIET experimental data.* Argonne National Laboratory.

These components are the foundation of the verification and validation work for TUAS, where simulated flowrates and temperatures were compared against CIET experimental data and SAM/RELAP predictions.

| Component | Module | Description |
|---|---|---|
| `HeaterTopBottomHead` | `ciet_heater_top_and_bottom_head_bare` | Unheated top and bottom head sections of the CIET heater |
| `StructuralSupport` | `ciet_struct_supports` | Structural support heat conduction path to ambient |
| CIET isothermal branch builders | `ciet_isothermal_test_components` | Pipes, valves, and fittings for isothermal pressure drop validation |
| CIET natural circulation components | `ciet_steady_state_natural_circulation_test_components` | Full DRACS and primary loop components for nat-circ V&V |
| Three-branch CIET + DRACS | `ciet_three_branch_plus_dracs` | Complete three-branch CIET loop solver used in the educational simulator |


I also planned to have 
the UW Madison FLiBe natural circulation loop components (`uw_madison_flibe_loop_components`) which follow the same pattern for a separate experimental facility. However, this is not done yet because FLiBe modelling with radiation is quite tedious and left for future work. 

---

## Summary

Rather than manually constructing node vectors, writing per-timestep connection loops, and advancing each node individually, the pre-built components reduce a full component definition to a single constructor call and a handful of per-timestep method calls. The CIET-specific components additionally encode the validated SAM/RELAP geometry so that simulation results can be directly compared against published experimental benchmarks.

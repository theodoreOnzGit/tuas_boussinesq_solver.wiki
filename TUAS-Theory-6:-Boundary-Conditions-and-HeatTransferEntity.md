# HeatTransferEntity and Connecting the Mesh

## The Problem: Many Types, Many Connections

A thermal-hydraulics mesh in TUAS can contain several different kinds of control volume:

- `SingleCVNode` — a standalone lumped node
- `FluidArray` — a 1D fluid pipe array
- `SolidColumn` — a 1D solid structure array

Each of these can also connect to several kinds of boundary condition. Without a unifying abstraction, connecting any two entities would require the user to know the concrete type of both ends and call the right low-level function — a combinatorial problem that grows with each new CV or BC type added.

To solve this, TUAS introduces two enums:

- **`HeatTransferEntity`** — a single type that can hold *any* control volume or boundary condition
- **`HeatTransferInteractionType`** — a single type that describes *how* any two entities interact

With these, every connection in the mesh is expressed as:

```rust
entity_1.link_to_front(&mut entity_2, interaction)?;
```

regardless of what concrete types are inside.

---

## Boundary Conditions — `BCType`

`BCType` is defined in `src/lib/boundary_conditions/mod.rs` and represents the three supported boundary condition types:

```rust
pub enum BCType {
    UserSpecifiedTemperature(ThermodynamicTemperature),
    UserSpecifiedHeatFlux(HeatFluxDensity),
    UserSpecifiedHeatAddition(Power),
}
```

| Variant | Physical meaning | Typical use |
|---|---|---|
| `UserSpecifiedTemperature` | Fixed temperature sink/source | Ambient temperature, coolant inlet |
| `UserSpecifiedHeatFlux` | Fixed heat flux (W/m²) over a specified area | Surface heating |
| `UserSpecifiedHeatAddition` | Fixed total power (W) | Heater power, adiabatic end (`Power::zero()`) |

Convenience constructors are available on `HeatTransferEntity` directly:

```rust
let ambient = HeatTransferEntity::new_const_temperature_bc(T_ambient);
let heater  = HeatTransferEntity::new_const_heat_addition(Power::new::<watt>(1000.0));
let adiabatic = HeatTransferEntity::new_adiabatic_bc();
```

---

## Control Volumes — `CVType`

`CVType` is defined in `src/lib/pre_built_components/heat_transfer_entities/cv_types.rs` and wraps the three concrete CV types:

```rust
pub enum CVType {
    SingleCV(SingleCVNode),
    FluidArrayCV(FluidArray),
    SolidArrayCV(SolidColumn),
}
```

`From` implementations exist for all three inner types, so any CV can be converted to a `CVType` (and therefore a `HeatTransferEntity`) without ceremony:

```rust
let hte: HeatTransferEntity = fluid_array.into();
```

---

## The Unified Wrapper — `HeatTransferEntity`

`HeatTransferEntity` wraps both of the above:

```rust
pub enum HeatTransferEntity {
    ControlVolume(CVType),
    BoundaryConditions(BCType),
}
```

This is what the user holds and passes around at the component level. Rather than tracking whether a neighbour is a `FluidArray` or a `SingleCVNode` or a temperature BC, every connection point in the system is a `HeatTransferEntity`.

---

## Specifying Interactions — `HeatTransferInteractionType`

`HeatTransferInteractionType` is defined in `src/lib/heat_transfer_correlations/heat_transfer_interactions/heat_transfer_interaction_enums.rs`. It is an enum of every supported heat transfer mode, designed so that the user can select the appropriate variant from their editor's autocomplete (LSP) rather than searching for the right function name.

The key variants are:

| Variant | Use case |
|---|---|
| `UserSpecifiedThermalConductance(ThermalConductance)` | Direct conductance — user computes H externally |
| `SingleCartesianThermalConductanceOneDimension(Material, XThickness)` | 1D slab conduction between two nodes |
| `DualCartesianThermalConductance(...)` | Two-layer 1D slab (e.g. two wall sections) |
| `DualCylindricalThermalConductance(...)` | Two-layer cylindrical conduction |
| `CylindricalConductionConvectionLiquidOutside(...)` | Cylindrical wall conduction + convection, fluid on outside |
| `CylindricalConductionConvectionLiquidInside(...)` | Cylindrical wall conduction + convection, fluid on inside |
| `UserSpecifiedHeatAddition` | Constant power injection (from BC to CV) |
| `UserSpecifiedHeatFluxCustomArea(Area)` | Constant heat flux over a user-specified area |
| `UserSpecifiedHeatFluxCylindricalOuterArea(...)` | Heat flux over outer cylindrical surface |
| `UserSpecifiedHeatFluxCylindricalInnerArea(...)` | Heat flux over inner cylindrical surface |
| `UserSpecifiedConvectionResistance(DataUserSpecifiedConvectionResistance)` | Convection with user-supplied HTC and surface area |
| `Advection(DataAdvection)` | Enthalpy advection with a specified mass flowrate |
| `SimpleRadiation(Area)` | Radiation exchange linearised as a conductance |

For advection, `DataAdvection` carries the mass flowrate and the densities of both entities, used to compute the enthalpy flux. A convenience constructor is available:

```rust
let advection = DataAdvection::new_from_temperature_and_liquid_material(
    mass_flowrate,
    LiquidMaterial::TherminolVP1,
    temperature_entity_1,
    temperature_entity_2,
).into(); // Into<HeatTransferInteractionType>
```

---

## Connecting Entities — `link_heat_transfer_entity`

The connection call is:

```rust
entity_1.link_to_front(&mut entity_2, interaction)?;
// or equivalently:
link_heat_transfer_entity(&mut entity_1, &mut entity_2, interaction)?;
```

Internally, `link_heat_transfer_entity` (in `preprocessing/mod.rs`) pattern-matches on the pair of entity types and dispatches to the appropriate low-level calculation:

```
(ControlVolume, ControlVolume) → calculate_control_volume_serial
(BoundaryCondition, ControlVolume) → attach_bc_to_cv_back
(ControlVolume, BoundaryCondition) → attach_bc_to_cv_front
(BoundaryCondition, BoundaryCondition) → Err (not implemented)
```

The `calculate_control_volume_serial` function then performs a further 9-way dispatch over all `CVType` × `CVType` combinations:

| entity_1 | entity_2 | Dispatches to |
|---|---|---|
| `SingleCV` | `SingleCV` | `calculate_between_two_singular_cv_nodes` |
| `SingleCV` | `FluidArrayCV` | `link_single_cv_to_lower_side` on the array |
| `SingleCV` | `SolidArrayCV` | `link_single_cv_to_lower_side` on the array |
| `FluidArrayCV` | `SingleCV` | `link_single_cv_to_higher_side` on the array |
| `SolidArrayCV` | `SingleCV` | `link_single_cv_to_higher_side` on the array |
| `FluidArrayCV` | `FluidArrayCV` | `link_fluid_array_to_the_front_of_this_fluid_array` |
| `FluidArrayCV` | `SolidArrayCV` | `link_solid_column_to_the_front_of_this_fluid_array` |
| `SolidArrayCV` | `FluidArrayCV` | `link_fluid_array_to_the_front_of_this_solid_column` |
| `SolidArrayCV` | `SolidArrayCV` | `link_solid_column_to_the_front_of_this_solid_column` |

The result is that every connection pushes a computed heat transfer rate into the relevant `rate_enthalpy_change_vector` (for `SingleCVNode` endpoints) or into the lateral/axial connection vectors of the arrays — without the user needing to know which underlying type they are connecting.

---

## Usage Pattern

```rust
use tuas_boussinesq_solver::prelude::beta_testing::*;

// Construct entities
let mut fluid: HeatTransferEntity = FluidArray::new_cylinder(...).into();
let mut wall:  HeatTransferEntity = SolidColumn::new_cylindrical_shell(...).into();
let mut ambient = HeatTransferEntity::new_const_temperature_bc(T_ambient);

// Connection phase — link fluid to wall (inner convection)
fluid.link_to_front(
    &mut wall,
    HeatTransferInteractionType::CylindricalConductionConvectionLiquidInside(...)
)?;

// Link wall to ambient (outer convection to BC)
wall.link_to_front(
    &mut ambient,
    HeatTransferInteractionType::UserSpecifiedConvectionResistance(
        DataUserSpecifiedConvectionResistance {
            surf_area: outer_area,
            heat_transfer_coeff: h_ambient,
        }
    )
)?;

// Advance timestep
HeatTransferEntity::advance_timestep_mut_self(&mut fluid, dt)?;
HeatTransferEntity::advance_timestep_mut_self(&mut wall, dt)?;
// BCs do not advance — they are fixed
```

---

## Summary

| Type | Role |
|---|---|
| `BCType` | Three boundary condition variants (temperature, heat flux, heat addition) |
| `CVType` | Wraps `SingleCVNode`, `FluidArray`, `SolidColumn` |
| `HeatTransferEntity` | Unified wrapper over `CVType` and `BCType` — the type the user holds |
| `HeatTransferInteractionType` | LSP-selectable enum of every heat transfer mode |
| `link_to_front` / `link_heat_transfer_entity` | Dispatches on entity type pair → calls the right low-level connection function |

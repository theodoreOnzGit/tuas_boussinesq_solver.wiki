# Boundary Conditions, HeatTransferEntity, and Connecting the Mesh

## Boundary Conditions in Thermal Engineering

In any thermal analysis, a boundary condition defines what happens at the edge of your system — where you stop modelling and instead prescribe a known physical constraint. Engineers familiar with heat transfer textbooks or tools like ANSYS or COMSOL will recognise the three standard types:

**Constant temperature (Dirichlet BC)**
The boundary is held at a fixed temperature, regardless of the heat flow required to maintain it. In practice this represents a large thermal reservoir — an ambient environment, a coolant stream with negligible temperature rise, or a thermostat-controlled surface. For example, the CIET TCHX (tube-and-shell heat exchanger cooler) is modelled with an air-side boundary condition at ambient temperature.

**Constant heat flux (Neumann BC)**
A fixed rate of heat per unit area is imposed on a surface. This is typical of electrically heated surfaces or surfaces with a known radiative flux. The total power delivered depends on the surface area over which the flux is applied.

**Constant heat addition**
A fixed total power (W) is delivered to the control volume, independent of area. This is the natural way to specify an electrical heater — the heater delivers a known wattage, and the surface temperature adjusts accordingly. Setting heat addition to zero gives an **adiabatic** boundary condition.

In TUAS, these three types are represented by the `BCType` enum:

```rust
pub enum BCType {
    UserSpecifiedTemperature(ThermodynamicTemperature),
    UserSpecifiedHeatFlux(HeatFluxDensity),
    UserSpecifiedHeatAddition(Power),
}
```

Convenience constructors are available on `HeatTransferEntity` (see below):

```rust
let ambient   = HeatTransferEntity::new_const_temperature_bc(T_ambient);
let heater    = HeatTransferEntity::new_const_heat_addition(Power::new::<watt>(1000.0));
let adiabatic = HeatTransferEntity::new_adiabatic_bc();
let flux_bc   = HeatTransferEntity::new_const_heat_flux_bc(heat_flux);
```

---

## The Coding Problem: Many Types, Many Connections

Once you have boundary conditions defined, you need to connect them to control volumes. In TUAS a mesh can contain three kinds of control volume — `SingleCVNode`, `FluidArray`, and `SolidColumn` — each of which stores state differently and accumulates heat inputs differently.

Without a unifying abstraction, connecting any two entities requires knowing the concrete type of both ends. A `SingleCVNode` connected to a constant-temperature BC needs a different function call than a `FluidArray` connected to the same BC. A `SolidColumn` connecting axially to a `FluidArray` needs yet another. As the number of CV types grows, the number of combinations grows with it — 3 CV types × 3 BC types × 3 CV types = a large matrix of bespoke connection functions the user would have to navigate.

In addition, different heat transfer mechanisms (conduction, convection, advection, radiation) each require different geometric and material inputs. The user would have to know not just which function to call, but what arguments to pass for each combination.

---

## The Solution: `HeatTransferEntity` and `HeatTransferInteractionType`

TUAS solves both problems with two enums.

### `CVType` and `HeatTransferEntity`

`CVType` wraps the three concrete CV types:

```rust
pub enum CVType {
    SingleCV(SingleCVNode),
    FluidArrayCV(FluidArray),
    SolidArrayCV(SolidColumn),
}
```

`HeatTransferEntity` then wraps both `CVType` and `BCType` into a single unified type:

```rust
pub enum HeatTransferEntity {
    ControlVolume(CVType),
    BoundaryConditions(BCType),
}
```

`From` implementations exist for all inner types, so any CV or BC can be wrapped without ceremony:

```rust
let hte: HeatTransferEntity = fluid_array.into();
```

This is what the user holds and passes around. Rather than tracking whether a neighbour is a `FluidArray` or a `SingleCVNode` or a temperature BC, every connection point in the system is a `HeatTransferEntity`.

### `HeatTransferInteractionType`

`HeatTransferInteractionType` is an enum of every supported heat transfer mode. It is designed so that the user can browse and select the appropriate variant from their editor's autocomplete (LSP) rather than searching for the right function name. The key variants are:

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

### Connecting Entities — `link_to_front`

With both types defined, every connection in the mesh is a single call:

```rust
entity_1.link_to_front(&mut entity_2, interaction)?;
```

Internally, `link_heat_transfer_entity` pattern-matches on the pair of entity types and dispatches to the appropriate low-level calculation:

```
(ControlVolume, ControlVolume)       → calculate_control_volume_serial (9-way CV×CV dispatch)
(BoundaryCondition, ControlVolume)   → attach_bc_to_cv_back
(ControlVolume, BoundaryCondition)   → attach_bc_to_cv_front
(BoundaryCondition, BoundaryCondition) → Err (not implemented)
```

The result is that every connection pushes a computed heat transfer rate into the relevant `rate_enthalpy_change_vector` (for `SingleCVNode` endpoints) or into the lateral/axial connection vectors of the arrays — without the user needing to know which underlying type they are connecting.

---

## Usage Pattern

```rust
use tuas_boussinesq_solver::prelude::beta_testing::*;

// Construct entities
let mut fluid:   HeatTransferEntity = FluidArray::new_cylinder(...).into();
let mut wall:    HeatTransferEntity = SolidColumn::new_cylindrical_shell(...).into();
let mut ambient: HeatTransferEntity = HeatTransferEntity::new_const_temperature_bc(T_ambient);

// Connection phase — link fluid to wall (inner convection + conduction)
fluid.link_to_front(
    &mut wall,
    HeatTransferInteractionType::CylindricalConductionConvectionLiquidInside(...)
)?;

// Link wall to ambient BC (outer convection)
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
| `HeatTransferInteractionType` | LSP-selectable enum of every supported heat transfer mode |
| `link_to_front` / `link_heat_transfer_entity` | Dispatches on entity type pair → calls the right low-level connection function |

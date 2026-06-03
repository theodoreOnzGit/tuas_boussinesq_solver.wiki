# Usage Example: Shell-and-Tube Heat Exchanger Validation

## Background

This page walks through a complete TUAS simulation using the shell-and-tube heat exchanger (STHE) validation case from the TUAS paper:

> Ong, T. K. C., Xiao, S., & Peterson, P. F. (2025). An Open-Source Thermo-hydraulic Uniphase Advection and Convection Solver for Salt Flows (TUAS). *International Journal of Advanced Nuclear Reactor Design and Technology*, 6, 281–301. https://doi.org/10.1016/j.jandt.2025.03.006

The experimental data comes from:

> Du, B.-C., et al. (2018). Investigation on heat transfer characteristics of molten salt in a shell-and-tube heat exchanger. *International Communications in Heat and Mass Transfer*, 96, 61–68.

Du's heat exchanger has HITEC molten salt flowing on the shell side and YD325 heat transfer oil flowing on the tube side in a **counter-current** arrangement. The goal of the validation is to confirm that the TUAS shell-side Nusselt number calculation matches the values reported by Du, using Du's own empirical shell-side correlation:

$$Nu_{shell} = 0.04318 \, (Re^{0.7797} - 280) \, Pr_f^{0.4} \left(1 + \left(\frac{D_e}{l}\right)^{2/3}\right) \left(\frac{Pr_f}{Pr_w}\right)^{0.25}$$

The test code is in `src/lib/pre_built_components/shell_and_tube_heat_exchanger/tests/hitec_molten_salt_to_yd325_du_heat_exchanger/`.

---

## Heat Exchanger Geometry

| Parameter | Value |
|---|---|
| Number of tubes | 19 |
| Tube OD / ID | 14 mm / 10 mm |
| Shell OD / ID | 108 mm / 100 mm |
| Pipe length | 1.95 m |
| Shell-side fluid | HITEC molten salt |
| Tube-side fluid | YD325 heat transfer oil |
| Flow arrangement | Counter-current |

The shell-side hydraulic diameter and flow area are computed from the geometry:

```rust
let shell_side_flow_area: Area = 
    PI * 0.25 * shell_side_id * shell_side_id 
    - number_of_tubes as f64 * PI * 0.25 * tube_side_od * tube_side_od;

let shell_side_fluid_hydraulic_diameter: Length =
    (shell_side_id * shell_side_id - number_of_tubes as f64 * tube_side_od * tube_side_od)
    / (shell_side_id + number_of_tubes as f64 * tube_side_od);
```

---

## Step 1 — Construct the `SimpleShellAndTubeHeatExchanger`

The STHE is assembled from raw array CV objects passed into the struct. Twelve inner nodes were found sufficient after mesh refinement to 25 nodes.

```rust
let number_of_inner_nodes = 12;

// tube-side fluid array (YD325 oil, flows back → front)
let tube_side_fluid_array: FluidArray = FluidArray::new_odd_shaped_pipe(
    pipe_length, tube_side_id, tube_side_flow_area,
    inlet_temp_oil, fluid_pressure, steel, yd325,
    form_loss, number_of_inner_nodes, incline_angle);

// shell-side fluid array (HITEC salt, flows front → back, counter-current)
let shell_side_fluid_array: FluidArray = FluidArray::new_odd_shaped_pipe(
    pipe_length, shell_side_fluid_hydraulic_diameter, shell_side_flow_area,
    inlet_temp_salt, fluid_pressure, steel, hitec,
    form_loss, number_of_inner_nodes, incline_angle);

// tube wall and outer shell solid arrays
let inner_shell: SolidColumn = SolidColumn::new_cylindrical_shell(
    pipe_length, tube_side_id, tube_side_od, inlet_temp_salt, solid_pressure, steel, number_of_inner_nodes);

let outer_shell: SolidColumn = SolidColumn::new_cylindrical_shell(
    pipe_length, shell_side_id, shell_side_od, inlet_temp_salt, solid_pressure, steel, number_of_inner_nodes);
```

The shell-side Nusselt correlation uses a custom Gnielinski form matching Du's equation. The tube side uses the standard pipe Gnielinski correlation:

```rust
let shell_side_nusselt_correlation_to_tubes =
    NusseltCorrelation::CustomGnielinskiGenericPrandtlBulk(
        shell_side_gnielinski_data, 
        Ratio::new::<ratio>(0.04318),  // coefficient C
        0.7797,                         // exponent m
    );

let tube_side_nusselt_correlation =
    NusseltCorrelation::PipeGnielinskiGeneric(tube_side_gnielinski_data);
```

These are passed into the `SimpleShellAndTubeHeatExchanger` struct along with all arrays and geometric parameters. The heat exchanger is set to have no insulation (`heat_exchanger_has_insulation: false`) and zero heat transfer to ambient, making the outer shell adiabatic.

---

## Step 2 — The Simulation Loop

Each timestep has three parts: axial boundary conditions, internal lateral connections, and timestep advance.

**Axial BCs** — constant-temperature inlets with adiabatic outlets, connected using advection interactions. Note the sign convention: shell-side mass flowrate is **negative** because shell fluid flows in the front → back direction (counter-current to the tube side):

```rust
let m_t: MassRate =  inlet_rho_oil  * vol_flowrate_oil;   // positive: back → front
let m_s: MassRate = -inlet_rho_salt * vol_flowrate_salt;   // negative: front → back
```

```rust
// tube side: inlet at back, outlet at front
sthe.tube_side_fluid_array_for_single_tube
    .link_to_back(&mut tube_inlet_bc, tube_inlet_interaction)?;
sthe.tube_side_fluid_array_for_single_tube
    .link_to_front(&mut outlet_bc, tube_outlet_interaction)?;

// shell side: inlet at front, outlet at back (counter-current)
sthe.shell_side_fluid_array
    .link_to_front(&mut shell_inlet_bc, shell_inlet_interaction)?;
sthe.shell_side_fluid_array
    .link_to_back(&mut outlet_bc, shell_outlet_interaction)?;
```

**Internal lateral connections** — handled in a single call that computes all fluid-to-wall conductances using the configured Nusselt correlations:

```rust
sthe.lateral_and_miscellaneous_connections(
    prandtl_wall_correction_setting,
    tube_mass_flowrate,
    shell_mass_flowrate,
)?;
```

**Advance timestep:**

```rust
sthe.advance_timestep(timestep)?;
```

The simulation runs to steady state at 1500 s with a timestep of approximately 0.036 s (chosen as `0.5 / number_of_nodes`).

---

## Step 3 — Post-processing and Validation

After reaching steady state, the outlet temperatures of both streams are read from the front and back of the respective fluid arrays:

```rust
let tube_outlet_temperature = *sthe.tube_side_fluid_array_for_single_tube
    .get_temperature_vector()?.last().unwrap();

let shell_outlet_temperature = *sthe.shell_side_fluid_array
    .get_temperature_vector()?.first().unwrap(); // first() because counter-current
```

From these, the test computes:

1. **Heat balance error** — checks that $|Q_{tube} - Q_{shell}| / Q_{avg} < 5\%$, consistent with the experimental uncertainty reported by Du
2. **Overall heat transfer coefficient** $U$ — computed from the log mean temperature difference (LMTD): $U = Q_{avg} / (A_{shell} \cdot LMTD)$
3. **Shell-side heat transfer coefficient** $h_s$ — back-calculated from $U$, $h_t$ (tube-side), and wall conduction resistance via the overall resistance formula
4. **Shell-side Nusselt number** — $Nu_{shell} = h_s D_e / \lambda_{shell}$

These calculated values are then asserted against reference values from Du's paper to within 1%:

```rust
// Set A, data point 1: Re_shell = 3496, Pr_bulk = 24.16, Pr_wall = 37.89, Nu_shell = 42.47
assert_relative_eq!(reynolds_shell.get::<ratio>(), 3496.0, max_relative = 0.01);
assert_relative_eq!(prandtl_bulk.get::<ratio>(),   24.16,  max_relative = 0.01);
assert_relative_eq!(prandtl_wall.get::<ratio>(),   37.89,  max_relative = 0.01);
assert_relative_eq!(nusselt_shell.get::<ratio>(),  42.47,  max_relative = 0.01);
```

---

## Test Datasets

Three datasets (Sets A, B, C) are tested in parallel threads, covering different combinations of salt and oil inlet temperatures and flowrates. Set A holds the salt flowrate constant at 12.63 m³/h and varies inlet temperatures. Sets B and C vary the salt flowrate to higher values (up to 16.23 m³/h), increasing the shell-side Reynolds number and Nusselt number.

Each data point is run as a separate `thread::spawn`, allowing all points within a dataset to be computed concurrently.

---

## Running the Test

```bash
cargo test --release du_test_shell_and_tube_heat_exchanger_set_a
cargo test --release du_test_shell_and_tube_heat_exchanger_set_b
cargo test --release du_test_shell_and_tube_heat_exchanger_set_c
```

Each test writes intermediate debug output via `dbg!` showing the computed $(Re_{shell}, Pr_{bulk}, Pr_{wall}, Nu_{shell})$ tuple for each data point.

---

## Key Takeaways for TUAS Users

This test demonstrates the complete TUAS workflow for a heat exchanger:

1. Construct raw `FluidArray` and `SolidColumn` objects with geometry and materials
2. Configure Nusselt correlations per side — tube side uses built-in Gnielinski, shell side uses a custom empirical correlation
3. Each timestep: connect axial BCs with advection interactions, call `lateral_and_miscellaneous_connections`, call `advance_timestep`
4. Read outlet temperatures from the temperature vector of each fluid array
5. Post-process to get $U$, $h_s$, and $Nu_{shell}$

The Prandtl wall correction (`prandtl_wall_correction_setting = true`) is important here because the wall temperature is significantly different from the bulk fluid temperature for high-Prandtl fluids like HITEC and YD325. The wall temperature is estimated from the `inner_pipe_shell_array_for_single_tube` bulk temperature.

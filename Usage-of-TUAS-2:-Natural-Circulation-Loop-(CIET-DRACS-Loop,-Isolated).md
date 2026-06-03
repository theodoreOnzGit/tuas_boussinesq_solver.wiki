# Usage Example: DRACS Natural Circulation Loop

## Background

This page walks through the TUAS simulation of the isolated DRACS (Direct Reactor Auxiliary Cooling System) natural circulation loop in CIET (Compact Integral Effects Test). This is one of the code-to-code verification cases from the TUAS paper:

> Ong, T. K. C., Xiao, S., & Peterson, P. F. (2025). An Open-Source Thermo-hydraulic Uniphase Advection and Convection Solver for Salt Flows (TUAS). *International Journal of Advanced Nuclear Reactor Design and Technology*, 6, 281–301. https://doi.org/10.1016/j.jandt.2025.03.006

The simulated flowrates are compared against SAM code predictions in a code-to-code verification exercise. The SAM results are taken from:

> Zou, L., Hu, G., O'Grady, D., & Hu, R. (2021). Code validation of SAM using natural-circulation experimental data from the CIET facility. *Nuclear Engineering and Design*, 377, 111144.

The test code is in:
`src/lib/pre_built_components/ciet_steady_state_natural_circulation_test_components/zero_parasitic_heat_loss_isolated_dracs_loop_tests/case_a.rs`

---

## What Is the DRACS Loop?

The DRACS loop is a **passive decay heat removal** circuit. It circulates Therminol VP-1 by natural convection alone — there is no pump. Hot fluid rises through the DHX (decay heat exchanger), where heat enters the loop from the primary side. The fluid then travels through the hot leg pipes (30–34) to the TCHX (tube-and-shell heat exchanger cooler), where heat is removed to ambient air. The cooled, denser fluid falls through the cold leg pipes (35–39) back to the DHX.

```
  [pipes 36-39, flowmeter]        [pipes 31a-33, static mixer]
          │                                    │
          │  cold leg (fluid falls)   hot leg  │  (fluid rises)
          │                                    │
  [TCHX 35a, 35b] ──────────────────── [pipe 34]
          │                                    │
          ↓                                    ↑
  [static mixer 36]                    [pipe 31a]
          │                                    │
          └──────── [DHX tube side 30] ─────────┘
                             ↑
                           HEAT
```

Flow direction is clockwise as drawn — cold fluid falls on the left, hot fluid rises on the right. Heat input at the DHX drives buoyancy — the temperature difference between the hot and cold legs creates the density gradient that sustains the circulation.

---

## Loop Components

All components are pre-built CIET parts from `dracs_loop_components.rs`, constructed with the SAM/RELAP geometry:

**Hot leg** (DHX → pipes → TCHX):
- `dhx_tube_side_30a`, `dhx_tube_side_heat_exchanger_30`, `dhx_tube_side_30b` — DHX tube side sections
- `static_mixer_61_label_31`, `pipe_31a`, `pipe_32`, `pipe_33`, `pipe_34` — hot leg pipes

**Cold leg** (TCHX → pipes → DHX):
- `tchx_35a` (horizontal), `tchx_35b` (vertical) — TCHX sections
- `static_mixer_60_label_36`, `pipe_36a`, `pipe_37`, `flowmeter_60_37a`, `pipe_38`, `pipe_39` — cold leg pipes

All are `InsulatedFluidComponent` or `NonInsulatedFluidComponent` instances:

```rust
let mut pipe_34  = new_pipe_34(initial_temperature);
let mut tchx_35a = new_ndhx_tchx_horizontal_35a(initial_temperature);
let mut dhx_tube_side_heat_exchanger_30 = new_isolated_dhx_tube_side_30(initial_temperature);
// ... and so on for all 16 components
```

---

## Operator Splitting: Fluid Mechanics and Thermal Hydraulics

Each timestep uses operator splitting — fluid mechanics and thermal hydraulics are solved sequentially, each using the state from the previous timestep. This is the same split described in Theory Page 2.

### Fluid Mechanics — Finding the Mass Flowrate

The mass flowrate is found by assembling the loop into a `FluidComponentSuperCollection` and solving the pressure balance. The loop has two branches in parallel (the hot leg in series and the cold leg in series) that together form one closed circuit:

```rust
let mut dracs_hot_branch = FluidComponentCollection::new_series_component_collection();
dracs_hot_branch.clone_and_add_component(pipe_34);
dracs_hot_branch.clone_and_add_component(pipe_33);
// ... all hot leg components in order

let mut dracs_cold_branch = FluidComponentCollection::new_series_component_collection();
dracs_cold_branch.clone_and_add_component(tchx_35a);
dracs_cold_branch.clone_and_add_component(tchx_35b);
// ... all cold leg components in order

let mut dracs_branches = FluidComponentSuperCollection::default();
dracs_branches.set_orientation_to_parallel();
dracs_branches.fluid_component_super_vector.push(dracs_hot_branch);
dracs_branches.fluid_component_super_vector.push(dracs_cold_branch);

// solve for the flowrate that satisfies the pressure balance
let pressure_change = dracs_branches.get_pressure_change(MassRate::ZERO);
let mass_flowrates  = dracs_branches.get_mass_flowrate_across_each_parallel_branch(pressure_change);
let mass_flowrate   = mass_flowrates[0].abs();
```

The pressure balance accounts for gravity (buoyancy) because each component stores its incline angle and computes the hydrostatic pressure change from the local fluid density and temperature. Natural circulation emerges automatically from the density difference between the hot and cold legs.

### Thermal Hydraulics — Advancing Component Temperatures

With the mass flowrate known, the thermal hydraulics calculation links all components axially via advection, sets lateral heat transfer coefficients, and advances each component:

**Step 1 — Axial advection links** (forming a closed loop):

```rust
let advection_interaction = HeatTransferInteractionType::new_advection_interaction(
    mass_flowrate_counter_clockwise,
    average_therminol_density,
    average_therminol_density,
);

// link components in series around the loop
dhx_tube_side_30a.pipe_fluid_array.link_to_front(
    &mut dhx_tube_side_heat_exchanger_30.pipe_fluid_array,
    advection_interaction).unwrap();
// ... continuing through all 16 components back to dhx_tube_side_30a
pipe_39.pipe_fluid_array.link_to_front(
    &mut dhx_tube_side_30a.pipe_fluid_array,
    advection_interaction).unwrap();
```

This forms a closed advective loop — enthalpy circulates around all 16 components.

**Step 2 — Set lateral heat transfer coefficients:**

All components except the TCHX are adiabatic (no parasitic losses in this idealised test). The TCHX receives a PID-controlled heat transfer coefficient (see below):

```rust
let adiabatic_htc = HeatTransfer::ZERO;

// all hot leg components are adiabatic
pipe_34.heat_transfer_to_ambient = adiabatic_htc;
dhx_tube_side_heat_exchanger_30.heat_transfer_to_ambient = adiabatic_htc;
// ...

// TCHX is cooled by controlled HTC to ambient at 20°C
tchx_35a.ambient_temperature = ThermodynamicTemperature::new::<degree_celsius>(20.0);
tchx_35a.heat_transfer_to_ambient = tchx_heat_transfer_coeff;   // set by PID
tchx_35b.heat_transfer_to_ambient = tchx_heat_transfer_coeff;
```

**Step 3 — Lateral connections and heat input:**

```rust
// heat enters the loop through the DHX
dhx_tube_side_heat_exchanger_30
    .lateral_and_miscellaneous_connections_no_wall_correction(
        mass_flowrate_counter_clockwise,
        heat_rate_through_dhx)    // e.g. 931.8 W for the first test point
    .unwrap();

// all other components get zero heater power
pipe_34.lateral_and_miscellaneous_connections_no_wall_correction(
    mass_flowrate_counter_clockwise, zero_power).unwrap();
// ... repeated for all 16 components
```

**Step 4 — Advance all component timesteps:**

```rust
dhx_tube_side_30a.advance_timestep(timestep).unwrap();
dhx_tube_side_heat_exchanger_30.advance_timestep(timestep).unwrap();
// ... all 16 components
pipe_39.advance_timestep(timestep).unwrap();
```

---

## The TCHX PID Controller

In CIET, the TCHX air-side heat transfer is modulated to hold the TCHX outlet temperature at a set point — in Case A, this is **46°C**. TUAS models this using an analog PID controller from the `chem-eng-real-time-process-control-simulator` crate:

```rust
let tchx_outlet_temperature_set_point =
    ThermodynamicTemperature::new::<degree_celsius>(46.0);

let controller_gain   = Ratio::new::<ratio>(1.75);
let integral_time     = controller_gain / Frequency::new::<hertz>(1.0);
let derivative_time   = Time::new::<second>(1.0);

let mut pid_controller = AnalogController::new_filtered_pid_controller(
    controller_gain, integral_time, derivative_time, alpha).unwrap();
```

Each timestep, the measured TCHX outlet temperature (read from the `static_mixer_60_label_36` bulk temperature) is fed to the controller, which outputs a dimensionless correction applied to a reference HTC of 40 W/(m²·K). The controller output is clamped to a minimum of 5 W/(m²·K) to keep the model physically realistic.

This PID approach mimics how a real TCHX would be operated — the air-side blower speed or valve position is adjusted to hold the outlet temperature at the set point, which in turn determines the steady-state mass flowrate.

---

## Code-to-Code Verification Against SAM

The simulation runs for **3800 seconds** with a timestep of **0.5 s**. Steady state is confirmed by comparing the flowrate at 3800 s to the value at 4000 s (which was pre-recorded) — they must agree to within 0.44%, the maximum error between SAM and its analytical solution.

The steady-state mass flowrate is then compared against the SAM solution to within **2%**:

```rust
approx::assert_relative_eq!(
    sam_solution_mass_flowrate_kg_per_s,
    final_mass_flowrate.get::<kilogram_per_second>(),
    max_relative = 0.02,
);
```

Case A covers 7 test points at different DHX input powers (931.8 W to 2137 W), all with the TCHX outlet temperature held at 46°C. Each test point is run on a separate thread for speed:

| Test | DHX Power (W) | SAM flowrate (kg/s) | TUAS flowrate (kg/s) |
|---|---|---|---|
| A1 | 931.8 | 0.035019 | 0.035444 |
| A2 | 1088.3 | 0.037275 | 0.037794 |
| A3 | 1338.4 | 0.040598 | 0.041135 |
| A4 | 1470.6 | 0.042127 | 0.042735 |
| A5 | 1699.9 | 0.044674 | 0.045315 |
| A6 | 1876.5 | 0.046411 | 0.047145 |
| A7 | 2137.0 | 0.048867 | 0.049653 |

Cases B and C repeat the same structure with TCHX set points of 35°C and 40°C respectively.

---

## Running the Test

```bash
cargo test --release case_a_tchx_out_319_kelvin_46_celsius
```

Each of the 7 threads runs 3800 s of simulated time. With a 0.5 s timestep this is 7600 timestep iterations per thread. In release mode this completes in a few seconds on a modern CPU.

---

## Key Takeaways for TUAS Users

This test demonstrates the complete TUAS workflow for a natural circulation loop:

1. **Component construction** — each pipe and fitting is one pre-built component constructor call
2. **Fluid mechanics** — assemble components into `FluidComponentCollection`s, stack into a `FluidComponentSuperCollection`, call `get_pressure_change` and `get_mass_flowrate_across_each_parallel_branch` to get the natural circulation flowrate
3. **Thermal hydraulics** — link components axially with advection interactions, set lateral HTCs and heat inputs via `lateral_and_miscellaneous_connections_no_wall_correction`, then call `advance_timestep` on each component
4. **Control** — the TCHX PID controller shows how external control logic can be coupled to the simulation to reproduce the experimental boundary condition
5. **Operator splitting** — fluid mechanics and thermal hydraulics are solved sequentially each timestep; they exchange information only through the mass flowrate and component temperatures, both evaluated at the previous timestep

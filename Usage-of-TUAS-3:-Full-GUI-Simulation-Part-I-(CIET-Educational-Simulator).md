# CIET Educational Simulator — Backend

## Overview

The CIET Educational Simulator is a real-time GUI application built on top of TUAS using the `egui`/`eframe` framework. It simulates the full three-branch CIET loop (heater branch, DHX branch, CTAH branch) plus the coupled DRACS natural circulation loop, all running simultaneously and keeping pace with wall-clock time.

The backend is in `examples/ciet_educational_simulator/ciet_simulator_v1/app/panels_and_pages/full_simulation/mod.rs`.

---

## Three-Thread Architecture

The application runs three concurrent threads:

```
┌─────────────────────┐     Arc<Mutex<CIETState>>     ┌───────────────────────┐
│   GUI thread        │ ◄────────────────────────────► │  Calculation thread   │
│   (egui/eframe)     │                                 │  (TUAS simulation)    │
│   main thread       │     Arc<Mutex<PagePlotData>>   └───────────────────────┘
│                     │ ◄────────────────────────────► ┌───────────────────────┐
└─────────────────────┘                                 │  Plot update thread   │
                                                        │  (history recording)  │
                                                        └───────────────────────┘
```

All three threads are spawned in `CIETApp::new` before the first frame renders:

```rust
let ciet_state_ptr = new_ciet_app.ciet_state.clone();  // Arc clone

thread::spawn(move || {
    educational_ciet_loop_version_4(ciet_state_ptr);   // simulation thread
});

thread::spawn(move || {
    update_ciet_plot_from_ciet_state(
        ciet_state_ptr_for_plotting,
        ciet_plot_ptr);                                 // plot history thread
});
```

The GUI thread (egui's `update` callback) runs on the main thread at the display refresh rate. The simulation thread runs an infinite loop independently of the GUI frame rate.

---

## Shared State — `CIETState`

All communication between threads goes through a single `Arc<Mutex<CIETState>>`. `CIETState` is a flat `Copy + Clone` struct containing every piece of simulation output (temperatures, flowrates, controller outputs) and every user input (heater power, pump pressure, set points):

```rust
#[derive(Debug, Clone, Copy)]
pub struct CIETState {
    // time diagnostics
    pub simulation_time_seconds: f64,
    pub elapsed_time_seconds: f64,
    pub calc_time_ms: f64,
    // user inputs
    pub heater_power_kilowatts: f64,
    pub bt_66_tchx_outlet_set_pt_deg_c: f64,
    pub bt_41_ctah_outlet_set_pt_deg_c: f64,
    // temperatures for every pipe in all three loops
    pub bt_11_heater_inlet_deg_c: f64,
    pub bt_12_heater_outlet_deg_c: f64,
    // ... ~80 fields total
}
```

The design deliberately bundles all state into one struct rather than having individual `Arc<Mutex<f64>>` for each value. The comment in the code explains: *"This is much easier compared to having arc mutex locks for each piece of data."*

The access protocol minimises lock hold time:

```rust
// READ: lock → clone → drop lock immediately
let local_state: CIETState = global_ciet_state_ptr.lock().unwrap().clone();

// WRITE: prepare local copy → lock → overwrite → drop lock
global_ciet_state_ptr.lock().unwrap().overwrite_state(local_state);
```

This means the mutex is held for only a single clone or overwrite operation, never across any TUAS computation.

---

## Parallel Fluid Mechanics

Every pre-built TUAS component implements `Clone`. The simulation loop exploits this to run the DRACS flowrate solve and the primary loop flowrate solve **concurrently** on separate threads, overlapping with the thermal hydraulics calculation on the main thread.

At the start of each timestep, every component is cloned:

```rust
let cloned_pipe_34 = pipe_34.clone();
let cloned_tchx_35a = tchx_35a.clone();
// ... ~50 clones, one per component
```

The clones are moved into two `thread::spawn` handles:

```rust
let dracs_flowrate_join_handle = thread::spawn(move || {
    let absolute_mass_flowrate_dracs =
        coupled_dracs_fluid_mechanics_calc_abs_mass_rate_sam_tchx_calibration(
            &cloned_pipe_34, &cloned_pipe_33, /* ... all DRACS components */
        );
    *mass_flow_dracs_loop_ptr_clone.lock().unwrap() = absolute_mass_flowrate_dracs;
});

let pri_flowrate_join_handle = thread::spawn(move || {
    let (dhx_flow, heater_flow, ctah_flow) =
        three_branch_pri_loop_flowrates_parallel_ver_4(
            pump_pressure, ctah_blocked, dhx_blocked,
            &cloned_pipe_4, /* ... all primary loop components */
        );
    // write results via Arc<Mutex<MassRate>>
});
```

Cloning is safe here because fluid mechanics only **reads** component state (temperatures and geometry for density and viscosity lookups) without mutating it. The results are written back via `Arc<Mutex<MassRate>>` pointers.

While these two threads solve the fluid mechanics, the main calculation thread simultaneously performs the thermal hydraulics calculation using the flowrates from the **previous** timestep — consistent with the operator splitting approach described in Theory Page 2.

After thermal hydraulics completes, the join handles are awaited and the new flowrates are committed:

```rust
// thermal hydraulics runs here on main thread (while fluid mechanics threads run)
coupled_dracs_loop_link_up_components_sam_tchx_calibration(...);
dracs_loop_advance_timestep_except_dhx_sam_tchx_calibration(...);
pri_loop_three_branch_advance_timestep_except_dhx_ver_4(...);
dhx_sthe.advance_timestep(timestep).unwrap();

// join fluid mechanics threads (they should already be done)
dracs_flowrate_join_handle.join().unwrap();
pri_flowrate_join_handle.join().unwrap();

// commit new flowrates for next timestep
mass_flowrate_dracs_loop_abs = *mass_flow_dracs_loop_ptr.lock().unwrap();
mass_flowrate_dhx_br = *mass_flow_dhx_br_ptr.lock().unwrap();
```

This structure means the two most expensive operations per timestep — the DRACS pressure balance and the three-branch primary loop pressure balance — run in parallel rather than in sequence.

---

## Real-Time Pacing

The simulation must run at wall-clock speed so that 1 second of simulated time corresponds to 1 second of real time for the educational purpose. The pacing logic at the end of each loop iteration manages this:

```rust
let simulation_time_seconds = current_simulation_time.get::<second>();
let elapsed_time_seconds = loop_time.elapsed().unwrap().as_secs_f64();

let overall_simulation_in_realtime_or_faster: bool =
    simulation_time_seconds > elapsed_time_seconds;

let time_to_sleep_milliseconds: u64 =
    (timestep.get::<millisecond>() - time_taken_for_calculation_loop_milliseconds)
    .round().abs() as u64;
```

The sleep strategy has four cases:

| Condition | Action |
|---|---|
| Simulation ahead of real-time, fast-fwd off | Sleep for `timestep − calc_time` to pace to real-time |
| Simulation ahead, fast-fwd on | Sleep 15 ms (allows GUI to remain interactive) |
| Slow-motion mode on | Sleep 50 ms (fixed, user controls timestep) |
| Simulation behind real-time | No sleep; also resets `timestep = max_timestep` (0.1 s) to run as fast as possible |

The maximum timestep is capped at **0.1 s** to respect numerical stability. In practice on a modern CPU running the full coupled loop (DRACS + three primary branches + DHX STHE), each timestep completes in well under 100 ms, leaving sufficient margin for the sleep to keep the simulation in real-time.

---

## Safety Killswitch

A heater safety killswitch cuts power to zero if any temperature threshold is exceeded, preventing simulation divergence at high power inputs:

```rust
if heater_outlet_temp_degc > 150.0 {
    heat_rate_through_heater = Power::ZERO;
    local_ciet_state.set_heater_power_kilowatts(0.0);
}

// also checks every node in the heater fluid and shell arrays
for heater_cv_temperature_degc in heater_temp_vec_degc.iter() {
    if *heater_cv_temperature_degc > 160.0 {
        heat_rate_through_heater = Power::ZERO;
    }
}
for heater_cv_temperature_degc in heater_surf_temp_vec_degc.iter() {
    if *heater_cv_temperature_degc > 350.0 {
        heat_rate_through_heater = Power::ZERO;
    }
}
```

---

## Calibration at Startup

Before entering the calculation loop, the simulation applies calibrated insulation thicknesses, Nusselt correction factors, and ambient heat transfer coefficients to every component. These values were determined from the regression tests against CIET experimental data:

```rust
// DHX STHE calibrated parameters
let (shell_side_to_tubes_nusselt_correction, dhx_insulation_cm, ...) = (4.7, 0.161, ...);
dhx_sthe.calibrate_insulation_thickness(Length::new::<centimeter>(0.161));
dhx_sthe.heat_transfer_to_ambient = HeatTransfer::new::<watt_per_square_meter_kelvin>(33.9);

// insulation thicknesses by loop region (cm)
// primary cold leg: 0.15, primary hot leg: 0.24
// DRACS cold leg: 3.00, DRACS hot leg: 0.75

// heater Nusselt calibration factor: 1.6×
calibrate_nusselt_correlation_of_heat_transfer_entity(
    &mut heater_fluid_array_clone.nusselt_correlation,
    Ratio::new::<ratio>(1.6));
```

The TCHX and CTAH are given an `IdealNusseltOneBillion` correlation — effectively infinite internal convective resistance — since their heat transfer to the process fluid is controlled entirely by the PID-modulated external HTC.

---

## Summary

| Concern | Solution |
|---|---|
| GUI and simulation on separate threads | `thread::spawn` at app init; share state via `Arc<Mutex<CIETState>>` |
| Minimise lock contention | Clone the full state on read; overwrite in one call on write |
| Parallel fluid mechanics | Clone components; solve DRACS and primary loop on two background threads simultaneously |
| Overlap fluid mechanics with thermal hydraulics | Operator splitting — thermal hydraulics uses last timestep's flowrates while new flowrates are computed in parallel |
| Real-time pacing | Measure calc time per loop; sleep the remainder of the timestep; skip sleep if falling behind |
| Numerical stability | Hard cap at 0.1 s timestep regardless of user setting |

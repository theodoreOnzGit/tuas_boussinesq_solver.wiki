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


# CIET Educational Simulator — Frontend

## Framework

The GUI is built with `egui` (immediate-mode GUI) rendered via `eframe`. In immediate-mode GUIs there is no persistent widget tree — every frame, the `update` callback re-declares all widgets from scratch, reading the current state and issuing draw calls. This makes it straightforward to display live simulation data: every frame simply reads the latest `CIETState` and draws whatever values it finds there.

The application runs with `cargo run --example ciet_educational_simulator --release`.

---

## Page Structure

The UI is divided into nine pages, selected from a horizontal tab bar at the top:

```rust
pub enum Panel {
    MainPage,
    Heater,
    CTAH,
    CTAHPump,
    DHX,
    TCHX,
    FrequencyResponseAndTransients,
    NodalisedDiagram,
    OnlineCalibration,
}
```

Navigation is handled by `ui.selectable_value` buttons in the top panel. Selecting a page sets `self.open_panel`, and the central panel renders whichever page is active.

---

## Main Page — Schematic Diagram

The main page renders a live schematic of the full CIET loop. Rather than using a layout manager, all widgets are placed at **explicit pixel coordinates** using `ui.put(rect, widget)`. This allows the schematic to look like an engineering flow diagram rather than a standard form layout.

### Placement Helpers

Three helper methods on `CIETApp` compute the `Rect` from a centre point and size:

```rust
// place any widget centred at (cx, cy) pixels, with given width and height
fn put_widget_with_size_and_centre(ui, widget, cx, cy, width, height)

// place a tall widget (pipe segment going vertically)
fn place_vertical_widget_with_length(ui, widget, cx, cy, length, aspect_ratio)

// place a wide widget (pipe segment going horizontally)
fn place_horizontal_widget_with_length(ui, widget, cx, cy, length, aspect_ratio)
```

All coordinates are relative to the top-left corner of the scroll area, which is obtained from `ui.min_rect()`. Component icon positions are calculated from a fixed anchor (e.g. heater position), and pipe positions are expressed as offsets from that anchor.

### Component Icons

Five PNG images (cooler, heat-exchanger, heater, pump) are placed as `egui::Image` widgets at the major component positions — TCHX, DHX, heater, CTAH, and CTAH pump:

```rust
let heater_pic = Image::new(include_image!("../../heater.png")).rounding(5.0);
self.put_widget_with_size_and_centre(ui, heater_pic, heater_x, heater_y, 150.0, 150.0);
```

### Temperature-Sensitive Pipe Buttons

Every pipe segment in the loop is represented by a coloured `egui::Button` placed adjacent to the icons, forming a schematic of the pipe network. The button colour reflects the current fluid temperature, mapping the temperature range onto a blue-to-red colour scale:

```rust
pub fn new_temp_sensitive_button(
    min_temp_degc: f32,   // 20°C → blue
    max_temp_degc: f32,   // 100°C → red
    button_temp_degc: f32,
    name: &str,
) -> egui::Button

fn hot_to_cold_colour(hotness: f32) -> Color32 {
    // hotness = (T - T_min) / (T_max - T_min), clamped to [0, 1]
    let red:   f32 = 255.0 * hotness;
    let green: f32 = 135.0 * (1.0 - hotness);
    let blue:  f32 = 255.0 * (1.0 - hotness);
    Color32::from_rgb(red as u8, green as u8, blue as u8)
}
```

A colour legend in the left side panel shows buttons at 10°C intervals from 20°C (blue) to 150°C+ (red) so the user can interpret the schematic at a glance.

Flowmeter buttons display the mass flowrate in their label text alongside the temperature colour, e.g.:

```rust
let fm40_text = "FM40 (14a). flowrate (kg/s) : ".to_string()
    + &fm14a_mass_rate_kg_per_s.to_string();
```

### User Input Controls

Three sliders and one checkbox group are placed on the main page for the primary user inputs:

| Control | Range | Effect |
|---|---|---|
| Heater Power slider (vertical) | 0–10 kW | Sets `heater_power_kilowatts` in `CIETState` |
| TCHX Outlet Set Point slider (vertical) | 25–110°C | Sets TCHX PID target temperature |
| CTAH Outlet Set Point slider (vertical) | 25–110°C | Sets CTAH PID target temperature |
| CTAH Pump Pressure slider (vertical) | −15,000–15,000 Pa | Sets pump head; negative reverses flow |
| Fast Forward / Slow Motion checkboxes | — | Toggle simulation pacing mode |

When the heater is in frequency response mode (set from the Frequency Response page), the heater power slider is replaced by a button that redirects the user to that page.

### State Read/Write Pattern

Every call to `insert_read_and_update_widgets` follows the same protocol as the backend:

```rust
// read: lock → clone → drop
let mut ciet_state_local: CIETState = self.ciet_state.lock().unwrap().clone();

// ... widgets read from and write to ciet_state_local ...

// write back: lock → overwrite → drop
self.ciet_state.lock().unwrap().overwrite_state(ciet_state_local);
```

The lock is never held while widgets are being rendered — it is only held for the clone at the start and the overwrite at the end.

---

## Component Detail Pages

Each of the five component pages (Heater, CTAH, CTAHPump, DHX, TCHX) provides:

- **Time-series plots** via `egui_plot` — temperatures, flowrates, and controller outputs plotted against simulation time
- **CSV-style tabular data** — scrollable table of historical readings at a user-controlled display interval
- **Additional controls** specific to that component (e.g. recording interval slider, CSV display interval slider)

The plot data comes from `PagePlotData`, a separate struct maintained by the plot update thread. The GUI reads a local copy directly from `self.ciet_plot_data` (which is periodically refreshed from the shared `Arc<Mutex<PagePlotData>>`), avoiding any lock contention with the plot update thread during rendering.

Each component's `insert_*_data` method appends a timestamped tuple to a `Vec` inside `PagePlotData`:

```rust
local_ciet_plot.insert_heater_data(
    current_time,
    heater_power,
    inlet_temp_bt11,
    outlet_temp_bt12,
);
```

The plot thread sleeps for the user-configured recording interval (default 100 ms, range 0.05 s–1000 s) between samples, so the history vectors do not grow unboundedly during short runs.

---

## Other Pages

**Frequency Response and Transients** — allows the user to switch on advanced heater control for step response or frequency response testing. When active, the main page heater slider is disabled and the heater power is driven by a signal generator instead.

**Online Calibration** — lets the user switch between heater mesh resolutions (fine 15-node vs coarse 8-node) during a running simulation without restarting.

**Nodalised Diagram** — shows a static reference diagram of the full CIET nodal layout for component identification.

---

## Summary

| Concern | Solution |
|---|---|
| Live schematic layout | Absolute pixel positioning via `ui.put(Rect, widget)` |
| Temperature visualisation | Colour-mapped buttons (blue→red) via `hot_to_cold_colour` |
| User inputs | Vertical sliders placed at fixed positions adjacent to component icons |
| State access from GUI | Same lock→clone→drop / overwrite pattern as the backend |
| Plot history | Separate `Arc<Mutex<PagePlotData>>` updated by a dedicated thread; GUI reads without locking |
| Simulation speed control | Fast-forward checkbox (15 ms sleep) and slow-motion checkbox (50 ms sleep + timestep slider) |

# Introduction

The simplest way to start using TUAS is to start constructing pipes and fluid components straightaway. In this wiki page,
you will learn how to use TUAS at a basic level, by coding pipes, simulating mass flowrate through them, and 
obtaining the pressure drop. You will also do obtain mass flowrate from pressure drop. This is done iteratively using 
a brent-dekker or bisection approach

# Pipe Construction

To start constructing pipes, we look no further than in the following code example to construct pipes from CIET.
For practical purposes, it is easier to copy/paste and modify the code rather than type it from scratch.

## Code Example for a CIET Pipe from v0.0.10

For this section, we will use code from v0.0.10 of TUAS from here:

https://github.com/theodoreOnzGit/tuas_boussinesq_solver/blob/main/src/lib/pre_built_components/ciet_isothermal_test_components/mod.rs

```rust
/// Zweibaum, Nicolas. Experimental validation of passive safety 
/// system models: Application to design and optimization of 
/// fluoride-salt-cooled, high-temperature reactors. University of 
/// California, Berkeley, 2015.
/// Argonne, IL (United States), 2019.
pub fn new_pipe_18(initial_temperature: ThermodynamicTemperature) -> InsulatedFluidComponent {
    let ambient_temperature = ThermodynamicTemperature::new::<degree_celsius>(20.0);
    let fluid_pressure = Pressure::new::<atmosphere>(1.0);
    let solid_pressure = Pressure::new::<atmosphere>(1.0);
    let hydraulic_diameter = Length::new::<meter>(2.79e-2);
    let pipe_length = Length::new::<meter>(0.1778);
    let flow_area = Area::new::<square_meter>(6.11e-4);
    let incline_angle = Angle::new::<degree>(-40.00520 + 180.0);
    let form_loss = Ratio::new::<ratio>(5.15);
    //estimated component wall roughness (doesn't matter here,
    //but i need to fill in)
    let surface_roughness = Length::new::<millimeter>(0.015);
    let shell_id = hydraulic_diameter;
    let pipe_thickness = Length::new::<meter>(0.0027686);
    let shell_od = shell_id + 2.0 * pipe_thickness;
    let insulation_thickness = Length::new::<meter>(0.0508);
    let pipe_shell_material = SolidMaterial::SteelSS304L;
    let insulation_material = SolidMaterial::Fiberglass;
    let pipe_fluid = LiquidMaterial::TherminolVP1;
    let htc_to_ambient = HeatTransfer::new::<watt_per_square_meter_kelvin>(20.0);
    // from SAM nodalisation, we have 2 nodes only, 
    // now because there are two outer nodes, the 
    // number of inner nodes is 2-2
    let user_specified_inner_nodes = 2-2; 

    let insulated_component = InsulatedFluidComponent::new_insulated_pipe(
        initial_temperature, 
        ambient_temperature, 
        fluid_pressure, 
        solid_pressure, 
        flow_area, 
        incline_angle, 
        form_loss, 
        shell_id, 
        shell_od, 
        insulation_thickness, 
        pipe_length, 
        hydraulic_diameter, 
        pipe_shell_material, 
        insulation_material, 
        pipe_fluid, 
        htc_to_ambient, 
        user_specified_inner_nodes, 
        surface_roughness);

    insulated_component
}

```

This is a Rust function to construct pipe 18 from CIET. Here, you will specify various materials used.

## Dimensioned Units

The first thing you will notice is that we do not use floats, ie to say, decimal numbers, to build quantities.
This is intentional because careless mistakes have been made due to differences in Units. 

The syntax is quite verbose, and it takes some getting used to.
However, this is very helpful because if you try adding pressure to mass, the code will throw you and error and not compile.

The source code is here:
https://github.com/iliekturtles/uom/tree/master

Suppose you wanted to start constructing a pressure quantity, of 1 atmosphere,
This is how you would do it:

```rust
use uom::si::f64::*;
use uom::si::pressure::atmosphere;

let fluid_pressure = Pressure::new::<atmosphere>(1.0);
```
Basically, you need to import all quantities using the first line, 
the specific unit for pressure (atmosphere) in the second line.

Finally, you use verbose syntax to construct the pressure quantity.

If you need more examples, please refer to my video here:

https://www.youtube.com/watch?v=t41VTw8-x-c&list=PLhPfNw4V4_YRzQ-vHkXMS-7M168CKm6Ti&index=7&t=4s

Along with those, you will determine many other quantities such as fluid pressure, solid pressure,
hydraulic diameter and so on.

## Fluid and Solid Pressure

Now, the fluid and solid pressure are in theory used to calculate thermophysical properties for the fluid and solid.
For example, density has some dependence on pressure. And fluid viscosity may also depend on pressure, especially if it is a 
gas.

However, in TUAS, this is not important. We deal with mostly incompressible fluids and solids. Hence pressure variations are 
not taken into account. I just left this as 1 atmosphere as a space filler. In future, I may want to incorporate 
the use of pressure in calculating thermophysical properties, but not in v0.0.10.

## Pipe length, Flow Area and Hydraulic Diameter

The length of the pipe is used to calculate pressure drop, and also elevation if the pipe is angled upwards or downward.

Flow Area and Hydraulic diameter are used to calculate Reynolds number important for the friction factor correlations,
and determining onset of turbulence.

## Incline Angle

The pipe may be inclined upwards or downwards. So there will be hydrostatic differences between the start 
and end of the pipe. 

## Form loss and surface roughness

These are again, used to calculate pressure drop using Churchill's correlation. 

Note that dimensionless quantities are specified using the Ratio quantity:

```rust
use uom::si::f64::*;
use uom::si::ratio::ratio;
let form_loss = Ratio::new::<ratio>(5.15);
```
## Heat Transfer settings

The rest of the settings here pertain to heat transfer, we don't have to touch them at this time.

```rust
    let surface_roughness = Length::new::<millimeter>(0.015);
    let shell_id = hydraulic_diameter;
    let pipe_thickness = Length::new::<meter>(0.0027686);
    let shell_od = shell_id + 2.0 * pipe_thickness;
    let insulation_thickness = Length::new::<meter>(0.0508);
    let pipe_shell_material = SolidMaterial::SteelSS304L;
    let insulation_material = SolidMaterial::Fiberglass;
    let pipe_fluid = LiquidMaterial::TherminolVP1;
    let htc_to_ambient = HeatTransfer::new::<watt_per_square_meter_kelvin>(20.0);
    // from SAM nodalisation, we have 2 nodes only, 
    // now because there are two outer nodes, the 
    // number of inner nodes is 2-2
    let user_specified_inner_nodes = 2-2; 

```

Finally, the insulated component is constructed, and then returned in the function.
This is essentially pipe 18 from CIET.

```rust
    let insulated_component = InsulatedFluidComponent::new_insulated_pipe(
        initial_temperature, 
        ambient_temperature, 
        fluid_pressure, 
        solid_pressure, 
        flow_area, 
        incline_angle, 
        form_loss, 
        shell_id, 
        shell_od, 
        insulation_thickness, 
        pipe_length, 
        hydraulic_diameter, 
        pipe_shell_material, 
        insulation_material, 
        pipe_fluid, 
        htc_to_ambient, 
        user_specified_inner_nodes, 
        surface_roughness);

let pipe_18 = insulated_component;

```

## Obtaining Pressure Drop from Mass Flowrate

Now, for insulated fluid components, you can obtain pressure drop from mass flowrate.

```rust 
let pipe_fluid_flow = MassRate::new::<kilogram_per_second>(0.0);
let pipe_pressure_drop = pipe_18.get_pressure_loss(pipe_fluid_flow);

// to print out or debug in the console

dbg!(&pipe_pressure_drop);

```

Now, of course, there are hydrostatic pressure changes too, if the pipe is angled.
If the pipe has some pump attached to is, then there is a pressure source. 
You can set the internal pressure source to simulate a pump, provided the pipe is mutable. 

```rust
pipe_18.set_internal_pressure_source(internal_pressure);
```

Now, if you want a sum of all these components, pressure loss, hydrostatic pressure and internal 
pressure sources, we can get pressure change from a given mass flowrate.

```rust
pipe_18.get_pressure_change(pipe_fluid_flow);
```

## Obtaining Mass Flowrate from Pressure Drop

Now, we can also obtain mass flowrate from pressure drop or pressure change. 
You will of course, have to determine what your pressure loss or pressure change is in dimensioned quantities.

```rust
    pipe_18.get_mass_flowrate_from_pressure_loss_immutable(pressure_loss);
    pipe_18.get_mass_flowrate_from_pressure_change_immutable(pressure_change);
```

# Branch Construction

## Obtaining Pressure Drop from Mass Flowrate
## Obtaining Mass Flowrate from Pressure Drop

# Construction of sets of Parallel Branches

## Obtaining Pressure Drop from Mass Flowrate

## Obtaining Mass Flowrate from Pressure Drop

# Use of Language Server Protocol
In using TUAS, you will find code that is quite verbose. It is better to use language server protocol (LSP) to navigate 
your way around TUAS. Else use AI or something to make your life easier.

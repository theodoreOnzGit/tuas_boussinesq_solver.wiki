# Introduction

The simplest way to start using TUAS is to start constructing pipes straightaway.

# Pipe Construction



## Notes:

For this section, we will use code from v0.0.10 of TUAS from here:

https://github.com/theodoreOnzGit/tuas_boussinesq_solver/blob/main/src/lib/pre_built_components/ciet_isothermal_test_components/mod.rs

## Code Example for a CIET Pipe from v0.0.10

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

## Dimensioned Units

## Obtaining Pressure Drop from Mass Flowrate

## Obtaining Mass Flowrate from Pressure Drop

# Branch Construction

## Obtaining Pressure Drop from Mass Flowrate
## Obtaining Mass Flowrate from Pressure Drop

# Construction of sets of Parallel Branches

## Obtaining Pressure Drop from Mass Flowrate

## Obtaining Mass Flowrate from Pressure Drop

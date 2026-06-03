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

## Sign Convention: Pressure Change vs Pressure Loss

TUAS distinguishes between two related quantities that are easy to confuse:

| Quantity | Definition | Sign for forward flow |
|---|---|---|
| **Pressure loss** $\Delta P_{loss}$ | Energy dissipated per unit volume (always non-negative) | Positive |
| **Pressure change** $\Delta P$ | Outlet pressure minus inlet pressure | Negative |

The relationship between them is:

$$\Delta P = -\Delta P_{loss} + \Delta P_{hydrostatic} + \Delta P_{source}$$

where $\Delta P_{hydrostatic} = \rho g L \sin\theta$ accounts for elevation change (positive when flow goes downhill),
and $\Delta P_{source}$ is the pressure added by an internal pump or fan (positive when it adds energy to the flow).

For a horizontal pipe with no internal pressure source, pressure change and pressure loss are equal in magnitude
and opposite in sign.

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

Now, for our case, we rarely deal with just one pipe. We often have branches with many pipes connected in series.

For this, we consider the code here:

https://github.com/theodoreOnzGit/tuas_boussinesq_solver/blob/main/src/lib/pre_built_components/ciet_isothermal_test_components/isothermal_ctah_heater_branch_test.rs

Consider how this is done: 

```rust
#[test]
pub fn ctah_branch_test(){

    use crate::pre_built_components::
        ciet_isothermal_test_components::*;
    use crate::array_control_vol_and_fluid_component_collections::
        fluid_component_collection::fluid_component_collection::FluidComponentCollection;
    use uom::si::mass_rate::kilogram_per_second;
    use crate::array_control_vol_and_fluid_component_collections::
        fluid_component_collection::fluid_component_collection::FluidComponentCollectionMethods;

    use uom::si::pressure::pascal;
    // first let's construct the ctah branch
    // this is pipe 6 all the way to branch 17
    let initial_temperature = ThermodynamicTemperature::new::<degree_celsius>(21.7);

    let static_mixer_41_label_6 = new_static_mixer_41_label_6(initial_temperature);
    let pipe_6a = new_pipe_6a(initial_temperature);
    let ctah_vertical_label_7a = new_inactive_ctah_vertical(initial_temperature);
    let ctah_horizontal_label_7b = new_inactive_ctah_horizontal(initial_temperature);
    let pipe_8a = new_pipe_8a(initial_temperature);
    let static_mixer_40_label_8 = new_static_mixer_40_label_8(initial_temperature);
    let pipe_9 = new_pipe_9(initial_temperature);
    let pipe_10 = new_pipe_10(initial_temperature);
    let pipe_11 = new_pipe_11(initial_temperature);
    let pipe_12 = new_pipe_12(initial_temperature);
    let ctah_pump = new_ctah_pump(initial_temperature);
    let pipe_13 = new_pipe_13(initial_temperature);
    let pipe_14 = new_pipe_14(initial_temperature);
    let flowmeter_40_14a = new_flowmeter_40_14a(initial_temperature);
    let pipe_15 = new_pipe_15(initial_temperature);
    let pipe_16 = new_pipe_16(initial_temperature);
    let branch_17 = new_branch_17(initial_temperature);

    // now I want to add each of these to the fluid component 
    // collection without the constant hassle of having to convert types

    let mut ctah_branch = FluidComponentCollection::new_series_component_collection();
    
    ctah_branch.clone_and_add_component(&static_mixer_41_label_6);
    ctah_branch.clone_and_add_component(&pipe_6a);
    ctah_branch.clone_and_add_component(&ctah_vertical_label_7a);
    ctah_branch.clone_and_add_component(&ctah_horizontal_label_7b);
    ctah_branch.clone_and_add_component(&pipe_8a);
    ctah_branch.clone_and_add_component(&static_mixer_40_label_8);
    ctah_branch.clone_and_add_component(&pipe_9);
    ctah_branch.clone_and_add_component(&pipe_10);
    ctah_branch.clone_and_add_component(&pipe_11);
    ctah_branch.clone_and_add_component(&pipe_12);
    ctah_branch.clone_and_add_component(&ctah_pump);
    ctah_branch.clone_and_add_component(&pipe_13);
    ctah_branch.clone_and_add_component(&pipe_14);
    ctah_branch.clone_and_add_component(&flowmeter_40_14a);
    ctah_branch.clone_and_add_component(&pipe_15);
    ctah_branch.clone_and_add_component(&pipe_16);
    ctah_branch.clone_and_add_component(&branch_17);

    // let's check the hydrostatic pressure, 0.0 kg/s fluid flow 
    {
        let pipe_fluid_flow = MassRate::new::<kilogram_per_second>(0.0);

        // and then let's get the pressure change

        let series_pipe_pressure_change = ctah_branch.
            get_pressure_change(pipe_fluid_flow);
        

        // pressure change is around 39041 Pa
        approx::assert_relative_eq!(
            series_pipe_pressure_change.get::<pascal>(),
            39041.0,
            max_relative=0.001);
    }
}

```

The idea is, we construct an empty branch, and slowly add components to it.

Constructing an empty branch where components are in series (order doesn't matter too much here, 
but order your pipes properly so the code is neat and readable).

```rust
let mut ctah_branch = FluidComponentCollection::new_series_component_collection();
    
    ctah_branch.clone_and_add_component(&static_mixer_41_label_6);
    ctah_branch.clone_and_add_component(&pipe_6a);
    ctah_branch.clone_and_add_component(&ctah_vertical_label_7a);
    ctah_branch.clone_and_add_component(&ctah_horizontal_label_7b);
    ctah_branch.clone_and_add_component(&pipe_8a);
    ctah_branch.clone_and_add_component(&static_mixer_40_label_8);
    ctah_branch.clone_and_add_component(&pipe_9);
    ctah_branch.clone_and_add_component(&pipe_10);
    ctah_branch.clone_and_add_component(&pipe_11);
    ctah_branch.clone_and_add_component(&pipe_12);
    ctah_branch.clone_and_add_component(&ctah_pump);
    ctah_branch.clone_and_add_component(&pipe_13);
    ctah_branch.clone_and_add_component(&pipe_14);
    ctah_branch.clone_and_add_component(&flowmeter_40_14a);
    ctah_branch.clone_and_add_component(&pipe_15);
    ctah_branch.clone_and_add_component(&pipe_16);
    ctah_branch.clone_and_add_component(&branch_17);

```

By doing so, you have constructed a branch, by cloning all the components and adding them to the branch.
We do a clone rather than transfer ownership because we want to do operator splitting. That is 
solve the mass balances and energy balances separately, so that this process can be parallelised on different threads.


## Obtaining Pressure Drop from Mass Flowrate
The syntax for obtaining pressure drop from mass flowrate is here:
```rust
    // let's check the hydrostatic pressure, 0.0 kg/s fluid flow 
    {
        let pipe_fluid_flow = MassRate::new::<kilogram_per_second>(0.0);

        // and then let's get the pressure change

        let series_pipe_pressure_change = ctah_branch.
            get_pressure_change(pipe_fluid_flow);
        
    }

```

## Obtaining Mass Flowrate from Pressure Drop

To obtain mass flowrate from pressure drop (or pressure change), use the following:
```rust
    {
        let pipe_fluid_flow = MassRate::new::<kilogram_per_second>(0.0);

        // and then let's get the pressure change

        let series_pipe_pressure_change = ctah_branch.
            get_pressure_change(pipe_fluid_flow);


        // This is how we obtain mass flowrate from pressure change
        let mass_flow = ctah_branch.get_mass_flowrate_from_pressure_change(
            series_pipe_pressure_change);
        // for pressure loss, we can use this, if you already pre-defined the pressure loss
        let mass_flow = ctah_branch.get_mass_flowrate_from_pressure_loss(
            series_pipe_pressure_loss);


    }

```

# Construction of sets of Parallel Branches

Now, in CIET or in reactors, fluid flow usually goes in more than one branch.
Hence, we need to calculate pressure change and mass flowrate across multiple branches.


For this, we consider the code here:

https://github.com/theodoreOnzGit/tuas_boussinesq_solver/blob/main/src/lib/pre_built_components/ciet_isothermal_test_components/isothermal_ctah_heater_branch_test.rs

Specifically, this test:
```rust
/// this is a isothermal pressure drop 
/// validation test against experimental data for the 
/// ctah and heater branch
///
#[test]
pub fn isothermal_ctah_and_heater_branch_validation_test(){

    /// the main difference with validation is that this 
    /// compares the results of the present solver to that of the 
    /// previous solver

    // let's construct the branches with test pressures and obtain 
    // mass flowrates
    use uom::si::f64::*;
    use super::ciet_branch_builders_isothermal::heater_branch_builder_isothermal_test;
    use super::ciet_branch_builders_isothermal::ctah_branch_builder_isothermal_test;
    use uom::si::mass_rate::kilogram_per_second;
    use uom::si::pressure::pascal;
    use uom::si::thermodynamic_temperature::degree_celsius;

    fn validate_mass_flowrate_given_pressure_change(
        test_pressure: Pressure,
        expected_mass_flow: MassRate){
        let validation_temperature = 
            ThermodynamicTemperature::new::<degree_celsius>(20.0);
        let heater_branch = heater_branch_builder_isothermal_test(validation_temperature);
        let ctah_branch = ctah_branch_builder_isothermal_test(
            test_pressure,
            validation_temperature);

        // expected flowrate 

        // you'll now need to add this into a super collection
        let mut ctah_and_heater_branches = 
            FluidComponentSuperCollection::default();
        ctah_and_heater_branches.set_orientation_to_parallel();
        ctah_and_heater_branches.fluid_component_super_vector
            .push(heater_branch);
        ctah_and_heater_branches.fluid_component_super_vector
            .push(ctah_branch);

        // obtain flowrate 
        // the overall pressure change across each branch must be
        // equal
        //
        // the total mass flowrate through the collection of parallel 
        // branches is zero
        let pressure_change_across_each_branch = 
            FluidComponentSuperCollection::
            isothermal_ciet_solve_pressure_change_across_each_branch_for_ctah_and_heater_branch(
                &ctah_and_heater_branches);




        // once we have pressure change across each branch,
        // then we can calculate mass flowrate.

        let mass_flowrate_across_each_branch: Vec<MassRate> = 
            ctah_and_heater_branches.
            get_mass_flowrate_across_each_parallel_branch(
                pressure_change_across_each_branch
            );


        // let's obtain the mass flowrate, it should be zero 
        // or close to it 

        let mut mass_flowrate_test: MassRate = 
            *mass_flowrate_across_each_branch
            .first()
            .unwrap();

        // get absolute value
        mass_flowrate_test = mass_flowrate_test.abs();

        // ...assertions omitted for brevity
    }

    validate_mass_flowrate_given_pressure_change(
        Pressure::new::<pascal>(0.0), 
        MassRate::new::<kilogram_per_second>(0.0)
        );
    validate_mass_flowrate_given_pressure_change(
        Pressure::new::<pascal>(5940.0), 
        MassRate::new::<kilogram_per_second>(0.0938)
        );
    // ... additional validation points
}

```

In this case, the way to construct branches is over here.
Supposing you have constructed branches earlier:

```rust
        // you'll now need to add this into a super collection
        let mut ctah_and_heater_branches = 
            FluidComponentSuperCollection::default();
        ctah_and_heater_branches.set_orientation_to_parallel();
        ctah_and_heater_branches.fluid_component_super_vector
            .push(heater_branch);
        ctah_and_heater_branches.fluid_component_super_vector
            .push(ctah_branch);

```

Basically, there is a collection of branches, what we call a FluidComponentSuperCollection,
and then we set the orientation to parallel. Of course, the branches are in parallel.

Next, we push the branches into the vector contained within the FluidComponentSuperCollection.

That's it!

## Obtaining Mass Flowrate from Pressure Drop

Supposing you have a set of parallel branches, the pressure change across each branch is equal.

You can then obtain the mass flowrate for each branch like so (it is in a vector):

```rust
        // once we have pressure change across each branch,
        // then we can calculate mass flowrate.

        let mass_flowrate_across_each_branch: Vec<MassRate> = 
            ctah_and_heater_branches.
            get_mass_flowrate_across_each_parallel_branch(
                pressure_change_across_each_branch
            );


        // let's obtain the mass flowrate

        let mut mass_flowrate_test: MassRate = 
            *mass_flowrate_across_each_branch
            .first()
            .unwrap();


```

Note, since we are getting a mass flowrate vector, we are getting the flowrates through all branches. 
You can check what the flowrate is for each branch by checking the vector.

The order of the flowrates depends on which branch you added in first. 
In this case, we pushed the heater branch first, then the CTAH branch.

In that order, the mass flowrate across each branch is returned as heater branch mass flowrate first,
then CTAH branch second.

## Obtaining Pressure Drop or change from Mass Flowrate

This section talks about how we obtain pressure drop or change given a set mass flowrate across the branches.

Suppose we have fluid from one pipe splitting into two parallel paths. Some fluid flows through the first path,
let's call this branch A, and the remaining goes through branch B. Given mass balance equations, the sum of fluid flowing 
through branch A and B must equal to the mass flowrate flowing from the original pipe. This also holds true if the 
fluid in one of the pipes flows in reverse, eg Branch A.

In the special case that the net flowrate through the branches is zero, then the positive flow through Branch A must 
equal the negative flow through branch B. Essentially, branch A and B form a complete loop.

Now, suppose we have three branches in parallel. How do we solve for mass flowrate across each branch if there is a pump 
in some branches and natural circulation phenomena?

Again, we make use of the fact that the *net* mass flowrate flowing through the set of parallel branches is zero kg/s. 

How does this work in code?

### Two Branch Case
For this, we refer to the isothermal branch solvers. 

Let's start with a two branch case.
```rust
/// specific functions and traits meant to solve mass flowrate 
/// and pressure drop for CIET only
pub trait IsothermalCIETSolvers{

    /// assuming the branch only contains the ctah and heater branch 
    /// and the max flowrate is 0.25 kg/s
    ///
    /// we can solve for pressure change across each of the branches
    /// 
    fn isothermal_ciet_solve_pressure_change_across_each_branch_for_ctah_and_heater_branch(
        ctah_and_heater_branch: &FluidComponentSuperCollection) -> Pressure {

        let pressure_change_root = |pressure_change_pascals: f64| -> f64 {
            //# both branches must be subject to the same
            //# pressure change since they are in parallel

            // given a pressure change, obtain the mass flowrate

            let mass_flowrate_vector_kg_per_s: Vec<f64> = 
                ctah_and_heater_branch
                .fluid_component_super_vector
                .iter()
                .map(|branch: &FluidComponentCollection|{

                    let pressure_change: Pressure = 
                        Pressure::new::<pascal>(pressure_change_pascals);

                    let branch_mass_flowrate = 
                        branch.get_mass_flowrate_from_pressure_change(
                            pressure_change);

                    branch_mass_flowrate.get::<kilogram_per_second>()


                })
            .collect();


            let total_mass_flowrate_ks_per_s: f64 = 
                mass_flowrate_vector_kg_per_s.into_iter().sum();

            return total_mass_flowrate_ks_per_s;
        };

        // let's get hydrostatic pressure (and pressure sources) next
        // I can pick any branch to get hydrostatic pressure
        //
        // So I'll
        // get the first element of the vector
        //
        // then apply zero mass flowrate
        let hydrostatic_pressure: Pressure = 
            ctah_and_heater_branch
            .fluid_component_super_vector
            .first() 
            .unwrap()
            .get_pressure_change(MassRate::ZERO); // 

        let upper_bound: Pressure = 
            hydrostatic_pressure +
            Pressure::new::<pascal>(50000_f64);

        let lower_bound: Pressure = 
            hydrostatic_pressure +
            Pressure::new::<pascal>(-50000_f64);


        let mut convergency = SimpleConvergency { eps:1e-12_f64, max_iter:30 };


        let pressure_change_pascals 
            = find_root_brent(
                upper_bound.get::<pascal>(),
                lower_bound.get::<pascal>(),
                &pressure_change_root,
                &mut convergency).unwrap();


        Pressure::new::<pascal>(pressure_change_pascals)


    }

}

impl IsothermalCIETSolvers for FluidComponentSuperCollection {
}

```

What's going on here?

The solver is finding the pressure change $\Delta P$ across all branches such that the net mass flowrate sums to zero.

**Step 1 — Define the root function.**
The closure `pressure_change_root` takes a candidate pressure change (in Pa) and returns the total mass flowrate (in kg/s)
summed across all branches. When this sum is zero, mass is conserved and we have found the correct pressure change.

```
f(ΔP) = Σ ṁ_branch(ΔP) = 0
```

Each branch independently computes its own mass flowrate given the same candidate pressure change, using its internal
Brent-Dekker solver. The results are collected into a vector and summed.

**Step 2 — Estimate the search bounds.**
The bounds for the outer Brent-Dekker search are centred on the hydrostatic pressure of the first branch at zero
flow. This is a reasonable starting estimate because at zero flowrate, the only pressure difference across a branch
is due to elevation and any internal pressure sources (such as a pump). The search window is then extended
±50,000 Pa around this estimate to bracket the root.

```rust
let hydrostatic_pressure = first_branch.get_pressure_change(MassRate::ZERO);
let upper_bound = hydrostatic_pressure + 50_000 Pa;
let lower_bound = hydrostatic_pressure - 50_000 Pa;
```

**Step 3 — Run Brent-Dekker.**
The `find_root_brent` function from the `roots` crate iterates until the total flowrate is within
`eps = 1e-12` kg/s of zero, or until 30 iterations are exhausted. The result is the pressure change
that simultaneously satisfies all branch momentum balances.

**Step 4 — Recover branch flowrates.**
Once the common pressure change is known, each branch's individual mass flowrate is computed independently
using `get_mass_flowrate_across_each_parallel_branch`. The order of the returned flowrates matches the
order in which branches were pushed into `fluid_component_super_vector`.

### Three Branch Case

For CIET, the primary loop has three parallel branches: the heater branch, the CTAH branch (which contains
the pump), and the DHX branch. The solver structure is identical to the two-branch case — only the number
of branches pushed into the super collection changes.

```rust
use crate::pre_built_components::ciet_isothermal_test_components::
    isothermal_ctah_heater_branch_test::IsothermalCIETSolvers;
use crate::array_control_vol_and_fluid_component_collections::
    fluid_component_collection::fluid_component_super_collection::FluidComponentSuperCollection;
use crate::pre_built_components::ciet_isothermal_test_components::
    ciet_branch_builders_isothermal::{
        heater_branch_builder_isothermal_test,
        ctah_branch_builder_isothermal_test,
        dhx_branch_builder_isothermal_test,
    };
use uom::si::thermodynamic_temperature::degree_celsius;
use uom::si::pressure::pascal;

let temperature   = ThermodynamicTemperature::new::<degree_celsius>(20.0);
let pump_pressure = Pressure::new::<pascal>(5000.0); // CTAH pump head

// Build each branch as a series FluidComponentCollection
let heater_branch = heater_branch_builder_isothermal_test(temperature);
let ctah_branch   = ctah_branch_builder_isothermal_test(pump_pressure, temperature);
let dhx_branch    = dhx_branch_builder_isothermal_test(temperature);

// Assemble into a parallel super collection
let mut ciet_loop = FluidComponentSuperCollection::default();
ciet_loop.set_orientation_to_parallel();
ciet_loop.fluid_component_super_vector.push(heater_branch);
ciet_loop.fluid_component_super_vector.push(ctah_branch);
ciet_loop.fluid_component_super_vector.push(dhx_branch);

// Step 1: find the pressure change that balances all three branches
// (net mass flowrate across all branches = 0)
let branch_pressure_change =
    FluidComponentSuperCollection::
    isothermal_ciet_solve_pressure_change_across_each_branch_for_ctah_and_heater_branch(
        &ciet_loop,
    );

// Step 2: recover each branch's individual mass flowrate
let branch_flowrates =
    ciet_loop.get_mass_flowrate_across_each_parallel_branch(
        branch_pressure_change,
    );

// branch_flowrates[0] → heater branch
// branch_flowrates[1] → CTAH branch  
// branch_flowrates[2] → DHX branch
```

The pump in the CTAH branch is represented as a fluid component with a non-zero `internal_pressure_source`.
This means the CTAH branch will drive flow in one direction even at zero net imposed pressure change,
which is exactly how a pump behaves in a natural circulation loop.

Note that the solver function name references "ctah and heater branch" but works for any number of branches —
it iterates over `fluid_component_super_vector` regardless of how many branches are present.

# Use of Language Server Protocol
A final note before we continue to the next bit of documentation...

In using TUAS, you will find code that is quite verbose. It is better to use language server protocol (LSP) to navigate 
your way around TUAS. Else use AI or something to make your life easier.

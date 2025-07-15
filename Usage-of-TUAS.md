# Intro

TUAS (Thermo-hydraulic Uniphase Advection and Convection Solver for Salt Flows) is an open-source Rust library 
meant to simulate salt flows. It was designed to simulate transient forced and natural circulation flows in real-time 
as far as possible, simplifying the equations using the boussinesq approximation.

# Pre-requisites

I assume you know some basic object oriented programming in Rust, and also know how to use the 
units of measure (UOM) package. 

# Basic usage

The easiest way to start using TUAS is to use its pre-built components to simulate flows through a pipe. 
[The pre-built components can be viewed here.](https://github.com/theodoreOnzGit/tuas_boussinesq_solver/tree/main/src/lib/pre_built_components/insulated_pipes_and_fluid_components)

The first example can be seen in the tutorials folder file.

The first step is to calculate fluid mechanics of a pipe. 

To run all tutorials, (only available from v0.0.11 onwards) type:
```
cargo test --release tutorials
```

If you want to watch for changes using cargo-watch
```
cargo watch -x "test --release tutorials"
```



# References:

Ong, T. K. C., Xiao, S., & Peterson, P. F. (2024). An open-source Thermo-hydraulic Uniphase Advection and Convection Solver for Salt Flows (TUAS). International Journal of Advanced Nuclear Reactor Design and Technology, 6(4), 281-301.
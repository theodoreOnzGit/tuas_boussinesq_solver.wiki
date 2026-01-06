# Intro

Your first contact point with TUAS will likely be the CIET Educational Simulator. 

Part of the User interface for the CIET Educational Simulator is shown below:
<img width="982" height="917" alt="image" src="https://github.com/user-attachments/assets/d0e56001-4fea-42fa-9f1c-3825590cd8c3" />


# Compact Integral Effects Test (CIET) and motivation for making the CIET Educational Simulator

CIET is the Compact Integral Effects Test, which is a scaled down version of the cooling systems (primary loop) of 
the Mark I Fluoride Salt Cooled High Temperature Reactor (FHR). 

Much of the documentation for CIET can be found here:
Zweibaum, N. (2015). Experimental validation of passive safety system models: Application to design and optimization of fluoride-salt-cooled, high-temperature reactors. University of California, Berkeley.

Now, during my (Theodore's) dissertation work, I found that much of the knowhow for operating CIET
was gone. Moreover, the COVID-19 pandemic disrupted any chance of operating CIET to conduct experiments for PhD graduation.

As such, I, Theodore, changed my PhD topic from an experimental approach to a simulations approach.
The key idea was to construct a real-time simulator for CIET, a sort of digital twin, so that I could then 
conduct my experiments on this real-time simulator or digital twin.

I developed two libraries, and these later became the foundations for the current Rust library called TUAS:

1. fluid_mecahnics_rs
2. thermal_hydraulics_rs

The fluid mechanics library was done in my master's thesis and became the basis for the fluid mechanics portion of TUAS.
This was further expanded upon in the PhD dissertation, where the heat transfer portions were developed. 

The result was the foundation of TUAS, which was then used to construct the CIET educational simulator.

The nodalisation of the CIET Educational Simulator was based of a mixture of Zweibaum's and Zou's model as elaborated in 
my dissertation work. This is seen below:

<img width="677" height="787" alt="image" src="https://github.com/user-attachments/assets/59d43bae-d48e-4ee0-8124-4cdf3f65235f" />

Now, CIET was meant to use simulant fluids in order to simulate forced and natural circulation flows in the molten salt known as FLiBe.
This simulant fluid is dowtherm A, otherwise known as Therminol VP-1. 

For forced circulation, the user will activate a pump to push fluid through an electrical heater.

The electrical heater simulates heat generation in the reactor core. 
This consists of both fission heat and decay heat.

The flow of fluid in forced circulation mode (seen in the CIET Educational Simulator) is as follows:
<img width="1247" height="755" alt="image" src="https://github.com/user-attachments/assets/f5636396-0515-4b18-b2ae-9ca17a3ea2a8" />

For natural circulation, we make use of the fact that hot fluid rises and cold fluid sinks, and this allows fluid to flow around 
the core without use of pumps. This is important because in station blackouts (such as in the Fukushima disaster), there 
may not be electrical power to cool the decay heat in the reactor core. Hence, natural circulation should be sufficient 
to transport heat out of the core so that the core does not overheat. We need to design the natural circulation loop 
such that the core does not overheat. To do so, we need to ensure that sufficient fluid flows through the core, and 
we need to eliminate as much resistance to flow as possible. 

To model this, we need simulation code. And to ensure simulation code simulates natural circulation correctly, we need 
experiments. Thankfully, experiments were already completed on CIET. Those were then used to validate TUAS. 

For CIET, a primary natural circulation loop extracts heat from the core in shutdown mode.
And then a secondary loop of molten salt is constructed which then extracts heat from the primary natural circulation loop
via a Thermosiphon Cooled Heat Exchanger (TCHX), before putting heat back into the environment.

The primary natural circulation loop flow is here:
<img width="969" height="736" alt="image" src="https://github.com/user-attachments/assets/4d5a7e45-1ce7-4cd2-9464-a71fae03e078" />

Whereas the secondary natural circulation loop (also known as the DRACS loop) is here:
<img width="969" height="736" alt="image" src="https://github.com/user-attachments/assets/deb2090d-c242-4457-a8ee-771b23d367ac" />

Note: DRACS stands for Direct Reactor Auxillary Cooling System.

This is the rough overview of how CIET works

# User Guide based on CIET Educational Simulator in V0.10 of TUAS



# Prerequisites for compiling from source

From a fresh linux mint install, you will need

1. Rustup for Rust 

```
rustup update stable
```

2. libraries 

These are libraries for compiling ciet educational simualtor
```
sudo apt install libopenblas-dev libssl-dev
```
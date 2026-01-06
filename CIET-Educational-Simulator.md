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
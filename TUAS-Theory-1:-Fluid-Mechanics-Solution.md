# Introduction

This page documents the fluid mechanics equations and algorithms 
employed in TUAS, explaining both what they are and why they were 
chosen. It is intended for developers wishing to understand or 
contribute to TUAS, as well as users who want to understand what 
is happening under the hood.

The theory and algorithms here were developed as part of Theodore's 
master's thesis at UC Berkeley. The thesis is not publicly available, 
but the key contents are documented here for the benefit of the 
community under the same GPL-3 license as TUAS itself.

The full citation for the thesis is:

Ong, T. K. C. (2023). Development of an Isothermal-Flow Digital Twin 
for the Compact Integral Effects Test (Master's thesis, University of 
California, Berkeley).

# Series of Pipes (Isothermal-Flow) — Mass and Momentum Balances

Suppose we have fluid flowing through a series of pipes. This is a liquid 
which does not change density. This series of pipes is connected to 
form a branch. 

The mass balance here is trivial — there is no mass accumulation through 
the pipes. Whatever shape the pipes are, provided there are no leaks, 
the mass flowrate through all pipes is equal. Of course, velocities may 
differ based on Bernoulli's Equation, but the mass flowrate through 
the pipes is the same, and there is no mass accumulation within each pipe.

<img width="229" height="68" alt="image" src="https://github.com/user-attachments/assets/1795b78c-795f-4ba9-ac37-4ec63441423e" />

Here, ṁ_i is the mass flowrate through each component.

For momentum balances, this is simplified in 1D form such that 
the pressure change across the entire branch (i.e. series of pipes) is:

<img width="398" height="105" alt="image" src="https://github.com/user-attachments/assets/302344b9-5508-4b39-b570-0553165ff555" />

The pressure loss across each individual component can be written as 
(from Perry's Chemical Engineering Handbook):

<img width="478" height="111" alt="image" src="https://github.com/user-attachments/assets/6cf81d5a-97fe-4b66-9efd-0e3c3aab0bd5" />

<img width="1313" height="118" alt="image" src="https://github.com/user-attachments/assets/70cd0473-872e-47b0-b03e-356acdaf29ef" />

In TUAS, we calculate everything in terms of mass flowrate rather than 
fluid velocity directly. This is consistent with how CIET measures flow 
via Coriolis flowmeters. Rewriting the Darcy-Weisbach equation in terms 
of mass flowrate:

<img width="1313" height="429" alt="image" src="https://github.com/user-attachments/assets/8780cc01-7d4e-4ed2-9127-4b2daffcda2b" />

For pressure changes across a full branch, we sum the frictional/form 
pressure losses, any hydrostatic pressure changes, and any pressure 
sources such as pumps:

<img width="529" height="59" alt="image" src="https://github.com/user-attachments/assets/88774847-a73f-4edc-89ca-ae5c7459ea97" />

Because the pressure loss coefficient (the "fldk" term in TUAS code) 
depends on the Reynolds number, which depends on mass flowrate, the 
momentum balance cannot be solved analytically — an iterative procedure 
is required.

# Solution Procedure for a Series of Fluid Components (Branch)

The solution procedure for a single branch is shown in Figure 3.4 of 
the master's thesis. Given a user-specified pressure change across the 
branch, the Brent-Dekker algorithm iteratively finds the mass flowrate 
that satisfies the momentum balance:

<img width="628" height="637" alt="image" src="https://github.com/user-attachments/assets/1b7aea8a-fda7-4a3b-9003-c1b2788b42b6" />

*Figure 3.4: Iterative Solution Procedure for Series of Fluid Components*

Where the governing equations are:

<img width="1179" height="122" alt="image" src="https://github.com/user-attachments/assets/ad00ea28-30ba-45c2-a371-aea38fe03587" />

<img width="895" height="126" alt="image" src="https://github.com/user-attachments/assets/a9f4b7f6-b717-439f-9132-5ba1ca575da4" />

For a single closed loop with no net flow in or out, the user-set 
pressure change is zero — the sum of hydrostatic and pressure source 
contributions must exactly balance the frictional pressure drop.

# Solution Procedure for Parallel Branches of Fluid Components

Flow in a reactor cannot always flow neatly through a single loop. 
More often, flow splits into parallel branches. CIET, for example, 
has a heater branch, a DHX branch, and a CTAH branch running in parallel.

To solve for flow across parallel branches, we first specify a net 
mass flowrate (ṁ_user_set) through the set of parallel branches — 
typically set to 0 kg/s for a closed loop. The outer Brent-Dekker loop 
then guesses a pressure change ΔP_change across all branches. For each 
guess, the inner loop (Figure 3.4) finds the mass flowrate through each 
individual branch. These are summed to give ṁ_guessed and compared 
against ṁ_user_set. The procedure iterates until convergence.

This two-level nested structure is shown in Figure 3.5:

<img width="720" height="614" alt="image" src="https://github.com/user-attachments/assets/f2505e28-247d-4ba7-b2b4-ede789288b51" />

*Figure 3.5: Iterative Solution Procedure for Parallel Branches of Fluid Components*

# Nested Parallel Loops — Why They Were Not Pursued

In theory, one could model a reactor where some branches themselves 
split into further parallel sub-branches, resulting in three or more 
levels of nested iteration. However, the computation time grows 
dramatically with each additional nesting level — three levels of 
nesting was found to be too slow for real-time simulation on consumer 
hardware.

For CIET, it was sufficient to model the primary loop as three branches 
in parallel (heater, DHX, CTAH) and the DRACS loop as two branches 
(hot leg, cold leg). The operating modes of CIET — forced circulation 
or natural circulation — always reduce to at most two active parallel 
branches at any time, which avoids three-level nesting entirely. 
This is a deliberate architectural decision that keeps TUAS real-time 
capable on consumer PCs.

# Structure of Control for CIET

CIET's remote operation architecture is shown below. The CIET plant 
side communicates via a PXI-e National Instruments PLC, which reads 
sensors (e.g. Coriolis flowmeters) and drives control elements 
(e.g. Variable Frequency Drives). This connects to the Advanced 
Reactor Control and Operations (ARCO) system, which in turn 
communicates with an OPC-UA server. The end user interacts with 
the system via an OPC-UA client.

<img width="606" height="864" alt="image" src="https://github.com/user-attachments/assets/1a84355f-9147-4ae3-87b6-c88a2be3f079" />

*Figure 2.3: Approximate Remote Operation Architecture for CIET*

# Structure of Control for the Isothermal Digital Twin

The isothermal digital twin mirrors this architecture. A Python OPC-UA 
server hosts the digital twin, with Rust fluid mechanics subroutines 
called via the Maturin/PyO3 interface for speed. The user interacts 
via a Python GUI OPC-UA client, which can run on a separate machine 
connected over Wi-Fi.

<img width="650" height="515" alt="image" src="https://github.com/user-attachments/assets/0c7a44f6-caa1-4ba1-bf00-2b33264a17b0" />

*Figure 3.1: Architectural Diagram of the Isothermal Type I Digital Twin*

# Why Rust?

## Compilers, Speed and Ease of Use

The language of choice for TUAS is Rust. Rust was chosen because it 
makes memory safety and concurrency easier with its borrow checker and 
helpful compiler. It also tends to be less verbose and cognitively 
complex than C or C++ [Ardito et al., 2021]. Additionally it is a 
systems-level language with speed comparable to C and C++. It contains 
useful libraries such as the Units of Measure (uom) library [Boutin, 2022] 
and various numerical solver libraries such as peroxide [Kim, 2022]. 
The uom library enforces unit safety — it prevents accidental addition 
of two quantities of the wrong units, which has proven very helpful in 
reducing computational errors during development.

## Fearless Concurrency in Rust

Rust was preferred over C and C# because of concurrency issues in the 
latter. In C#, data races occurred frequently during unit testing 
(via xUnit [James Newkirk, 2022]) when tests accessed shared libraries 
in a multithreaded manner, causing exceptions once every ten to twenty 
test runs. Data races occur when two parallel processes try to access 
and change the same data concurrently — the function returns different 
values depending on which process finishes first. Rust has built-in 
compile-time safeguards against data races via its borrow checker, 
so code that would cause a data race generally will not compile. This 
makes Rust the preferred choice for TUAS, especially as parallelism 
may be needed in future for additional speed.

# Credits

This work was completed as part of Theodore's master's thesis in 
Spring 2023 (May 2023).

Thanks go to the thesis committee for their guidance and support — 
Prof Per Peterson, Prof Raluca Scarlat and Prof Guanyu Su:

<img width="358" height="166" alt="image" src="https://github.com/user-attachments/assets/47d31766-18c9-495d-9e7c-8f31d0b5b3c5" />

I was literally the last person to finish in the ceremony (LOL):
https://www.youtube.com/watch?v=Q4b-FEaUscw

<img width="1386" height="882" alt="image" src="https://github.com/user-attachments/assets/b99f84dd-72c7-4902-aa43-c99c3e30daed" />
# Introduction

For fluid mechanics, TUAS works via solution of simplified 
momentum and mass balances. We first consider an isothermal case of 
incompressible flow through parallel branches. This is the simplest 
case of fluid flow which is easiest to understand.

Much of this writeup is basically a summary of my (Theodore's) 
master's thesis written in UC Berkeley.

This is: Ong, T. K. C. (2023). Development of an 
Isothermal-Flow Digital Twin for the Compact Integral Effects 
Test (Doctoral dissertation, MA thesis. University of California, Berkeley).


It is not exactly publicly available, but I can provide snippets of 
information from it valuable for documenting TUAS.


# Series of Pipes (Isothermal-Flow) Mass and Momentum Balances
Suppose we have fluid flowing through a series of pipes. This is liquid 
which does not change density. This series of pipes is connected to 
form a branch. 

The mass balance here is trivial, as there is no mass accumulation through 
the pipes. And whatever shapes the pipes are in, provided there are no 
leaks, the mass flowrate through all pipes are equal. Of course, the 
velocities may differ based on Bernoulli's Equation, but the mass flowrate 
through the pipes is the same. And there is no mass accumulation within 
each pipe.

<img width="229" height="68" alt="image" src="https://github.com/user-attachments/assets/1795b78c-795f-4ba9-ac37-4ec63441423e" />

Here, mi is the mass flowrate through each component.

For momentum balances, this is simplified in a 1D form to a point such that 
the pressure change across the entire branch (ie series of pipes) is equal. 
In this case, we can say that at steady state, the pressure loss across the
series of pipes is the sum of the of the pressure losses through each pipe component. This
can be written as follows:

<img width="398" height="105" alt="image" src="https://github.com/user-attachments/assets/302344b9-5508-4b39-b570-0553165ff555" />

The pressure loss terms can be written as:

<img width="478" height="111" alt="image" src="https://github.com/user-attachments/assets/6cf81d5a-97fe-4b66-9efd-0e3c3aab0bd5" />

This can be seen from perry's chemical engineering handbook.

<img width="1313" height="118" alt="image" src="https://github.com/user-attachments/assets/70cd0473-872e-47b0-b03e-356acdaf29ef" />

In TUAS, we often don't calculate using fluid velocity directly, but we want to 
calculate everything in terms of mass flowrate. This is similar to CIET, as this excerpt 
from my master's thesis shows:

<img width="1313" height="429" alt="image" src="https://github.com/user-attachments/assets/8780cc01-7d4e-4ed2-9127-4b2daffcda2b" />

Now, we have not quite considered hydrostatic pressure changes or any pressure sources 
yet. For pressure changes across a branch, we simply sum of pressure losses across the pipes due to friction or form losses,
any hydrostatic changes in pressure, as well as any pressure source such as pumps.

This is shown here:

<img width="529" height="59" alt="image" src="https://github.com/user-attachments/assets/88774847-a73f-4edc-89ca-ae5c7459ea97" />

Solution procedure for this individual branch of piping requires an iterative solution 
procedure such as the Brent Dekker Algorithm, Newton Raphson method or Bisection method.

# Solution Procedure for Series of Fluid Components (aka Branch) for Isothermal Flow

The solution procedure for a series of fluid components or branch is shown 
in Figure 3.4 of my master's thesis, stated here:

<img width="628" height="637" alt="image" src="https://github.com/user-attachments/assets/1b7aea8a-fda7-4a3b-9003-c1b2788b42b6" />

Where Eqs 3.12 and Eq 3.13 are:

<img width="1179" height="122" alt="image" src="https://github.com/user-attachments/assets/ad00ea28-30ba-45c2-a371-aea38fe03587" />

<img width="895" height="126" alt="image" src="https://github.com/user-attachments/assets/a9f4b7f6-b717-439f-9132-5ba1ca575da4" />

Using this procedure, we have found a way to iteratively find mass flowrate over each
branch given a pressure change. 

For a single loop, we can model the branch as having zero pressure change. Ie the 
sum of hydrostatic pressure and pressure source contributions must equal the pressure
drop. 

# Solution Procedure for Parallel Branches of Fluid Components

Unfortunately, flow for a reactor cannot always flow neatly in one single loop.
More often than not, we have flow branching into parallel branches.

To solve the flow across parallel branches, we first assume a net flowrate (m_user set) through 
the set of parallel branches. We would then guess the pressure
change across each branch to obtain the mass flowrate through each branch. Once this
is done, we sum the mass flowrates across all branches (m_guessed) to see if it equals m_user set. 
If the error is too large, we
iteratively guess the pressure change until the desired m_user set is reached.

It is best to see the flowchart here, from my master's thesis:

<img width="720" height="614" alt="image" src="https://github.com/user-attachments/assets/f2505e28-247d-4ba7-b2b4-ede789288b51" />

# Nested Parallel Loops

In theory, one could have a reactor setup of parallel branches, where some of the branches themselves branch into parallel branches.
This results in nested parallel loops.

The iterative procedure was found to be too costly for these solutions to be obtained in real-time. Hence, this was not pursued.

For CIET, it was sufficient to model it as three branches in parallel. That is the upper limit of TUAS.

# Code snippets and examples

## Pipe Construction

### Notes:

For this section, we will use code from v0.10 of TUAS from here:

https://github.com/theodoreOnzGit/tuas_boussinesq_solver/blob/main/src/lib/pre_built_components/ciet_isothermal_test_components/mod.rs



### Dimensioned Units

### Obtaining Pressure Drop from Mass Flowrate

### Obtaining Mass Flowrate from Pressure Drop

## Branch Construction

### Obtaining Pressure Drop from Mass Flowrate

### Obtaining Mass Flowrate from Pressure Drop

## Construction of sets of Parallel Branches

### Obtaining Pressure Drop from Mass Flowrate

### Obtaining Mass Flowrate from Pressure Drop

# Structure of Control for CIET

<img width="606" height="864" alt="image" src="https://github.com/user-attachments/assets/1a84355f-9147-4ae3-87b6-c88a2be3f079" />

# Structure of Control for the Isothermal Digital Twin

<img width="650" height="515" alt="image" src="https://github.com/user-attachments/assets/0c7a44f6-caa1-4ba1-bf00-2b33264a17b0" />

# Mass and Momentum Balances

<img width="166" height="61" alt="image" src="https://github.com/user-attachments/assets/9c2cc4e2-557d-4dec-85c3-7c7ce21b9783" />

<img width="529" height="59" alt="image" src="https://github.com/user-attachments/assets/88774847-a73f-4edc-89ca-ae5c7459ea97" />




# Why Rust?

## Compilers, Speed and Ease of use
The language of choice I used was
Rust. Rust was chosen because it made memory safety and concurrency easier with its borrow
checker and helpful compiler. It also tends to be less verbose and cognitively complex than C
or C++ [Ardito et al., 2021]. Additionally it is a systems level code that can be used for high
speed applications with speed comparable to C and C++. Furthermore, it contains useful
libraries such as the Units of Measure (uom) library [Boutin, 2022] and various numerical
solver libraries such as peroxide [Kim, 2022] which can help perform numerical calculations.
The uom library forces unit safety which prevents accidental addition of two quantities of
the wrong units. This has proven very helpful in reducing computational errors during code
development of the digital twin.

## Fearless Concurrency in Rust 

Rust was used in preference to C and C# because of
concurrency issues within the latter codes. In C#, data races occured frequently during unit
testing (via xUnit [James Newkirk, 2022]) likely as these unit tests were accessing shared
libraries in a multithreaded manner. Thus, exceptions were thrown once every ten to twenty
unit tests. For the non computer science reader, data races and race conditions usually occur
because two parallel processes try to access and change the same piece of data concurrently.
The net result of this is that the same function can return different values depending on
which process finishes first. These functions are in a sense “racing” against each other, and
hence the name of “data race” and “race condition”. This is most commonly encountered
during parallelisation. While parallel computing is not used in this work, it may be required
in future if extra speed is needed. Thus, writing in a language that has built in safeguards
against such data races is also a decision meant to enable less frustration with parallelism in
future.
Rust has built in safeguards against such data races in that code will generally not compile
if it tends to cause data races. Therefore, Rust was preferred over C#, C and C++, which
lacks these comprehensive compile time checks.


# Credits

My master's thesis was contributed and completed in Spring 2023 (may 2023).

I thank my committee for journeying with me, Prof Per Peterson, Prof Raluca Scarlat and Prof Guanyu Su:
<img width="358" height="166" alt="image" src="https://github.com/user-attachments/assets/47d31766-18c9-495d-9e7c-8f31d0b5b3c5" />

I was literally the last person to finish in the ceremony (LOL)
https://www.youtube.com/watch?v=Q4b-FEaUscw
<img width="1386" height="882" alt="image" src="https://github.com/user-attachments/assets/b99f84dd-72c7-4902-aa43-c99c3e30daed" />


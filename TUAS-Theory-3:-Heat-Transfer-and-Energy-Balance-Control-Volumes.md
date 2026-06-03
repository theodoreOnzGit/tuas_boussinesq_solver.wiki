# Introduction

This page documents the heat transfer equations and discretisation 
schemes employed in TUAS. It follows directly from Theory Page 1, 
which covered the fluid mechanics (mass and momentum balances).

Having solved for mass flowrates across branches, TUAS then solves 
the energy balance to determine temperature profiles within the loop. 
This is done separately from the momentum balance via operator 
splitting — a deliberate design decision explained below.

The theory here is drawn from Theodore's master's thesis and PhD 
dissertation at UC Berkeley, as well as the published TUAS paper:

Ong, T. K. C. (2023). Development of an Isothermal-Flow Digital Twin 
for the Compact Integral Effects Test (Master's thesis, University of 
California, Berkeley).

Ong, T. K. C. (2024). Digital Twins as Testbeds for Iterative 
Simulated Neutronics Feedback Controller Development (PhD dissertation, 
University of California, Berkeley).

Ong, T. K. C., Xiao, S., & Peterson, P. F. (2025). An Open-Source 
Thermo-hydraulic Uniphase Advection and Convection Solver for Salt 
Flows (TUAS). International Journal of Advanced Nuclear Reactor Design 
and Technology, 6, 281–301. https://doi.org/10.1016/j.jandt.2025.03.006

# Why Operator Splitting?

In a natural circulation loop, fluid mechanics and heat transfer are 
tightly coupled. Temperature differences drive density differences, 
which drive buoyancy forces, which drive mass flowrates — but mass 
flowrates also determine how heat is advected around the loop, which 
determines the temperature profile. The system is therefore nonlinear 
and tightly coupled.

One approach is to solve both simultaneously using a multivariate 
Newton-Raphson method. However, as discussed in Theory Page 1, this 
approach is prone to divergence and is computationally expensive — 
matrix multiplication scales as O(n^2.37), which is too slow for 
real-time simulation on consumer hardware.

Instead, TUAS uses **operator splitting**: the mass/momentum balance 
and the energy balance are solved separately at each timestep, using 
fluid properties and mass flowrates from the previous timestep. This 
reduces the problem to two independent solves per timestep, each of 
which can be parallelised onto separate computing threads. The 
trade-off is a small splitting error, but this has been shown to 
remain within acceptable bounds for CIET-like systems.

Schematically, at each timestep:

| Thread | Task | Inputs from time $t$ | Output |
|---|---|---|---|
| Thread 1 | Solve momentum balance | $\rho$, $\mu$ | $\dot{m}^{t+\Delta t}$ |
| Thread 2 | Solve energy balance | $\dot{m}$ | $T^{t+\Delta t}$ |

Both threads run concurrently. Their outputs are then combined to 
form the complete system state at $t + \Delta t$.

# The 1D Energy Balance

For a single pipe control volume carrying an incompressible fluid, 
the energy balance in 1D is:

$$\rho A_{xs} \frac{\partial h}{\partial t} = 
-\rho A_{xs} u \frac{\partial h}{\partial x} + 
\sum_j q_j P_{heated,j}$$

where:
- $\rho$ is fluid density (kg/m³)
- $A_{xs}$ is the cross-sectional area (m²)
- $h$ is specific enthalpy (J/kg)
- $u$ is fluid superficial velocity (m/s)
- $q_j$ is heat flux at surface $j$ (W/m²)
- $P_{heated,j}$ is the heated perimeter at surface $j$ (m)

The left-hand side is the rate of change of enthalpy within the 
control volume. The right-hand side has two contributions:

1. **Advection** — enthalpy carried into or out of the control volume 
   by the flowing fluid
2. **Heat sources** — heat flux through the pipe walls (from heaters, 
   heat exchangers, or parasitic losses to ambient)

For a circular tube, $P_{heated,j} = \pi d_i$, where $d_i$ is the 
inner diameter.

# Discretisation of the Energy Balance

To solve the energy balance numerically, it must be discretised in 
both space and time.

## Spatial Discretisation — First-Order Upwind Scheme

TUAS uses a **first-order upwind finite volume scheme** for spatial 
discretisation. For a control volume at position $x$, the discretised 
energy balance is:

$$\rho c_p(T^t_x) A_{xs}\Delta x 
\frac{T^{t+\Delta t}_x - T^t_x}{\Delta t} = 
-\rho c_p(T^t_x) A_{xs} u 
\left(T^{t+\Delta t}_x - T^{t+\Delta t}_{x-\Delta x}\right)+\sum_j q^t_j A_j$$

The upwind scheme evaluates the advection term using the upstream 
control volume — $T_{x-\Delta x}$ when flow is in the positive 
$x$ direction, or $T_{x+\Delta x}$ when flow is reversed. This 
ensures that information propagates in the direction of flow, 
which is physically correct and numerically stable.

The first-order upwind scheme is **diffusive** — it introduces 
numerical diffusion errors that smooth out sharp temperature 
gradients. Higher-order schemes reduce this diffusion but can 
introduce oscillatory behaviour. For TUAS, the first-order scheme 
was chosen because:

- It is unconditionally stable for advection-dominated flows
- Its numerical diffusion errors were shown to be within acceptable 
  bounds for CIET (within the 2–4% typical of system code comparisons)
- It is computationally cheap, supporting real-time simulation

## Time Discretisation — Explicit vs Implicit

There are two broad approaches to time discretisation:

### Explicit (Forward Euler)

$$\frac{T^{t+\Delta t} - T^t}{\Delta t} = f(T^t)$$

The new temperature is computed entirely from quantities at the 
current timestep. This is simple and fast — no matrix solve is 
required — but it is **conditionally stable**: the timestep $\Delta t$ 
must satisfy the CFL (Courant-Friedrichs-Lewy) condition, 
$\Delta t \leq \Delta x / u$, or the solution will diverge.

### Implicit (Backward Euler)

$$\frac{T^{t+\Delta t} - T^t}{\Delta t} = f(T^{t+\Delta t})$$

The new temperature appears on both sides of the equation, requiring 
a system of equations $$A\mathbf{x} = \mathbf{b}$$ to be solved at each 
timestep. This is **unconditionally stable** — any timestep size 
can be used without divergence — but requires a matrix solve, which 
is computationally more expensive.

### Semi-Implicit Scheme in TUAS

TUAS uses a **semi-implicit** approach, which can be summarised as:

- **Within a fluid array (axial nodes)**: fully **implicit** — the 
  temperature array $T^{t+\Delta t}$ is solved simultaneously across 
  all nodes within the array by constructing and solving a coefficient 
  matrix $A\mathbf{x} = \mathbf{b}$. This is why the coefficient 
  matrix and power source vector are built node-by-node in the code 
  before calling `solve_conductance_matrix_power_vector`.

- **Lateral connections to other arrays** (e.g. fluid-to-wall, 
  wall-to-insulation): **explicit** — the temperatures of laterally 
  connected arrays are taken from the previous timestep $t$. These 
  appear as known quantities in the power source vector rather than 
  unknowns in the coefficient matrix.

- **Axial connections to other arrays** (e.g. the back and front 
  single CVs connecting this array to adjacent components): also 
  **explicit** — enthalpy flows from adjacent arrays use temperatures 
  from the previous timestep.

In short: implicit within an array, explicit across array boundaries. 
This means each array can be solved independently at each timestep, 
which is what enables operator splitting and parallel computation 
across multiple threads. The trade-off is that coupling errors 
accumulate at array boundaries, but these have been shown to remain 
within acceptable bounds for CIET-like systems at timesteps of ~0.1s.# Conduction Heat Transfer

For solid components such as pipe walls, the energy balance has no 
advection term. Only axial conduction and lateral heat exchange 
with adjacent materials remain:

$$\rho c_p A_{xs} \Delta x \frac{T^{t+\Delta t} - T^t}{\Delta t} = -\frac{\lambda A_{xs}}{\Delta x}\left(T^{t+\Delta t} - T^{t+\Delta t}_{neighbour}\right) + \dot{Q}_{lateral}$$

where $\lambda$ is the thermal conductivity of the solid (W/m·K).

Axial conduction within the solid is generally small compared to 
advective heat transport in the fluid for high Péclet number flows, 
and can be neglected in many cases. However, TUAS does include axial 
conduction in solid components — its effect was shown to reduce 
parasitic heat loss slightly, consistent with literature on 
counterflow heat exchangers.

# Convection Heat Transfer

Heat transfer between the fluid and the pipe wall is modelled using 
a convective heat transfer coefficient $h$ (W/m²·K):

$$\dot{Q}_{conv} = h A_{surface} (T_{wall} - T_{fluid})$$

The convective heat transfer coefficient is computed from a Nusselt 
number correlation. In TUAS, the **Gnielinski correlation** is used 
for internal pipe flow:

$$Nu = \frac{(f/8)(Re - 1000)Pr}{1 + 12.7\sqrt{f/8}(Pr^{2/3} - 1)}$$

valid for $0.5 \leq Pr \leq 2000$ and $3000 \leq Re \leq 5 \times 10^6$.

The Darcy friction factor $f$ here is the same as used in the 
momentum balance, linking the fluid mechanics and heat transfer 
consistently through the same Reynolds number.

For the shell side of shell and tube heat exchangers, user-specified 
empirical correlations can be provided. In the V&V study for TUAS, 
the Du et al. (2018) correlation for the HITEC salt shell-and-tube 
heat exchanger was used:

$$Nu_{shell} = 0.04318 (Re^{0.7797}_f - 280) Pr^{0.4}_f \left(1 + \left(\frac{D_e}{l}\right)^{2/3}\right)\left(\frac{Pr_f}{Pr_{wall}}\right)^{0.25}$$

# Thermal Conductance — Connecting Fluid and Solid

In TUAS, heat transfer between adjacent control volumes (fluid-to-wall, 
wall-to-insulation, insulation-to-ambient) is represented as a 
**thermal conductance** $H$ (W/K):

$$\dot{Q} = H (T_{source} - T_{sink})$$

For cylindrical geometries such as a pipe wall, the thermal 
conductance accounts for the logarithmic mean area:

$$H = \frac{2\pi\lambda\Delta x}{\ln(d_o/d_i)}$$

This conductance-based formulation is used throughout TUAS to connect 
SingleCVs and ArrayCVs in the lateral (radial) direction, independent 
of whether the connection is conductive or convective. The user 
simply specifies the conductance value, and TUAS handles the heat 
transfer calculation.

# Credits

The heat transfer formulation in TUAS builds on the work of many 
researchers. In particular, the operator splitting approach follows 
MacNamara and Strang (2016), and the Gnielinski correlation is from 
Gnielinski (2013). The Du et al. (2018) correlation was used for 
STHE validation.

Many thanks to Prof Per Peterson, Prof Raluca Scarlat, and Prof 
Guanyu Su for their guidance in developing these methods as part of 
Theodore's master's thesis. Additional thanks to Prof Van P. Carey 
(UC Berkeley) for his review of the PhD dissertation, in which the 
heat transfer formulations in TUAS were further developed and validated.
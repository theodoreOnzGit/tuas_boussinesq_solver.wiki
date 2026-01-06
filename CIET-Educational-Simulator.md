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

# Forced Circulation for CIET Educational Simulator in V0.10 of TUAS

Now, for forced circulation mode, we are using a pump to force fluid to flow through the reactor core.

For this, we want to manually block flow through the natural circulation loop.
<img width="1009" height="750" alt="image" src="https://github.com/user-attachments/assets/cdfe1f5a-1328-493e-a039-dcd828e8f152" />

## Blocking Flow through the Natural Circulation Loop (DHX Branch)
To block flow through the natural circulation loop, the first thing to do is click on the DHX STHE tab

<img width="1023" height="409" alt="image" src="https://github.com/user-attachments/assets/f4688519-6536-4789-b351-28ce967904eb" />

DHX STHE is short for DRACS Heat Exchanger Shell and Tube Heat Exchanger

Once there, toggle the switch to block flow here:
<img width="1310" height="526" alt="image" src="https://github.com/user-attachments/assets/0f4eb61c-0d9d-457a-8862-c6ce2d594d04" />

If done correctly, the DHX Branch Flow blocked will be true.
<img width="879" height="191" alt="image" src="https://github.com/user-attachments/assets/7d7aa4e6-562f-4ecb-a204-95b9d5e720e2" />

Go back to the main page.
<img width="879" height="191" alt="image" src="https://github.com/user-attachments/assets/2a049032-3818-47f2-b5d4-e5787cec8a62" />

## Turning on the Pump

Once at the main page, turn on the pump by shifting the slider.
The flowmeter, FM-40 will tell you the amount of fluid flowing through the pump.

<img width="1165" height="807" alt="image" src="https://github.com/user-attachments/assets/f9833529-a9c0-4509-856d-0ca38f455fc6" />

The Flowmeter (FM), FM-40 here shows a mass flowrate of approximately 0.1136 kg/s. The pump is exerting a pressure of 8000 Pascals for this loop.

<img width="1170" height="779" alt="image" src="https://github.com/user-attachments/assets/7518b01f-7693-4a20-93c5-b96f277c0f32" />

Note that the pump can also run in reverse direction.

## Reading the Flowmeter FM-40
<img width="1199" height="833" alt="image" src="https://github.com/user-attachments/assets/9d807e60-3ab8-462c-989c-0b02ce0223ec" />

The Flowmeter (FM), FM-40 here shows a mass flowrate of approximately -0.0938 kg/s. The pump is exerting a pressure of -6000 Pascals for this loop.
The negative number just means pressure in the reverse direction, not that there is literal negative pressure where we have a vacuum.

## Switching on the Heater (Simple Version)
Now, to switch on the heater, use the slider here.

<img width="1390" height="843" alt="image" src="https://github.com/user-attachments/assets/a7311f3a-9883-4f8f-bde5-3a9efd04f7ca" />

CIET had a maximum power of 10 kW when it was running. So we will slide it to 10 kW.

## Temperature Indicators in the Loop

As the loop heats up, the colours of the pipe will start to change. This gives the user a rough visual guide as to how hot the loop is.
<img width="1192" height="761" alt="image" src="https://github.com/user-attachments/assets/6d43a9ad-6b2e-43f6-b102-83ea1e361ea5" />

The temperature scale can be found on the sidebar on the right.
<img width="592" height="392" alt="image" src="https://github.com/user-attachments/assets/28a66f45-ab2d-498e-8200-0c6d47816c53" />

In addition to the colours, there will be temperatures at various points in the loop displayed.

For example, temperatures before and after the heater.

<img width="650" height="508" alt="image" src="https://github.com/user-attachments/assets/891a9b37-06f8-44f0-bf6c-e141b7dd4973" />

And temepratures before and after the Cooler. 
This cooler here is called the Coiled Tube Air Heater (CTAH), or "cheetah".

<img width="514" height="305" alt="image" src="https://github.com/user-attachments/assets/b746dc96-8b3b-41f6-9e80-e26c62e996df" />

For more detailed look at temperature graphs, one can use the tabs in order to look at them more closely.
For example, you can go to the CTAH tab.

<img width="1184" height="420" alt="image" src="https://github.com/user-attachments/assets/a32edcf6-5502-4e80-a5e1-5fa57415b37e" />

Here you can find graphs for the inlet and outlet temperature of the CTAH vs Time, and for those interested, the heat transfer coefficient 
of the CTAH vs time as well.

<img width="898" height="915" alt="image" src="https://github.com/user-attachments/assets/bffbed37-79bb-4c66-a943-b31c0a61e8f3" />

## Controlling the Cooling in the CTAH

The cooler in CIET is controlled at the backend by a simple PID controller, programmed to work in real-time.
On the user's end, the user need only manage the target outlet temperature after the cooler, and the controller does the rest.

<img width="540" height="439" alt="image" src="https://github.com/user-attachments/assets/e25aab89-c993-4eb5-b9b5-ec17db7ecd1c" />

The outlet set point is adjusted using the slider.

Let's adjust the set point to 50 degrees celsius.

<img width="536" height="383" alt="image" src="https://github.com/user-attachments/assets/a3b7e8ad-4564-4382-be54-4722d842f621" />

You will be able to see that the outlet temperature of the CTAH slowly rises.

Congratulations, you now know the basics to controlling the CIET Educational Simulator in Forced Circulation Mode.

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
# Intro
In the previous tutorial, you should have already known how to use sliders and the 
pumps and heaters in the forced circulation loop. 

You should also have learnt how to read temperatures from the graphs available. 

## Valve setup

For natural circulation mode, the CTAH Branch should be blocked, and the DHX branch should be open.
<img width="1329" height="398" alt="image" src="https://github.com/user-attachments/assets/a05da696-dff6-46cd-a244-67cef88a1ab5" />

Toggle the DHX branch flow blocking mechanism until the DHX branch flow is not blocked. (You should see the false)
<img width="889" height="333" alt="image" src="https://github.com/user-attachments/assets/f3a7e373-84e4-4627-b235-d8c369337806" />

In the same way, toggle the CTAH branch flow blocking mechanism until the CTAH flow blocked indicator is true.
<img width="927" height="462" alt="image" src="https://github.com/user-attachments/assets/95b02fd6-e222-4dad-ba8f-b97d249cf380" />

For natural circulation, the flow should proceed in this direction.

<img width="985" height="744" alt="image" src="https://github.com/user-attachments/assets/63385488-e44e-4d24-b41d-27d35f558054" />

## Turning on the heater

For natural circulation flows, there are no pumps to activate. You only need to ensure that no flow proceeds through the CTAH branch.

Turn on the heater to 10 kW to start natural circulation flow
<img width="1001" height="866" alt="image" src="https://github.com/user-attachments/assets/5b4fda55-e2c4-49da-ae5b-b313d3e1e290" />

## Monitoring mass flowrates

For mass flowrate monitoring, we use FM20 and FM60 to monitor mass flowrates for natural 
circulation in the primary loop and DRACS loop respectively.
<img width="1003" height="764" alt="image" src="https://github.com/user-attachments/assets/e1ddf2fb-85cb-4c12-bb86-9c1a16972cd7" />


## Safety Shutdown

You will notice that after some time, the heater switches off

<img width="962" height="746" alt="image" src="https://github.com/user-attachments/assets/2c5a0e82-29f0-4d0d-8e6f-3e63b7f85378" />

If you go to the heater tab, you can see roughly when it switched off:
<img width="1070" height="994" alt="image" src="https://github.com/user-attachments/assets/eb1cd591-85cc-40df-9ce9-4bba705af051" />

Why does this happen?

In CIET, if the temperature of the oil gets too high, it will start to degrade and form nasty gunk choking the system.
This may block flow, and cause temperature to rise even further. We want to avoid this and any reaction that causes a fire.

To avoid this, a killswitch was programmed in CIET that prevents the temperature from getting too high.
This killswitch shuts down the heater.
The killswitch mechanism is also replicated in the CIET Educational Simulator so that it replicates the real CIET Experiment.

Now, we want to turn on the heater. 
For natural circulation, the maximum power recommended is around 3 kW. 

Let's set the heater at 3 kW

## Fast Forwarding

Now for natural circulation, we are sometimes interested in the steady state 
natural circulation flowrates.

Steady state is where the system flowrates and temperatures do not fluctuate with time anymore.

Now for this, we can turn on the fast forward button.

<img width="949" height="866" alt="image" src="https://github.com/user-attachments/assets/1fc9f158-7f2a-4f85-8f85-f61372e269f2" />

Doing so, we can accelerate the simulation if computational resources are available.
We can see that the simulation time is bigger than the elapsed time:

<img width="931" height="890" alt="image" src="https://github.com/user-attachments/assets/15bdcd5d-1212-46c4-b32d-3cfd7a69e684" />

Elapsed time is how much actual time has passed, wheras
Simulation time measures how much time the CIET Educaitonal Simulator has progressed.

You can turn off the fast forward button again by turning off the fast forward button.

## Validation using CIET Natural Circulation Flows

In my (Theodore's) conference paper presented in Nureth-21 in Korea, Busan,

I gave a presentation detailing how the CIET Educational simulator was validated using experimental data from CIET.

<img width="553" height="406" alt="image" src="https://github.com/user-attachments/assets/04d4ec07-e192-4b36-b218-1656f7529267" />

This was based on three experimental datasets were given for various heater power settings and TCHX outlet temperature. 

At those settings, the following tables show the resulting mass flowrates the CIET Educational Simulator gave:

<img width="814" height="361" alt="image" src="https://github.com/user-attachments/assets/e829a4dc-dcb5-46c5-afb9-ee2bf607e7ab" />

<img width="873" height="377" alt="image" src="https://github.com/user-attachments/assets/da21aaa6-4943-4bf8-8f73-d82ebaffe936" />

<img width="827" height="397" alt="image" src="https://github.com/user-attachments/assets/d8cabac2-1b68-429d-bfff-287fecf31c3f" />

We can attempt to replicate some of these simulation results. 

Let's try replicating set B8 or B9 since the heater is around 3 kW.

We start by changing the heater power to 3.07 kW.
You should do it not by shifting the slider, but by typing the values straight into the box as shown:

<img width="962" height="749" alt="image" src="https://github.com/user-attachments/assets/442233b1-7388-4d30-a726-d1cd0e2b94d6" />

For experimental set B9, the TCHX outlet temperature for the CIET Educational Simulator should be around 
35 degrees celsius.

<img width="920" height="728" alt="image" src="https://github.com/user-attachments/assets/3ebe4d1a-9d80-4031-b0eb-4df81c4dce55" />

I'm going to use the fast forward button to accelerate the simulation's progress to steady state.

Go have a coffee and come back later after the simulation has settled out:
<img width="990" height="878" alt="image" src="https://github.com/user-attachments/assets/e816c1a9-676d-4543-88ab-1f0de7561c52" />

After settling out:

<img width="990" height="885" alt="image" src="https://github.com/user-attachments/assets/f8a421a2-c5ef-47d7-9836-b31af8f9ec08" />

Looks like the results match close enough!
<img width="815" height="403" alt="image" src="https://github.com/user-attachments/assets/2b8f89a5-004d-4801-9718-fb15165c72d7" />

And that's it, you know how to use the CIET Educational Simulator in fast forward mode.
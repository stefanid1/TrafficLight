# TrafficLight
This repository contains the code for a traffic light code developed in Xilinx Vivado using System Verilog. 
Here is the logic behind it:
- The green light lets cars pass
- The yellow light lets the cars know that they have to slow down
- The red light lets the cars know they have to stop, and a blue light turns on, which lets people know that they can pass
- The flash state tells the poeople that the crossing time is almost over, while the cars still have to wait at the red light
- The green comes back on and the cycle is completed

Hardware :

-traffic_light_fsm: the finite state machine which handles the logic behind it

-rom: read only memory which that stores a local parameter wich serves as the duration that a state is on

-change_detector: a synchronous circuit that compares current and previous FSM outputs, generating a 1-clock-cycle pulse whenever the traffic light changes color

-countdown_timer: an inverse timer, which receives a set value from the rom and counts until it reaches the value 0, then sends a value timer_done that changes the state of the fsm

-mux: multiplexer used to control the pedestrian blue led, switching between a solid signal and a flashing signal

In this repository I also included a screenshot of the testbench and of the schematic.

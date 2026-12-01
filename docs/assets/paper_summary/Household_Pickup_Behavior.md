# MODEL OF HOUSEHOLD TRIP CHAIN SEQUENCING IN AN EMERGENCY EVACUATION

[Click here to go back to the paper_inventory](../../paper_inventory.md)

## Summary

This paper presents an evacuation modeling framework that includes household evacuation behavior into evacuation simulations.
It does that by incorporating goal chaining into simulations, to model pickup behavior in disaster scenarios.
This paper tries to incorporating that, to bring evacuation time estimates closer to the realistic evacuation time.
Through a series of two linear integer programs, this paper provides an
expression for the household behavior in evacuation conditions. The first formulation
determines the final meeting location for the household members using more than one car. The second formulation
determines which drivers pick up each of the family members and the sequence of the
collection. Tying these linear programs to traffic simulation software allows for a more
complete evacuation simulation.

## System State

- No Formal System State, implicitly defined through inputs
- Network State
    - Travel times calculated on everyday traffic times are used as perceived travel times.
    - Perceived travel time is used as basis for the pickup point calculation.
    - every used node connection has a perceived travel time.
- Household state
    - perceived travel times
    - Vehicle fleet with seat capacity
    - Network Information: Meeting locations, start locations of vehicles, current location of members.
- Hazard State
    - Static Hazard locations, so far away, that not influencing the pickup locations


## Environments

- Traffic Simulation using DYNASMART-P
- k-shortest-path algorithm to calculate expected travel times for each node.
- During the simulation, the routing algorithm of the framework may overwrite the planned route, but not the pickup order or final destination.
- Final evacuation point is taken as a different problem and therefore static, given and not part of this study.

## Methodology

two sequential linear integer program with a dynamic traffic assignment-simulation tool (DYNASMART-P)

Simulation is done in 4 steps

**1. Calculate expected travel time to the destination using k-shortest-path algorithm**

Algorithm from DYNASMART-P is used. Not specifically mentioned what algorithm or how.

**2. Calculate a optimal meeting location with a linear Integer program for all household members with car. Goal is to minimize the maximum travel time for each member.**

- Meeting locations are parks, shopping centers...
- Problem is solved based on an evoked network (not the actual network, combination of perceive travel times and informations of actual network) specific to each household, using the perceived travel times from k-shortest-path
- Linear integer program minimizes the perceived travel time to the meeting location from every family members location
    - constraints are the maximum perceived travel time for every meeting location, only one location, maximum distance to every member and minimum distance to disaster zone
    - The meeting location determined by this is used to compute vehicle routing

**3. Second Linear Integer Program solves a vehicle routing problem.**

- vehicle routing problem is formulated as a traveling salesman problem
    - People with vehicles are salesmen, people without vehicles are customers
    - Salesman starts at home and visits every customer exactly once
    - vehicles should reach the meeting location at a similar time

$$
\min
\sum_{k,l \in C} \left|
\sum_{i,j \in N} t_{ij}x^{k}_{ij}
-
\sum_{i,j \in N} t_{ij}x^{l}_{ij} \right|
$$

* Indices for the vehicles are denoted by k and l.
* C is the set of vehicles available to household h. 
* The decision variables are $x^{k}_{ij}$ which take the value one if vehicle k uses the hyperlink connecting nodes i and j.
* $t_{ij} is the perveived travel time between nodes i and j.
* $N$ is the set of Nodes in the Graph.

- Also optimizes the amounts of vehicles in the network at the same time with a similar formulation.
- The results of this program are fed into travel simulation.

**4. Travel simulation with DYNASMART-P. Drivers may resequence en route. But The second Linear Integer Program is not rerun.**

- Not specific, just uses routing from the simulation environment. New strategy is not developed, just adjustments to the route using real time information
- Test Network is in Texas, south-central Fort Worth
- 5 Test Groups (1-2 Drivers, 1-3 Children, 1-3 Pickup locations)

## Connection to my Research

- baseline for household goal sequencing
- Give reasoning for the research in this area
- Methodology can be used in combination with the MARL for evacuation paper
- Particularly interesting is framing the problem as traveling salesman problem
- En Route Rerouting
    - only conceptually, using the logic of the simulator
    - not mentioned how rerouting functions or is triggered
    - Retriggering of Second Linear Integer program is possible, but not part of this papers scope
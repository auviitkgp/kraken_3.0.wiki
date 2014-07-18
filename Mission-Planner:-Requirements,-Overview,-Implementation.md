# Mission planner documentation

## Overview

Code must be modular. This makes changes fast and improvements understandable. The approach that we take to solve a problem must be structured and lucid. At no point, during the testing and runtime phase should the model go out of our control. This is the reason for the existence and the one of the requirements for a **mission planner.** 

The vision and IMU sensors take control of the vehicle at appropriate times, but when the switch must take place is decided by the mission planner. This is one of the many things that the mission planner performs during runtime. The mission planner acts as a top-level manager for all the low-level code (such as the different tasks, changing depth etc). An example will illustrate this concept better. 

**Eg.** As the vehicle enters the arena, from the approximately constructed pre-map, we know the approximate position of the Orange marker for the first task. The IMU stack now has control of the vehicle. As the vehicle goes close to the marker, the vision stack may have spotted the marker. This is a crucial moment. As it is not wise to allow all the code to interact with each other, at this moment the vision tack will give a pre-decided feedback to the mission planner, which will switch control from Imu to vision stack. Note that, this is the only task performed by the mission planner. It does not have any code that is related to any task. Once the control is switched, the vision stack will (try to) center the vehicle over the marker. When this is complete, the vision stack will again give feedback to he mission planner. Now the mission planner must trigger the code for the first task. 

In this manner, the mission planner is the communication interface for all the code. It also holds a unique position, in the sense that it is the only stack which has access to all the other stacks. 

## Advantages

- **Structure** A well defined and nicely modelled structure exists. 

- **Easier to debug** As all the communication goes through the mission planner, the debugging phase becomes logical and painless (instead of being confusing and frustrating, as is often the case , when debugging complex code). 

- **Standardized** Only the package kraken-msgs is used for the communication between the mission planner and other modules of code. Thus ensuring that a common standard is followed throughout.

- **Easier to understand** As well be clear once you read the implantation subsection of this document,the mission planner is implemented as a finite state machine. This is a scalable concept and can be easily understood by all members of the team using a simple state diagram. 


## Implementation

#### Implementation overview

The mission planner is implemented as a [finite state machine](http://en.wikipedia.org/wiki/Finite-state_machine). An FSM can be in one of a finite number of pre-defined states. It is implemented in Python using [Smach](http://wiki.ros.org/smach) Library alongwith ROS capabilities. 

**Note** that Smach is a library for Python and is independent of ROS.

- [ ] link to doc: action server: concept and implementation: separate document
- [ ] the states in the mission planner and the state diagram
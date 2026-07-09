# Robotics Simulink Project — Autonomous Object Sorting using a Mobile Robot

ME 598A (Introduction to Robotics) final group project: a mobile robot that autonomously locates, identifies, and sorts colored objects into designated zones within a simulated arena, built in MATLAB Simulink / Robotics Playground.

## Objective

The robot starts at the arena origin with two colored objects (red, green, or blue — one color per object, arrangement randomized across six possible initial conditions) placed at fixed positions. Using only the robot's built-in sensors, it must:

- Detect and identify each object by color
- Navigate to each object and push it into its correspondingly colored zone
- Avoid collisions with arena walls throughout
- Return to the arena origin and come to a complete stop once both objects are sorted

## Robot sensing

The robot hardware is fixed (no sensor modification or additions allowed) and provides:
- A forward-facing color object detector
- Three distance sensors
- Odometry (position/heading feedback)

## Approach

- **`ME598_ProjectLibrary-1.slx`** — Simulink library of reusable blocks/subsystems (object-seek, color-sort, wall-avoidance, return-to-origin logic).
- **`V1_Final_Project-1.slx`** — Final integrated Simulink model combining the above into the full autonomous sorting behavior.
- **`Plots.zip`** — Exported XY trajectory and orientation-vs-time plots from simulation trials.

Core algorithms implemented:
- Color-based object seek and identification
- Arena-geometry-based zone targeting
- Object-push maneuvering toward the correct color zone
- Wall-collision avoidance using distance sensor feedback
- Return-to-origin homing and stop

## Running

Open the `.slx` files in MATLAB Simulink (requires a compatible MATLAB/Simulink version with the Robotics Playground add-on). Run `V1_Final_Project-1.slx` as the main model; it references blocks from `ME598_ProjectLibrary-1.slx`.

## Tools

MATLAB, Simulink, Stateflow

# Embedded Control and Robot Learning

This repository contains two projects. Each has its own entry point and hardware requirements.

| Project | What to inspect | Status |
| --- | --- | --- |
| [Two-axis arm](rdk_two_dof_arm/) | ROS 2 node, simulated feedback, configuration and core tests | Simulation only. Hardware CAN transport is unimplemented. |
| [Cliff walking](rl-gridworld/) | SARSA and Q-learning under the same exploration settings | Standard-library Python experiment |

## Explore the arm simulation

Read the [package guide](rdk_two_dof_arm/README.md) for the simulation boundary and links to the driver interface and tests.

## Compare two learning rules

Run both commands with Python 3.9 or later. Hold the seed and exploration rate fixed, then compare the learned routes and episode returns.

~~~sh
cd rl-gridworld
python3 train.py --algorithm sarsa --episodes 3000 --epsilon 0.1 --seed 7
python3 train.py --algorithm q-learning --episodes 3000 --epsilon 0.1 --seed 7
~~~

SARSA uses the next action sampled by the current policy. Q-learning uses the best estimated next action. That distinction matters near the cliff, where exploration can turn a short route into a costly one.

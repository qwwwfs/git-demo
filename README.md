# Embedded Control and Robot Learning

This repository contains three projects. Each has its own entry point and hardware requirements.

| Project | What to inspect | Status |
| --- | --- | --- |
| [Self-balancing robot](Balance%20Car/) | STM32F103 firmware, MPU6050 measurements, Kalman pitch estimation and LQR control | Firmware and a separate desktop PID exercise |
| [Two-axis arm](rdk_two_dof_arm/) | ROS 2 node, simulated feedback, configuration and core tests | Simulation only. Hardware CAN transport is unimplemented. |
| [Cliff walking](rl-gridworld/) | SARSA and Q-learning under the same exploration settings | Standard-library Python experiment |

## Follow the balance loop

Start with the [scheduler](Balance%20Car/Core/CODE/car_app_scheduler.cpp), then follow the [state estimator](Balance%20Car/Core/CODE/car_kalman.cpp) and [LQR controller](Balance%20Car/Core/CODE/car_lqr_control.cpp). Timer flags and sensor interrupts schedule the firmware. The [PID example](Balance%20Car/examples/pid_basics/) runs a first-order plant on a computer, independently of the firmware.

Run the desktop tests from the repository root with CMake and a C++ compiler.

~~~sh
cmake -S "Balance Car/examples/pid_basics" -B build/pid-basics
cmake --build build/pid-basics
ctest --test-dir build/pid-basics --output-on-failure
~~~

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

See the [third-party notices](Balance%20Car/THIRD_PARTY_NOTICES.md) for the embedded project.

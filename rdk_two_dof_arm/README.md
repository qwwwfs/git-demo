# Two-Axis Arm Simulation for ROS 2

This Python package separates the arm logic from ROS 2 integration. The node uses simulated feedback. The CAN interface is a placeholder, and changing a parameter cannot enable physical motion.

## Reading order

1. Compare [core.py](rdk_arm/core.py) with [test_core.py](tests/test_core.py) to see what the core tests cover.
2. Inspect [arm_node.py](rdk_arm/arm_node.py) alongside the [launch file](launch/arm.launch.py) and [configuration](config/arm.yaml).
3. Review the [driver interface](rdk_arm/can_driver.py) and the [hardware checklist](docs/hardware.md) before evaluating the remaining integration work.

## Verification boundary

The core tests cover software behavior. They cannot validate hardware feedback, actuator limits or a physical stop. No specific RDK board, CAN adapter or motor driver is certified by this example.

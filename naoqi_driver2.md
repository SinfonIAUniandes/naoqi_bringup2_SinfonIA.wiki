# `naoqi_driver2`

The `naoqi_driver2` package is the core ROS 2 driver that establishes the bridge between the ROS ecosystem and the robot's native NAOqi OS. It is responsible for publishing sensor data, subscribing to command topics, and exposing essential robot functionalities as ROS services.

This bringup uses a slightly modified version of the official `ros-naoqi` driver to ensure full compatibility with the `naoqi_utilities` nodes and the overall architecture of the `naoqi_bringup2_sinfonIA` system.

## Official Documentation

For a complete and detailed overview of the original `naoqi_driver2`, including its architecture, topics, services, and parameters, please refer to the official documentation:

-   **Official ROS Wiki Page:** [https://docs.ros.org/en/humble/p/naoqi_driver/](https://docs.ros.org/en/humble/p/naoqi_driver/)
-   **Official GitHub Repository:** [https://github.com/ros-naoqi/naoqi_driver2](https://github.com/ros-naoqi/naoqi_driver2)

## Forked Repository for This Bringup

The version used in this project can be found at the following repository. The modifications are minor and primarily focused on ensuring seamless integration.

-   **SinfonIA Fork:** [https://github.com/SinfonIAUniandes/naoqi_driver2_sinfonIA](https://github.com/SinfonIAUniandes/naoqi_driver2_sinfonIA)
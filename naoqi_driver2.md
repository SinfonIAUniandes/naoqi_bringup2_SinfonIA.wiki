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

## Published Topics

The driver publishes a wide range of sensor data and robot state information.

| Topic | Message Type | Description |
| :--- | :--- | :--- |
| `/diagnostics` | `diagnostic_msgs/msg/DiagnosticArray` | General robot diagnostics. |
| `/joint_states` | `sensor_msgs/msg/JointState` | Publishes the current angle, velocity, and effort for all joints. |
| `/odom` | `nav_msgs/msg/Odometry` | Odometry data from the robot's motion. |
| `/robot_description` | `std_msgs/msg/String` | The URDF model of the robot. |
| `/sonar` | `sensor_msgs/msg/Range` | Sonar sensor data (e.g., for Pepper). |
| `/tf` | `tf2_msgs/msg/TFMessage` | Transformations between different robot coordinate frames. |
| `/camera/camera_info` | `sensor_msgs/msg/CameraInfo` | Camera calibration and metadata. |
| `/camera/image_raw` | `sensor_msgs/msg/Image` | Raw image stream from the robot's camera. |
| `/bumper` | `naoqi_bridge_msgs/msg/Bumper` | Bumper press/release events. |
| `/hand_touch` | `naoqi_bridge_msgs/msg/HandTouch` | Hand tactile sensor events. |
| `/head_touch` | `naoqi_bridge_msgs/msg/HeadTouch` | Head tactile sensor events. |
| `/info` | `naoqi_bridge_msgs/msg/RobotInfo` | General robot information (name, type, version). |
| `/word_recognized` | `naoqi_bridge_msgs/msg/WordRecognized` | Words recognized by the speech recognition engine. |

## Subscribed Topics

The driver subscribes to topics to receive commands for the robot.

| Topic | Message Type | Description |
| :--- | :--- | :--- |
| `/cmd_vel` | `geometry_msgs/msg/Twist` | Commands the robot's base movement (velocity). |
| `/joint_angles` | `naoqi_bridge_msgs/msg/JointAngleTrajectory` | Commands a trajectory of joint angles. |
| `/speech` | `std_msgs/msg/String` | Sends text to the robot's text-to-speech engine. |
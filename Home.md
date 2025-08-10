# Welcome to the naoqi_bringup2_SinfonIA Wiki!

This project provides a complete, feature-rich ROS 2 interface for SoftBank Robotics' NAO and Pepper robots. The `naoqi_bringup2_sinfonIA` package is a metapackage that serves as a top-level entry point, launching and configuring all the necessary nodes to control and interact with the robot in a structured and reliable way.

## Architecture

The system is designed in two main layers:

1.  **Core Driver**: At the base is `naoqi_driver`, which provides the fundamental bridge between the ROS 2 ecosystem and the robot's native NAOqi OS.
2.  **Utility Nodes**: On top of the driver, a collection of `naoqi_utilities` nodes provide a simplified, high-level API for specific robot functionalities like manipulation, speech, and navigation.

This layered approach separates low-level hardware communication from high-level application logic, making it easier to develop and manage robotic applications.

## Repositories (`sinfonia.repos`)

The entire workspace is composed of several Git repositories, which are managed by the `sinfonia.repos` file. This allows you to clone all the required packages with a single command. The key repositories are:

| Repository | Description |
| :--- | :--- |
| **Core Components** | |
| `naoqi_driver2_sinfonIA` | A fork of the official `ros-naoqi` driver, modified for compatibility. |
| `naoqi_libqi` / `naoqi_libqicore` | Core C++ libraries from SoftBank Robotics required by the driver. |
| **Message Definitions** | |
| `naoqi_bridge_msgs` | Standard ROS 2 messages and actions for the `naoqi_driver`. |
| `naoqi_utilities_msgs` | Custom ROS 2 messages and services for the high-level utility nodes. |
| **Utility Nodes** | |
| `naoqi_manipulation` | Manages posture, stiffness, and animations. |
| `naoqi_miscellaneous` | Manages autonomous life, blinking, and battery monitoring. |
| `naoqi_navigation` | Handles robot base movement and exploration. |
| `naoqi_perception` | Controls pointing and tracking functionalities. |
| `naoqi_speech` | Manages TTS, speech recognition, and audio playback. |
| **Bringup Package** | |
| `naoqi_bringup2_sinfonIA` | This metapackage, which contains the main launch file. |

## Core Components Documentation

For detailed information on the specific packages, please see the following pages:

*   **`naoqi_driver2`**: Learn about the core bridge to the NAOqi OS, its topics, and services.
    *   [**`naoqi_driver2` Documentation**](naoqi_driver2.md)

*   **`naoqi_utilities` Nodes**: Get the full API reference for all the high-level utility nodes that provide simplified control over the robot.
    *   [**`naoqi_utilities` Nodes Documentation**](naoqi_utilities-nodes.md)

## Usage

The primary way to run the system is by using the main launch file, which starts all nodes and runs a safe startup sequence.

```bash
ros2 launch naoqi_bringup2_sinfonIA naoqi_full_bringup.launch.py nao_ip:=<your_robot_ip>
```

This command will:
1.  Launch the `naoqi_driver` and all `naoqi_utilities` nodes.
2.  Enable autonomous blinking.
3.  Disable the robot's autonomous life and basic awareness to give full control to ROS.
4.  Command the robot to a standing posture.
5.  Stop any active trackers.

After the sequence, the robot is ready to receive commands via the documented ROS 2 topics
# Welcome to the naoqi_bringup2_SinfonIA Wiki!

This project provides a complete, feature-rich ROS 2 interface for SoftBank Robotics' **NAO** and **Pepper** robots. The `naoqi_bringup2_sinfonIA` package is a metapackage that serves as the top-level entry point, launching and configuring all required nodes to control and interact with the robot in a structured, modular, and reliable manner.

---

## Architecture

The system is designed with a layered architecture:

```
                      +-------------------------------------------------------------+
                      |                 Application / User Layer                    |
                      |          (ROS 2 Topics, Services, Actions & Demo)           |
                      +-------------------------------------------------------------+
                                                     |
                      +-------------------------------------------------------------+
                      |             High-Level Utility Nodes Layer                  |
                      |                                                             |
                      |  * naoqi_manipulation   * naoqi_miscellaneous               |
                      |  * naoqi_navigation     * naoqi_perception                  |
                      |  * naoqi_speech         * naoqi_interface (Pepper Tablet)   |
                      +-------------------------------------------------------------+
                                                     |
                      +-------------------------------------------------------------+
                      |                  Core Driver & Bridge Layer                 |
                      |                                                             |
                      |  * naoqi_driver2 (Low-latency streams, converters, command) |
                      |  * naoqi_libqi / naoqi_libqicore (Qi communication)         |
                      |  * audio_common (Standard ROS 2 audio streaming & play)     |
                      |  * web_video_server (Pepper tablet ROS image streaming)     |
                      +-------------------------------------------------------------+
                                                     |
                      +-------------------------------------------------------------+
                      |                       Robot Hardware                        |
                      |            NAOqi OS (NAO / Pepper, Port 9559)               |
                      +-------------------------------------------------------------+
```

1. **Core Driver & Audio Bridge (`naoqi_driver2` & `audio_common`)**: 
   Provides the fundamental bridge between the ROS 2 ecosystem and the robot's native NAOqi OS. It handles sensor streaming (cameras, sonar, laser, joint states, IMU, odometry, diagnostics), microphone audio publishing via `audio_common_msgs`, command subscriptions (`cmd_vel`, `joint_trajectory`, `speech`, `goal_pose`), and standard speech recognition action servers (`listen`). Driver runtime configuration and converter behaviors are managed dynamically via YAML configuration files (`config/naoqi_driver_nao.yaml` and `config/naoqi_driver_pepper.yaml`).

2. **High-Level Utility Nodes (`naoqi_utilities`)**:
   Built on top of the driver and NAOqi APIs, these nodes expose specialized, clean ROS 2 services and topics for high-level robot capabilities:
   * **`naoqi_manipulation`**: Robot postures (`Stand`, `Sit`, `Rest`), stiffness control, hand opening/closing, breathing animations, arm locomotion coordination, and safety reflexes.
   * **`naoqi_miscellaneous`**: Autonomous Life, Basic Awareness, Autonomous Blinking, battery percentage monitoring, and RGB LED color control.
   * **`naoqi_navigation`**: Relative motion (`move_to`), map-based navigation (`navigate_to`), and SLAM exploration (`start_exploring` / `stop_exploring`).
   * **`naoqi_perception`**: Effector pointing (`point_at`) and ALTracker modes (head tracking, body movement tracking, body rotation tracking).
   * **`naoqi_speech`**: Text-to-speech (`say`), speech interruption (`shut_up`), speech recognition configuration, volume control, local audio file playback, and web audio streaming.
   * **`naoqi_interface`**: Pepper tablet display (images, web views, video streams, ROS topic video streaming via `web_video_server`), word-by-word streaming text, interactive tablet input collection (`text`, `bool`, `list`), photo capture, and App Launcher integration.

3. **Metapackage Orchestration (`naoqi_bringup2_sinfonIA`)**:
   Provides master launch files with event-driven startup sequences, configuration presets, and an interactive capabilities demo tool.

---

## Repositories (`sinfonia.repos`)

The workspace is composed of several Git repositories managed via `sinfonia.repos`. You can clone all dependencies using `vcs import`:

| Repository | Source URL | Branch | Description |
| :--- | :--- | :--- | :--- |
| **Core Components** | | | |
| `naoqi_driver2` | [naoqi_driver2_sinfonIA](https://github.com/SinfonIAUniandes/naoqi_driver2_sinfonIA.git) | `main` | ROS 2 driver bridge between NAOqi OS and ROS 2. |
| `naoqi_libqi` | [libqi](https://github.com/ros-naoqi/libqi.git) | `ros2` | SoftBank Robotics core C++ communication library. |
| `naoqi_libqicore` | [libqicore](https://github.com/ros-naoqi/libqicore.git) | `ros2` | SoftBank Robotics core Qi service framework. |
| `audio_common` | [audio_common](https://github.com/ros-drivers/audio_common.git) | `ros2` | Standard ROS 2 audio streaming and capture/playback packages. |
| **Message Definitions** | | | |
| `naoqi_bridge_msgs` | [naoqi_bridge_msgs2](https://github.com/ros-naoqi/naoqi_bridge_msgs2.git) | `main` | Standard ROS 2 messages, actions, and services for the driver. |
| `naoqi_utilities_msgs` | [naoqi_utilities_msgs](https://github.com/SinfonIAUniandes/naoqi_utilities_msgs.git) | `main` | Custom ROS 2 messages and services for the utility nodes. |
| **Utility Nodes** | | | |
| `naoqi_manipulation` | [naoqi_manipulation](https://github.com/SinfonIAUniandes/naoqi_manipulation.git) | `main` | Posture, stiffness, hands, breathing, and animation control. |
| `naoqi_miscellaneous` | [naoqi_miscellaneous](https://github.com/SinfonIAUniandes/naoqi_miscellaneous.git) | `main` | Autonomous life, awareness, blinking, battery, and LED control. |
| `naoqi_navigation` | [naoqi_navigation](https://github.com/SinfonIAUniandes/naoqi_navigation.git) | `main` | Relative movement, map navigation, and SLAM exploration. |
| `naoqi_perception` | [naoqi_perception](https://github.com/SinfonIAUniandes/naoqi_perception.git) | `main` | Pointing and face/target tracking behaviors. |
| `naoqi_speech` | [naoqi_speech](https://github.com/SinfonIAUniandes/naoqi_speech.git) | `main` | TTS, speech recognition setup, volume, and audio playback. |
| `naoqi_interface` | [naoqi_interface](https://github.com/SinfonIAUniandes/naoqi_interface.git) | `main` | Pepper tablet control, web views, input forms, and camera snapshot. |
| **Bringup Metapackage** | | | |
| `naoqi_bringup2_sinfonIA` | [naoqi_bringup2_SinfonIA](https://github.com/SinfonIAUniandes/naoqi_bringup2_SinfonIA.git) | `main` | Top-level launch files, YAML configurations, and capabilities demo. |

---

## Detailed Component Documentation

For in-depth references, available topics, service definitions, and examples, visit the subpages:

* **[[naoqi_driver2]]**: Complete guide to the core ROS 2 driver, YAML converter configuration, sensor topics (cameras, audio, joint states, sonar, laser, IMU, odom), subscribed command topics, action servers, and microphone recording.
* **[[naoqi_utilities nodes]]**: Full API reference for all high-level utility nodes (`naoqi_manipulation`, `naoqi_miscellaneous`, `naoqi_navigation`, `naoqi_perception`, `naoqi_speech`, and `naoqi_interface`).

---

## Installation & Setup

### 1. Prerequisites & System Dependencies

Install `vcs-tool` and required ROS 2 helper plugins (adjust for your ROS 2 distro, e.g., `humble`, `iron`, `jazzy`):

```bash
sudo apt-get update && sudo apt-get install -y python3-vcstool
sudo apt-get install -y ros-${ROS_DISTRO}-image-transport-plugins ros-${ROS_DISTRO}-web-video-server
```

### 2. Create Workspace and Import Sources

```bash
mkdir -p ~/ros2_naoqi_ws/src
cd ~/ros2_naoqi_ws
wget https://raw.githubusercontent.com/SinfonIAUniandes/naoqi_bringup2_SinfonIA/refs/heads/main/sinfonia.repos
cd src
vcs import < ../sinfonia.repos
```

### 3. Install ROS and Python Dependencies

```bash
cd ~/ros2_naoqi_ws
rosdep install --from-paths src --ignore-src -r -y
pip install -r src/naoqi_bringup2_sinfonIA/requirements.txt
```

### 4. Build and Source

```bash
cd ~/ros2_naoqi_ws
colcon build --symlink-install
source install/setup.bash
```

> **Note on 3D Meshes**: If building 3D mesh packages (`nao_meshes2` / `pepper_meshes2`), you can accept licenses non-interactively:
> ```bash
> I_AGREE_TO_NAO_MESHES_LICENSE=1 I_AGREE_TO_PEPPER_MESHES_LICENSE=1 colcon build --symlink-install
> ```

---

## Usage

### 1. Master Launch Files

The bringup metapackage provides distinct master launch files tailored to each robot model:

#### For NAO Robot:
```bash
ros2 launch naoqi_bringup2_sinfonIA naoqi_full_bringup.launch.py nao_ip:=<your_robot_ip>
```

#### For Pepper Robot:
```bash
ros2 launch naoqi_bringup2_sinfonIA naoqi_pepper_bringup.launch.py nao_ip:=<your_robot_ip>
```

### 2. Common Launch Arguments

| Argument | Default | Description |
| :--- | :--- | :--- |
| `nao_ip` | `127.0.0.1` | Robot IP address on your network. |
| `nao_port` | `9559` | Robot NAOqi port. |
| `namespace` | `"nao"` or `"pepper"` (from YAML) | ROS 2 namespace applied to all robot nodes, topics, and services. |
| `driver_params_file` | `config/naoqi_driver_<robot>.yaml` | Path to custom YAML driver converter parameter file. |
| `launch_video_server` | `true` *(Pepper only)* | Launches `web_video_server` for streaming ROS camera topics to the tablet. |
| `driver_cmd_vel_topic` | `cmd_vel` | Remapped command velocity topic name. |
| `driver_joint_trajectory_topic` | `joint_trajectory` | Remapped joint trajectory command topic name. |
| `driver_goal_pose_topic` | `goal_pose` | Remapped 2D goal pose command topic name. |
| `driver_speech_topic` | `speech` | Remapped speech text topic name. |

Example with custom parameters:
```bash
ros2 launch naoqi_bringup2_sinfonIA naoqi_pepper_bringup.launch.py \
    nao_ip:=192.168.1.105 \
    nao_port:=9559 \
    namespace:=pepper_robot \
    driver_cmd_vel_topic:=mobile_base/cmd_vel
```

---

## Automated Startup Sequence

Upon launch, the bringup executes a safe, event-driven startup sequence to ensure nodes are synchronized and the robot is placed in an operational state:

```
[Start Nodes] ---> [Enable Blinking] ---> [Disable Autonomous Life] ---> [Go to Stand Posture]
                                                                                |
                                                                                v
[Ready for Commands] <--- [Stop Trackers] <--- [Disable Basic Awareness] <------+
        |
        +---> (Pepper Only) ---> [Stop App Launcher] ---> [Show Initial Tablet Image]
```

1. **Node Initialization**: Launches `naoqi_driver` and all utility nodes (`manipulation`, `miscellaneous`, `navigation`, `perception`, `speech`, and `interface` for Pepper).
2. **Autonomous Blinking**: Enabled via `/toggle_blinking` for natural visual appearance.
3. **Autonomous Life Disabled**: Disabled via `/set_autonomous_state` to prevent conflicting background behaviors and grant full control to ROS.
4. **Stand Posture**: Commands the robot to the default `Stand` posture via `/go_to_posture`.
5. **Basic Awareness Disabled**: Disabled via `/toggle_awareness` to prevent unrequested head turns.
6. **Trackers Stopped**: Stops active trackers via `/set_tracker_mode` mode `"stop"`.
7. **(Pepper Only) Tablet Initialization**: Stops existing `AppLauncher` instances and displays the SinfonIA splash image on the tablet.

---

## Recording Microphone Audio

The driver streams raw audio over ROS 2 using standard `audio_common_msgs` on `/mic` (raw audio), `/mic_stamped` (timestamped audio), and `/mic_info` (format metadata).

The default audio configuration is **16 kHz mono, 16-bit signed little-endian (`S16LE`)**. You can capture and record the robot microphone directly to a `.wav` file using `audio_play`:

```bash
ros2 run audio_play audio_play_node --ros-args \
    -r audio:=/mic \
    -p dst:="$PWD/nao_recording.wav" \
    -p format:=wave \
    -p channels:=1 \
    -p sample_rate:=16000 \
    -p depth:=16 \
    -p sample_format:=S16LE
```

---

## Interactive Capabilities Demo

The package includes a comprehensive capability demonstration node (`naoqi_capabilities_demo.py`) that tests all robot subsystems interactively or non-interactively.

```bash
ros2 run naoqi_bringup2_sinfonIA naoqi_capabilities_demo.py --ros-args \
    -p robot_namespace:=nao
```

### Demo Features & Controls

* **Interactive Menus**: Select specific test actions for each capability or skip sections using `s`.
* **Execution Navigation**:
  * `Enter` / `n`: Proceed to next step / section.
  * `b`: Return to previous step / section.
  * `q`: Quit the demo safely.
* **Safe Motion**: Motion commands (`cmd_vel`) are held until `Enter` is pressed, immediately sending a stop command (`0, 0, 0`).

### Demo Parameters

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `robot_namespace` | `string` | `"nao"` | ROS namespace of the target robot. |
| `interactive_demo` | `bool` | `true` | When `false`, runs unattended smoke testing using default choices. |
| `step_pause_sec` | `float` | `2.0` | Pause duration between individual capability steps. |
| `section_pause_sec` | `float` | `4.0` | Pause duration between capability sections. |
| `service_timeout_sec` | `float` | `2.0` | Timeout when probing ROS 2 services. |
| `call_tablet_services` | `bool` | `false` | Enable Pepper tablet tests (requires Pepper robot). |
| `call_sound_playback` | `bool` | `false` | Enable local audio file playback tests. |
| `call_exploration_services`| `bool` | `false` | Enable autonomous exploration service tests. |
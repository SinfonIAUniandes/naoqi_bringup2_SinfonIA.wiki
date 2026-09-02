# `naoqi_driver2`

The `naoqi_driver2` package is the core ROS 2 driver that establishes the low-latency bridge between the ROS 2 ecosystem and the robot's native NAOqi OS (NAOqi C++ SDK via `libqi` and `libqicore`). It publishes sensor data (cameras, joint states, IMU, odometry, sonar, laser, tactile sensors, microphone audio), subscribes to command topics (`cmd_vel`, `joint_trajectory`, `speech`, `goal_pose`), and provides core services and action servers (`listen`).

This bringup uses a specialized fork maintained by SinfonIA to support ROS 2 distributions (Humble/Iron/Jazzy/Rolling), dynamic YAML configuration parameters, standard `audio_common_msgs` streaming, and seamless integration with `naoqi_utilities` nodes.

---

## Repositories & References

* **SinfonIA Driver Fork:** [https://github.com/SinfonIAUniandes/naoqi_driver2_sinfonIA](https://github.com/SinfonIAUniandes/naoqi_driver2_sinfonIA)
* **Official ROS Wiki Reference:** [https://docs.ros.org/en/humble/p/naoqi_driver/](https://docs.ros.org/en/humble/p/naoqi_driver/)
* **Official Upstream Repository:** [https://github.com/ros-naoqi/naoqi_driver2](https://github.com/ros-naoqi/naoqi_driver2)

---

## Driver Configuration & Converter Architecture

The driver architecture uses modular **converters** that extract data from NAOqi memory/services and publish them as standard ROS 2 messages. 

Configuration is managed at runtime via YAML files located in `config/`:
* `config/naoqi_driver_nao.yaml` (NAO robot configuration)
* `config/naoqi_driver_pepper.yaml` (Pepper robot configuration)

These files configure:
1. **Connection defaults**: `nao_ip`, `nao_port`, `user`, `password`, `network_interface`, `qi_listen_url`.
2. **Boot presets**: References `boot_config_NAO.json` or `boot_config_PEPPER.json`.
3. **Converter overrides**: Enables/disables individual converters, sets publishing frequencies, resolutions, and topic names without recompiling.
4. **Command topic remaps**: Configures topic names for `cmd_vel`, `joint_trajectory`, `goal_pose`, and `speech`.

---

## Published Topics & Converters

The driver exposes a comprehensive set of sensor streams and state topics:

| Topic Name | Message Type | Description | Default Enabled |
| :--- | :--- | :--- | :--- |
| **Robot State & Diagnostics** | | | |
| `joint_states` | `sensor_msgs/msg/JointState` | Joint angles, velocities, and effort (at 5 Hz by default). | Yes |
| `odom` | `nav_msgs/msg/Odometry` | Odometry data from robot wheel/leg motion (15 Hz). | Yes |
| `tf` | `tf2_msgs/msg/TFMessage` | Transformations between robot frames. | Yes |
| `robot_description` | `std_msgs/msg/String` | URDF model string of the robot. | Yes |
| `info` | `naoqi_bridge_msgs/msg/RobotInfo` | Robot hardware information (model, version, IP). | Yes |
| `/diagnostics` | `diagnostic_msgs/msg/DiagnosticArray` | Diagnostics from robot hardware modules. | Configurable |
| `/rosout` | `rcl_interfaces/msg/Log` | NAOqi system logs converted to ROS 2 log events. | Configurable |
| **Vision & Cameras** | | | |
| `camera/front/image_raw` | `sensor_msgs/msg/Image` | Front/top camera raw image stream (10–15 FPS). | Yes |
| `camera/front/camera_info` | `sensor_msgs/msg/CameraInfo` | Front camera calibration metadata. | Yes |
| `camera/bottom/image_raw` | `sensor_msgs/msg/Image` | Bottom camera raw image stream. | Yes |
| `camera/bottom/camera_info`| `sensor_msgs/msg/CameraInfo` | Bottom camera calibration metadata. | Yes |
| `camera/depth/image_raw` | `sensor_msgs/msg/Image` | 3D depth camera image (Pepper / 3D NAO). | Pepper default |
| `camera/stereo/image_raw`| `sensor_msgs/msg/Image` | Stereo camera image stream. | Configurable |
| `camera/ir/image_raw` | `sensor_msgs/msg/Image` | Infrared camera stream. | Configurable |
| **Range & Perception** | | | |
| `sonar/front`, `sonar/back` | `sensor_msgs/msg/Range` | Sonar distance measurements. | Yes |
| `sonar/left`, `sonar/right` | `sensor_msgs/msg/Range` | Sonar distance measurements. | Yes |
| `laser` | `sensor_msgs/msg/LaserScan` | Base laser scan data (Pepper only). | Pepper default |
| `imu/torso`, `imu/base` | `sensor_msgs/msg/Imu` | Inertial measurement units data. | Configurable |
| **Audio Streams** | | | |
| `mic` | `audio_common_msgs/msg/AudioData` | Raw microphone audio stream (16 kHz mono S16LE). | Yes |
| `mic_stamped` | `audio_common_msgs/msg/AudioDataStamped` | Stamped audio stream for synchronization. | Yes |
| `mic_info` | `audio_common_msgs/msg/AudioInfo` | Audio stream format metadata (channels, rate, depth).| Yes |
| **Tactile & Events** | | | |
| `bumper` | `naoqi_bridge_msgs/msg/Bumper` | Foot/base bumper press events. | Configurable |
| `hand_touch` | `naoqi_bridge_msgs/msg/HandTouch` | Hand capacitive touch sensors. | Configurable |
| `head_touch` | `naoqi_bridge_msgs/msg/HeadTouch` | Head tactile sensors (front, middle, rear). | Configurable |

---

## Subscribed Topics (Command Inputs)

The driver listens to command topics to control robot movement, joints, and basic speech:

| Topic Name | Message Type | Description |
| :--- | :--- | :--- |
| `cmd_vel` | `geometry_msgs/msg/Twist` | Commands base movement (linear and angular velocity). |
| `joint_trajectory` | `trajectory_msgs/msg/JointTrajectory` | Trajectory commands for robot joints. |
| `joint_angles` | `naoqi_bridge_msgs/msg/JointAnglesWithSpeed` | Direct joint angle positioning with speed factor. |
| `goal_pose` | `geometry_msgs/msg/PoseStamped` | Base goal pose command in local coordinate frame. |
| `speech` | `std_msgs/msg/String` | Direct string sent to NAOqi text-to-speech engine. |

---

## Services & Actions

### Services
* **`get_robot_config`** (`naoqi_bridge_msgs/srv/GetRobotInfo`): Retrieves detailed NAOqi system configuration.
* **`set_language`** (`naoqi_bridge_msgs/srv/SetString`): Sets the active language for speech synthesis and recognition.
* **`get_language`** (`naoqi_bridge_msgs/srv/GetString`): Queries the active language on the robot.

### Actions
* **`/listen`** (`naoqi_bridge_msgs/action/Listen`): Action server for speech recognition. Takes a list of expected words and language, and returns the recognized word.

---

## Microphone Audio Capture & Recording

The driver uses `audio_common` to capture microphone data directly from NAOqi's `ALAudioDevice`.

### Audio Parameters in YAML:
```yaml
converters.audio.enabled: true
converters.audio.frequency: 1
converters.audio.topic: mic
converters.audio.stamped_topic: mic_stamped
converters.audio.info_topic: mic_info
converters.audio.sample_rate: 16000
converters.audio.channel_config: 3  # AL::ALLCHANNELS or front/mono
converters.audio.channels: 1
converters.audio.sample_format: S16LE
converters.audio.bitrate: 256000
converters.audio.coding_format: wave
```

### Recording to a `.wav` file:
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

## Usage Examples

### 1. Send Base Velocity (`cmd_vel`)
```bash
ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.2, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"
```
*To stop base motion:*
```bash
ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"
```

### 2. Move Head Joints (`joint_trajectory`)
```bash
ros2 topic pub --once /joint_trajectory trajectory_msgs/msg/JointTrajectory "{
  joint_names: ['HeadYaw', 'HeadPitch'],
  points: [{positions: [0.3, 0.1], velocities: [0.1, 0.1], time_from_start: {sec: 1, nanosec: 0}}]
}"
```

### 3. Speak Text (`speech`)
```bash
ros2 topic pub --once /speech std_msgs/msg/String "{data: 'Hello from ROS 2 driver'}"
```

### 4. Listen for Speech (`listen` action)
```bash
ros2 action send_goal /listen naoqi_bridge_msgs/action/Listen "{expected: ['hello', 'robot'], language: 'en'}"
```
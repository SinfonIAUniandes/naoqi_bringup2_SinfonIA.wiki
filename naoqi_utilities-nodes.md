# `naoqi_utilities` Nodes

The `naoqi_utilities` is a suite of ROS 2 nodes that expose high-level capabilities of SoftBank Robotics' **NAO** and **Pepper** robots (running NAOqi OS) to the ROS 2 ecosystem. Each node encapsulates a specific functional domain (manipulation, miscellaneous controls, navigation, perception, speech, and tablet interface), wrapping NAOqi C++ / Python SDK calls (`qi.Session`) into standard and custom ROS 2 services, topics, and actions.

These nodes are launched as part of the `naoqi_bringup2_sinfonIA` master launch files (`naoqi_full_bringup.launch.py` and `naoqi_pepper_bringup.launch.py`). They support ROS 2 namespaces (e.g., `/nao/...` or `/pepper/...`) and include automatic reconnection handling if the robot session drops.

Each node can also be run independently by providing the robot IP and port:
```bash
ros2 run <package_name> <node_executable> --ros-args -p ip:=<robot_ip> -p port:=<robot_port>
```

---

## 1. `naoqi_manipulation`

Manages physical posture, joint stiffness, hand grasping, breathing motions, arm movement coordination during locomotion, and motion safety reflexes. It interfaces with NAOqi's `ALMotion`, `ALRobotPosture`, and `ALBehaviorManager`.

* **Executable:** `naoqi_manipulation_node`
* **Default Namespace:** `/naoqi_manipulation_node/` (or `/<robot_namespace>/`)

### Services

| Service Name | Service Type | Description |
| :--- | :--- | :--- |
| `~/go_to_posture` | `naoqi_utilities_msgs/srv/GoToPosture` | Commands the robot to assume a predefined posture (`Stand`, `Rest`, `Sit`, `SitRelax`, `LyingBack`, `LyingBelly`). |
| `~/set_stiffnesses` | `naoqi_utilities_msgs/srv/SetStiffnesses` | Sets stiffness (0.0 to 1.0) for individual joints or joint groups (e.g. `Head`, `Body`, `LArm`, `RArm`). |
| `~/toggle_smart_stiffness` | `std_srvs/srv/SetBool` | Enables or disables Smart Stiffness (automatic power reduction when idle). |
| `~/set_open_close_hand` | `naoqi_utilities_msgs/srv/SetOpenCloseHand` | Opens (`state: true`) or closes (`state: false`) a hand (`"LHand"` or `"RHand"`). |
| `~/toggle_breathing` | `naoqi_utilities_msgs/srv/SetBreathing` | Enables or disables subtle idle breathing movements for a joint group (`"Body"`, `"Arms"`, `"Head"`, `"Legs"`). |
| `~/set_move_arms_enabled` | `naoqi_utilities_msgs/srv/SetMoveArmsEnabled` | Enables or disables natural arm swing during walking/navigation (`left_arm_enabled`, `right_arm_enabled`). |
| `~/set_tangential_security_distance` | `naoqi_utilities_msgs/srv/SetSecurityDistance` | Sets the tangential security distance (meters) for motion safety reflexes. |
| `~/set_orthogonal_security_distance` | `naoqi_utilities_msgs/srv/SetSecurityDistance` | Sets the orthogonal security distance (meters) for motion safety reflexes. |
| `~/toggle_arms_collision_protection` | `std_srvs/srv/SetBool` | Enables or disables collision detection/protection for the arms. |
| `~/enable_default_security` | `std_srvs/srv/Trigger` | Resets security distances (0.4 m orthogonal, 0.1 m tangential) and enables arm collision protection. |
| `~/play_animation` | `naoqi_utilities_msgs/srv/PlayAnimation` | Runs an installed behavior from the `animations/` family (e.g., `Stand/Gestures/Hey_1`). |

### CLI Usage Examples

```bash
# Stand posture
ros2 service call /naoqi_manipulation_node/go_to_posture naoqi_utilities_msgs/srv/GoToPosture "{posture_name: 'Stand'}"

# Sit posture
ros2 service call /naoqi_manipulation_node/go_to_posture naoqi_utilities_msgs/srv/GoToPosture "{posture_name: 'Sit'}"

# Open left hand
ros2 service call /naoqi_manipulation_node/set_open_close_hand naoqi_utilities_msgs/srv/SetOpenCloseHand "{hand: 'LHand', state: true}"

# Set Head joint stiffness to 0.5
ros2 service call /naoqi_manipulation_node/set_stiffnesses naoqi_utilities_msgs/srv/SetStiffnesses "{joint_names: ['HeadYaw', 'HeadPitch'], stiffnesses: [0.5, 0.5]}"

# Play a greeting gesture animation
ros2 service call /naoqi_manipulation_node/play_animation naoqi_utilities_msgs/srv/PlayAnimation "{animation_name: 'Stand/Gestures/Hey_1'}"
```

---

## 2. `naoqi_miscellaneous`

Controls robot-wide autonomous behaviors (Autonomous Life, Basic Awareness, Autonomous Blinking), periodic battery monitoring, and RGB LED color transitions. It interfaces with `ALAutonomousLife`, `ALBasicAwareness`, `ALAutonomousBlinking`, `ALBattery`, and `ALLeds`.

* **Executable:** `naoqi_miscellaneous_node`
* **Default Namespace:** `/naoqi_miscellaneous_node/` (or `/<robot_namespace>/`)

### Services

| Service Name | Service Type | Description |
| :--- | :--- | :--- |
| `~/set_autonomous_state` | `std_srvs/srv/SetBool` | Enables (`true` -> interactive) or disables (`false` -> disabled) Autonomous Life mode. |
| `~/toggle_awareness` | `std_srvs/srv/SetBool` | Enables or disables Basic Awareness (head tracking in response to environmental stimuli). |
| `~/toggle_blinking` | `std_srvs/srv/SetBool` | Enables or disables autonomous eye LED blinking. |

### Published Topics

| Topic Name | Message Type | Description |
| :--- | :--- | :--- |
| `~/battery_percentage` | `std_msgs/msg/Float32` | Robot battery charge percentage (published every 5.0 seconds). |

### Subscribed Topics

| Topic Name | Message Type | Description |
| :--- | :--- | :--- |
| `~/set_leds` | `naoqi_utilities_msgs/msg/LedParameters` | Sets LED color (`red`, `green`, `blue` from 0–255) and fade `duration` (seconds) for a target LED or LED group. |

### LED Groups Reference

| Target Group (`name`) | Robot | Description |
| :--- | :--- | :--- |
| `FaceLeds` | NAO | Both eyes LEDs. |
| `LeftFaceLeds` / `RightFaceLeds` | NAO | Left / right eye LEDs. |
| `ChestLeds` | NAO | Chest power button LED. |
| `BrainLeds` | NAO | Top head tactile/indicator LEDs. |
| `EarLeds` (`LeftEarLeds` / `RightEarLeds`) | NAO / Pepper | Ear circular LEDs. |
| `FeetLeds` | NAO | Foot bumper LEDs. |
| `EyeLeds` (`LeftEyeLeds` / `RightEyeLeds`) | Pepper | Eye surround LEDs. |
| `ShoulderLeds` (`LeftShoulderLeds` / `RightShoulderLeds`) | Pepper | Shoulder status LEDs. |
| `AllLeds` | NAO / Pepper | All robot LEDs simultaneously. |

### CLI Usage Examples

```bash
# Disable Autonomous Life (gives full control to ROS)
ros2 service call /naoqi_miscellaneous_node/set_autonomous_state std_srvs/srv/SetBool "{data: false}"

# Enable Autonomous Blinking
ros2 service call /naoqi_miscellaneous_node/toggle_blinking std_srvs/srv/SetBool "{data: true}"

# Set Face LEDs to solid blue over 1.0 second fade
ros2 topic pub --once /naoqi_miscellaneous_node/set_leds naoqi_utilities_msgs/msg/LedParameters "{name: 'FaceLeds', red: 0, green: 50, blue: 255, duration: 1.0}"

# Echo battery level
ros2 topic echo /naoqi_miscellaneous_node/battery_percentage
```

---

## 3. `naoqi_navigation`

Handles relative base positioning, coordinate navigation on pre-loaded maps, and SLAM-based autonomous exploration. It interfaces with `ALMotion` and `ALNavigation`.

* **Executable:** `naoqi_navigation_node`
* **Default Namespace:** `/naoqi_navigation_node/` (or `/<robot_namespace>/`)

### Services

| Service Name | Service Type | Description |
| :--- | :--- | :--- |
| `~/move_to` | `naoqi_utilities_msgs/srv/MoveTo` | Displaces the robot relative to its current pose by `x_coordinate` (m), `y_coordinate` (m), and `theta_coordinate` (rad). |
| `~/navigate_to` | `naoqi_utilities_msgs/srv/MoveTo` | Navigates the robot to absolute coordinates `(x, y)` on a pre-loaded NAOqi map (theta is ignored). |
| `~/start_exploring` | `naoqi_utilities_msgs/srv/Explore` | Starts autonomous SLAM exploration within a given `radius` (meters). |
| `~/stop_exploring` | `std_srvs/srv/Trigger` | Immediately stops ongoing exploration. |

### CLI Usage Examples

```bash
# Move 0.5 meters forward in local frame
ros2 service call /naoqi_navigation_node/move_to naoqi_utilities_msgs/srv/MoveTo "{x_coordinate: 0.5, y_coordinate: 0.0, theta_coordinate: 0.0}"

# Rotate 90 degrees (1.57 radians) counter-clockwise
ros2 service call /naoqi_navigation_node/move_to naoqi_utilities_msgs/srv/MoveTo "{x_coordinate: 0.0, y_coordinate: 0.0, theta_coordinate: 1.57}"

# Navigate to point (1.5, 2.0) on loaded map
ros2 service call /naoqi_navigation_node/navigate_to naoqi_utilities_msgs/srv/MoveTo "{x_coordinate: 1.5, y_coordinate: 2.0, theta_coordinate: 0.0}"

# Start exploration with 2.0 meter radius
ros2 service call /naoqi_navigation_node/start_exploring naoqi_utilities_msgs/srv/Explore "{radius: 2.0}"

# Stop exploration
ros2 service call /naoqi_navigation_node/stop_exploring std_srvs/srv/Trigger "{}"
```

---

## 4. `naoqi_perception`

Provides high-level perception and tracking behaviors using NAOqi's `ALTracker`, `ALMotion`, and `ALBasicAwareness`.

* **Executable:** `naoqi_perception_node`
* **Default Namespace:** `/naoqi_perception_node/` (or `/<robot_namespace>/`)

### Services

| Service Name | Service Type | Description |
| :--- | :--- | :--- |
| `~/point_at` | `naoqi_utilities_msgs/srv/PointAt` | Points an effector (`"LArm"`, `"RArm"`, `"Arms"`) at a 3D target `Point(x, y, z)` in a specified coordinate frame (e.g. `frame: 2` for `FRAME_ROBOT`) at a given `speed` (0.0–1.0). |
| `~/set_tracker_mode` | `naoqi_utilities_msgs/srv/SetTrackerMode` | Controls target tracking modes: `"stop"`, `"start_head"`, `"start_move"`, or `"start_body_rotation"`. |

### Tracker Modes

* **`"stop"`**: Disables tracking, centers head pitch/yaw to neutral (0.0, 0.0), and unregisters targets.
* **`"start_head"`**: Tracks detected human faces using head movement only (up to 3.5 m range).
* **`"start_move"`**: Tracks detected human faces moving both the head and robot base.
* **`"start_body_rotation"`**: Engages body rotation tracking towards faces and sound sources.

### CLI Usage Examples

```bash
# Start head-only face tracking
ros2 service call /naoqi_perception_node/set_tracker_mode naoqi_utilities_msgs/srv/SetTrackerMode "{mode: 'start_head'}"

# Point left arm forward-left
ros2 service call /naoqi_perception_node/point_at naoqi_utilities_msgs/srv/PointAt "{effector_name: 'LArm', point: {x: 1.0, y: 0.4, z: 0.0}, frame: 2, speed: 0.2}"

# Stop tracking
ros2 service call /naoqi_perception_node/set_tracker_mode naoqi_utilities_msgs/srv/SetTrackerMode "{mode: 'stop'}"
```

---

## 5. `naoqi_speech`

Provides comprehensive audio and speech capabilities using `ALTextToSpeech`, `ALSpeechRecognition`, `ALAudioPlayer`, `ALAudioDevice`, `ALSpeakingMovement`, `ALAnimatedSpeech`, and `ALMemory`. Operates on a multi-threaded executor to support concurrent, non-blocking audio tasks.

* **Executable:** `naoqi_speech_node`
* **Default Namespace:** `/naoqi_speech_node/` (or `/<robot_namespace>/`)

### Services

| Service Name | Service Type | Description |
| :--- | :--- | :--- |
| `~/say` | `naoqi_utilities_msgs/srv/Say` | Speaks text with configurable `language` (e.g., `"English"`, `"Spanish"`), `animated` (body language gestures), and `asynchronous` execution. |
| `~/shut_up` | `std_srvs/srv/Trigger` | Immediately cancels and stops current speech output. |
| `~/set_volume` | `naoqi_utilities_msgs/srv/SetVolume` | Sets the master speaker volume (0 to 100). |
| `~/get_volume` | `naoqi_utilities_msgs/srv/GetVolume` | Queries current master volume level. |
| `~/configure_speech` | `naoqi_utilities_msgs/srv/ConfigureSpeech` | Configures speech recognition vocabulary array, recognition language, recognition enable/disable, and audio/visual cues. |
| `~/play_sound` | `naoqi_utilities_msgs/srv/PlaySound` | Plays an audio file stored on the robot filesystem (e.g., `/home/nao/audio/file.wav`). |
| `~/play_web_stream` | `naoqi_utilities_msgs/srv/PlayWebStream` | Plays an audio stream asynchronously from a remote URL. |
| `~/stop_all_sounds` | `std_srvs/srv/Trigger` | Stops all playback from the audio player (files and web streams). |

### Published Topics

| Topic Name | Message Type | Description |
| :--- | :--- | :--- |
| `~/word_recognized` | `naoqi_utilities_msgs/msg/WordConfidence` | Publishes recognized words alongside confidence score (0.0 to 1.0) when recognition events trigger. |

### CLI Usage Examples

```bash
# Speak animated greeting in English
ros2 service call /naoqi_speech_node/say naoqi_utilities_msgs/srv/Say "{text: 'Hello, welcome to SinfonIA!', language: 'English', animated: true, asynchronous: false}"

# Speak in Spanish
ros2 service call /naoqi_speech_node/say naoqi_utilities_msgs/srv/Say "{text: 'Hola, ¿cómo estás?', language: 'Spanish', animated: false, asynchronous: false}"

# Configure speech recognition vocabulary
ros2 service call /naoqi_speech_node/configure_speech naoqi_utilities_msgs/srv/ConfigureSpeech "{
  vocabulary: ['yes', 'no', 'hello', 'robot', 'stop'],
  language: 'English',
  update_recognition_settings: true,
  recognition_enabled: true,
  audio_expression_enabled: false,
  visual_expression_enabled: false
}"

# Listen for recognized words
ros2 topic echo /naoqi_speech_node/word_recognized

# Set volume to 60%
ros2 service call /naoqi_speech_node/set_volume naoqi_utilities_msgs/srv/SetVolume "{volume: 60}"
```

---

## 6. `naoqi_interface`

Manages Pepper's integrated tablet, web interface, camera snapshots, and tablet user interaction. It interfaces with `ALTabletService`, `ALPhotoCapture`, `ALServiceManager`, and `ALAutonomousLife`.

* **Executable:** `naoqi_interface_node`
* **Default Namespace:** `/naoqi_interface_node/` (or `/<robot_namespace>/`)
* **Robot Compatibility:** Pepper (and simulation environments with tablet service)

### Parameters

* `video_server_ip` (`string`): IP address of the host machine running `web_video_server` (used to format video streaming URLs for the tablet). Defaults to robot IP.

### Services

| Service Name | Service Type | Description |
| :--- | :--- | :--- |
| `~/show_image` | `naoqi_utilities_msgs/srv/SendURL` | Displays an image from a given HTTP/HTTPS or local URL on the tablet. |
| `~/show_webview` | `naoqi_utilities_msgs/srv/SendURL` | Loads and displays a full web page on the tablet from a URL. |
| `~/play_video` | `naoqi_utilities_msgs/srv/SendURL` | Plays a video file from a given URL on the tablet. |
| `~/hide_tablet` | `std_srvs/srv/Trigger` | Hides whatever content is currently displayed on the tablet. |
| `~/show_topic_stream` | `naoqi_utilities_msgs/srv/SendURL` | Streams a live ROS 2 image topic (e.g. `/camera/front/image_raw`) to the tablet using `web_video_server`. |
| `~/show_text` | `naoqi_utilities_msgs/srv/ShowText` | Displays streaming text on the tablet word-by-word at a readable cadence based on language (`"English"` or `"Spanish"`). |
| `~/get_input` | `naoqi_utilities_msgs/srv/GetInput` | Displays an interactive HTML form on the tablet to retrieve user input (`type: 'text'`, `'bool'`, or `'list'`). **Blocking service with a 30s timeout.** |
| `~/take_and_show_picture` | `std_srvs/srv/Trigger` | Takes a photo using Pepper's camera, stores it in the tablet web directory, and immediately displays it. |
| `~/toggle_app_launcher` | `std_srvs/srv/SetBool` | Starts and displays (`true`) or hides and stops (`false`) the SoftBank AppLauncher service. |

### CLI Usage Examples

```bash
# Show image on tablet
ros2 service call /naoqi_interface_node/show_image naoqi_utilities_msgs/srv/SendURL "{url: 'http://198.18.0.1/apps/robot-page/img/SinfonIA-Tablet.png'}"

# Display web page
ros2 service call /naoqi_interface_node/show_webview naoqi_utilities_msgs/srv/SendURL "{url: 'https://sinfonia.uniandes.edu.co'}"

# Stream front camera ROS topic to tablet
ros2 service call /naoqi_interface_node/show_topic_stream naoqi_utilities_msgs/srv/SendURL "{url: '/camera/front/image_raw'}"

# Stream text word by word
ros2 service call /naoqi_interface_node/show_text naoqi_utilities_msgs/srv/ShowText "{text: 'Welcome to the SinfonIA robotics lab!', language: 'English'}"

# Prompt user for input on tablet
ros2 service call /naoqi_interface_node/get_input naoqi_utilities_msgs/srv/GetInput "{type: 'bool', content: 'Do you want to continue?'}"

# Take snapshot and show on tablet
ros2 service call /naoqi_interface_node/take_and_show_picture std_srvs/srv/Trigger "{}"

# Hide tablet content
ros2 service call /naoqi_interface_node/hide_tablet std_srvs/srv/Trigger "{}"
```
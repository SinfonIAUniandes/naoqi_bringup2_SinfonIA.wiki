# `naoqi_utilities` Nodes

The `naoqi_utilities` is a collection of ROS 2 nodes that expose the functionalities of a NAO or Pepper robot's NAOqi OS to the ROS2 ecosystem. Each node is responsible for a specific domain of the robot's capabilities, such as manipulation, navigation, or speech.

These nodes are launched by the `naoqi_bringup2_sinfonIA` package, which provides a unified entry point for controlling the robot.

## 1. `naoqi_manipulation`

This node manages the robot's physical movements and posture, including joint stiffness, hand control, and pre-defined animations. It interfaces primarily with NAOqi's `ALMotion`, `ALRobotPosture`, and `ALBehaviorManager` modules.

### Services

| Service Name | Type | Description |
| :--- | :--- | :--- |
| `~/set_stiffnesses` | `naoqi_utilities_msgs/srv/SetStiffnesses` | Sets the stiffness for a specific joint or a group of joints (e.g., "Body", "Head"). |
| `~/toggle_smart_stiffness` | `std_srvs/srv/SetBool` | Enables or disables smart stiffness, which automatically adjusts joint stiffness based on activity. |
| `~/set_open_close_hand` | `naoqi_utilities_msgs/srv/SetOpenCloseHand` | Opens or closes a specified hand ("LHand" or "RHand"). |
| `~/toggle_breathing` | `naoqi_utilities_msgs/srv/SetBreathing` | Enables or disables the subtle breathing movements for a joint group to make the robot appear more natural. |
| `~/set_move_arms_enabled` | `naoqi_utilities_msgs/srv/SetMoveArmsEnabled` | Enables or disables arm movements during walking and other motions. |
| `~/set_tangential_security_distance` | `naoqi_utilities_msgs/srv/SetSecurityDistance` | Sets the tangential security distance for motion safety reflexes. |
| `~/set_orthogonal_security_distance` | `naoqi_utilities_msgs/srv/SetSecurityDistance` | Sets the orthogonal security distance for motion safety reflexes. |
| `~/toggle_arms_collision_protection` | `std_srvs/srv/SetBool` | Enables or disables external collision protection for the arms. |
| `~/enable_default_security` | `std_srvs/srv/Trigger` | A convenience service to enable default security distances and arm collision protection. |
| `~/go_to_posture` | `naoqi_utilities_msgs/srv/GoToPosture` | Commands the robot to assume a predefined posture (e.g., "Stand", "Sit", "LyingBelly") at a given speed. |
| `~/play_animation` | `naoqi_utilities_msgs/srv/PlayAnimation` | Executes a pre-installed behavior or animation on the robot. |

---

## 2. `naoqi_miscellaneous`

This node handles various robot-wide states and functionalities that don't fit into other categories. It controls autonomous behaviors, blinking, and provides battery status updates.

### Services

| Service Name | Type | Description |
| :--- | :--- | :--- |
| `~/set_autonomous_state` | `std_srvs/srv/SetBool` | Enables or disables the robot's full Autonomous Life mode. |
| `~/toggle_awareness` | `std_srvs/srv/SetBool` | Enables or disables Basic Awareness, which controls head movements in response to stimuli. |
| `~/toggle_blinking` | `std_srvs/srv/SetBool` | Enables or disables the autonomous blinking of the robot's eye LEDs. |

### Published Topics

| Topic Name | Type | Description |
| :--- | :--- | :--- |
| `/battery_percentage` | `std_msgs/msg/Float32` | Publishes the robot's current battery charge level as a percentage. |

### Subscribed Topics

| Topic Name | Type | Description |
| :--- | :--- | :--- |
| `/set_leds` | `naoqi_utilities_msgs/msg/LedParameters` | Listens for messages to change the color and fade duration of an LED or LED group. |

---

## 3. `naoqi_navigation`

This node is responsible for the robot's base movement, from simple relative moves to more complex map-based navigation and exploration.

### Services

| Service Name | Type | Description |
| :--- | :--- | :--- |
| `~/move_to` | `naoqi_utilities_msgs/srv/MoveTo` | Commands the robot to move to a relative target position (x, y, theta). |
| `~/navigate_to` | `naoqi_utilities_msgs/srv/MoveTo` | Commands the robot to navigate to an absolute coordinate on a pre-loaded map. |
| `~/start_exploring` | `naoqi_utilities_msgs/srv/Explore` | Starts the SLAM-based exploration process within a specified radius. |
| `~/stop_exploring` | `std_srvs/srv/Trigger` | Stops an ongoing exploration process. |

---

## 4. `naoqi_perception`

This node manages perception-related actions, primarily focusing on tracking and pointing. It allows the robot to interact with its environment based on what it "sees".

### Services

| Service Name | Type | Description |
| :--- | :--- | :--- |
| `~/point_at` | `naoqi_utilities_msgs/srv/PointAt` | Makes the robot point an effector (e.g., an arm) at a specific 3D coordinate. |
| `~/set_tracker_mode` | `naoqi_utilities_msgs/srv/SetTrackerMode` | Configures the tracking mode. Can be used to start tracking faces with head movement, start tracking with whole-body movement, or stop tracking altogether. |

---

## 5. `naoqi_speech`

This node handles all audio-related functionalities, including text-to-speech (TTS), speech recognition, and sound playback.

### Services

| Service Name | Type | Description |
| :--- | :--- | :--- |
| `~/say` | `naoqi_utilities_msgs/srv/Say` | Makes the robot speak a given text string. |
| `~/shut_up` | `std_srvs/srv/Trigger` | Immediately stops the robot from speaking. |
| `~/set_volume` | `naoqi_utilities_msgs/srv/SetVolume` | Sets the robot's master speaker volume. |
| `~/get_volume` | `naoqi_utilities_msgs/srv/GetVolume` | Retrieves the current speaker volume. |
| `~/configure_speech` | `naoqi_utilities_msgs/srv/ConfigureSpeech` | Configures the speech recognition engine with a specific language, vocabulary, and sensitivity. |
| `~/play_sound` | `naoqi_utilities_msgs/srv/PlaySound` | Plays an audio file stored on the robot's local file system. |
| `~/play_web_stream` | `naoqi_utilities_msgs/srv/PlayWebStream` | Plays an audio stream from a given URL. |
| `~/stop_all_sounds` | `std_srvs/srv/Trigger` | Stops all audio playback, including web streams and local files. |

### Published Topics

| Topic Name | Type | Description |
| :--- | :--- | :--- |
| `~/word_recognized` | `naoqi_utilities_msgs/msg/WordConfidence` | Publishes words recognized by the speech recognition engine along with a confidence score. |
| `/mic` | `naoqi_bridge_msgs/msg/AudioBuffer` | Publishes the raw audio stream from the robot's microphones. |
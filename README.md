# Battery Monitor Interfaces

Custom ROS2 action interface package for the battery monitor project.
Defines the `Charge.action` file used by the battery monitor action server and client.

## Action Interface

**File:** `action/Charge.action`
Goal
float32 target_percentage

Result
bool charging_complete

string message

Feedback
float32 current_percentage

## Dependencies

- ROS2 (tested on Humble)
- `rosidl_default_generators`
- `action_msgs`

## Setup

```bash
cd ~/ros2_ws/src
git clone https://github.com/dmittal17/battery-monitor-interfaces-ros2.git battery_monitor_interfaces
cd ~/ros2_ws
colcon build --packages-select battery_monitor_interfaces
source install/setup.bash
```

## Verify

```bash
ros2 interface show battery_monitor_interfaces/action/Charge
```

## Related

- [battery-monitor-ros2](https://github.com/dmittal17/battery-monitor-ros2) — action server and client implementation

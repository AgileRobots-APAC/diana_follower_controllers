# ROS 2 Follower Controllers for Diana Robots

> **Migration notice:** _diana_follower_controllers_ was migrated from
> [_franka_follower_controllers_](https://github.com/frankarobotics/franka_follower_controllers)
> to support the Diana series of robotic arms, in the same way that
> [_diana_ros2_](https://github.com/AgileRobots-APAC/diana_ros2) was migrated from
> [_franka_ros2_](https://github.com/frankarobotics/franka_ros2). The package
> layout, code structure, and configuration style intentionally mirror
> _franka_follower_controllers_, while the controllers, launch file, and
> configurations have been adapted to build on top of _diana_ros2_.

> ### ⚠️ IMPORTANT: libfranka is built for ONE Diana arm type
>
> _diana_ros2_ selects the libfranka rate-limiting parameters **at compile time**
> (see the
> [diana_ros2 README](https://github.com/AgileRobots-APAC/diana_ros2#select-the-diana-arm-for-libfranka-static-build)).
> The `robot_type` in your config file must match the arm libfranka was built for.
>
> - In Docker, the arm is selected by the `ROBOT_TYPE` build argument / environment
>   variable. **Rebuild the image whenever you switch to a different real robot.**
> - In a local workspace, run `select_diana_arm.sh <arm>` from _diana_ros2_ and
>   rebuild libfranka and every package that depends on it, including this one.
> - One build serves one arm type. Multi-robot configs must use the same
>   `robot_type` for all robots.
>
> Mock hardware (`mock_hardware: true`) does not use the libfranka rate limits,
> so it works with any build.

## Table of Contents

- [About](#about)
- [Supported Robots](#supported-robots)
- [State Topic](#state-topic)
- [Setup](#setup)
  - [Docker Container Installation](#docker-container-installation)
  - [Local Machine Installation](#local-machine-installation)
- [Launch a Controller](#launch-a-controller)
- [Config File](#config-file)
- [Dependencies](#dependencies)
- [License](#license)
- [Contributing](#contributing)

## About

This package provides follower controllers for Diana robots.
The purpose of these controllers is the control of Diana robots with a
low-frequency control signal. Examples are teleoperation devices (GELLO, space
mouse) or AI models (VLA, VLM, imitation learning etc.), which usually publish
control signals at much less than 1 kHz. The follower controller listens to a
specified topic and matches the published positions while maintaining the
required 1 kHz control loop.

Currently, the following controllers are available:

| Controller | Type | Description |
|---|---|---|
| `joint_follower_controller` | `diana_follower_controllers/JointFollowerController` | Joint impedance controller that follows absolute joint positions (`sensor_msgs/JointState`) received on a configurable topic. |

The following supporting controllers from _diana_ros2_ are also registered in
`config/follower_controllers.yaml` and can be listed in `controller_names` to
switch to at runtime:

| Controller | Type |
|---|---|
| `move_to_position_controller` | `diana_example_controllers/MoveToStartExampleController` |
| `gravity_compensation_controller` | `diana_example_controllers/GravityCompensationExampleController` |

## Supported Robots

| Robot type | Degrees of freedom | Example config |
|---|---|---|
| `diana3` | 7 | `config/diana3_gello_joint_follower.yaml` (single robot) |
| `diana7` | 7 | `config/diana7_gello_joint_follower.yaml` (left/right dual arm) |
| `diana7g2` | 7 | `config/diana7g2_gello_joint_follower.yaml` (left/right dual arm) |

The controller claims the joints `<robot_type>_joint{1..7}` (prefixed with
`<namespace>_` when a namespace is set), so `robot_type` must match the robot
description loaded by `diana_bringup`.
The first 7 entries of `position` in the incoming `JointState` message are used
as targets, in joint order 1–7. Messages older than 0.5 s are rejected.

## State Topic

Each controller publishes its current state on `~/state` (`std_msgs/String`,
transient local QoS):

- **INACTIVE**: Controller is not active (published on configure and deactivate)
- **SYNCING**: Controller is active and moving to the start position (only when `sync_after_activation: true`)
- **FOLLOWING**: Controller is active and following the target joint states

## Setup

_**diana_follower_controllers**_ is built upon _**ROS 2 humble**_ and
_**diana_ros2**_. We recommend using Docker, for the same reasons given in the
_diana_ros2_ README.

### Docker Container Installation

The package includes a `Dockerfile` and a `docker-compose.yml` with two targets:

- `devcontainer`: a ROS 2 humble image with _diana_ros2_ cloned, patched for
  `ROBOT_TYPE`, and its dependencies installed.
- `application`: builds this package on top of `devcontainer` and starts
  `follower.launch.py` with the config file mounted at `/config.yml`.

#### Option A: using Docker Compose

1. **Create your `.env` file:**
   ```bash
   cp .env.example .env
   ```
   and adjust its values:

   | Variable | Default | Description |
   |---|---|---|
   | `ROBOT_TYPE` | `diana3` | Arm libfranka is patched for (`diana3`, `diana7`, `diana7g2`). Also selects the default config file. |
   | `CONFIG_FILE` | `./config/${ROBOT_TYPE}_gello_joint_follower.yaml` | Optional. Path to your own config file, mounted at `/config.yml`. |
   | `ROS_DISTRIBUTION` | `humble` | ROS 2 distribution. |
   | `DIANA_ROS2_VERSION` | `0.1.0` | Git branch/tag of _diana_ros2_ to build against. |
   | `ROS_DOMAIN_ID` | `0` | ROS 2 domain ID. |
   | `RMW_IMPLEMENTATION` | `rmw_cyclonedds_cpp` | ROS 2 middleware. |

2. **Edit the config file** for your robot (at least `robot_ip` and
   `mock_hardware`), see [Config File](#config-file).

3. **Build the image:**
   ```bash
   docker compose build
   ```
   Rebuild whenever you change `ROBOT_TYPE`, since libfranka is patched at
   build time.

4. **Run the controller:**
   ```bash
   docker compose up
   ```

   To try another arm or config without editing `.env`:
   ```bash
   ROBOT_TYPE=diana7 docker compose up --build
   CONFIG_FILE=/path/to/your/config_file.yaml docker compose up
   ```

5. **Stop the container:**
   ```bash
   docker compose down -t 0
   ```

#### Option B: using Dev Containers in Visual Studio Code

1. Open the repository folder in Visual Studio Code.
2. Choose `Reopen in container` when prompted. The source is mounted at
   `/home/diana/ros2_ws/src/diana_follower_controllers`.
3. Build and source the workspace in `/home/diana/ros2_ws`:
   ```bash
   colcon build --symlink-install --packages-up-to diana_follower_controllers \
     --cmake-args -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTS=OFF
   source install/setup.bash
   ```

### Local Machine Installation

1. **Set up _diana_ros2_** following its README, including selecting the Diana
   arm with `select_diana_arm.sh`.

2. **Clone this package** into the `src` folder of the same workspace:
   ```bash
   cd ~/diana_ros2_ws
   git clone https://github.com/AgileRobots-APAC/diana_follower_controllers.git src/diana_follower_controllers
   ```

3. **Install dependencies and build:**
   ```bash
   rosdep install --from-paths src --ignore-src --rosdistro humble -y
   colcon build --symlink-install --packages-up-to diana_follower_controllers \
     --cmake-args -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTS=OFF
   source install/setup.bash
   ```

## Launch a Controller

You can launch a controller with:

```bash
ros2 launch diana_follower_controllers follower.launch.py config_file:=/path/to/your/config_file.yaml
```

For example, to test without a robot, set `mock_hardware: true` in the config
and run:

```bash
ros2 launch diana_follower_controllers follower.launch.py \
  config_file:=$(ros2 pkg prefix diana_follower_controllers)/share/diana_follower_controllers/config/diana3_gello_joint_follower.yaml
```

The launch file:

1. sets the collision behavior through `/service_server/set_full_collision_behavior`;
2. includes `diana_bringup/launch/diana.launch.py` with the robot settings and
   `config/follower_controllers.yaml`;
3. spawns all controllers in `controller_names` as inactive;
4. if `activate_controller: true`, activates the first controller in the list.

## Config File

The launch file accepts two formats:

- **Single robot:** all keys at the top level of the file.
- **Multiple robots:** one top-level section per robot (any name, e.g. `left`
  and `right`). Each section containing `robot_ip` is launched as a separate
  robot; give each one a unique `namespace`.

This is an example of a single-robot section:

```yaml
single:
  # Diana arm type: diana3, diana7 or diana7g2
  # Must match the arm libfranka was built for
  robot_type: 'diana3'

  # List of controllers that you want to load
  # That is usually a single follower controller and some supporting controllers that you might want to switch to at some point
  controller_names:
    - joint_follower_controller

  # If `true` the first controller in the `controller_names` list is activated automatically
  # If `false` no controller will be activated and you will need to activate one using calls to the switch_controller service
  activate_controller: true

  # Name of the topic the target joint states are published on
  target_topic_name: "gello/joint_states"

  # If true, the follower controller will use a syncing procedure after activation
  sync_after_activation: true

  # IP of the robot you want the controller to connect to
  robot_ip: "enter_your_robot_ip_here"

  # Set to true to test without a robot
  mock_hardware: false

  # Set a namespace for your controllers
  namespace: ""

  # Target position for the move_to_position_controller
  reset_position: [0.0, -0.7854, 0.0, 2.3562, 0.0, 1.5708, 0.0]

  # Joint impedance parameters you might want to tune
  k_gains: [240.0, 240.0, 240.0, 240.0, 100.0, 60.0, 20.0]
  d_gains: [20.0, 20.0, 20.0, 10.0, 10.0, 10.0, 5.0]

  # Low-pass filter factor for the target, max joint velocity [rad/s] and max torque rate [Nm/s]
  k_alpha: 0.99
  max_joint_velocity: 2.0
  max_torque_rate: 1800.0
```

Keys that are omitted fall back to the defaults in `launch/follower.launch.py`.
`robot_type` and `robot_ip` have no usable default and must always be set.

Optional collision thresholds (7 values for torques, 6 for forces):
`upper_torque_thresholds_acceleration`, `upper_torque_thresholds_nominal`,
`upper_force_thresholds_acceleration`, `upper_force_thresholds_nominal`.

> **Note:** Diana arms cannot be fitted with a Franka Hand, so `load_gripper`
> defaults to `false`. The Franka-specific `urdf_file` key from
> _franka_follower_controllers_ is not used; the robot description is selected by
> `robot_type`.

## Dependencies

This package requires _diana_ros2_ (`v0.1.0+`) for **ROS 2 Humble**, in
particular `diana_bringup`, `diana_example_controllers`, `diana_msgs` and
`controller_manager_msgs`.

## License

All packages of diana_follower_controllers are licensed under the Apache 2.0
license. See `LICENSE` and `NOTICE`.

Copyright (c) 2026 Agile Robots SE. This package is a migration of
_franka_follower_controllers_, Copyright (c) 2023–2026 Franka Robotics GmbH.
Source files derived from _franka_follower_controllers_ keep the original
Franka Robotics copyright line and add an Agile Robots SE line for the
modifications.

## Contributing

Contributions are welcome! Please see `CONTRIBUTING.md` for more details on how
to contribute to this project.

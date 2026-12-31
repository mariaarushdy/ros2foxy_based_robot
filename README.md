# ros2foxy_based_robot

A ROS 2 Foxy package for a small differential-drive mobile robot with a 2D LIDAR and a
monocular camera. It contains the robot description in xacro, a Gazebo Classic simulation
that spawns the robot and publishes odometry and sensor data, and two ways to drive the
wheels: the Gazebo diff-drive plugin or `ros2_control`'s `diff_drive_controller`. It also
ships a set of maze worlds built from AprilTag-tagged panels and a `slam_toolbox` parameter
file for online asynchronous mapping.

## What it does

- Describes the robot in URDF/xacro: chassis, two driven wheels, a caster, a 360-sample 2D
  LIDAR, a 640x480 camera, plus inertial properties for every link so Gazebo physics behaves.
- Spawns the robot into an empty Gazebo world, or into the maze worlds in `worlds/` when one
  is passed to Gazebo.
- Publishes a laser scan on `/scan` and camera images from the monocular camera, through the
  `gazebo_ros` sensor plugins.
- Converts wheel velocity commands into motion and publishes `/odom` plus the `odom -> base_link`
  transform, either through the Gazebo diff-drive plugin or through a `diff_drive_controller`
  managed by `controller_manager`.
- Provides a `slam_toolbox` configuration (`config/mapper_params_online_async.yaml`) for building
  a map from `/scan` while driving. The launch files do not start it; it is launched separately,
  as shown below.

## The robot

| Link / joint | Description |
| --- | --- |
| `base_link` | Root frame. `base_footprint` is attached to it with a fixed joint at the origin. |
| `chassis` | Fixed to `base_link`, offset -0.1 m in x. Box 0.30 x 0.30 x 0.15 m, 0.5 kg. |
| `left_wheel_joint`, `right_wheel_joint` | Continuous joints at y = +/-0.175 m, so wheel separation is 0.35 m. Cylinders of radius 0.05 m, width 0.04 m, 0.1 kg each. |
| `caster_wheel_link` | Fixed sphere of radius 0.05 m at x = 0.24 m with low friction (`mu` 0.001) so it slides rather than drags. |
| `lidar_frame` | Fixed at x = 0.1 m, z = 0.175 m. Gazebo `ray` sensor, 360 samples over -pi..pi, range 0.3-12 m, `sensor_msgs/LaserScan` on `/scan`. |
| `camera_link`, `camera_link_optical` | Fixed at x = 0.305 m, z = 0.08 m. Monocular camera, 640x480, 62 deg horizontal FOV, clip 0.05-8.0 m. The optical frame applies the usual -90 deg roll / -90 deg yaw rotation. |

A depth camera variant is included as `description/depth_camera.xacro` and is currently
commented out in `robot.urdf.xacro`.

## Stack

| Component | Version used |
| --- | --- |
| ROS 2 | Foxy Fitzroy (Ubuntu 20.04) |
| Simulator | Gazebo Classic 11 with `gazebo_ros` |
| Robot description | URDF + xacro, `robot_state_publisher` |
| Control | `gazebo_ros2_control` / `ros2_control` with `diff_drive_controller` and `joint_state_broadcaster`, or the `gazebo_ros_diff_drive` plugin |
| Mapping | `slam_toolbox`, online asynchronous mode, Ceres solver |
| Visualisation | RViz2 |

## Repository layout

```
ros2foxy_based_robot/
├── CMakeLists.txt
├── package.xml
├── LICENSE.md
├── config/
│   ├── my_controllers.yaml              # controller_manager, diff_drive_controller, joint_state_broadcaster
│   ├── gazebo_param.yaml                # Gazebo publish_rate
│   ├── mapper_params_online_async.yaml  # slam_toolbox online async mapping
│   ├── drive_bot.rviz                   # RViz config for the simulation
│   ├── view_bot.rviz                    # RViz config for inspecting the model
│   └── empty.yaml                       # placeholder so git keeps the folder
├── description/
│   ├── robot.urdf.xacro                 # top-level model, switches control plugin by argument
│   ├── robot_core.xacro                 # chassis, wheels, caster, materials
│   ├── lidar.xacro                      # LIDAR link and Gazebo ray sensor
│   ├── camera.xacro                     # monocular camera link and Gazebo camera sensor
│   ├── depth_camera.xacro               # depth variant, not included by default
│   ├── ros2_control.xacro               # GazeboSystem hardware and wheel command/state interfaces
│   ├── robot_control.xacro              # alternative: gazebo_ros_diff_drive plugin
│   └── inertial_macros.xacro            # inertia macros for box, cylinder and sphere
├── launch/
│   ├── rsp.launch.py                    # xacro processing + robot_state_publisher
│   └── launch_sim.launch.py             # robot_state_publisher + Gazebo + spawn + controller spawners
├── models/                              # Gazebo models: plywood and metal panels, joints, parquet
│   │                                    # floor, four maze layouts, tag36h11 AprilTag textures
├── worlds/
│   ├── empty.world
│   └── maze_1_6x5.world                 # 6x5 m maze, parquet floor, AprilTag set
└── README.md
```

## Requirements

- Ubuntu 20.04 with ROS 2 Foxy Fitzroy (`desktop` install is simplest, it includes RViz2).
- Gazebo Classic 11 and the `gazebo_ros` package.
- `gazebo_ros2_control`, `ros2_control`, `ros2_controllers` (for the `ros2_control` path).
- `xacro`, `robot_state_publisher`, `slam_toolbox`.
- Optional, for driving and for saving maps: `teleop_twist_keyboard`, `nav2_map_server`.

The package dependencies are listed in `package.xml`; run `rosdep` to install them.

## Build

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone https://github.com/mariaarushdy/ros2foxy_based_robot.git

cd ~/ros2_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

The package name is `ros_based_robot`, so that is what you pass to `ros2 launch` and
`ros2 pkg prefix`, even though the repository is called `ros2foxy_based_robot`.

## Run

### Simulation

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ros_based_robot launch_sim.launch.py
```

This starts `robot_state_publisher`, Gazebo, and the `gazebo_ros` spawner, which reads
`robot_description` and creates an entity called `my_bot`. Once the spawner exits, the launch
file starts the two controller spawners (`diff_cont` and `joint_broad`).

The launch file includes `rsp.launch.py` with `use_ros2_control: 'false'`, so the robot is
driven by the Gazebo diff-drive plugin and the wheels take velocity commands on `/cmd_vel`.
Passing `use_ros2_control: 'true'` to that include switches to the `ros2_control` path
described below.

The launch file starts Gazebo without a world argument, so this opens an empty world. To load
the maze, pass the world file to the Gazebo include in `launch/launch_sim.launch.py`:

```python
gazebo = IncludeLaunchDescription(
    PythonLaunchDescriptionSource([os.path.join(
        get_package_share_directory('gazebo_ros'), 'launch', 'gazebo.launch.py')]),
    launch_arguments={
        'world': os.path.join(get_package_share_directory(package_name), 'worlds', 'maze_1_6x5.world'),
        'extra_gazebo_args': '--ros-args --params-file ' + gazebo_params_file,
    }.items()
)
```

Gazebo resolves the models in `worlds/maze_1_6x5.world` through `GAZEBO_MODEL_PATH`. The models
folder is not installed by `CMakeLists.txt`, so point Gazebo at the source tree before launching:

```bash
export GAZEBO_MODEL_PATH=$GAZEBO_MODEL_PATH:~/ros2_ws/src/ros2foxy_based_robot/models
```

### Robot description only

```bash
ros2 launch ros_based_robot rsp.launch.py use_sim_time:=true
```

`rsp.launch.py` takes two arguments: `use_sim_time` (default `false`) and `use_ros2_control`
(default `true`). They are passed to xacro, which includes either `ros2_control.xacro` or
`robot_control.xacro` depending on `use_ros2_control`.

### Visualise

```bash
rviz2 -d $(ros2 pkg prefix ros_based_robot)/share/ros_based_robot/config/drive_bot.rviz
```

`drive_bot.rviz` shows TF and the robot model in the `odom` frame, with the standard pose and
goal tools; `view_bot.rviz` is the same setup in `base_link`, for inspecting the model on its
own.

### Drive the robot

The Gazebo diff-drive plugin listens on `/cmd_vel`, so any publisher works:

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

If you switch the launch file to the `ros2_control` path, the `diff_drive_controller` is named
`diff_cont`, so its command topic is `/diff_cont/cmd_vel` instead.

### Build a map

The `slam_toolbox` configuration is in `config/mapper_params_online_async.yaml`. Start the online
asynchronous node with it while the simulation is running:

```bash
ros2 launch slam_toolbox online_async_launch.py \
  use_sim_time:=true \
  params_file:=$(ros2 pkg prefix ros_based_robot)/share/ros_based_robot/config/mapper_params_online_async.yaml
```

Then drive around and watch the map appear in RViz (`/map`). Save it with:

```bash
ros2 run nav2_map_server map_saver_cli -f ~/maps/maze_1
```

To continue an existing map instead of starting a new one, set `map_file_name` and
`map_start_pose` in the parameter file and change `mode` to `localization`.

## Configuration

### Controllers (`config/my_controllers.yaml`)

`controller_manager` runs at 30 Hz with `use_sim_time: true` and loads two controllers:

- `diff_cont` (`diff_drive_controller/DiffDriveController`): publishes at 50 Hz, `base_frame_id`
  `base_link`, `wheel_separation` 0.35 m, `wheel_radius` 0.05 m, unstamped velocity commands
  (`use_stamped_vel: false`). Velocity, acceleration and jerk limits are left commented out.
- `joint_broad` (`joint_state_broadcaster/JointStateBroadcaster`): publishes joint states so the
  wheel links move in TF.

The `ros2_control` hardware interface is `gazebo_ros2_control/GazeboSystem`, defined in
`description/ros2_control.xacro`, with a velocity command interface of -10 to 10 rad/s plus
position and velocity state interfaces on both wheel joints. The plugin loads the controller
parameters from `config/my_controllers.yaml`.

The alternative path, `description/robot_control.xacro`, uses `libgazebo_ros_diff_drive` with the
same wheel separation, a 0.1 m wheel diameter, 200 Nm maximum wheel torque and 10 rad/s^2 maximum
wheel acceleration, publishing `/odom` and the odometry transform.

### Gazebo (`config/gazebo_param.yaml`)

Sets the Gazebo `publish_rate` to 400 Hz.

### Mapping (`config/mapper_params_online_async.yaml`)

A `slam_toolbox` online asynchronous configuration:

- Solver: `solver_plugins::CeresSolver`, `SPARSE_NORMAL_CHOLESKY` linear solver,
  `SCHUR_JACOBI` preconditioner, `LEVENBERG_MARQUARDT` trust strategy.
- Frames: `odom` -> `map`, base frame `base_footprint`, scan topic `/scan`.
- Mode `mapping`, with `do_loop_closing: true` and loop search within 3.0 m.
- Map resolution 0.05 m, map update every 5 s, transform published every 0.02 s, one scan per
  message (`throttle_scans: 1`).
- A new scan node is added after 0.5 m or 0.5 rad of motion, with a 10-scan buffer.
- `max_laser_range: 20.0`, interactive mode enabled.

## License

Apache License 2.0, see `LICENSE.md`.

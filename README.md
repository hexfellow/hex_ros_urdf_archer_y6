# hex_ros_urdf_archer_y6

A dual ROS1/ROS2 URDF package for the Archer Y6 6-DOF serial manipulator robot model, with optional GR100 gripper.

## Structure

```
hex_ros_urdf_archer_y6/
├── CMakeLists.txt            # Auto-detect ROS version, install assets
├── package.xml               # Dual ROS1/ROS2 dependencies
├── config/
│   ├── ros1/
│   │   ├── display.rviz      # RViz1 configuration for the display launches
│   │   └── rviz.rviz         # RViz1 configuration for rviz.launch
│   └── ros2/
│       ├── display.rviz      # RViz2 configuration for the display launches
│       └── rviz.rviz         # RViz2 configuration for rviz.launch.py
├── launch/
│   ├── ros1/
│   │   ├── display_empty.launch  # Visualize arm-only robot in RViz
│   │   ├── display_gr100.launch  # Visualize arm+gripper robot in RViz
│   │   └── rviz.launch           # Model display for robot nodes (rviz:=true)
│   └── ros2/
│       ├── display_empty.launch.py  # Visualize arm-only robot in RViz2
│       ├── display_gr100.launch.py  # Visualize arm+gripper robot in RViz2
│       └── rviz.launch.py           # Model display for robot nodes (rviz:=true)
├── meshes/                   # STL mesh assets
├── urdf/
│   ├── empty.urdf            # 6-DOF arm (no gripper)
│   ├── gr100_full.urdf       # 6-DOF arm + actuated GR100 gripper (revolute joints)
│   └── gr100_comp.urdf       # 6-DOF arm + simplified GR100 gripper (fixed joints)
└── README.md
```

## Usage

Three robot model variants are available:

### ROS1

```bash
# Arm only (6-DOF, no gripper)
roslaunch hex_ros_urdf_archer_y6 display_empty.launch

# Arm + GR100 gripper (full actuation, display_gr100.launch uses gr100_full.urdf by default)
roslaunch hex_ros_urdf_archer_y6 display_gr100.launch
```

### ROS2

```bash
# Arm only (6-DOF, no gripper)
ros2 launch hex_ros_urdf_archer_y6 display_empty.launch.py

# Arm + GR100 gripper (full actuation, display_gr100.launch.py uses gr100_full.urdf by default)
ros2 launch hex_ros_urdf_archer_y6 display_gr100.launch.py
```

## Robot Model

### empty.urdf — 6-DOF Arm

| Link | Type | Description |
|------|------|-------------|
| base_link | fixed | Base plate |
| link_1 ~ link_5 | actuated | Serial chain links driven by revolute joints |
| link_6 | actuated | End-effector mount flange (rotational) |

Joint axes alternate between Z and Y axes, providing 6 degrees of freedom suitable for reaching arbitrary poses within the workspace.

### gr100_full.urdf — Arm + Actuated GR100 Gripper

Extends the 6-DOF arm with a fully actuated GR100 2-DOF parallel gripper mounted on link_5 through joint_6 (the flange link_6 becomes the gripper base):

| Link | Type | Description |
|------|------|-------------|
| base_link | fixed | Base plate |
| link_1 ~ link_5 | actuated | Serial chain links driven by revolute joints |
| link_6 | actuated | Gripper base (driven by joint_6, Z axis) |
| grip_link_1 | actuated | Left gripper finger (driven by grip_joint_1, -X axis) |
| grip_link_2 | actuated | Right gripper finger (mimics grip_joint_1 with multiplier 1, +X axis) |

Gripper joints: `grip_joint_1` is a revolute joint around the -X axis (0 ~ 0.6 rad) and `grip_joint_2` is a mimic joint that mirrors it around the +X axis.

### gr100_comp.urdf — Arm + Simplified GR100 Gripper

Same link structure as `gr100_full.urdf`, but the gripper finger joints (`grip_joint_1`, `grip_joint_2`) are of type `fixed`, making the gripper rigid. Useful for simplified simulations where gripper dynamics are not needed.

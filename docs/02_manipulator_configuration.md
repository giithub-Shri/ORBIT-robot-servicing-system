# ORBIT — 6-DOF Manipulator Configuration

**Version:** 0.1  
**Status:** Preliminary

## 1. Manipulator Architecture

The ORBIT servicing system will use a six-degree-of-freedom articulated serial robotic manipulator.

The manipulator consists of six revolute joints connected through a sequence of rigid links.

## 2. Joint Configuration

| Joint | Name | Function |
|---|---|---|
| J1 | Base | Horizontal rotation |
| J2 | Shoulder | Upper-arm elevation |
| J3 | Elbow | Arm extension and folding |
| J4 | Wrist Roll | Forearm rotation |
| J5 | Wrist Pitch | End-effector tilt |
| J6 | Wrist Yaw | End-effector orientation |

## 3. Mechanical Subassemblies

- Base mounting interface
- Shoulder assembly
- Upper arm link
- Elbow assembly
- Forearm link
- Three-axis wrist assembly
- Magnetic end-effector interface

## 4. Design Considerations

- Reachability of all target satellite modules.
- Joint range of motion.
- Structural stiffness.
- Link mass and inertia.
- Collision avoidance.
- Reaction motion transferred to the free-floating servicing platform.

## 5. Pending Design Parameters

- Individual link lengths.
- Joint angle limits.
- Link cross-sections.
- Joint actuator specifications.
- Total manipulator mass.
- Workspace dimensions.

All dimensions and specifications remain provisional until mechanical layout and workspace analysis are completed.

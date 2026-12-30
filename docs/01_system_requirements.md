# ORBIT — Initial System Requirements

**Project:** Autonomous Free-Floating Robotic Satellite Servicing System  
**Document:** Initial System Requirements  
**Version:** 0.1  
**Status:** Preliminary

## 1. System Overview

ORBIT is a conceptual robotic servicing system designed to replace modular components on a target satellite using a free-floating servicing platform and a 6-DOF robotic manipulator.

## 2. Functional Requirements

| ID | Requirement | Verification |
|---|---|---|
| OR-01 | The manipulator shall have six revolute joints. | Joint configuration inspection |
| OR-02 | The end effector shall use magnetic coupling. | Attachment simulation |
| OR-03 | The servicing platform shall support free-floating motion. | Dynamics simulation |
| OR-04 | The system shall identify target modules. | Perception test |
| OR-05 | The manipulator shall reach the designated target modules. | Workspace analysis |
| OR-06 | Manipulator movement shall produce corresponding platform reaction motion. | Dynamics test |
| OR-07 | The system shall demonstrate a component replacement sequence. | Mission simulation |

## 3. Initial Architecture

- Servicing spacecraft: free-floating platform.
- Manipulator: six-degree-of-freedom articulated arm.
- End effector: magnetic coupling mechanism.
- Target: modular satellite with replaceable components.

## 4. Development Constraints

- Initial simulation will use simplified free-floating rigid-body dynamics.
- Full orbital mechanics and propulsion modelling are outside the initial scope.
- Magnetic coupling will initially be represented through a simulated attachment constraint.
- Physical hardware construction is not part of the initial development phase.

## 5. Open Engineering Decisions

- Spacecraft dimensions and mass.
- Manipulator link lengths and joint limits.
- End-effector geometry and coupling strength assumptions.
- Target module dimensions.
- Simulation physics parameters.

These values will be established through engineering calculations and iterative design.

# X3D Robotics Hub

**Live:** https://hagsmac.github.io/x3d.robotics/ (a browser with WebGPU works best; it falls back to WebGL2)

One Franka Panda URDF becomes one X3D 4.1 file. That file carries the whole robot: kinematics, inertia, limits, collision geometry, provenance and live joint bindings. Converting it back to URDF gives exactly the original model. Two engines draw it side by side:

- **Engine A:** [x3d.wgpu](https://github.com/hagopjay/x3d.wgpu), Rust compiled to WebAssembly on WebGPU. It loads `data/hub.x3d` as-is and is posed through the hub's live handles.
- **Engine B:** a WebGL2 renderer that reads the robot's kinematics from the X3D metadata alone. Every frame the page checks them against the Rust kinematics computed from the URDF.

A fault-injected ROS `sensor_msgs/JointState` stream drives a pick-and-place and a 7-DoF null-space sweep. The same model is exported as a UsdPhysics articulation (`data/robot.usda`) for Omniverse and Isaac Sim, and Pixar's usd-core checked that stage (`data/usd_witness.json`).

## Files

| path | what |
|---|---|
| `data/hub.x3d` | the X3D hub (schema `urn:x3d-robotics:2`) |
| `data/robot.usda` | UsdPhysics stage |
| `data/roundtrip.urdf` | URDF regenerated from `hub.x3d` alone |
| `data/panda.urdf` | the source URDF (xacro-expanded; visuals split by material) |
| `data/trajectory.json`, `data/reach.bin`, `data/analysis.json` | the baked plan, reachability and witness ledger |
| `pkg/` | x3d.wgpu built for the browser |

This repository holds the **built site only**. The source (the `x3d-robotics` crate, the bake and the page) is in [hagopjay/x3d.wgpu#67](https://github.com/hagopjay/x3d.wgpu/pull/67). Rebuild with `web/robotics/build.sh` there.

Not verified: an Isaac Sim / Omniverse import, the PhysX mimic attributes, and the ROS 2 (r2r) adapter.

## Licences

Franka Panda description and meshes: [frankaemika/franka_description](https://github.com/frankaemika/franka_description), Apache-2.0. See `data/franka_description/LICENSE` and `NOTICE`. x3d.wgpu is under its own repository's licence.

---
seo_title: "Whole-Body Motion Tracking Pipeline: Mocap Retargeting, Data Cleaning & Sim2Sim"
description: "End-to-end whole-body motion imitation RL pipeline for custom URDF humanoid and bipedal robots, covering model asset conversion, monocular video mocap, GMR retargeting, trajectory cleaning, BeyondMimic and SuperMimic training, and CPU MuJoCo Sim2Sim validation."
title: Whole-Body Motion Tracking
---

# Whole-Body Motion Tracking RL Training Pipeline

This guide is intended for engineering teams developing whole-body motion imitation reinforcement learning (RL) policies for custom humanoid or bipedal URDF robot models. It covers the end-to-end workflow from model asset derivation, monocular RGB video motion capture, kinematic retargeting, reference trajectory cleaning, and policy training to CPU MuJoCo Sim2Sim validation and Sim2Real deployment handoff. It is based on open-source toolchains and the BXI ROS 2 control framework, and does not cover low-level motor firmware calibration or proprietary motion-capture hardware setup.

- Online video motion capture service: [BXI Online Video Mocap](https://mocap.bxirobotics.com/)
- Motion retargeting framework: [MelodyAI/GMR](https://github.com/MelodyAI/GMR)
- Single-motion RL training (BeyondMimic): [HybridRobotics/whole_body_tracking](https://github.com/HybridRobotics/whole_body_tracking)
- Multi-motion RL training (SuperMimic): [HybridRobotics/supermimic](https://github.com/HybridRobotics/supermimic)
- Sim2Sim and real-robot control framework: [bxirobotics/bxi_controller_ros2](https://github.com/bxirobotics/bxi_controller_ros2)

!!! danger "Complete Sim2Sim closed-loop validation first; never deploy an unverified policy directly to hardware"
    Convergence in GPU-parallelized training does not guarantee stable execution on a real control stack. Joint-order mismatches, observation frame errors, control-loop jitter, or dynamics parameter discrepancies can cause violent oscillations or falls on physical hardware.

    Every custom URDF policy must pass closed-loop Sim2Sim acceptance testing in standalone CPU MuJoCo over the ROS 2 communication topology first. Before moving to hardware debugging, install a physical safety gantry with a suspension tether and verify that the emergency stop is functional.

## Supported Environment

| Item | Requirement |
|---|---|
| Operating system | Ubuntu Linux (see the [ELF3 Motion Control Development Guide](../elf3/developer/motioncontrol.md) for the ROS 2 control environment) |
| Input model assets | Custom robot `URDF` (`.urdf`) and complete 3D meshes (`.stl` / `.obj`) with accurate masses, inertias, and joint limits |
| Motion capture source | Monocular RGB demonstration video (recommended: 1080p, constant 30 FPS, `.mp4`), exported as `.npz` via [mocap.bxirobotics.com](https://mocap.bxirobotics.com/) |
| Retargeting environment | Runs on CPU; `MelodyAI/GMR` (MuJoCo + Mink, Python 3.10 / Conda + `pip install -e .`) with legitimately licensed SMPL-X body model files |
| Policy training hardware | NVIDIA GPU workstation; Isaac Lab v2.1.0 for the single-motion track, or `mjlab` + MuJoCo Warp (managed with `uv`) for the multi-motion track |
| Sim2Sim validation environment | Linux PC + ROS 2 + `bxi_ros2_pkg` + `bxi_controller_ros2` (CPU MuJoCo node and ONNX inference node) |

## End-to-End Pipeline

The engineering pipeline for whole-body motion tracking on a custom URDF consists of six sequential stages. Treat the original `URDF` as the single source of truth for physical parameters, derive the downstream `MJCF` (`.xml`) and `USD` (`.usd`) assets first, and then progress through capture, retargeting, data cleaning, policy training, and Sim2Sim validation.

```mermaid
flowchart TD
    S0["1. Robot Model Asset Preparation (URDF to MJCF .xml / USD .usd)"]
    S1["2. Monocular RGB Capture and Online Mocap (mocap.bxirobotics.com to .npz)"]
    S2["3. Motion Retargeting (MelodyAI/GMR outputs robot .pkl)"]
    S3["4. Data Cleaning and Physical Refinement (Filter / Grounding / Self-Collision / CoM / Foot Skate)"]
    DEC{"5. Policy Training Track Selection"}
    S4A["5.1 Single-Motion Training: BeyondMimic (Isaac Lab v2.1.0 + RSL-RL PPO)"]
    S4B["5.2 Multi-Motion Training: SuperMimic (mjlab + MuJoCo Warp + BPTT)"]
    S5["6. Sim2Sim Closed-Loop Validation (bxi_controller_ros2 + CPU MuJoCo + .onnx)"]
    REAL["Sim2Real Deployment Handoff (Switch to _hw Launch Config and Safety Interlocks)"]

    S0 --> S2
    S0 --> S4A
    S0 --> S4B
    S0 --> S5
    S1 --> S2 --> S3 --> DEC
    DEC -->|"Single motion or first end-to-end bring-up"| S4A
    DEC -->|"Single policy covering a multi-motion library"| S4B
    S4A --> S5
    S4B --> S5
    S5 --> REAL
```

1. **Model asset preparation**: Derive both `MJCF` (`.xml`) and `USD` (`.usd`) from the same `URDF`, keeping inertias, limits, collision geometries, and DOF ordering unified.
2. **Video capture and online motion capture**: Record RGB demonstration clips following monocular 3D pose estimation guidelines, and obtain 3D human skeleton `.npz` files from the online service.
3. **Motion retargeting**: Use open-source `GMR` to map human motion onto the custom robot's `MJCF` kinematic tree and output joint-space `.pkl` trajectories.
4. **Data cleaning and physical feasibility refinement**: Remove frame jumps, ground floating or penetration, self-collisions, statically unstable center-of-mass (CoM) poses, and stance-phase foot skating.
5. **RL policy training**: Choose BeyondMimic (single-motion) or SuperMimic (multi-motion) based on project scope, train the policy, and export `.onnx`.
6. **Sim2Sim validation and Sim2Real handoff**: Align deployment interfaces and complete closed-loop CPU MuJoCo validation in `bxi_controller_ros2` before switching to `_hw` launch files on the physical robot.

## 1. Robot Model Asset Preparation

The original `URDF` serves as the single authoritative source of truth. Downstream retargeting engines, GPU training simulators, and CPU validation simulators require different model formats, so prepare all three asset formats synchronously from the same physical parameters before starting:

| Model Format | Target Modules and Toolchains | Key Technical Requirements |
|---|---|---|
| `URDF` + 3D meshes (`.urdf` / `.stl` / `.obj`) | Authoritative kinematic and dynamic definition, `bxi_ros2_pkg/description/` | Clean link frames and valid visual/collision mesh paths; serves as the sole physical parameter source for `MJCF` and `USD` |
| `MJCF` (`.xml`) | `GMR` retargeting, `SuperMimic` (`mjlab` / MuJoCo Warp) training, `bxi_controller_ros2` Sim2Sim validation | Root link (e.g., `pelvis` or `base_link`) must declare a floating base `<freejoint/>`; accurately define actuator parameters, IMU sites, and contact geoms |
| `USD` (`.usd`) | `BeyondMimic` (Isaac Lab v2.1.0) training | Generated via the official Isaac Lab URDF converter or Isaac Sim GUI, preserving physical materials, joint drive attributes, and collision hierarchies |

Complete these four pre-flight engineering checks before starting retargeting or training:

1. **Mass and inertia tensor verification**: Never use placeholder masses or default diagonal inertias. Every link's mass (`kg`), center-of-mass offset (`m`), and inertia tensor must match the real mechanical assembly or CAD properties, and every inertia matrix must be positive definite and satisfy triangle-inequality constraints. Distorted mass distribution skews CoM dynamics and destabilizes Sim2Real transfer.
2. **Joint limits, torque limits, and rotor inertia (`armature`)**: Mechanical position limits (`rad`), maximum angular velocities (`rad/s`), and peak/continuous torque limits (`N·m`) must match the actual hardware and actuators. Accurately specify reflected motor rotor inertia `armature` (`kg·m²`) at the joint output shaft—it directly governs simulation dynamics and the natural-frequency-based PD gains used in BeyondMimic.
3. **Collision geometry integrity**: Carefully audit collision shapes on the soles, shins, thighs, pelvis, torso, and arms. Prefer simplified geometric primitives (Box / Capsule / Cylinder) or clean convex decompositions so foot-ground contact planes stay flat without penetration and limb-to-limb self-collisions are reliably detected.
4. **Cross-pipeline DOF joint-order consistency**: Establish one canonical global joint index table upfront and verify alignment across all four stages (write an explicit remapping layer wherever orders differ):
    - The MJCF depth-first traversal (DFS) joint order exported by `GMR`;
    - The Articulation joint order parsed by Isaac Lab (BeyondMimic) or `mjlab` (SuperMimic);
    - The observation vector and action output order inside the exported `.onnx` policy;
    - The actuator command array order sent by `bxi_controller_ros2` to the low-level interface.

!!! warning "Correct visual rendering does not mean the dynamics model is valid"
    Seeing the robot meshes load cleanly in a viewer does not verify masses, inertias, collision geometries, or `armature`. Always drop the robot under gravity or run a zero-torque / high-damping standing test in MuJoCo for several seconds to confirm stable ground contact, no ground penetration or solver blow-up, and no unintended self-collisions before moving on.

## 2. Video Capture Guidelines and Online Motion Capture

Monocular RGB video quality directly determines 3D human pose estimation accuracy and the amount of cleanup required in Section 4. Prepare the filming area and camera placement according to the guidelines below before recording.

### 2.1 Video Capture Guidelines

| Capture Aspect | Recommended Standard | Anti-Patterns and Common Failure Modes |
|---|---|---|
| Camera mount and lens | Mount the camera on a fixed tripod with a level horizon; use a standard focal-length, distortion-free lens | Handheld tracking, zooming, panning/tilting, or ultra-wide/fisheye lenses, which induce tilted ground normals and depth drift |
| Resolution and frame rate | Recommended 1080p, constant 30 FPS `.mp4`; if shooting at 60 FPS, keep a constant timebase and downsample cleanly | Low-resolution heavily compressed clips, variable frame rate (VFR) recording, or severe motion blur |
| Framing and margin | Keep the performer completely in frame from head to toe with generous margins covering jump peaks and full arm extensions | Feet, ankles, or raised hands clipping outside frame boundaries, triggering end-effector extrapolation spikes |
| Lighting and background | Bright, even diffuse lighting; uncluttered background with strong contrast against the performer's clothing | Heavy backlighting, harsh floor shadows, mirrors, or reflective floors that disrupt silhouette segmentation and ground-height estimation |
| Subject count and attire | Strictly one performer in frame throughout the clip; wear form-fitting athletic clothing so shoulder, elbow, hip, knee, and ankle joints remain clearly visible | Bystanders entering the background and causing ID switches; loose robes, long coats, skirts, or clothing blending into the background |
| Occlusion and start/end pose | Clear all obstacles from the capture area; favor front or three-quarter front angles to minimize prolonged side-view self-occlusion; begin and end each clip in a natural neutral standing pose | Tables, chairs, or pillars occluding the lower limbs; starting or ending mid-stride or half out of frame |
| Clip duration and segmentation | Keep each clip between 5 and 30 seconds, following a "one clip per motion" rule | Multi-minute unedited continuous recordings that increase processing overhead and complicate per-motion cleaning |

### 2.2 Downloading Online Motion Capture Data

Use the BXI online video motion capture service at [https://mocap.bxirobotics.com/](https://mocap.bxirobotics.com/) to extract 3D human motion sequences:

1. Open [https://mocap.bxirobotics.com/](https://mocap.bxirobotics.com/).
2. Upload a single-person full-body RGB demonstration video recorded according to Section 2.1.
3. Wait for the cloud pipeline to complete 3D human skeleton extraction.
4. Download the generated motion-capture output file (typically in `.npz` format).

!!! note "Web portal operations and limits"
    Specific account sign-in methods, UI button labels, job queue behavior, and single-file upload limits are governed by the live web interface at [https://mocap.bxirobotics.com/](https://mocap.bxirobotics.com/).

### 2.3 Inspecting Exported `.npz` Structure and Coordinate Conventions

Before feeding the downloaded `.npz` file into `GMR`, inspect its keys, array shapes, frame rate, and coordinate convention with Python:

```bash
# Inspect keys, array shapes, and dtypes in the exported .npz file
python3 -c '
import numpy as np
d = np.load("motion.npz", allow_pickle=True)
for k in d.files:
    v = d[k]
    shape = getattr(v, "shape", None)
    dtype = getattr(v, "dtype", type(v))
    print(f"{k}: shape={shape}, dtype={dtype}")
'
```

Two standard 3D parametric human skeleton formats are widely used and must be distinguished clearly before connecting downstream tools:

- **SMPL-H format (52 joints)**:
    - `poses`: typically shape `(T, 52, 3)` or flattened `(T, 156)`, storing axis-angle rotations (`rad`) for 52 joints per frame (1 root + 21 body joints + 30 finger joints);
    - `trans`: shape `(T, 3)`, world-frame root translation (`m`), typically in a **Y-up** coordinate system;
    - `betas`: shape `(16,)` or `(1, 16)`, body shape parameters;
    - `mocap_framerate`: scalar capture frame rate (e.g., `30`).
- **SMPL-X format (55 joints)**:
    - Commonly stores split keys such as `root_orient` (root orientation), `pose_body` (21 body joints), and `trans` (root translation), typically following a **Z-up** coordinate convention in the downstream `GMR` pipeline.

## 3. Motion Retargeting (GMR)

The retargeting stage uses the open-source framework **GMR** (General Motion Retargeting, [MelodyAI/GMR](https://github.com/MelodyAI/GMR) | [arXiv:2510.02252](https://arxiv.org/abs/2510.02252)). Built on **MuJoCo** and **Mink** differential inverse kinematics (running in real time on CPU), GMR applies body-part-level Non-Uniform Local Scaling and a two-stage hierarchical IK solver—first aligning the root, torso, and coarse limb poses, then refining foot and hand end-effector poses—to map human skeleton motion onto the target robot kinematic tree. `MelodyAI/GMR` ships with built-in BXI `elf3` assets and multi-format IK configs, ready to use directly for ELF3 or as a reference template for custom robots.

`MelodyAI/GMR` natively supports the following input formats:

- **SMPL-X / AMASS / OMOMO** (`.npz` / `.pkl`, via `scripts/smplx_to_robot.py` and batch script `scripts/smplx_to_robot_dataset.py`; place legitimately licensed SMPL-X body model files such as `SMPLX_NEUTRAL.pkl` under `assets/body_models/smplx/` before running);
- **BVH** (offline mocap formats such as LAFAN1, Nokov, and SOMA via `scripts/bvh_to_robot.py --format <lafan1|nokov|soma>`, and Xsens offline BVH via `scripts/xsens_bvh_to_robot.py`);
- **FBX** (e.g., OptiTrack captures converted to `.pkl` via `third_party/poselib/fbx_importer.py` and retargeted via `scripts/fbx_offline_to_robot.py`).

!!! warning "Verify SMPL-H vs. SMPL-X keys and coordinate axes before running GMR"
    `load_smplx_file` in `MelodyAI/GMR` already normalizes packed AMASS `.npz` files—automatically extracting `root_orient = poses[:, :3]` and `pose_body = poses[:, 3:66]` from a 2D `(N, >=66)` `poses` array and accepting `mocap_framerate`—provided `trans`, `betas`, and `gender` are present and the trajectory is in the **Z-up** coordinate convention.

    Before retargeting, inspect the `.npz` downloaded from `mocap.bxirobotics.com`. If the file is raw Y-up SMPL-H (e.g., 3D `(T, 52, 3)` `poses`, missing `gender`, or Y-up coordinates), do not naively truncate or zero-pad between 52-joint and 55-joint dimensions; flatten `poses`, populate the required keys, and rotate global orientation and root translation from Y-up to Z-up. If dexterous hand joints are required, apply a proper SMPL-H-to-SMPL-X topology conversion.

### 3.1 Four-Step Custom Robot Integration

Replace `<your_robot>` below with a lowercase identifier for your custom robot (if targeting BXI ELF3, you can use the built-in `--robot elf3` configuration directly).

1. **Deploy MJCF assets**: `GMR` loads MuJoCo `MJCF` (`.xml`) directly rather than raw URDF. Place your validated custom `.xml` from Section 1 (confirming `<freejoint/>` on the root link along with accurate joint limits and collision geoms) and mesh files into `assets/<your_robot>/` (see the built-in `assets/elf3/xml/elf3.xml` as a reference).

2. **Create and tune the IK configuration file**: Under `general_motion_retargeting/ik_configs/`, copy the closest existing template (such as `smplx_to_elf3.json` or `smplx_to_g1.json`) to `smplx_to_<your_robot>.json`, and update these key fields for your XML:
    - `robot_root_name`: root link name in your robot XML (e.g., `"pelvis"`, `"torso_link"`, or `"base_link"`); keep `human_root_name` as `"pelvis"`.
    - `human_height_assumption` (e.g., `1.8`), `human_scale_table`, and optional `root_horizontal_scale` (default `1.0`, decoupling horizontal XY root displacement scaling from vertical pelvis Z scaling): tune per-segment non-uniform scaling factors for thighs, shins, torso, upper arms, and forearms to eliminate stride anomalies or foot skating caused by human-to-robot limb proportion differences.
    - `use_ik_match_table1` / `use_ik_match_table2` and `ik_match_table1` / `ik_match_table2`: define tracking pairs between robot links and human body segments using the format:

        ```text
        "robot_body_name": ["human_body_name", pos_weight, rot_weight, [x, y, z]_offset, [w, x, y, z]_quat_offset]
        ```

        Note that `[w, x, y, z]_quat_offset` uses **scalar-first (`wxyz`)** quaternion order to correct local axis misalignment between robot links and the human skeleton. If arms or thighs intrude into the torso during preview, add outward clearance via `[x, y, z]_offset`.

3. **Register the robot in `params.py` and entry scripts**: Edit `general_motion_retargeting/params.py` to register `<your_robot>` in all four dictionaries, and add `<your_robot>` to the `--robot` `choices` list in `scripts/smplx_to_robot.py` (or the corresponding entry script):
    - `ROBOT_XML_DICT`: path to the `.xml` file inside `assets/<your_robot>/`;
    - `IK_CONFIG_DICT`: path to the JSON config from Step 2 under the corresponding input format key (e.g., `"smplx"`, `"bvh_lafan1"`, or `"bvh_soma"`);
    - `ROBOT_BASE_DICT`: robot root link name;
    - `VIEWER_CAM_DISTANCE_DICT`: default camera distance for the MuJoCo preview viewer (e.g., `2.0` or `3.0`).

4. **Run retargeting and visually inspect**: Inside your Python environment where `pip install -e .` has been installed, launch the real-time MuJoCo preview and save the retargeted trajectory (replace placeholders with local paths):

    ```bash
    # Run single-clip retargeting and preview at native speed in MuJoCo
    python scripts/smplx_to_robot.py \
      --smplx_file <input_motion.npz> \
      --robot <your_robot> \
      --save_path <output.pkl> \
      --rate_limit
    ```

    `scripts/smplx_to_robot.py` enables per-frame SMPL-X foot grounding by default (adjustable via `--ground_clearance`, default `0.058` m, or disabled via `--no_offset_to_ground` to preserve airborne jump heights). Inspect torso orientation, limb alignment, sole height, and body clearances in the viewer, and iteratively tune `human_scale_table`, weights, and offsets until no obvious distortion or interpenetration remains. The repository also includes `scripts/motion_postprocess.py` (preview-level quality diagnostics and smoothing post-processing) and `scripts/batch_gmr_pkl_to_csv.py` (batch conversion to BeyondMimic `.csv`).

### 3.2 Retargeted `.pkl` Fields and Conventions

The `.pkl` file exported by `GMR` is a Python dictionary containing:

| Field | Shape / Type | Physical Meaning and Integration Notes |
|---|---|---|
| `fps` | scalar | Trajectory sampling rate (`Hz`) |
| `root_pos` | `(T, 3)` | World-frame root position (`m`) |
| `root_rot` | `(T, 4)` | World-frame root orientation quaternion; `smplx_to_robot.py` and `smplx_to_robot_dataset.py` save `xyzw`, whereas other scripts may keep `wxyz`—explicitly verify component order before connecting downstream training frameworks |
| `dof_pos` | `(T, num_dof)` | Joint angle trajectory (`rad`), ordered by MJCF kinematic-tree depth-first traversal (DFS) |
| `local_body_pos` / `link_body_list` | optional array / list | Local link positions and link name list; usually populated by batch dataset scripts, but may be `None` in single-file quick scripts |

## 4. Data Cleaning and Physical Feasibility Refinement

Purely kinematic retargeting approximates geometric pose only—it does not enforce rigid-body dynamics, ground friction, or self-collision constraints. Feeding uncleaned trajectories directly into RL leads to collapsed tracking rewards, severe actuator spikes, or policies that fail Sim2Real transfer. Systematically detect and fix all five defect classes below before moving to Section 5.

| # | Defect Category | Typical Symptoms and Root Causes | Failure Mechanism in RL Training |
|---|---|---|---|
| 1 | Trajectory smoothing and jump filtering | High-frequency frame jitter, or single-frame teleports from occlusion, IK branch switches, or quaternion `q` / `-q` sign flips | Finite-difference target velocities (`Δq / Δt`) explode on single-frame jumps, triggering action-rate penalties, actuator saturation, or early termination |
| 2 | Ground contact height and floating/penetration | Stance foot hovers above ground (floating) or sole/ankle geometry sinks below `z = 0` (penetration) | Floating targets are physically unreachable and cause hopping artifacts; ground penetration generates huge normal impulses that launch or topple the robot |
| 3 | Self-collision detection and avoidance | Hands/forearms clip into pelvis or chest, or thighs/knees intersect (robot shells and actuators are typically bulkier than human limbs) | Physics engines apply rigid repulsion forces or trigger self-collision termination; intersecting targets cause joint jamming and repeated falls |
| 4 | Support-foot CoM / ZMP balance refinement | During single-leg stance, slow squats, or static holds, CoM projection falls outside the support polygon without compensating momentum | Statically unstable references inevitably tip over in physics simulation, causing frequent early resets, poor convergence, or unintended recovery steps |
| 5 | Stance-phase foot-skate suppression and pinning | Load-bearing stance foot drifts horizontally on the floor (from monocular root translation drift or human-robot leg length mismatch) | Real ground friction prevents sideways sliding under load; commanding lateral foot slip causes stumbles or micro-hopping gaits that break Sim2Real |

### 4.1 Step-by-Step Engineering Fixes

1. **Trajectory smoothing and jump filtering**:
    - First enforce quaternion sign continuity (flip `q_t` whenever `dot(q_t, q_{t-1}) < 0`) and unwrap joint angles.
    - Detect single-frame outliers using angular-velocity thresholds or median filtering and replace them via neighborhood interpolation.
    - Apply zero-phase low-pass filtering (such as Savitzky-Golay or Butterworth `filtfilt`) to translations and joint angles, and smooth rotations with SLERP or exponential-map filtering. Tune the cutoff frequency carefully so crisp dynamic features like foot strikes and sudden stops are not washed out.

2. **Ground contact height and floating/penetration correction**:
    - Run forward kinematics (FK) frame by frame on the target robot model to compute the lowest foot-sole collision height `z_min(t)` at every frame.
    - For motions where at least one foot remains in contact throughout, adjust `root_pos[:, 2]` using a global offset or smooth piecewise-stance interpolation so stance feet rest cleanly on `z = 0`.
    - For motions with genuine flight phases (such as jumping), segment flight intervals first and preserve their true airborne height rather than pulling the robot down to the floor.

3. **Self-collision detection and avoidance**:
    - First return to `GMR` to refine `human_scale_table` and add outward `[x, y, z]_offset` clearances in `ik_configs` for collision-prone links so systematic intersections are eliminated upstream.
    - Enable self-collision avoidance constraints during IK solving or post-processing optimization.
    - Run a frame-by-frame MuJoCo FK collision scanner across the entire clip to log all colliding intervals and link pairs, then locally adjust affected joint angles or trim unrecoverable segments.

4. **Support-foot CoM / ZMP balance refinement**:
    - Compute the robot's true CoM via FK using real URDF / MJCF link masses and inertias. Verify that the horizontal CoM projection (for quasi-static poses) or ZMP / Capture Point (for dynamic motions) stays inside the support polygon.
    - Correct global pitch or roll tilt drift introduced by monocular video capture.
    - Smoothly optimize `root_pos` and torso lean to pull CoM back into the support region; discard or re-record extreme motions that exceed the hardware's mass distribution or torque envelope.

5. **Stance-phase foot-skate suppression and pinning**:
    - Tune lower-limb `human_scale_table` factors in `GMR` first to remove most stride-to-leg-length mismatch.
    - Automatically detect stance contact intervals using a dual criterion: sole height near `z = 0` and horizontal sole speed below threshold.
    - Pin the stance foot target `(x, y, z)` to its touchdown coordinates throughout each stance interval (with smooth blending at touchdown and liftoff transitions), then re-solve lower-body IK and horizontal root trajectory so the load-bearing foot remains firmly planted.

## 5. Reinforcement Learning Policy Training

Once reference trajectories are cleaned, select between **BeyondMimic** and **SuperMimic** based on motion library size, compute budget, and first-bring-up maturity requirements:

| Comparison Aspect | Track A: BeyondMimic (Single-Motion Priority) | Track B: SuperMimic (General Multi-Motion Policy) |
|---|---|---|
| Typical use cases | Single flagship motion or a small set of standalone demonstrations (e.g., specific dances, dynamic stunts, first closed-loop bring-up) | One unified policy covering dozens to thousands of heterogeneous motions for general whole-body control |
| Official open-source repos | Training: [HybridRobotics/whole_body_tracking](https://github.com/HybridRobotics/whole_body_tracking) (archived read-only); C++ deployment reference: [HybridRobotics/motion_tracking_controller](https://github.com/HybridRobotics/motion_tracking_controller) | Training: [HybridRobotics/supermimic](https://github.com/HybridRobotics/supermimic) (Apache-2.0; requires sibling clone of [HybridRobotics/mjlab_research](https://github.com/HybridRobotics/mjlab_research)); core framework: [mujocolab/mjlab](https://github.com/mujocolab/mjlab) |
| Simulator and algorithm stack | Isaac Lab v2.1.0 + RSL-RL (PPO) model-free RL | `mjlab` + MuJoCo Warp (no Omniverse dependency, native `MjModel` / `MjData`); jointly trains a single differentiable world model and optimizes policies via short-horizon BPTT analytic gradients |
| Training efficiency and physics fidelity | High single-motion tracking accuracy and convergence stability; exported `.onnx` embeds complete control metadata for low-friction deployment | Paper reports over 1,000x GPU compute reduction versus large-scale model-free baselines, training large motion libraries (e.g., LAFAN1 / BONES-SEED) in minutes to roughly 3 hours on a single GPU; shares the MuJoCo physics core with CPU Sim2Sim |
| Engineering maturity recommendation | Mature ecosystem and troubleshooting references; **recommended first choice when establishing your first custom URDF Sim2Real loop** | Newer open-source codebase with fewer out-of-the-box custom robot templates; requires MuJoCo / `mjlab` engineering familiarity (see community references [CuboiLeo/SuperMimic-Reproduced](https://github.com/CuboiLeo/SuperMimic-Reproduced) and [miao-org/awesome-supermimic](https://github.com/miao-org/awesome-supermimic)) |

### 5.1 Single-Motion Training: BeyondMimic

BeyondMimic runs on **Isaac Lab v2.1.0**. Clone `HybridRobotics/whole_body_tracking` outside the Isaac Lab directory and install it in editable mode inside the Isaac Lab Python environment:

```bash
# Install in editable mode from the whole_body_tracking repository root
python -m pip install -e source/whole_body_tracking
```

Replacing the default G1 robot with your custom URDF requires five steps:

1. **Convert reference motion and upload to W&B Registry**: Convert the cleaned trajectory from Section 4 into BeyondMimic's generalized-coordinate `.csv` format (Unitree / LAFAN1 convention), strictly verifying that its joint columns match the target robot's Isaac Lab Articulation joint order. Run the conversion script to compute maximal link coordinates via Isaac Lab FK and upload the resulting `.npz` to Weights & Biases Registry (`wandb-registry-motions`):

    ```bash
    # Convert generalized-coordinate CSV via Isaac Lab FK to maximal-coordinate NPZ and upload to W&B Registry
    python scripts/csv_to_npz.py \
      --input_file {motion_name}.csv \
      --input_fps 30 \
      --output_name {motion_name} \
      --headless
    ```

2. **Convert robot assets (URDF to USD)**: Place the custom URDF and 3D meshes under `source/whole_body_tracking/whole_body_tracking/assets/<robot_name>/`, then generate the `.usd` file using the official Isaac Lab URDF conversion utility or Isaac Sim GUI.

3. **Create the robot configuration (modeled on `g1.py`)**: Under `source/whole_body_tracking/whole_body_tracking/robots/`, create `<robot>.py` modeled after `g1.py`, specifying `ArticulationCfg` (pointing to your custom `.usd` or URDF), `default_joint_pos`, joint and torque limits, motor `armature`, `action_scale`, and PD gains. Retain the natural-frequency PD parameterization from `g1.py` using `NATURAL_FREQ` and `DAMPING_RATIO`:

    ```text
    stiffness = armature × NATURAL_FREQ²
    damping   = 2 × DAMPING_RATIO × armature × NATURAL_FREQ
    ```

4. **Adapt task and MDP configurations**: Update `tasks/tracking/config/<robot>/flat_env_cfg.py`, `tasks/tracking/tracking_env_cfg.py`, and `tasks/tracking/mdp/{commands,observations,rewards,terminations,events}.py`:
    - Point `scene.robot` to your custom robot configuration and register a new Gym task ID (e.g., `Tracking-Flat-<Robot>-v0`);
    - Explicitly set `anchor_body_name` (such as the pelvis or torso link, providing a local reference frame that eliminates global position drift in Sim2Real) and `body_names` (the key tracked body links);
    - Review and adapt observations (`observations.py`), link pose/velocity tracking and action-smoothness rewards (`rewards.py`), fall/tilt/tracking-error early terminations (`terminations.py`), adaptive sampling and initial-state randomization (`commands.py`), and domain randomization (`events.py`) to your robot's dynamics.

5. **Train, replay-verify, and export ONNX**:

    ```bash
    # Launch headless PPO training (replace placeholders with your task ID, W&B org, and motion name)
    python scripts/rsl_rl/train.py \
      --task=<TASK_ID> \
      --registry_name=<org>/wandb-registry-motions/<motion> \
      --headless \
      --logger wandb

    # Run simulation playback verification after training completes
    python scripts/rsl_rl/play.py \
      --task=<TASK_ID> \
      --wandb_path=<run>
    ```

    Once playback passes, export the `.onnx` model via `source/whole_body_tracking/whole_body_tracking/utils/exporter.py` (`attach_onnx_metadata`). The exported `.onnx` embeds joint order, PD gains, `action_scale`, `anchor_body_name`, `body_names`, and observation/action dimensions, and its `forward()` graph can directly output reference motion frames for downstream controllers (`motion_tracking_controller` or `bxi_controller_ros2`) to load or cross-check.

!!! note "URDF-to-USD converter paths vary by Isaac Lab version"
    Script paths for URDF-to-USD conversion differ across Isaac Lab releases. Always follow the official documentation for your installed Isaac Lab v2.1.0 build or use the Isaac Sim GUI importer rather than copying legacy script paths.

### 5.2 Multi-Motion Training: SuperMimic

SuperMimic ([arXiv:2610.28480](https://arxiv.org/abs/2610.28480) | [Project Page](https://supermimic.github.io/)) is built on `mjlab` and MuJoCo Warp, requiring neither Isaac Sim nor Omniverse.

1. **Prepare source code and environment**: Clone [HybridRobotics/supermimic](https://github.com/HybridRobotics/supermimic) and clone [HybridRobotics/mjlab_research](https://github.com/HybridRobotics/mjlab_research) as a **sibling directory**, then sync the Python environment with `uv`.

2. **Integrate the custom MJCF and task config**: Connect your validated MJCF `.xml` from Section 1 (including full inertias, collision geoms, joint limits, `armature`/damping, and PD actuators) into `mjlab` / `supermimic`. Use the official G1 reference tasks `SuperMimic-GenCoord-G1` (generalized-coordinate tracking) and `SuperMimic-MaxCoord-G1` (maximal-coordinate tracking) as templates for your custom robot and task configuration.

3. **Build the multi-motion `.npz` dataset**: Use the batch `GMR` retargeting and Section 4 cleaning workflow to assemble multiple clips into a `.npz` motion library following your robot's unified DOF ordering.

4. **Run training and playback verification**:

    ```bash
    # Launch single-GPU multi-motion training (replace GPU ID, task ID, and run description)
    CUDA_VISIBLE_DEVICES=<GPU_ID> uv run src/supermimic/scripts/train.py \
      <TASK_ID> \
      --runner.run_name <description>

    # Verify trained policy playback from a W&B run path
    uv run src/supermimic/scripts/play.py \
      <TASK_ID> \
      --wandb-path <RUN_PATH>
    ```

5. **Export deployment weights**: Export the converged policy to `.onnx` or a checkpoint and proceed to Section 6 for standalone CPU MuJoCo Sim2Sim validation.

!!! note "Verify custom robot paths and local dataset flags against your cloned revision"
    `HybridRobotics/supermimic` is actively evolving; internal config file paths for custom robots and CLI flags for local `.npz` datasets may vary across commits and community forks. Always inspect the README and `src/supermimic/` source in your cloned repository before configuring runs.

## 6. Sim2Sim Validation and Sim2Real Deployment Handoff

BXI provides a unified ROS 2 control framework for both Sim2Sim validation and real-robot deployment: [bxirobotics/bxi_controller_ros2](https://github.com/bxirobotics/bxi_controller_ros2) (paired with the base ROS 2 binary package `bxi_ros2_pkg`). If you stay strictly within BeyondMimic's official C++ deployment stack, you may also reference [HybridRobotics/motion_tracking_controller](https://github.com/HybridRobotics/motion_tracking_controller), which builds on ROS 2 Jazzy and [legged_control2](https://qiayuanl.github.io/legged_control2_doc/).

### 6.1 Workspace and Core Module Layout

The responsibilities across `bxi_controller_ros2` and `bxi_ros2_pkg` are organized as follows:

```text
bxi_ros2_pkg / bxi_controller_ros2
├── description/              # URDF, MuJoCo MJCF (.xml), and 3D mesh assets (e.g., elf3_dof29, elf3_dof31)
├── mujoco/                   # ROS 2 CPU MuJoCo physics simulation node (hosts Sim2Sim)
├── communication/            # Custom ROS 2 messages (.msg): joint states, IMU, foot contact forces, actuator commands
├── hardware/                 # Real-robot hardware driver nodes (including hardware_arm; udev rules such as /dev/ttyIMU)
├── remote_controller/        # Teleop input node (gamepad /dev/input/js0 or keyboard; unified across sim and hardware)
└── src/
    └── bxi_example_py_elf3/  # Reference Python RL inference package (place .onnx under policy/; C++ nodes also supported)
```

### 6.2 Integrating a Custom MJCF Model and `.onnx` Policy

1. **Deploy custom robot descriptions**: Place the MJCF `.xml`, URDF, and 3D mesh assets matching your training model exactly into `description/`, and configure the `mujoco` simulation node to load your custom `.xml` following the existing launch files in the repository.
2. **Create a custom policy package and load `.onnx`**: Copy the `src/bxi_example_py_elf3` template into a package named for your custom robot, place the `.onnx` exported in Section 5 under `policy/`, and adapt sensor subscriptions and actuator command publications to match `communication/` message definitions and the `bxi_example_py_elf3` reference implementation.

!!! note "Confirm launch arguments and custom message fields in source"
    Exact launch argument names for pointing the `mujoco` node to a custom `.xml`, as well as field names inside `communication/` `.msg` files, can evolve across `bxi_ros2_pkg` and `bxi_controller_ros2` releases. Check the launch files and `src/bxi_example_py_elf3` source in your local checkout before integrating.

### 6.3 Five Pre-Launch Interface Alignment Checks

Verify all five interface items below before launching the policy in simulation:

1. **Joint-order mapping**: The actuator command array sent to the low-level interface must match the robot model and training code 100%; joint-order mismatches are the single most common high-severity failure mode in Sim2Sim and hardware deployment.
2. **Observation vector consistency**: Audit every observation dimension—element order, local vs. world frame definition, physical units (`rad`, `rad/s`, `m/s²`), history stack length, and scaling factors—against the training environment.
3. **Control parameters and loop rate**: Confirm that `Kp`, `Kd`, `default_joint_pos`, `action_scale`, and the control frequency (e.g., `50 Hz`) match training. For BeyondMimic policies, parse the embedded `.onnx` metadata directly to cross-check these values.
4. **Reference phase and command interface**: Verify that motion-tracking phase inputs or teleoperation command tensors match the policy's input specification.
5. **Releasing simulation virtual suspension**: MuJoCo starts with a virtual suspension holding the robot aloft by default. Once initialization stabilizes, issue the suspension-release command so the robot lands cleanly before engaging the RL motion policy.

### 6.4 Launching Sim2Sim and Runtime Monitoring

Start the simulation launch file without the `_hw` suffix (topic namespace prefix `simulation/`). The example below uses `bxi_example_py_elf3`; substitute your custom package and launch file names:

```bash
# Source ROS 2 and workspace environments (adjust paths to your local setup)
source /opt/ros/humble/setup.bash
source /opt/bxi/bxi_ros2_pkg/setup.bash
source ./install/setup.bash

# Launch CPU MuJoCo Sim2Sim and the RL policy node (without _hw suffix)
ros2 launch bxi_example_py_elf3 example_dance.launch.py
```

After triggering the policy through `remote_controller`, monitor three key areas in the MuJoCo viewer and terminal logs:

- Balance stability and motion-tracking fidelity across standing and dynamic motion transitions;
- Whether joint positions, angular velocities, or commanded torques approach or persistently saturate limits;
- Real-time execution metrics: monitor per-cycle `control_runtime`, control-thread **P99 wakeup latency**, and `/proc/stat` CPU utilization to confirm deterministic loop timing without significant jitter.

### 6.5 Sim2Real Deployment Handoff and Built-in Safety Mechanisms

`bxi_controller_ros2` shares a unified codebase between simulation and hardware. Once Sim2Sim acceptance passes, you do not need to rewrite RL control logic—simply switch to the `_hw`-suffixed launch file (e.g., `example_dance_hw.launch.py` or `example_walk_hw.launch.py`), which automatically switches the topic namespace from `simulation/` to `hardware/`.

Before starting physical hardware tests, review these three Sim-vs-Real behavioral differences and three built-in hardware safety interlocks:

| Category | Mechanism / Item | Sim-vs-Real Behavior Differences and Engineering Constraints |
|---|---|---|
| Sim-vs-Real difference | Virtual Suspension | Active only in MuJoCo simulation and ignored on hardware; physical testing must use a safety gantry and suspension tether |
| Sim-vs-Real difference | Global Odometry (`odom` / `odm`) | Available in MuJoCo for early debugging, but absent on physical hardware; policies targeting hardware must never depend on global odometry observations |
| Sim-vs-Real difference | Foot Contact Force (`touch_sensor`) | MuJoCo reports physical contact forces, whereas hardware provides only coarse estimates; avoid tight coupling to exact contact force magnitudes |
| Hardware safety interlock | Comm Watchdog | Automatically disables all motors if no valid control command arrives for over `100 ms`; requires re-initialization before resuming |
| Hardware safety interlock | Error Counter | Trips shutdown at threshold `1000`; adds `+50` per overspeed event, `+100` per overtorque event, and decrements `-1` per valid motor feedback frame (floored at `0`); hitting `1000` immediately disables motors |
| Hardware safety interlock | Position Limits | Reaching a joint position limit does not increment the error counter; the low-level driver blocks further motion past the limit while still allowing recovery back into the safe range |

## Acceptance Checklist

Verify each stage in order—model assets, retargeting and cleaning, training playback, Sim2Sim closed-loop behavior, and real-time safety margins:

1. Custom `URDF`, `MJCF` (`.xml`), and `USD` (`.usd`) share identical physical parameters, and the model stands cleanly in MuJoCo with stable ground contact, no ground penetration, and no unintended self-collisions.
2. Exported `.npz` keys, frame rate, and coordinate convention are verified, and the `GMR`-retargeted `.pkl` shows properly aligned limbs without axis inversions or obvious mesh interpenetration in MuJoCo preview.
3. Cleaned reference trajectories pass all five physical checks: no single-frame spikes or quaternion sign flips, stance feet flush at `z = 0` without penetration, zero self-collision frames, CoM / ZMP within balance envelopes, and no noticeable stance-phase foot skate.
4. Training metrics converge and `play.py` playback executes the full target motion cleanly without triggering early termination.
5. After integrating the exported `.onnx` into `bxi_controller_ros2` CPU MuJoCo Sim2Sim, joint order, observation vector, `Kp`/`Kd`, and control frequency are verified; the robot lands stably after releasing virtual suspension, reproduces the full motion, and stays within safe velocity and torque limits.
6. During Sim2Sim execution, per-cycle `control_runtime` stays well below the control period, P99 wakeup latency remains flat without spikes, and policy observations contain no dependency on global odometry (`odom`).

## Troubleshooting

### Distorted Limbs, Arm-Torso Penetration, or Stride Mismatch After Retargeting

Diagnose these issues during `GMR` preview before entering RL training:

- Check whether the input `.npz` is Y-up SMPL-H data; skipping Y-up-to-Z-up transformation and key remapping causes global root and limb misalignment.
- Inspect `[w, x, y, z]_quat_offset` (scalar-first `wxyz`) for each link in `ik_configs/smplx_to_<your_robot>.json` to fix local axis offsets between robot links and the human skeleton.
- Tune `human_scale_table` to match your robot's leg and arm lengths, and add outward `[x, y, z]_offset` clearance for collision-prone links such as arms and thighs.

### RL Training Fails to Converge, Terminates Early, or Produces Tiptoe Hopping

| Symptom | Common Causes and Diagnostic Actions |
|---|---|
| Immediate early termination or instant collapse at episode start | Verify that `.csv`/`.npz` reference DOF order matches the training Articulation; check `root_rot` quaternion `wxyz` vs. `xyzw` order; check whether single-leg or static poses place CoM outside the support polygon |
| Violent jitter, leg kicks, or continuous torque saturation | Inspect reference trajectories for unfiltered single-frame spikes or quaternion sign flips; verify that `armature` and PD gains (`stiffness`/`damping`) are not oversized |
| Policy learns tiptoe hopping, foot dragging, or hovering gaits | Check reference trajectories for stance-foot floating, ground penetration, or foot skating; complete Section 4 grounding and stance pinning before retraining |
| Continuous global position drift during motion tracking | Confirm that `anchor_body_name` is properly configured as the local reference frame in BeyondMimic and ensure global position error is not leaking into observations |

### GPU Training Replay Succeeds, but CPU MuJoCo Sim2Sim Destabilizes Immediately

Do not blindly increase training domain randomization. Audit deployment interfaces in this order first:

1. **Verify joint mapping and sign conventions**: Send small static position offsets one joint at a time to confirm every joint index and positive rotation direction matches between training and `bxi_controller_ros2`.
2. **Verify control parameters and observation scaling**: Cross-check `Kp`, `Kd`, `default_joint_pos`, `action_scale`, control frequency, and per-dimension observation units/scales against `.onnx` metadata or training configs.
3. **Verify physics model parity**: Confirm that the Sim2Sim `MJCF` `.xml` matches the training model in link masses, CoM offsets, `armature`, joint damping, and foot collision geoms.
4. **Verify loop timing and startup sequence**: Inspect `control_runtime`, P99 wakeup latency, and CPU load to rule out timing overruns, and confirm that virtual suspension is released before activating the RL policy.

### Motors Disable or Stop Responding After Switching to `_hw` Hardware Launch

- Check control-node publish rate and communication latency to verify that the `100 ms` Comm Watchdog is not tripping.
- Inspect driver logs for Error Counter trips (`1000`) caused by transient overspeed (`+50`) or overtorque (`+100`) events; reduce motion amplitude or lower `Kp`/`Kd` and re-validate in Sim2Sim if needed.
- Confirm that the hardware policy does not subscribe to the simulation-only `odom` topic and does not rely on precise `touch_sensor` force readings.

## References

- [BXI Online Video Mocap Service](https://mocap.bxirobotics.com/)
- [GMR Motion Retargeting Repository (MelodyAI/GMR)](https://github.com/MelodyAI/GMR)
- [BeyondMimic Training Repository (HybridRobotics/whole_body_tracking)](https://github.com/HybridRobotics/whole_body_tracking)
- [BeyondMimic C++ Deployment Repository (HybridRobotics/motion_tracking_controller)](https://github.com/HybridRobotics/motion_tracking_controller)
- [SuperMimic Training Repository (HybridRobotics/supermimic)](https://github.com/HybridRobotics/supermimic)
- [SuperMimic Companion Repository (HybridRobotics/mjlab_research)](https://github.com/HybridRobotics/mjlab_research)
- [mjlab Framework Repository (mujocolab/mjlab)](https://github.com/mujocolab/mjlab)
- [BXI ROS 2 Control Framework (bxirobotics/bxi_controller_ros2)](https://github.com/bxirobotics/bxi_controller_ros2)
- [ELF3 Motion Control Development Guide](../elf3/developer/motioncontrol.md)
- [ELF3 Safety Guidelines and Precautions](../elf3/safty.md)
- [Sonic Teleoperation: Real Robot and Simulation](../software/sonic.md)

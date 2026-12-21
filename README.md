# 🎹 Robot Pianist: ROS 2 (Lyrical)

A **4-axis robotic arm that plays the piano**, simulated in **RViz**. Choose a song and a tempo in a custom RViz panel: the arm plans its finger path, computes its joint angles with **inverse kinematics**, presses the keys and every note sounds.

![Robot Pianist in RViz](media/demo.png)
<!-- TODO: add a screenshot of RViz + the panel, and ideally a short GIF of the arm playing -->

## How it works

1. **Choose**: the user picks one of 6 songs and a tempo in the RViz panel.
2. **Plan**: the planner computes the finger path for each note: hover, press, lift, move.
3. **Compute**: inverse kinematics turns each finger position into 4 joint angles.
4. **Play**: the arm moves, the keys go down and each note is played as sound.

## Key figures

| | |
|---|---|
| **4** revolute joints | base, shoulder, elbow, wrist |
| **11** white keys | G3 to C5, 2.5 cm apart, each a prismatic joint (8 mm travel) |
| **6** songs | from *Frère Jacques* to *Ode to Joy* (25 to 51 notes) |
| **50 Hz** | the arm position is recomputed and published every 20 ms |

## Architecture

Two packages in one ROS 2 workspace:

| Package | Type | Role |
|---|---|---|
| `piano_robot` | Python (`ament_python`) | all the robot logic |
| `piano_robot_rviz` | C++ (`ament_cmake`) | the RViz panel (Qt plugin) |

| File | Role |
|---|---|
| `songs.py` | the 6 melodies |
| `kinematics.py` | inverse kinematics (joint angles) |
| `planner.py` | finger trajectory |
| `piano_player.py` | node that drives the arm |
| `piano_sound.py` | node that plays the sound |
| `piano_panel.cpp / .hpp` | Qt panel + class declarations |
| `plugins_description.xml` | declares the RViz plugin |

### Nodes and topics

```
RViz panel (C++/Qt) ── /piano/command ──► piano_player ── /joint_states ──► robot_state_publisher ─► 3D model
        ▲                                     │
        └──── /piano/status, /piano/songs ────┘
                                              └── /piano/note_on ──► piano_sound (aplay)
RViz panel ── /piano/sound (sound on/off) ──► piano_sound
```

## Robot model (URDF / xacro)

- **revolute** joints for the 4 arm axes, **prismatic** joints for the 11 keys, **fixed** joints for the base, the piano and the decorative black keys
- a `white_key` xacro macro, called 11 times
- link lengths L1 = 0.22 m, L2 = 0.20 m, L3 = 0.07 m, the same values used in `kinematics.py`

## Inverse kinematics

- `q1 = atan2(y, x)`: the base turns towards the key
- the **wrist** is placed L3 above the fingertip
- `q2, q3`: **law of cosines**, elbow-up solution
- `q4 = π − q2 − q3`: keeps the finger vertical
- Verified with forward kinematics: for key E4, the computed position matches the target exactly.

## Motion planning

Each note follows the same cycle: **press and hold** (0–55%, the note sounds at the start) → **lift** (55–70%) → **move** (70–88%) → **descend** (88–100%).

- Beat duration: `60 / bpm` seconds (the panel tempo scales it from ×0.5 to ×1.5)
- Smooth motion: `s = 0.5 − 0.5·cos(π·u)`, so the finger accelerates and brakes without jerks

## Sound

A small piano synthesiser: A4 = 440 Hz, each semitone multiplies the frequency by 2^(1/12); **4 harmonics** with a decay envelope for a piano-like timbre; each note is played with `aplay` in a **separate thread** so the arm never blocks.

## Tests

| File | Check | Result |
|---|---|---|
| `songs.py` | songs load | 6 songs, 25 to 51 notes |
| `kinematics.py` | angles for key E4 | exact position, key pressed −8 mm |
| `planner.py` | every note reachable | 6 songs OK, sampled every 20 ms |
| `piano_player.py` | the arm plays | "Playing: Ode to Joy (tempo x1.00)" |
| `piano_sound.py` | sound output | "Sound on (aplay)" |
| `piano_panel.cpp` | panel builds | 2 packages finished, 6 songs shown |

## Run it

```bash
# in your ROS 2 workspace (Lyrical)
colcon build
source install/setup.bash
# TODO: replace with your real launch file name
ros2 launch piano_robot piano.launch.py
```

## Problems I solved

| Problem | Cause | Fix |
|---|---|---|
| RViz empty on first launch | RViz did not know the robot yet | Fixed Frame = `world`, add RobotModel |
| Sliders did not move the arm | an old launch was still running | run one `ros2 launch` at a time |
| Panel stuck under "Displays" | RViz default layout | tuned `piano_robot.rviz` |
| Bottom of the panel cut off | window taller than the screen | `Height: 700` in the `.rviz` file |

## What I learned

- The full **ROS 2 chain**: nodes, topics, QoS, launch files, colcon
- **Modelling a robot** in URDF/xacro and displaying it in RViz
- **The maths of motion**: inverse kinematics and smooth trajectories
- **Extending RViz** with a C++/Qt plugin

---
Author: **Nesrine Selmi**, Mechatronics Engineering, ENICarthage · [LinkedIn](https://linkedin.com/in/nesrineselmi)

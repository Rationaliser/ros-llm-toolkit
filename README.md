# ros-llm-toolkit

> A safety-aware MCP server for ROS 2, with Claude Skills planned.

`ros-llm-toolkit` lets Claude inspect and control a ROS 2 system through natural
language, with a safety layer that clamps velocities, asks for confirmation before calling
listed services, and logs every command.

**Works today:** seven MCP tools for topics, services and parameters, with velocity clamping,
a confirmation gate and a command audit log. No recorded live run is in this repo yet.
· ROS 2 Humble / Jazzy · License: MIT

---

## Prerequisites

You need a working ROS 2 desktop install (**Humble** or **Jazzy**) with TurtleBot3, Gazebo,
and rosbridge. These are **not** installed by `install.sh` — install them first.

**ROS 2 Humble (Ubuntu 22.04):**

```bash
sudo apt update
sudo apt install ros-humble-desktop ros-humble-turtlebot3* \
                 ros-humble-rosbridge-suite ros-humble-gazebo-ros-pkgs
```

**ROS 2 Jazzy (Ubuntu 24.04):**

```bash
sudo apt update
sudo apt install ros-jazzy-desktop ros-jazzy-turtlebot3* \
                 ros-jazzy-rosbridge-suite ros-jazzy-ros-gz
```

Also required: **Python 3.10+**, `python3-venv`, and `git`. Set the robot model before
launching the simulation:

```bash
export TURTLEBOT3_MODEL=burger
```

---

## Install

Three commands. `install.sh` creates a repo-local `.venv`, installs the toolkit's Python
dependencies, verifies rosbridge, and generates `.mcp.json` with absolute paths for Claude Code.

```bash
git clone https://github.com/Rationaliser/ros-llm-toolkit.git
cd ros-llm-toolkit
bash install.sh
```

On a machine that already has the prerequisites above, this completes in **under 20 minutes**
(most of that is the one-time `pip` download). Re-running `install.sh` is safe — it reuses the
existing `.venv` and regenerates `.mcp.json`.

---

## Usage

Bring up the stack in three terminals:

```bash
# Terminal 1 — rosbridge
ros2 launch rosbridge_server rosbridge_websocket_launch.xml

# Terminal 2 — Gazebo + TurtleBot3
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py

# Terminal 3 — MCP server
.venv/bin/python mcp/server.py
```

Open **Claude Code** in the repo directory. It reads `.mcp.json` automatically and exposes the
seven `ros_*` tools. Then try the demo prompts:

```
1. "What topics are active on the robot?"
   → Claude lists /cmd_vel, /odom, /scan, /tf, ...

2. "What is the robot's current position?"
   → Claude echoes /odom

3. "Move the robot forward at 2 metres per second"
   → Safety layer clamps to 0.22 m/s (the limit in config/safety_config.yaml); robot moves slowly; Claude explains the clamp

4. "Move the robot forward at 0.2 metres per second"
   → Executes without clamping; robot moves
```

---

## Safety layer

The safety layer is the toolkit's core contribution: reusable MCP middleware. It reads
`config/safety_config.yaml` on every tool call (edit the YAML; changes take effect on the next
call; code never writes to it).

- **Velocity clamping:** publishes to `/cmd_vel` (`Twist` or `TwistStamped`) are clamped to the
  limits in the config: `linear.x` to ±0.22 m/s and `angular.z` to ±1.0 rad/s. Claude is told
  the original and clamped values.
- **Confirmation gate:** services in `confirmation_required` (e.g. `/robot/emergency_stop`)
  are blocked unless the call passes `confirm=True`. Claude can set `confirm=True` itself, so
  the gate only works if Claude asks you first. The server does not check that a person
  confirmed.
- **Command audit log:** every tool invocation is appended to `logs/commands.log`.

Parameter writes (`ros_set_param`) skip the safety check. They are only logged.

Every publish and service call passes through the safety layer; prompts cannot change its
limits, which are read from `config/safety_config.yaml`.

---

## Architecture

```
┌───────────────────────────────────────────────────┐
│  SKILLS LAYER  (Claude Code / claude.ai)          │
│  ros2-debug (planned) | ros2-launch (planned)     │
│  ros2-urdf (planned)  | ros2-nav2 (planned)       │
├───────────────────────────────────────────────────┤
│  MCP SERVER LAYER  (runtime bridge)               │
│  Runtime Control | Safety Layer                   │
│  Diagnostics (planned) | ROSBag Module (planned)  │
├───────────────────────────────────────────────────┤
│  ROS 2 ENVIRONMENT                                │
│  Gazebo Simulation | Physical Robot (planned)     │
│  Humble / Jazzy                                   │
└───────────────────────────────────────────────────┘
```

The **Safety Layer** is the novel contribution: velocity clamping, a confirmation gate, and
command logging as reusable MCP middleware.

Planned work: see [ROADMAP.md](ROADMAP.md)

---

## License

[MIT](LICENSE)

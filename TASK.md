# UniSim technical guide

How to write an autonomous script for **RoboGames 2027 University Category, Phase 1: Path to the Portal** (macOS).

- Set up and start the platform first, as described in [SETUP.md](../SETUP.md).
- Your script reads **camera frames** over TCP, and sends commands and reads telemetry over **MAVLink**.
- The Delegate Booklet is the official task description. This file is the reference for the camera stream and the MAVLink interface.

```text
┌──────────────────────┐   TCP 5600 (Camera frames)  ┌──────────────────────┐
│  MuJoCo Simulator    ├────────────────────────────►│     Your Script      │
│     (bin/sim)        │                             │    (task/main.py)    │
└──────────┬───────────┘                             └──────────┬───────────┘
           ↕                                                    ↕
       UDP 9002                                             UDP 14551
     (JSON / PWM)                                           (MAVLink)
           ↕                                                    ↕
┌──────────┴───────────┐     TCP 5760 (MAVLink)      ┌──────────┴───────────┐
│   ArduCopter SITL    │◄───────────────────────────►│       MAVProxy       │
│                      │◄────────────────────────────┤    (Optional GUI)    │
└──────────────────────┘      UDP 5501 (RC Input)    └──────────┬───────────┘
                                                                │
                                                            UDP 14552
                                                             (MAVLink)
                                                                ▼
                                                     ┌──────────────────────┐
                                                     │    AP Console        │
                                                     │   (ap_console.py)    │
                                                     └──────────┬───────────┘
                                                                ↕
                                                            TCP 8080
                                                              (HTTP)
                                                                ↕
                                                     ┌──────────────────────┐
                                                     │  Web Browser         │
                                                     └──────────────────────┘
```

## What your script must do

1. Start with the drone resting on the starting platform.
2. Take off to a height between **1 m and 4 m** above the starting platform and stabilise. Keep that height within **±10 cm** until the final landing.
3. Read the starting tag (family 36h11). Its value is the total number of platforms, including the starting one.
4. Follow the yellow lines to every platform. The path may branch, at a platform or at a junction, and has no loops. Your script decides which branch to explore first.
5. Land on the last platform discovered and end the script.

Print one line per platform, once, in the order first visited. The starting platform is number 1.

```text
PLATFORM <number> TAG <value>
```

Different platforms may carry the same tag. Each one counts separately.

## Rules

- The run must be fully autonomous. No keyboard, mouse, network or other outside input is allowed after your script starts.
- Do not hard-code the path, platform positions, number of platforms or tag values.
- Use only the camera frames and the MAVLink interface described in this file.
- Do not read simulator or world files while running. `bin/flight_log.csv` is for evaluation only.
- Do not assume anything that is not stated in the task description.

## Your workspace

Make changes only inside this `task/` directory.

- **`main.py` is the entry point of your code.** Your program must start from it, though you can split your code into other files inside `task/`.
- `requirements.txt` in this directory lists commonly used libraries. You can add others.

**All dependencies your code needs must be listed in `requirements.txt`, each with its version**, including any you add yourself.

## Set up your workspace

```bash
cd task
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Use the Python version you installed, for example `python3.13`.

## Run your script

Start the simulation platform first. Then run your script from a **different terminal**.

With the virtual environment activated, inside `task/`:

```bash
python main.py
```

## Ports

All addresses are `127.0.0.1`.

| Port | Protocol | Use it? | Purpose |
|---|---|---|---|
| 5600 | TCP | **Yes** | Camera stream. Change with `--camera-port`. |
| 14551 | UDP | **Yes** | MAVLink for your script. |
| 14552 | UDP | No | Used by the AP console (`ap_console.py`). |
| 5760 | TCP | No | ArduCopter to MAVProxy. |
| 5501 | UDP | No | ArduCopter RC input. |
| 9002 | UDP | No | ArduCopter to simulator. |

## Camera

| Property | Value |
|---|---|
| Transport | TCP. Connect as a client to `127.0.0.1:5600`. |
| Resolution | 640 x 480 |
| Pixel format | RGB24: 3 bytes per pixel in R, G, B order |
| Frame rate | 10 per simulated second by default (`--fps`, up to 60) |

Each frame on the stream is:

| Part | Size | Content |
|---|---|---|
| Header | 32 bytes | Starts with the ASCII characters `MJCF` |
| Image | 921,600 bytes | 640 x 480 x 3 |

## MAVLink

### Velocity commands

Use `SET_POSITION_TARGET_LOCAL_NED` with the frame `MAV_FRAME_BODY_OFFSET_NED`, so directions are relative to the drone's nose.

| Value | Positive means |
|---|---|
| `vx` (m/s) | forward |
| `vy` (m/s) | right |
| `vz` (m/s) | **down** |
| `yaw_rate` (rad/s) | turn right (clockwise seen from above) |

A velocity command expires after 3 s by default.

### Useful telemetry

| Message | Gives you |
|---|---|
| `HEARTBEAT` | Flight mode and armed state |
| `LOCAL_POSITION_NED` | Position and velocity from the start point. `z` is negative above it. |
| `ATTITUDE` | Roll, pitch, yaw (radians) |
| `STATUSTEXT` | Messages such as why arming failed |

## Examples

These show only how to reach each interface. The MAVLink example uses [pymavlink](https://mavlink.io/en/mavgen_python/).

### Camera connection

```python
import socket

camera = socket.create_connection(("127.0.0.1", 5600))
```

### MAVLink commands

```python
from pymavlink import mavutil

mav = mavutil.mavlink
master = mavutil.mavlink_connection("udpin:127.0.0.1:14551")
master.wait_heartbeat()

# flight mode and arming
master.set_mode("GUIDED")
master.arducopter_arm()

# take off to 2 m
master.mav.command_long_send(
    master.target_system, master.target_component,
    mav.MAV_CMD_NAV_TAKEOFF, 0,
    0, 0, 0, 0, 0, 0, 2.0)

# velocity command: forward 0.5 m/s
master.mav.set_position_target_local_ned_send(
    0, master.target_system, master.target_component,
    mav.MAV_FRAME_BODY_OFFSET_NED,
    0x05C7,         # use only velocity and yaw rate
    0, 0, 0,        # position (ignored)
    0.5, 0, 0,      # vx, vy, vz
    0, 0, 0,        # acceleration (ignored)
    0, 0)           # yaw (ignored), yaw_rate

# land
master.set_mode("LAND")
```

The calls above are separate illustrations, not a working mission.

## Submission

**Deadline: 12 January 2027.**

Submit one file named after your team, `[team_name].zip`:

```text
[team_name].zip
├── task/
│   ├── main.py
│   ├── (your other Python files)
│   └── requirements.txt
└── recording.txt
```

- `recording.txt` contains the link to your screen recording, uploaded to an online drive. Make sure anyone with the link can view it.
- The recording shows one full run, unedited, with the command used to start the script, the simulator view and the console output.
- Do not include the virtual environment.

Create `recording.txt` in the root folder, next to `task/`. Then run this **from the root folder**, replacing `team_name`.

```bash
zip -r team_name.zip task recording.txt -x "task/.venv/*" "*/__pycache__/*"
```

**Test before you submit.** Unzip your submission into a new folder and check that it runs in a clean environment using only the submitted files and `requirements.txt`.

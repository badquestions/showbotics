# Showbotics

**Operator Rig** is a first-person robotics workshop. A double-click sends both hands to the MULE-1 transmitter. Once your thumbs are on the sticks, the drive keys move the rover and the wheel encoders report what happened.

**[Start at the bench](https://badquestions.github.io/showbotics/)** · [Download gameplay (MP4)](https://raw.githubusercontent.com/badquestions/showbotics/main/media/operator-at-the-bench.mp4) · [Component credits](third-party/README.md)

[![First-person gameplay showing the operator reaching for the transmitter, gripping it with both hands, and applying drive input](media/operator-at-the-bench.webp)](https://badquestions.github.io/showbotics/)

*From the running v24 build. Watch the hand indicators change as the grip closes, then follow the encoder readings in the rover telemetry panel.*

## Two stations to explore

| Berkeley Humanoid Lite | Open Source Rover electronics |
| --- | --- |
| ![The voxel humanoid suspended beneath its workshop gantry](media/humanoid-gantry.jpg) | ![The rover electronics stack with individual connectors and control boards](media/rover-boards.jpg) |
| The gantry supports the robot while its controller changes modes. The workshop embeds Berkeley's walking policy and runs the robot model in MuJoCo. | The board stack is modeled from the NASA-JPL project's KiCad files and parts list. Use the multimeter probes to inspect electrical connections. |

## Reproduce the transmitter pickup

1. Select **Start at the bench**. Use the mouse to look down at the transmitter beside the laptop.
2. Double-click the transmitter. Watch the two hand indicators and the grips close around the controller.
3. Hold **W** briefly. Read **Encoders L / R** and **bus V** in the MULE-1 telemetry panel. Right-click to release a hand. **H** opens the control layout.

## Follow the simulation

The v24 release ships as one [HTML file](index.html). Download it and search for the module names below to follow an interaction from input to response.

| Question | Where to look |
| --- | --- |
| How does a hand reach and hold a tool? | `grips.js`, `hand.js`, and `rig.js` define the grips and arm geometry. `game.js` handles the pickup and hands the controls to the transmitter. |
| What changes when the rover moves? | `sim.js` models the pack, motors, and feedback controller. The laptop exposes the heading gains for comparison. |
| Where does the walking policy run? | `bhl_policy.js`, `bhl_brain.js`, and `bhl_live.js` connect the trained policy and controller to the MuJoCo simulation. |

## Run locally

From the repository root, run `python -m http.server 8000` and open `http://localhost:8000` in a desktop browser. The page fetches Three.js and fonts from external hosts.

The [component credits](third-party/README.md) identify the original robot assets, policy, and licenses. For a vehicle simulation built around part fitment, try [Voxel Garage](https://github.com/badquestions/Voxel-garage). For a local language model that can take a caller through to a booking, see [Missed Call Agent](https://github.com/badquestions/missed-call-agent).

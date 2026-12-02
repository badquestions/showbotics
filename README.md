# Showbotics ? Operator Rig

A first-person robotics workshop you can run in a desktop browser. Start at the bench with MULE-1, a skid-steer rover. Your hands can hold a tool, brace the chassis, or work the transmitter. The telemetry panel shows what happens to the battery, motors, and encoders as you work.

**[Open the workshop](https://badquestions.github.io/showbotics/)**

## Try it

1. Choose your primary hand and select **Start at the bench**.
2. Aim at a part or tool and read the action beside the crosshair. Click to send a hand, hold to keep working, and right-click to release. Press **H** for the full control layout.
3. Pick up the transmitter with both hands. Use the drive controls and watch bus voltage and encoder readings. The laptop exposes the heading controller's gains, so you can compare a tuned response with an over-gained one.

## What runs in the simulation

| System | What you can inspect |
| --- | --- |
| MULE-1 drivetrain | Battery voltage, current, gear ratio, wheel encoders, and the feedback loop that holds a heading. |
| Electrical bench | A multimeter and modeled connections on the NASA-JPL Open Source Rover control boards. |
| Humanoid station | A voxel adaptation of Berkeley Humanoid Lite and its trained walking policy running against the robot's MuJoCo model. |

For a different example of a model acting inside software, [Missed Call Agent](https://github.com/badquestions/missed-call-agent) turns a conversation into a booked appointment. You can run the intake with Ollama and trace the scheduling decisions in Python.

## Build and credits

This repository contains the v24 browser build. The JavaScript modules and simulation data are embedded in [index.html](index.html). To run it locally, use `python -m http.server 8000` in this folder and open `http://localhost:8000`. The page loads Three.js and fonts from external hosts.

The Berkeley Humanoid Lite developers created the robot assets and walking policy. The voxel adaptation retains the assets' CC BY-SA 4.0 license. The workshop also incorporates Google DeepMind's MuJoCo and material from NASA-JPL's Open Source Rover. [Component credits and licenses](third-party/README.md)

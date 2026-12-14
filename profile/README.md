<p align="center">
  <img src="https://cdn.imweb.me/thumbnail/20260428/0d71d1c272521.png" alt="WHATs LAB" width="160" />
</p>

<h3 align="center">We build hand interaction technology.</h3>

Our **Air Glove** is a glove-shaped controller that captures hand motion in real time —
it becomes the user's hands in VR, and a way for robots to learn from human demonstration.

We started in medical XR: VR training for clinicians, a digital therapeutic for mild
cognitive impairment (currently in exploratory clinical trials), and simulation content
like dispatch helicopter CPR. We're GMP certified for medical device software.

The same hand data that makes VR feel real turns out to be what robots need to learn
manipulation. So we're now also building tools around **physical AI** — hand motion
capture, teleoperation, and embodied learning datasets.

Based in Seoul.

### Open source — Physical AI

Hand tracking from the Air Glove (through our Spine app) or Quest hand tracking, retargeted to
dexterous robot hands. Version 1.0.0 targets Spine 3.0.0.

| Repository | What it is |
|---|---|
| [**AirGloveClient_SDK**](https://github.com/whats-lab/AirGloveClient_SDK) | Receive Air Glove hand joints (26 OpenXR joints) from Spine and send finger haptics — Python, C/C++, C# (.NET). Windows, Linux, macOS. |
| [**Py_AirGlove_SDK**](https://github.com/whats-lab/Py_AirGlove_SDK) | Hand retargeting in pure Python, no ROS — Air Glove or Quest hand input to robot-hand joint angles (DexPilot), safety filter, visualization. |
| [**Ros2_AirGlove_SDK**](https://github.com/whats-lab/Ros2_AirGlove_SDK) | ROS 2 (Jazzy) packages — Air Glove driver, messages, and hand retargeting nodes on top of the SDK. |
| [**RoboticsHandURDF_Assets**](https://github.com/whats-lab/RoboticsHandURDF_Assets) | URDF models for the dexterous robot hands the SDK supports. |

Only need the raw glove data? Start with [**AirGloveClient_SDK**](https://github.com/whats-lab/AirGloveClient_SDK).
Driving a robot hand? Start with [**Py_AirGlove_SDK**](https://github.com/whats-lab/Py_AirGlove_SDK).

### Get in touch

- [whatslab.co.kr](https://www.whatslab.co.kr)
- [YouTube](https://www.youtube.com/@whatslab_official) · [Instagram](https://www.instagram.com/whatslab_official/)

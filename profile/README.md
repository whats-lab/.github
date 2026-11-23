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
| [**AirGlove-Client**](https://github.com/whats-lab/AirGlove-Client) | Receive Air Glove hand joints (26 OpenXR joints) from Spine and send finger haptics — Python, Unity, Unreal Engine, C/C++. Windows, Linux, macOS. |
| [**whatslab-sdk**](https://github.com/whats-lab/whatslab-sdk) | Hand retargeting in pure Python, no ROS — Air Glove or Quest hand input to robot-hand joint angles (DexPilot or GeoRT), safety filter, visualization. |
| [**whatslab-ros2**](https://github.com/whats-lab/whatslab-ros2) | ROS 2 (Jazzy) packages — Air Glove driver, messages, and hand retargeting nodes on top of the SDK. |
| [**dexterous-hand-urdf**](https://github.com/whats-lab/dexterous-hand-urdf) | URDF models for the dexterous robot hands the SDK supports. |

Only need the raw glove data? Start with [**AirGlove-Client**](https://github.com/whats-lab/AirGlove-Client).
Driving a robot hand? Start with [**whatslab-sdk**](https://github.com/whats-lab/whatslab-sdk).

### Get in touch

- [whatslab.co.kr](https://www.whatslab.co.kr)
- [YouTube](https://www.youtube.com/@whatslab_official) · [Instagram](https://www.instagram.com/whatslab_official/)

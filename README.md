# Centipede-Based Rescue Robot with Object Detection

## Overview
A modular, multi-segmented rescue robot designed to inspect difficult-to-reach or potentially hazardous environments. A Raspberry Pi 4 acts as the central processing unit, receives camera footage, performs object-detection tasks, and coordinates the robot's wireless segments.

> **Project status:** Development documentation and repository structure. Add your tested source code, wiring diagrams, photographs, and measured performance results before presenting this as a completed system.

## Key Features
- Centipede-inspired modular mechanical design.
- Multiple independently controlled segments.
- Raspberry Pi 4 as the central controller.
- OV5647 5 MP camera module with infrared illumination for low-light viewing.
- Wireless communication between the controller and robot segments.
- Browser-based dashboard concept for monitoring and control.
- Object detection using a suitable computer-vision model.

## Proposed System Architecture
1. **Head / Main controller:** Raspberry Pi 4, camera, processing and user interface.
2. **Segment 2:** Servo-actuated movement section.
3. **Segment 3:** Servo-actuated movement section.
4. **Tail segment:** Motor-driven movement section.

The segment allocation and actuator details should be updated to match the final physical build.

## Hardware
- Raspberry Pi 4 Model B
- OV5647 5 MP camera module with IR LEDs
- ESP8266 / NodeMCU wireless controllers (where used)
- DC geared motors
- Servo motors
- Motor-driver boards (for example, L298N, where used)
- DC-DC buck converter
- Battery and wiring
- Chassis and mechanical links

Check voltage, current capacity, common ground, and motor-driver ratings before powering the assembled robot.

## Software
- Raspberry Pi OS
- Python 3
- Raspberry Pi camera stack (`rpicam-apps` / libcamera)
- Flask (if using the web dashboard)
- OpenCV and an object-detection framework/model (record the exact versions and model used)

## Repository Structure
```text
Centipede_Rescue_Robot/
├── README.md
├── ABSTRACT.md
├── SYSTEM_ARCHITECTURE.md
├── SEGMENT_DESIGN.md
├── HARDWARE.md
├── SOFTWARE.md
├── requirements.txt
├── .gitignore
├── src/
│   ├── raspberry_pi/
│   └── esp8266_segments/
├── hardware/
│   ├── circuit_diagrams/
│   └── photographs/
├── docs/
└── results/
```

## Getting Started
1. Add the Raspberry Pi controller code under `src/raspberry_pi/`.
2. Add each segment's microcontroller code under `src/esp8266_segments/`.
3. Add wiring diagrams and build photographs under `hardware/`.
4. Record installation steps and tested commands in `SOFTWARE.md`.
5. Update the project status and add real test results.

## Important
The camera module was identified from the supplied product/photo information as an OV5647-based 5 MP camera. The Raspberry Pi camera test output showed the OV5647 sensor being detected and a still image being captured. The browser dashboard screenshot, however, showed a broken image area; the live-stream endpoint still needs to be configured and tested.

## License
Choose a license before making the repository public. For example, MIT is suitable for many personal software projects; confirm that it fits your intended use.

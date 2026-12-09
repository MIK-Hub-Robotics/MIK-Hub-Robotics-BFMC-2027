# System Architecture — BFMC 2027

**Team:** MIK Hub Robotics  
**Status:** Initial working document; details must be verified against the supplied vehicle, Bosch documentation, and practical tests.

## Purpose

Document the hardware and software architecture used by the team for BFMC 2027.

## Platform overview

The supplied platform uses a Raspberry Pi-based high-level computer and an STM32-based embedded controller. The high-level software supports functions such as sensor processing, decision-making, and communication with the embedded controller. The embedded controller handles low-level vehicle control. Exact interfaces, message formats, and component responsibilities must be confirmed from the supplied source code and tested on the vehicle.

## Functional flow

1. Sensors provide input to the vehicle software.
2. High-level software processes sensor data and determines control commands.
3. Commands are sent to the embedded controller through the platform's documented interface.
4. The embedded controller operates the steering and propulsion systems.
5. Feedback and test observations are recorded for validation.

## Interfaces to document

- Camera input and image-processing pipeline.
- IMU data access and interpretation.
- Communication between the high-level computer and embedded controller.
- Steering and motor command interfaces.
- Dashboard, telemetry, and manual-control interfaces.

## Verification

Mark an interface as verified only after testing it on the vehicle and recording evidence. Add diagrams, software versions, message details, and test references as they become confirmed.

> Prepare and include the final architecture document in the format requested by BFMC (the repository example uses `Architecture.pdf`).

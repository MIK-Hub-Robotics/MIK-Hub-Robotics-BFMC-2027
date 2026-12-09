# System Architecture — BFMC 2027

**Team:** MIK Hub Robotics  
**Status:** Working document. Confirm details against the supplied Bosch documentation, source code, and tests before treating them as final.

## Purpose

This document describes the hardware and software architecture used by the team for BFMC 2027.

## Platform overview

The supplied platform includes a Raspberry Pi-based high-level computer and an STM32-based embedded controller. The high-level software is used for functions such as camera processing, decision-making, and communication with the embedded controller. The embedded controller handles low-level vehicle control.

The exact interfaces, message formats, and responsibilities must be verified from the supplied platform documentation and source code.

## Functional flow

1. Sensors provide input to the vehicle software.
2. High-level software processes sensor data and determines control commands.
3. Commands are sent to the embedded controller through the platform's documented interface.
4. The embedded controller operates the steering and propulsion systems.
5. Feedback and test observations are recorded for validation.

## Interfaces to document and verify

- Camera input and image-processing pipeline.
- IMU data access and interpretation.
- Communication between the high-level computer and embedded controller.
- Steering and motor command interfaces.
- Dashboard, telemetry, and manual-control interfaces.

## Validation record

Only mark an interface as verified after testing it on the vehicle. Add confirmed diagrams, software versions, message details, and links to test evidence as the team establishes them.

# Vehicle architecture

The laptop browser connects over vehicle Wi-Fi to the Angular dashboard. Bosch Brain runs on the Raspberry Pi, handles the camera and dashboard backend, and exchanges commands and telemetry with the Nucleo over serial. The Nucleo handles low-level steering and motor control and reports battery and IMU data.

This documents the supplied platform as tested during the first meeting.

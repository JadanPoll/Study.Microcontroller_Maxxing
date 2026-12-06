# Jetson — embedded Linux and accelerated robotics

Original direction: Jetson and Isaac. Jetson is a Linux-capable SoC platform, not a microcontroller. Preserve the existing direction while distinguishing it from bare-metal firmware and deterministic low-level control.

[Research landscape](../Research.md) · [Jetson software](https://developer.nvidia.com/embedded/develop/software) · [Isaac ROS](https://developer.nvidia.com/isaac/ros) · [Isaac](https://developer.nvidia.com/isaac)

Investigate boot/BSP/device tree, camera-to-GPU pipelines, buffer copies, latency, thermal/power limits and a bounded MCU/Jetson control interface. Select a supported device before implementation; GPU throughput is not a real-time guarantee.

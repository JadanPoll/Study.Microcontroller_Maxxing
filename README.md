# Microcontroller Maxxing

Rather than cloning a bunch of repos I try to do what is actually interesting about that specific micro-controller, for example direct register access or flashing the chip.

[Research.md](Research.md) — interview-derived landscape, device-specific opportunities, working implementations and projects.

| Existing area | Direction |
|---|---|
| [STMicroelectronics](STMicroelectronics/) | Bare-metal startup, register access, flash/debug, timers, DMA, ADC and cache/bus behavior. |
| [Jetson](Jetson/) | Embedded Linux, accelerated sensing and Isaac robotics; related SoC work rather than microcontroller firmware. |

Add device families when a concrete investigation warrants them, not merely to populate the repository.

[glossary.json](glossary.json) — canonical graded microcontroller vocabulary, explanations, related concepts and investigation notes, loaded on demand by [Neural Coactivation](https://github.com/JadanPoll/Frontier.Intelligence_OS). Keep stable term IDs; grades 0–1 support recognition, 2–4 prioritize operational activation, and 5 denotes specialist material. General embedded vocabulary remains in FKEN; own device-specific mechanisms here.

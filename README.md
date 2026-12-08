# Microcontroller Maxxing

Rather than cloning a bunch of repos I try to do what is actually interesting about that specific micro-controller, for example direct register access or flashing the chip.

[Research.md](Research.md) — interview-derived landscape, device-specific opportunities, working implementations and projects.

| Existing area | Direction |
|---|---|
| [STMicroelectronics](STMicroelectronics/) | Bare-metal startup, register access, flash/debug, timers, DMA, ADC and cache/bus behavior. |
| [Jetson](Jetson/) | Embedded Linux, accelerated sensing and Isaac robotics; related SoC work rather than microcontroller firmware. |

Add device families when a concrete investigation warrants them, not merely to populate the repository.

[glossary.json](glossary.json) — canonical graded microcontroller vocabulary, explanations, related concepts and investigation notes, loaded on demand by [Neural Coactivation](https://github.com/JadanPoll/Frontier.Intelligence_OS). Keep stable term IDs; grades 0–1 support recognition, 2–4 prioritize operational activation, and 5 denotes specialist material. General embedded vocabulary remains in FKEN; own device-specific mechanisms here.

## Glossary factoring

`glossary.json` owns shared mechanisms and `includes` routes to significant independent investigations. `glossary.Arduino.json` owns Arduino and its currently investigated AVR mechanisms; `glossary.STMicroelectronics.json` owns STM32. New files earn their existence when they would reasonably be a substantial folder of research. Dot-qualified filenames can express deeper specialization without directory depth. Jetson has a research folder but no separate glossary until sufficient vocabulary is developed.

Each structured term has an explicit `scope` (e.g. `General`, `AVR`, `STM32`, `STM32.H7`) independent of file, category, label, and grade. Scope denotes the intellectual territory, not the current storage path. To split a collection, select an exact scope or its dot-delimited descendants, move the complete term objects unchanged, then update `includes` and route cues. Preserve repository-wide unique `id` and `related_ids`; new vocabulary is a separate authoring step. Do not create duplicate definitions merely to put them in two files. Related IDs can cross glossary files; they resolve when those files are active. `includes` entries use a relative dot-qualified sibling `path`, `scope`, optional `name`, `anchors` and `recognition`; child `domain` is parent domain + `.` + scope. The current userscript bounds recursive loading to four simultaneously active territories and a finite nesting depth.

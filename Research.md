# Microcontroller Maxxing — research landscape

Goal: own the path from a firmware image and hardware configuration to physical signals, timing, faults and useful devices. Study what is distinctive about each chip; do not accumulate cloned SDKs or repeat generic blink projects. A board is an instrument for discovering engineering mechanisms.

## Interview-derived discovery

Surveyed 2026-12-05. These collections identify competence territories, not a statistically representative interview curriculum. The questions below are original research formulations, not quotations. Indexed source descriptions were used to identify directions; verify answers against manuals and implementations.

| Source | What to recover |
|---|---|
| [UPenn Embedded Systems Handbook — interview preparation](https://embedded.seas.upenn.edu/resources/interview-prep/) | Curated embedded interview material. |
| [Nigel Jones — A C Test: The 0x10 Best Questions](https://rmbconsulting.us/publications/a-c-test-the-0x10-best-questions-for-would-be-embedded-programmers/) | Hardware-facing C, qualifiers, interrupts, fixed addresses and integer representation. Historical article; check language and target assumptions. |
| [Embedded SWE Prep](https://github.com/srnvl/Embedded_SWE_Prep) | Architecture, scheduling, peripheral protocols and firmware updates. |
| [Embedded Interview Prep](https://github.com/Amir7698/embedded-interview-prep) | Applied C exercises, ring buffers, DMA, RTOS and boot architecture. |
| [TheEmbeDEADInterview](https://github.com/imsunilvaghela/TheEmbeDEADInterview) | Embedded Linux, drivers, BSP and debug; useful for Jetson. |
| [EmbeddedInterview topics](https://embeddedinterview.com/topics/) | Register access, timing, memory, DMA, power, fault diagnosis and RTOS. |

## From competence to investigation

| Territory | Question that motivates investigation | Discriminating demonstration |
|---|---|---|
| Reset and startup | What executes between reset and main(), and why can an image that links correctly fail to boot? | Own the Cortex-M vector table, startup, linker layout, data initialization and BSS; inspect ELF and confirm cold-reset behavior. |
| Flash and debug | How can an external computer program or inspect a chip whose CPU is not executing application firmware? | Use supported SWD and documented ROM bootloader where available; observe reset PC, image addresses and permitted readback. |
| MMIO | Why can setting one register bit accidentally modify an unrelated bit? | Compare read-modify-write, STM32 BSRR-style atomic set/reset and write-one-to-clear semantics under controlled interference. Volatile is not atomicity. |
| Clock tree and pin multiplexing | Why can correct GPIO or UART register writes produce no pin activity? | Bring up a selected peripheral from reset without HAL; remove clock, pin-mux and reset prerequisites individually. |
| Interrupts | Why can an interrupt-driven receiver lose bytes when average CPU utilization is low? | Compare polling, ISR and DMA under bursts and higher-priority work; measure data loss and latency distribution. |
| Hardware triggering | Can a chip produce a waveform and acquire samples without the CPU servicing each event? | STM32 timer → ADC → DMA with measured timing under CPU load, where supported. |
| DMA and buffers | How can continuous samples arrive while software is busy consuming the previous batch? | Circular/double-buffered acquisition with sequence numbers, wraparound and deliberately delayed consumer. |
| Cache and buses | Why can an STM32H7 DMA transfer complete while the CPU reads stale values? | Compare cache maintenance and supported non-cacheable placement; control alignment and transfer direction. |
| RTOS | How can a high-priority task miss its deadline because a low-priority task holds a resource? | Three-task priority-inversion fixture with and without inheritance; trace deadline misses and blocking. |
| Protocol/electrical boundary | Why can I2C remain stuck after a peripheral resets mid-transaction? | Use a voltage-compatible, open-drain owned fixture; observe bus traces, timeouts and supported recovery. |
| Programmable I/O | Can a microcontroller implement a peripheral its manufacturer never provided? | RP2040 PIO + DMA logic analyzer; compare with CPU bit-banging under CPU load. |
| Analog acquisition | Why can readings of a stable voltage change with sampling rate? | Control source impedance, acquisition time and trigger frequency; distinguish settling, aliasing and noise. |
| Power | Can a sensor observe events while the main CPU sleeps? | Compare supported low-power event routes or coprocessor with periodic wake; measure board current and wake latency. |
| Fault handling | How can a device reveal the exact instruction responsible for a crash after reboot? | Save bounded fault records/reset cause; symbolize PC/LR against exact ELF; inject known fault classes on a recoverable test target. |
| Watchdog | How can broken firmware continue feeding its watchdog? | Freeze one task, compare unconditional feeding against supervised progress and verify bounded recovery. |
| Flash persistence | What if power disappears between erasing a page and committing configuration? | Two-slot or journaled record on sacrificial partition; simulate resets at transaction boundaries and check recovery. |
| Updates | How can an interrupted firmware upgrade avoid leaving an unusable device? | Study MCUboot and test supported test/confirm/revert modes with self-authored images and a documented recovery path. |
| Embedded Linux and edge computing | How can Jetson process a camera stream without unnecessary copies or unbounded latency? | Timestamp capture, processing and output; measure drops, copying, thermal and power limits. |
| Firmware simulation | Can executable firmware be tested before physical hardware is available? | Run a real ELF in a supported Renode model, drive peripheral input, assert output and later repeat on hardware. |

## Device-specific possibilities

Do not repeat identical exercises on every target. Select exact part, board, revision, voltage and reference manual before implementing; family-level descriptions are not universal guarantees.

| Platform | Distinctive machinery | Concrete project |
|---|---|---|
| [STM32](STMicroelectronics/) | Cortex-M, timer trigger networks, DMA, clocks, memory regions; cache on relevant H7 parts | Register-only boot and a timer-triggered acquisition pipeline; H7 cache/DMA experiment if appropriate. |
| RP2040 / RP2350 | PIO state machines, DMA, multicore; device-dependent ISA and security choices | Custom digital protocol decoder or triggered logic analyzer. |
| ESP32 family | Integrated radio, RMT and low-power subsystems on applicable targets | Capture pulse timings during network activity; compare sleeping-main-CPU sensing on a ULP-capable part. |
| AVR ATmega | Small 8-bit architecture, separate program/data memory and limited SRAM | Fixed-point signal processing, cycle budget and ISR behavior. |
| Nordic nRF52 | Low-power BLE and PPI hardware event routing | Timed acquisition and radio reporting; measure energy per report. |
| RISC-V MCU | Different startup/trap/ISA contract; platform-specific peripherals and interrupt controllers | Freestanding trap handler and MMIO driver; compare with Cortex-M. |
| [NVIDIA Jetson](Jetson/) | Linux SoC, GPU, camera and robotics stack; not a microcontroller | Camera-to-inference pipeline and bounded MCU/Jetson communication. |

## High-leverage projects

### 1. Microcontroller as an instrument
Build a triggered digital logic analyzer using RP2040 PIO + DMA; investigate the existing Pico example before inventing a capture architecture. Then, as a distinct project, use STM32 timer/ADC/DMA for analog acquisition. Measure against an independent known waveform, test wraparound, trigger placement and overload. A self-generated waveform with a self-decoder does not alone establish accuracy. This composes register access, timing, DMA, protocols, host communication and debugging.

### 2. Own the firmware lifecycle
Minimal bootable C image → linker/startup → flash → reset → observable output → fault record → recovery/update. Retain ELF, map, exact flashing commands and reset observations. Use supported boot/update mechanisms, known-good firmware and recoverable owned hardware rather than inventing a production bootloader.

### 3. Peripheral pipeline without continuous CPU service
Timer schedules acquisition, DMA fills buffers, a task consumes blocks, UART/USB transmits results. Sweep sample rate and consumer delay; locate the first data loss and identify the actual bottleneck rather than benchmark isolated functions.

### 4. Firmware failure laboratory
Inject bounded, controlled failures into self-authored firmware: missed deadline, stalled consumer, watchdog, and supported memory fault. Diagnose the symptom from trace and persisted reset/fault evidence before seeing the injected cause.

### 5. Two-computer robot or sensor system
An MCU handles predictable timing and low-level control; Jetson handles high-bandwidth perception. Begin with a benign sensor/LED or virtual actuator. Specify timestamps, timeout and safe-state behavior, then delay/disconnect the high-level processor and verify the MCU still behaves within its contract.

## Working implementations and practitioner resources

| Resource | Research leverage |
|---|---|
| [Interrupt / Memfault](https://interrupt.memfault.com/tags) · [Cortex-M HardFault guide](https://interrupt.memfault.com/blog/cortex-m-hardfault-debug) | Real startup, fault forensics, linker, bootloader and watchdog problems. |
| [STM32CubeH7](https://github.com/STMicroelectronics/STM32CubeH7) · [STM32 documentation](https://www.st.com/en/microcontrollers-microprocessors/stm32-32-bit-arm-cortex-mcus.html) | Working peripheral sequences; recover the essential register/trigger dependencies. |
| [Pico SDK examples](https://github.com/raspberrypi/pico-examples) · [PIO/DMA logic analyzer](https://github.com/raspberrypi/pico-examples/tree/master/pio/logic_analyser) | Actual programmable peripheral and capture implementation. |
| [Pico SDK hardware APIs](https://www.raspberrypi.com/documentation/pico-sdk/hardware.html) | Device-specific primitives. |
| [ESP-IDF](https://github.com/espressif/esp-idf) · [ESP32 ULP](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/system/ulp.html) | Radio stack, peripherals and low-power computation. |
| [avr-libc](https://avrdudes.github.io/avr-libc/) · [Nordic documentation](https://docs.nordicsemi.com/) · [RISC-V specifications](https://riscv.org/specifications/) | Alternative device ecosystems and contracts. |
| [CMSIS](https://github.com/ARM-software/CMSIS_6) · [OpenOCD](https://openocd.org/) · [pyOCD](https://github.com/pyocd/pyOCD) | Core/debug interfaces, programming, debugger integration. |
| [libopencm3](https://github.com/libopencm3/libopencm3) | Lean register-level interfaces. |
| [FreeRTOS kernel](https://github.com/FreeRTOS/FreeRTOS-Kernel) · [Zephyr](https://github.com/zephyrproject-rtos/zephyr) | Actual scheduling, concurrency, configuration and drivers. |
| [MCUboot design](https://docs.mcuboot.com/design) | Boot and interrupted-update recovery; behavior depends on upgrade strategy. |
| [Renode](https://renode.readthedocs.io/en/latest/) · [Zephyr Twister](https://docs.zephyrproject.org/latest/develop/test/twister.html) | Execute and test real firmware on supported modeled/hardware targets. |
| [sigrok](https://sigrok.org/wiki/Main_Page) | Logic captures and protocol decoders. |
| [Embedded Artistry](https://embeddedartistry.com/) · [r/embedded](https://www.reddit.com/r/embedded/) | Practitioner designs and failure reports. |
| [Jetson](https://developer.nvidia.com/embedded/develop/software) · [Isaac ROS](https://developer.nvidia.com/isaac/ros) | Accelerated robotics and embedded Linux. |
| [FPGA and ASIC laboratory](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs) | Shared architecture and physical hardware investigations; avoid duplicated content. |

## Start and evidence

Choose an available board or supported emulator. Start with a minimal boot/flash/register experiment or the existing RP2040 PIO logic analyzer; the latter is a particularly compelling applied project. Preserve exact part number, revision, source versions, build/flash commands, wiring, expected signals, observations and failed attempts. Distinguish physical measurements, simulated observations, disassembly and proposed experiments.

Use [Operational2](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operational2.md), [Operational2B](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operational2B.md) and [Operation2Bminor](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operation2Bminor.md). Add folders only when substantive device material warrants them. No hardware acquisition, compilation, flashing, timing or physical tests have been performed for this survey; external resources are entry points, not a fully verified source audit.

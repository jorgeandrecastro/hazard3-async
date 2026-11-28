# hazard3-async

[![Target](https://img.shields.io/badge/target-riscv32imac--unknown--none--elf-blue)](#quick-start)
[![Chip](https://img.shields.io/badge/chip-RP2350%20Hazard3-green)](#vision--architecture)
[![no_std](https://img.shields.io/badge/no__std-async-orange)](#ecosystem-crates)
[![License](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-lightgrey)](#license--acknowledgements)

> **An independent async embedded Rust ecosystem for the RP2350 Hazard3 RISC-V cores.**
>
> Maintained by [Jorge Andre Castro](https://github.com/jorgeandrecastro). Project: [github.com/jorgeandrecastro/Hazard3](https://github.com/jorgeandrecastro/Hazard3).

A special thank-you to the Rust embedded community and to everyone who builds, tests, documents, and shares open-source tools. Your work makes independent embedded innovation possible.

`hazard3-async` brings together a RISC-V-focused runtime, hardware access, networking, and optional building blocks for sensors, displays, fixed-point mathematics, watchdog supervision, and cycle measurement. Use only the components your firmware needs.

## Table of Contents

- [Start here](#start-here)
- [Vision & Architecture](#vision--architecture)
- [Flagship Feature: Native ESP-NOW over CYW43](#flagship-feature-native-esp-now-over-cyw43)
- [Ecosystem Crates](#ecosystem-crates)
  - [Core Runtime, HAL & Networking](#core-runtime-hal--networking)
  - [Sensors, Input & Protocols](#sensors-input--protocols)
  - [Embedded Mathematics](#embedded-mathematics)
  - [Watchdog & Cycle Measurement](#watchdog--cycle-measurement)
  - [Display Stack (SSD1306)](#display-stack-ssd1306)
  - [Display Stack (ST7789V)](#display-stack-st7789v)
  - [DMA Utility](#dma-utility)
  - [Networking Utilities](#networking-utilities)
  - [Tooling & Linker](#tooling--linker)
- [Quick Start](#quick-start)
- [Migration from Legacy `*-riscv` Packages](#migration-from-legacy--riscv-packages)
- [Hardware Validation & Benchmarks](#hardware-validation--benchmarks)
- [Contributing](#contributing)
- [License & Acknowledgements](#license--acknowledgements)

## Start here

| If you want to… | Start with… |
|---|---|
| Build firmware for the RP2350 Hazard3 core | [Quick Start](#quick-start) |
| Use async tasks, timers, and synchronization | [Core Runtime, HAL & Networking](#core-runtime-hal--networking) |
| Connect a Pico 2 W or use ESP-NOW | [Flagship Feature](#flagship-feature-native-esp-now-over-cyw43) |
| Read sensors or handle touch input | [Sensors, Input & Protocols](#sensors-input--protocols) |
| Run math without a hardware FPU | [Embedded Mathematics](#embedded-mathematics) |
| Supervise tasks or measure CPU cycles | [Watchdog & Cycle Measurement](#watchdog--cycle-measurement) |
| Drive an OLED or color TFT | [Display Stacks](#display-stack-ssd1306) |
| Set up Wi-Fi on a supported ESP32 target | [Networking Utilities](#networking-utilities) |
---

## Vision & Architecture

`hazard3-async` is a **RISC-V-first** embedded async stack designed to give developers total agility and zero legacy bloat on Hazard3 silicon:

- **100% RISC-V only:** All Arm Cortex-M and RP2040 code, interrupt vector tables, and conditional `cfg` flags are stripped out. For Arm or RP2040 targets, use upstream [Embassy](https://github.com/embassy-rs/embassy).

- **Source-compatible library names:** Core crates preserve standard Rust library names (`embassy_rp`, `embassy_time`, `embassy_executor`, `embassy_net`, `cyw43`, `rp_pac`) so existing async Rust code works seamlessly by aliasing `package = "hazard3-*"` in `Cargo.toml`.

- **Modular & fast-moving:** Independent crates for sensors, displays, protocols, fixed-point mathematics, watchdog supervision, and wireless links can evolve without forcing every application to adopt every component.

- **Async everywhere:** Drivers are built on `embedded-hal-async` and `embedded-io-async`, so they plug directly into the `hazard3-executor`.

```text
Your application
├── Sensors & protocols   bmp280 · am2302 · gl5528 · gy-bmi160 · hall-analog · ttp223b · mqtt-lite
├── Displays              ssd1306 (+graphics, +physics, +3d) · st7789v (+sprite, +plot)
├── Mathematics           embedded-maths · embedded-maths-fixed · embedded-trig-fixed
├── Reliability & timing  hazard3-watchdog · hazard3-mcycle · dma-cancel-guard
├── Networking            cyw43 · cyw43-pio · net-async · esp-net-easy (ESP32)
├── Runtime               executor · time · sync · embedded-hal adapters
├── HAL                   hazard3-rp (RP2350 Hazard3 only)
└── PAC & linker          hazard3-rp-pac · rp2350-riscv-linker
```

> **Important:** Always use the core `hazard3-*` crates **together** to avoid duplicate or incompatible copies of underlying runtime dependencies.

---

## Flagship Feature: Native ESP-NOW over CYW43

[`hazard3-cyw43`](https://crates.io/crates/hazard3-cyw43) and [`hazard3-cyw43-pio`](https://crates.io/crates/hazard3-cyw43-pio) deliver bidirectional **ESP-NOW** communication directly on the **Raspberry Pi Pico 2 W** (RP2350 Hazard3 + CYW43439 radio over RISC-V PIO transport), eliminating heavy Wi-Fi association overhead for low-latency peer-to-peer IoT links.

- **Hardware-validated** with an ESP32-C3 Mini using PING/PONG action frames, sequence-number validation, timeout detection, and round-trip-time (RTT) tracking.

- **1,000-exchange benchmark:** 100% delivery rate with **0 TX errors**, **0 invalid/unexpected PONGs**, **0 timeouts**, and an average RTT of **13.732 ms**.

---

## Ecosystem Crates

### Core Runtime, HAL & Networking

| Crate | Rust Library Name | Role |
| :--- | :--- | :--- |
| [`hazard3-rp`](https://crates.io/crates/hazard3-rp) | `embassy_rp` | RP2350 async HAL (RISC-V Hazard3 only) |
| [`hazard3-rp-pac`](https://crates.io/crates/hazard3-rp-pac) | `rp_pac` | RP2350 Peripheral Access Crate |
| [`hazard3-cyw43`](https://crates.io/crates/hazard3-cyw43) | `cyw43` | CYW43 Wi-Fi, BLE & native ESP-NOW driver |
| [`hazard3-cyw43-pio`](https://crates.io/crates/hazard3-cyw43-pio) | `cyw43_pio` | RP2350 PIO transport for CYW43 |
| [`hazard3-net-async`](https://crates.io/crates/hazard3-net-async) | `embassy_net` | Async TCP/UDP/DNS networking stack |
| [`hazard3-net`](https://crates.io/crates/hazard3-net) | `xarxa` | Xarxa-derived core network stack |
| [`hazard3-net-driver`](https://crates.io/crates/hazard3-net-driver) | `xarxa_driver` | Network driver interface |
| [`hazard3-net-driver-channel`](https://crates.io/crates/hazard3-net-driver-channel) | `embassy_net_driver_channel` | Channel-based network drivers |
| [`hazard3-executor`](https://crates.io/crates/hazard3-executor) | `embassy_executor` | Async task executor for RISC-V |
| [`hazard3-executor-macros`](https://crates.io/crates/hazard3-executor-macros) | `embassy_executor_macros` | Procedural macros for `hazard3-executor` |
| [`hazard3-executor-timer-queue`](https://crates.io/crates/hazard3-executor-timer-queue) | `embassy_executor_timer_queue` | Timer queue backend for executor |
| [`hazard3-time`](https://crates.io/crates/hazard3-time) | `embassy_time` | Async timers, delays, and duration types |
| [`hazard3-time-driver`](https://crates.io/crates/hazard3-time-driver) | `embassy_time_driver` | Hardware time driver traits |
| [`hazard3-time-queue-utils`](https://crates.io/crates/hazard3-time-queue-utils) | `embassy_time_queue_utils` | Timer queue utilities |
| [`hazard3-sync`](https://crates.io/crates/hazard3-sync) | `embassy_sync` | Async synchronization primitives (channels, mutexes, signals) |
| [`hazard3-embedded-hal`](https://crates.io/crates/hazard3-embedded-hal) | `embassy_embedded_hal` | `embedded-hal` and `embedded-hal-async` adapters |
| [`hazard3-usb-driver`](https://crates.io/crates/hazard3-usb-driver) | `embassy_usb_driver` | USB device driver traits |
| [`hazard3-hal-internal`](https://crates.io/crates/hazard3-hal-internal) | `embassy_hal_internal` | Shared HAL internal utilities |
| [`hazard3-unitrait`](https://crates.io/crates/hazard3-unitrait) | `unitrait` | Global implementation traits |
| [`hazard3-unitrait-macros`](https://crates.io/crates/hazard3-unitrait-macros) | `unitrait_macros` | Procedural macros for `hazard3-unitrait` |
### Standalone Drivers, Sensors & Protocols

| Crate | Role |
| :--- | :--- |
| [`Hazard3-bmp280`](https://crates.io/crates/Hazard3-bmp280) | Async `no_std` driver for the Bosch BMP280 temperature & pressure sensor |
| [`hazard3-am2302`](https://crates.io/crates/hazard3-am2302) | Async `no_std` driver for the AM2302 / DHT22 temperature & humidity sensor |
| [`hazard3-gl5528`](https://crates.io/crates/hazard3-gl5528) | Driver for GL5528 photoresistor / ambient-light sensing |
| [`hazard3-gy-bmi160`](https://crates.io/crates/hazard3-gy-bmi160) | Driver for the GY-BMI160 inertial measurement module |
| [`hazard3-ttp223b`](https://crates.io/crates/hazard3-ttp223b) | GPIO driver for the TTP223B capacitive touch sensor |
| [`hazard3-hall-analog`](https://crates.io/crates/hazard3-hall-analog) | Analog Hall-effect sensor support for magnetic-field sensing |
| [`hazard3-mqtt-lite`](https://crates.io/crates/hazard3-mqtt-lite) | Lightweight `no_std` async MQTT client built on `embedded-io-async` |
## Embedded Mathematics

Embedded targets do not all have a hardware floating-point unit (FPU). This ecosystem therefore offers both floating-point and fixed-point numerical building blocks. Select the representation based on the MCU, required range, precision, and execution-time constraints.

| Crate | Numeric approach | Role |
|---|---|---|
| [`embedded-maths`](https://crates.io/crates/embedded-maths) | Floating point (`f32`) | General mathematical primitives for embedded applications |
| [`embedded-maths-fixed`](https://crates.io/crates/embedded-maths-fixed) | Fixed point | Mathematical operations for resource-constrained MCUs where floating-point emulation is undesirable |
| [`embedded-trig-fixed`](https://crates.io/crates/embedded-trig-fixed) | Fixed point | Trigonometric operations without requiring a hardware FPU |

**Which one should I use?** For an MCU without an FPU, start with `embedded-maths-fixed`; add `embedded-trig-fixed` when your application needs trigonometry. Use `embedded-maths` when floating-point is supported and appropriate for your performance and precision requirements.

Fixed-point arithmetic requires deliberate scaling and range design. Check each crate's documentation for its numeric format, overflow behavior, rounding, supported operations, and conversion costs. Fixed-point is not a universal drop-in replacement for `f32`.

## Watchdog & Cycle Measurement

| Crate | Role |
|---|---|
| [`hazard3-watchdog`](https://crates.io/crates/hazard3-watchdog) | RP2350 Hazard3 watchdog support and task-supervision utilities |
| [`hazard3-mcycle`](https://crates.io/crates/hazard3-mcycle) | Access to the RISC-V machine-cycle counter for measuring core execution cycles |

`hazard3-watchdog` is intended for detecting stalled firmware tasks and improving fault diagnosis. Review its documentation for the watchdog setup, task registration, supervision model, and reset diagnostics before integrating it into a product.

`hazard3-mcycle` exposes the Hazard3 RISC-V cycle counter for low-level timing and profiling. Cycle counts are core-cycle measurements, not wall-clock time; convert them using the actual configured core frequency. Check the crate documentation for counter enablement, multicore behavior, and measurement constraints.

### Display Stack (SSD1306)

A layered stack for SSD1306 OLED displays on Hazard3: start with the driver, then add graphics and physics on top as needed.

| Crate | Layer | Role |
| :--- | :--- | :--- |
| [`hazard3-ssd1306`](https://crates.io/crates/hazard3-ssd1306) | Driver | Async `no_std` SSD1306 OLED driver for Hazard3 |
| [`hazard3-ssd1306-graphics`](https://crates.io/crates/hazard3-ssd1306-graphics) | Graphics | Drawing primitives and rendering helpers on top of `hazard3-ssd1306` |
| [`hazard3-ssd1306-physics`](https://crates.io/crates/hazard3-ssd1306-physics) | Physics | Lightweight physics / animation layer for SSD1306 displays |
| [`hazard3-ssd1306-3d`](https://crates.io/crates/hazard3-ssd1306-3d) | 3D | 3D rendering for SSD1306 displays |
```

hazard3-ssd1306-3d  ┐

hazard3-ssd1306-physics  ┴→  hazard3-ssd1306-graphics  →  hazard3-ssd1306  →  hazard3-rp (I2C / SPI)

```

> Pick only the layers you need: the driver alone is enough to push a framebuffer, the others are optional.

### Display Stack (ST7789V)

A layered stack for ST7789V color TFT/LCD displays on Hazard3: start with the driver, then add sprites and plotting as needed.

| Crate | Layer | Role |
| :--- | :--- | :--- |
| [`hazard3-st7789v`](https://crates.io/crates/hazard3-st7789v) | Driver | Async `no_std` ST7789V TFT/LCD driver for Hazard3 |
| [`hazard3-st7789v-sprite`](https://crates.io/crates/hazard3-st7789v-sprite) | Sprites | Sprite rendering for ST7789V displays |
| [`hazard3-st7789v-plot`](https://crates.io/crates/hazard3-st7789v-plot) | Plotting | Real-time plotting / graphing for ST7789V displays |
```

hazard3-st7789v-sprite  ┐

hazard3-st7789v-plot    ┴→  hazard3-st7789v  →  hazard3-rp (SPI)

```

> Pick only the layers you need: the driver alone is enough to push pixels, the others are optional.

## DMA Utility

| Crate | Role |
|---|---|
| [`dma-cancel-guard`](https://crates.io/crates/dma-cancel-guard) | Utility for making DMA operation cancellation safer; consult its documentation for the exact driver/HAL integration contract |

A cancellation guard does not replace correct hardware shutdown. The DMA channel and peripheral must still be left in a valid state according to the HAL and device requirements.

### Networking Utilities

| Crate | Target | Role |
|---|---|---|
| [`esp-net-easy`](https://crates.io/crates/esp-net-easy) | Supported Espressif ESP32 chips | Simplifies asynchronous Wi-Fi station setup and network-stack startup; this is a companion crate for ESP32 projects, not an RP2350 Hazard3 HAL component |

`esp-net-easy` belongs to the wider set of companion tools around the project. Its target-specific dependencies and chip features are separate from the RP2350 Hazard3 runtime.

### Tooling & Linker

| Crate | Role |
| :--- | :--- |
| [`rp2350-riscv-linker`](https://crates.io/crates/rp2350-riscv-linker) | Custom linker scripts, `IMAGE_DEF` blocks, and memory layout for RP2350 RISC-V |
---

## Quick Start

### 1. Install the target

```sh
rustup target add riscv32imac-unknown-none-elf
```

### 2. Add the core dependencies

Use the published Hazard3 package names and keep the core runtime crates on compatible release lines:

```toml
[dependencies]
hazard3-rp = { version = "0.4", features = ["rp235xa", "time-driver", "critical-section-impl", "imagedef-none"] }
hazard3-time = "0.3"
hazard3-executor = { version = "0.3", features = ["platform-riscv32", "executor-thread"] }
hazard3-sync = "0.3"
rp2350-riscv-linker = "1.0.0"
```

Add optional sensor, display, networking, and utility crates only when your application needs them. Use the current versions and feature flags shown on each [crates.io package page](https://crates.io/search?q=hazard3).

### 3. Build for RP2350 Hazard3

```sh
cargo build --release --target riscv32imac-unknown-none-elf
```

See the [`hazard3-rp` README](https://github.com/jorgeandrecastro/Hazard3/tree/main/hazard3-rp) for board setup, features, linker configuration, and complete examples.

---

## Migration from Legacy `*-riscv` Packages

All legacy `*-riscv` packages have been yanked from crates.io and superseded by `hazard3-*`. Keep your dependency keys unchanged and point `package = "..."` to the new crate names:

| Former Package (Yanked) | Current Hazard3 Package |
| :--- | :--- |
| `embassy-rp-riscv` | `hazard3-rp` |
| `rp-pac-riscv` | `hazard3-rp-pac` |
| `embassy-net-riscv` | `hazard3-net-async` |
| `xarxa-riscv` | `hazard3-net` |
| `xarxa-driver-riscv` | `hazard3-net-driver` |
| `embassy-net-driver-channel-riscv` | `hazard3-net-driver-channel` |
| `cyw43-riscv` | `hazard3-cyw43` |
| `cyw43-pio-riscv` | `hazard3-cyw43-pio` |
| `embassy-executor-riscv` | `hazard3-executor` |
| `embassy-executor-macros-riscv` | `hazard3-executor-macros` |
| `embassy-executor-timer-queue-riscv` | `hazard3-executor-timer-queue` |
| `embassy-time-riscv` | `hazard3-time` |
| `embassy-time-driver-riscv` | `hazard3-time-driver` |
| `embassy-time-queue-utils-riscv` | `hazard3-time-queue-utils` |
| `embassy-sync-riscv` | `hazard3-sync` |
| `embassy-embedded-hal-riscv` | `hazard3-embedded-hal` |
| `embassy-usb-driver-riscv` | `hazard3-usb-driver` |
| `embassy-hal-internal-riscv` | `hazard3-hal-internal` |
| `unitrait-riscv` | `hazard3-unitrait` |
| `unitrait-macros-riscv` | `hazard3-unitrait-macros` |
---

## Hardware Validation & Benchmarks

- **RP2350 core (`hazard3-rp`):** Validated via `cargo check` for `rp235xa` and `rp235xb` on `riscv32imac-unknown-none-elf` (including `RUSTFLAGS="-D unexpected-cfgs"`), multicore via RISC-V `SIO_IRQ_FIFO`, and real hardware execution on Raspberry Pi Pico 2 / Pico 2 W.

- **Wireless & ESP-NOW (`hazard3-cyw43` / `hazard3-cyw43-pio`):** Validated on Raspberry Pi Pico 2 W hardware with bidirectional ESP-NOW PING/PONG against an ESP32-C3 Mini (1,000 exchanges, 0 errors, 13.732 ms average RTT), CYW43 LED control, and OLED display integration.

- **Sensors & MQTT (`Hazard3-bmp280`, `hazard3-am2302`, `hazard3-mqtt-lite`):** Built as standalone `no_std` async crates using `embedded-hal-async` and `embedded-io-async` traits.

- **Display stack (`hazard3-ssd1306`, `-graphics`, `-physics`, `-3d`):** Standalone `no_std` async crates for SSD1306 OLED displays, used together with the CYW43 / ESP-NOW demos.

- **Display stack (`hazard3-st7789v`, `-sprite`, `-plot`):** Standalone `no_std` async crates for ST7789V color displays.

---

## Contributing

Bug reports, hardware test feedback, and issues, especially around Hazard3 interrupt handling, peripherals, new sensor drivers, or display features, are welcome on the GitHub issue tracker. Pull requests reintroducing Arm or RP2040 support are out of scope.

---

## License & Acknowledgements

- **Core Embassy-derived crates:** Dual-licensed under Apache License, Version 2.0 (`LICENSE-APACHE`) or MIT License (`LICENSE-MIT`) at your option.

- **Networking crates (`hazard3-net`, `hazard3-net-driver`):** 0-Clause BSD License.

- **PAC (`hazard3-rp-pac`):** BSD-3-Clause License.

- **SSD1306 crates:** the upstream [`ssd1306`](https://crates.io/crates/ssd1306) driver is dual-licensed MIT / Apache-2.0; keep its notices if the Hazard3 variant is derived from it.

`hazard3-async` is an independent project derived from Embassy and Xarxa. All original copyright notices and author credits are preserved. This project is not affiliated with or endorsed by the Embassy, Xarxa, or Raspberry Pi teams.
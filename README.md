<div align="center">

# itsVinM

**Low-level systems, emulators, and bare-metal firmware.**

I build things close to the metal — virtual machines, CPU emulators, Linux isolation
tools, and embedded firmware — mostly in Rust, C, C++20, and Go.

[LinkedIn](https://www.linkedin.com/in/itsvinm/) · [Game Boy Emulator](https://itsvinm.github.io/gameboy_emu_poke/) · [CHIP-8 Runtime](https://itsvinm.github.io/chip8-go-runtime/)

</div>

---

## Featured projects

| Project | What it is | Stack |
| --- | --- | --- |
| **[KernelScope](https://github.com/itsVinM/kernelscope)** | Linux driver-stack analyzer. Collects kernel modules, USB/PCI devices, and kernel logs, correlates them into a typed graph, and produces findings in JSON, YAML, CSV, or Markdown. | C · MIT |
| **[scopedriver](https://github.com/itsVinM/scopedriver)** | Bench automation: SCPI oscilloscope and wave-generator control, DAQ acquisition, synchronized multi-instrument capture, telemetry record/replay, live monitoring with rules, and signal analysis. | Rust · MIT |
| **[rv64vm](https://github.com/itsVinM/rv64vm)** | Minimal RV64IMA RISC-V virtual machine in pure Rust, with a freestanding C11 bare-metal kernel and Python host tooling. Boots xv6, Linux, and custom S-mode kernels. | Rust · C11 · Python |
| **[pico_yubikey](https://github.com/itsVinM/pico_yubikey)** | YubiKey-style OTP token for the RP2040 in C++20. HOTP/TOTP, challenge-response, flash-backed slots, and configuration over USB CDC; presents as a USB keyboard. | C++20 |
| **[sandbox](https://github.com/itsVinM/sandbox)** | Lightweight Linux task execution daemon that isolates untrusted workloads with namespaces, cgroups v2, seccomp BPF, and a private root filesystem. | C++20 |
| **[PokéGB](https://github.com/itsVinM/gameboy_emu_poke)** | Cycle-accurate Game Boy (DMG) emulator in Rust: LR35902 core, scanline PPU, timers, MBC1/3/5 mappers, integrated debugger, and a WebAssembly build. [Play in browser →](https://itsvinm.github.io/gameboy_emu_poke/) | Rust · WASM |

## More things I've built

### Embedded & firmware

- **[stm32_daq](https://github.com/itsVinM/stm32_daq)** — bare-metal mixed-signal analyzer firmware for the STM32F401RE, written in Rust with the Embassy async executor. No heap, no OS: analog capture over DMA, PWM generation and input capture, and DWT cycle tracing.
- **bitbang** *(private)* — C + Rust platform for generating and decoding bit-banged GPIO traces: SPI, I²C, 1-Wire, UART, Modbus, and CAN, with VCD export and STM32F4 firmware targets.

### Emulators, VMs & runtimes

- **CHIP-8 Go Runtime** *(private)* — hardened CHIP-8 execution environment in Go with a WebAssembly build and integrated debugger. [Live demo →](https://itsvinm.github.io/chip8-go-runtime/)
- **arm_thumb2** *(private)* — minimal ARM Thumb-2 CPU emulator in C11. Runs bare-metal flat binaries and ELF32 executables, with an optional interactive debugger.

### Systems & data tooling

- **redis_database_golang** *(private)* — Redis-like in-memory database built from scratch in Go: strings, sorted sets, per-key TTL, and a custom binary protocol, with no external dependencies.
- **fastapi_project_tracker** *(private)* — gate-based project portfolio manager for hardware validation campaigns.
- **powertrain_analysis_selection** *(private)* — electric powertrain dynamics analysis and component selection tool in Python, deployed on Streamlit.

## Toolbox

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Embedded](https://img.shields.io/badge/Embedded-STM32%20%7C%20RP2040-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)

## Find me

- LinkedIn: [in/itsvinm](https://www.linkedin.com/in/itsvinm/)
- Live demos: [PokéGB](https://itsvinm.github.io/gameboy_emu_poke/) · [CHIP-8 Go Runtime](https://itsvinm.github.io/chip8-go-runtime/)

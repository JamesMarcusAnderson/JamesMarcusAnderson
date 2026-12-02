Available for firmware security audits & custom C11/GPU inference contracts — jamesmarcusanderson@protonmail.com

# James Anderson

Houston, TX

Hardware and systems engineer. I build test benches, embedded firmware, industrial protocol tools, and firmware analysis tooling. Everything runs. Recent work includes firmware image and ELF analysis with vulnerability-pattern flagging, from-scratch C11 GPU drivers, and measured board-level diagnostics.

## Stack

- C11 — pure-C11 inference engine, GPU drivers, originality auditor, firmware tooling
- Python — firmware analysis CLI, protocol analyzers, test harnesses
- RP2040 / FreeRTOS — hardware self-test harness, sensor node
- Modbus TCP, CAN / OBD-II — industrial protocol decoding
- JTAG / SWD — board-level diagnostics
- GGUF — model loading in the Verum inference engine
- SBOM — CycloneDX / SPDX generation in FirmwareScope

## Projects

- [firmware-security-toolkit](https://github.com/JamesMarcusAnderson/firmware-security-toolkit) — FirmwareScope, the firmware security analysis CLI. Format detection, ELF sections, CVE lookup, SBOM (CycloneDX/SPDX), HTML reports. v1.0.0.
- [Verum-Bespoke-Singularity](https://github.com/JamesMarcusAnderson/Verum-Bespoke-Singularity) — Pure-C11 GPU LLM inference engine. GGUF models on CPU and GPU, from-scratch C11 GPU drivers, recursive self-optimization. v0.10.0.
- [touchstone](https://github.com/JamesMarcusAnderson/touchstone) — Pure-C11 originality auditor. Scores a codebase on original names, no third-party code, no duplication, real work, and docs matching code.
- [autistaudit](https://github.com/JamesMarcusAnderson/autistaudit) — Zero-trust hardware and firmware verification. The AutistAudit service site and brand; services live at autistaudit.com.
- [firmwarescope](https://github.com/JamesMarcusAnderson/firmwarescope) — FirmwareScope product site and downloads for the firmware security tool (v1.0.0).
- [bareboard](https://github.com/BareBoardOrg/bareboard) — BareBoard, free repair education. Teardowns, diagnostics, and power-mobility-device guides, free forever. Live at bareboard.org.
- [scada-protocol-analyzer](https://github.com/JamesMarcusAnderson/scada-protocol-analyzer) — Industrial protocol analyzer. Modbus TCP and CAN/OBD-II decoding with CSV logging.
- [avionics-test-bench](https://github.com/JamesMarcusAnderson/avionics-test-bench) — RP2040 hardware self-test harness. GPIO, I2C, SPI, ADC, UART. JSON report.
- [rtos-sensor-node](https://github.com/JamesMarcusAnderson/rtos-sensor-node) — FreeRTOS sensor node on RP2040. I2C temperature, ADC voltage, watchdog, UART logging.
- [definitely-not-skynet](https://github.com/JamesMarcusAnderson/definitely-not-skynet) — Bare-metal UEFI experiments: PCIe enumeration, physical memory manager, CPU inference stubs. Early work that fed into Verum-Bespoke-Singularity; not boot-tested. Superseded by Verum-Bespoke-Singularity, kept as history.

## Now building

- AutistAudit verified-SBOM service — independent binary-derived SBOM verification, with the public Sample Kill proof (OpenWrt 23.05.5 audit: 23 CVEs found, scan 8.44 s core).
- Verum benchmarks — reproducible, public numbers for the Verum engine (tokens/sec, memory footprint, hot-swap loop).
- Pure-C11 stack builds — deterministic symbolic execution + coverage-guided fuzzer (done), side-channel analysis + cycle-accurate fault-injection engine on RP2040 (done), formal equivalence verifier for self-modifying GPU kernels (done, slowest verification 0.022 ms), cross-boundary hardware-firmware verifier (done), hardware-aware memory scheduler for sparse workloads (done).
- BareBoard — free repair education, with power mobility devices first.

## Contact

- Email: jamesmarcusanderson@protonmail.com
- BareBoard (free repair education): https://www.bareboard.org
- AutistAudit (hardware and firmware verification): https://autistaudit.com
- LinkedIn: https://www.linkedin.com/in/JamesMarcusAnderson

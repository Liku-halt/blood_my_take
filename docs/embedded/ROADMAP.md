# Blood Embedded: RP2040 roadmap

Status: planning; no embedded support implemented or verified.
Target: RP2040 Cortex-M0+, ARMv6-M Thumb, little endian, 32-bit pointers, 264 KiB SRAM. First board: Seeed XIAO RP2040; board settings separate from architecture.

## Milestones
- [ ] M0 (days 1–3): bootstrap unmodified compiler; record toolchain versions, baseline tests and compiler audit.
- [ ] M1 (days 4–8): add experimental thumbv6m-none-eabi target, AAPCS32 soft-float ABI, correct data layout and object emission. Inspect ELF with arm-none-eabi-readelf and objdump. Test scalar, aggregate, pointer and stack argument ABI against C.
- [ ] M2 (days 9–12): link a pure Blood exported add function into a Pico SDK C host; generate ELF/UF2; flash and verify result 42 over serial. Check overflow semantics and unresolved symbols.
- [ ] M3 (days 13–18): minimal freestanding runtime; audit traps, memory helpers, compiler arithmetic builtins, allocation and initialization. Reject unsupported features explicitly. Measure flash, SRAM and stack usage.
- [ ] M4 (days 19–25): GPIO, UART, timer, SPI, I2C, ADC and PWM via Pico SDK wrappers and mock services. Validate on hardware.
- [ ] M5 (days 26–30): Blood application entry point, reproducible build, blink and UART examples, documentation and regression CI.
- [ ] M6 (later): interrupts, PIO, DMA, multicore, optional allocator and concurrency. Audit atomicity, ownership across cores and ISR safety first.

Dates are aspirational effort estimates; do not advance until acceptance criteria pass. M1/M2 may take substantially longer.

## Rules
Keep dev unchanged. Small commits, regression tests for existing targets, no broad refactors. Pin toolchain and SDK versions after baseline. Use Pico SDK startup, boot2, linker scripts and drivers. No hardware claims without physical evidence. Prefer heap-free single-core code initially. No desktop OS services, networking or threading in MVP.

## References
- [Pico SDK](https://github.com/raspberrypi/pico-sdk)
- [Pico examples](https://github.com/raspberrypi/pico-examples)
- [LLVM](https://github.com/llvm/llvm-project)
- [AAPCS32](https://github.com/ARM-software/abi-aa)
- [Blood target definitions](../../compiler/codegen/target_profile.blood)
- [Blood FFI](../guide/ffi.md)
- [Architecture](ARCHITECTURE.md)
- [First agent task](CODEX_TASK_001.md)

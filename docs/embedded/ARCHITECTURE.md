# RP2040 architecture proposal

Status: design only; all new interfaces and paths are proposals.

## Pipeline
Blood source -> existing frontend/type/ownership checks -> target-aware LLVM IR -> ARMv6-M Thumb object -> Pico SDK CMake link with startup, boot2, linker script and minimal runtime -> ELF -> UF2 -> RP2040.

## Compiler
Existing compiler/codegen/target_profile.blood enumerates Aarch64, X86_64 and Wasm32. Investigate adding Arm32, a bare-metal OS kind and a dedicated target profile. Audit exhaustive matches, target parsing, data layout, pointer conversions, C ABI, runtime selection, caching and linker policy. Use thumbv6m-none-eabi, cortex-m0plus, Thumb, soft-float, ELF and AAPCS32. Do not reuse Wasm32 ABI or assume pointer width alone is sufficient. Verify aggregate returns, alignment, narrow integer extensions, stack alignment, callbacks and compiler-generated helpers against C. Prefer object emission or external linking before adding a native firmware driver.

## Runtime
Start with a restricted, single-core, heap-free subset: scalars, functions, fixed arrays, simple structs/enums and supported ownership operations. Inventory emitted symbols and provide only required memory routines, arithmetic builtins and trap handling. Never silently stub unsupported OS services. Avoid thread-local state, unwinding and desktop libc assumptions. Audit export wrappers for hidden runtime dependencies. Use SDK initialization and board-specific flash layout; do not hardcode GPIO25 for XIAO.

## HAL
C wrappers around SDK functions (including inline functions) expose stable ABI. Blood extern services call wrappers; mock services run on host for tests. Separate board pin mapping from MCU drivers. GPIO/timer/UART first, then SPI/I2C/ADC/PWM. Interrupts, PIO, DMA and multicore deferred until resource ownership and synchronization are designed.

## First acceptance test
Proposed Blood export: blood_add(u32,u32)->u32. C host calls blood_add(20,22), prints 42 via SDK stdio. Confirm ELF ARM attributes, Thumb disassembly, ABI interoperability, link map and physical serial output. Test multiple inputs; distinguish host tests, cross-build tests and silicon tests. No claims of success until evidence exists.

## Proposed layout
- embedded/rp2040/runtime/
- embedded/rp2040/sdk_bridge/
- embedded/rp2040/examples/
- embedded/rp2040/tests/
- pkg/embedded/hal/
- pkg/embedded/rp2040/

Actual layout subject to compiler audit. Existing source remains untouched during planning.

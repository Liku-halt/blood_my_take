# Codex Task 001: compiler feasibility audit

Repository: Liku-halt/blood_my_take
Branch: feature/embedded-rp2040
Target: RP2040 / ARMv6-M / thumbv6m-none-eabi

Read ROADMAP.md, ARCHITECTURE.md and existing skills/blood/SKILL.md. Inspect repository instructions before work.

## Objective
Produce an evidence-based implementation plan for a minimal freestanding ARM target. Do not implement the port yet.

## Work
1. Record branch, commit, OS and available compiler/LLVM/Clang/SDK versions. Follow repository bootstrap instructions; run baseline checks/tests where feasible. Record exact commands and exit status.
2. Trace CLI target parsing through compiler/codegen/target_profile.blood, LLVM IR generation, runtime emission, linking and cache keys. Identify every relevant architecture/OS/ABI match and hardcoded pointer-size assumption.
3. Audit AAPCS32 requirements, Thumb features, data layout, scalar and aggregate ABI, callbacks, stack alignment, soft-float and atomic limitations.
4. Trace existing freestanding Wasm32 implementation. Identify reusable mechanisms versus Wasm-specific assumptions.
5. Trace a pure exported arithmetic function and list hidden runtime dependencies, traps, allocation, TLS, libc, compiler builtins and initialization.
6. Propose minimal object emission and Pico SDK CMake integration. Identify how to inspect ELF and produce UF2. Keep board selection separate.
7. Specify regression tests and incremental patches. Identify blockers, alternatives and unknowns.

## Deliverable
Create docs/embedded/COMPILER_AUDIT.md with source file and line references, call paths, dependency inventory, proposed patch sequence, acceptance tests, commands/results and explicit unverified assumptions. Include a minimal proposed C/Blood interop fixture and distinguish actual build results from hypothetical commands.

## Constraints
Documentation-only task. Preserve compiler and existing source code. No changes to dev, no unrelated refactors, no invented successful tests. Do not install untrusted scripts or expose credentials. If bootstrap fails, document the blocker and continue static inspection. Commit the audit on the feature branch with a descriptive message and report SHA. Stop after audit; implementation requires review.

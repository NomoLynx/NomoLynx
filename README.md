# NomoLynx

NomoLynx is an experimental RISC-V software and toolchain project built primarily in Rust. It explores assembly and linking, C and CIL/IR compilation, code generation, simulation, debugging, data-driven macros, and developer tooling. The public work is most useful for RV64/RV32 research, bare-metal builds, compiler experiments, ISA coverage, and reproducible RISC-V demonstrations.

This repository serves as the project's public homepage. The NomoLynx organization also publishes the following public repositories:

- [riscv_asm_lib](https://github.com/NomoLynx/riscv_asm_lib) — Rust RISC-V assembler and linker support for RV32/RV64 assembly, ELF output, and related toolchain workflows.
- [core_utils](https://github.com/NomoLynx/core_utils) — Shared Rust utilities for NomoLynx projects.
- [rust_macro](https://github.com/NomoLynx/rust_macro) — Public Rust macro utilities intended to reduce boilerplate.
- [rust_macro_internal](https://github.com/NomoLynx/rust_macro_internal) — Public procedural-macro implementation and generated-code support.

Additional components of the workspace may exist in private repositories and are intentionally omitted here. Repository visibility can change; check [the NomoLynx organization](https://github.com/NomoLynx) for the current public catalog.

## Main workflows

- Assemble and link RISC-V assembly through the public [`riscv_asm_lib`](https://github.com/NomoLynx/riscv_asm_lib) crate.
- Reuse shared infrastructure from [`core_utils`](https://github.com/NomoLynx/core_utils).
- Explore Rust ergonomics through [`rust_macro`](https://github.com/NomoLynx/rust_macro) and [`rust_macro_internal`](https://github.com/NomoLynx/rust_macro_internal).
- Visit the [public NomoLynx organization](https://github.com/NomoLynx) for repository and release updates.

## Status

NomoLynx is an active research and engineering project, not a drop-in replacement for a complete upstream toolchain. Coverage and interoperability vary across projects and revisions. Public component maturity should be checked from each repository's current source, tests, and license.

VS Code tooling is actively under development. Stronger RISC-V linting, debugging, emulator integration, C language compiler support, and CLR tooling are key in-progress goals.

The repository's project test record is maintained in [test_record.md](test_record.md).

## Conference PPT and video

- [Oxidize 2026 video — A RISC-V Assembler and Linker Using Rust Macros, Data and Diagrams](https://youtu.be/3fjI8PFPX38)
- [Oxidize 2026 — A RISC-V Assembler and Linker Using Rust Macros, Data and Diagrams](Conference%20PPT/Oxidize%20Germany%202026/A%20RISC-V%20Assembler%20and%20Linker%20Using%20Rust%20Macros%20v3.pdf)
- [RustLab 2026 — Rethinking Pattern Matching: Flowcharts and PEG Parsing in a RISC-V C Compiler](Conference%20PPT/Rustlab%20Italy%202026/Rustlab2026.pdf)

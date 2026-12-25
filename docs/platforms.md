# Platforms

The inputs that take platforms use these names, written `ARCH-OS`:

| Name | Runner | Rust target | Python wheel tag | Notes |
|---|---|---|---|---|
| `x86_32-linux` | `ubuntu-latest` | `i686-unknown-linux-gnu` | | Cross-built (below) |
| `x86_32-windows` | `windows-latest` | `i686-pc-windows-msvc` | | Cross-built |
| `x86_64-linux` | `ubuntu-latest` | `x86_64-unknown-linux-gnu` | `manylinux_2_28_x86_64` | Native wheels are built in `quay.io/pypa/manylinux_2_28_x86_64` |
| `x86_64-macos` | `macos-15-intel` | `x86_64-apple-darwin` | `macosx_10_12_x86_64` | Built for macOS 10.12 and later |
| `x86_64-windows` | `windows-latest` | `x86_64-pc-windows-msvc` | `win_amd64` | |
| `aarch32-linux` | `ubuntu-latest` | `armv7-unknown-linux-gnueabihf` | | Cross-built; ARMv7, hard float; tests run under QEMU |
| `aarch64-linux` | `ubuntu-24.04-arm` | `aarch64-unknown-linux-gnu` | `manylinux_2_28_aarch64` | Native wheels are built in `quay.io/pypa/manylinux_2_28_aarch64` |
| `aarch64-macos` | `macos-latest` | `aarch64-apple-darwin` | `macosx_11_0_arm64` | Built for macOS 11.0 and later; jobs queue (below) |
| `aarch64-windows` | `windows-11-arm` | `aarch64-pc-windows-msvc` | `win_arm64` | |
| `riscv64-linux` | `ubuntu-latest` | `riscv64gc-unknown-linux-gnu` | | Cross-built; tests run under QEMU |

An unknown name, a name listed twice, or an empty `platforms` stops the run in its
`Plan` job. A name in both lists counts as required.

## Cross-built platforms

GitHub has no runners for 32-bit or RISC-V machines, so the four names marked cross-built are built on the
runner of a 64-bit platform of the same OS, with `CARGO_BUILD_TARGET` set to their Rust target by
`actions/cross` (which also installs the C and C++ compilers and, for ARM and RISC-V, the QEMU user-mode
emulator that runs the tests). `cargo build`, `test` and `clippy` need no extra arguments. The
output is in `target/TARGET/PROFILE`; `rust-artifacts` paths under `target/` are read there.

A cross-built platform supports `build-rust` and `test-rust`. It does not support Python, the
C ABI tests, Docker or benchmarks: their jobs leave it out, and naming one
in `python-platforms` or `ffi-platforms` stops the run in its `Plan` job. `platforms` needs at
least one platform that is not cross-built; the first of those is the one jobs that run once use.

Not offered: 32-bit macOS (Rust dropped it), RISC-V 32-bit (Rust has only tier 3 targets, and
no Linux or Windows toolchain exists to link them), and 32-bit ARM on Windows (a tier 3 target
without a prebuilt standard library).

Jobs that run once (`build-rust-docs`, `build-rust-crates`, a pure Python `build-python`,
`build-android`, `test-rust-features`, `test-rust-miri`, `test-go`, `test-swift`, `test-js`,
`test-android`) run on the first name of `platforms` that is not cross-built. Docker jobs run on the
Linux names only.

## The macOS queue

Every job on `macos-latest` joins one concurrency group, `runner-macos-latest`, with
`queue: max`: such jobs run one at a time and wait rather than cancel each other. Other
runners run in parallel as usual. `.docs/design.md` explains why.

## Experimental platforms

A platform in `experimental-platforms` runs with `continue-on-error`, and the name of each of its
jobs ends in ` [experimental]`.

# Platforms

The `platforms` and `experimental-platforms` inputs take these names:

| Name | Runner | Rust target | Python wheel tag | Notes |
|---|---|---|---|---|
| `linux-x86_64` | `ubuntu-latest` | `x86_64-unknown-linux-gnu` | `manylinux_2_28_x86_64` | Native wheels are built in `quay.io/pypa/manylinux_2_28_x86_64` |
| `linux-aarch64` | `ubuntu-24.04-arm` | `aarch64-unknown-linux-gnu` | `manylinux_2_28_aarch64` | Native wheels are built in `quay.io/pypa/manylinux_2_28_aarch64` |
| `macos-x86_64` | `macos-15-intel` | `x86_64-apple-darwin` | `macosx_10_12_x86_64` | Built for macOS 10.12 and later |
| `macos-aarch64` | `macos-latest` | `aarch64-apple-darwin` | `macosx_11_0_arm64` | Built for macOS 11.0 and later; jobs queue (below) |
| `windows-x86_64` | `windows-latest` | `x86_64-pc-windows-msvc` | `win_amd64` | |
| `windows-aarch64` | `windows-11-arm` | `aarch64-pc-windows-msvc` | `win_arm64` | |

An unknown name, a name listed twice, or an empty `platforms` stops the run in its
`Plan` job. A name in both lists counts as required.

Jobs that run once (`test-rust-docs`, `test-go`, `test-swift`, `test-js`, `test-android`,
`build-rust-docs`, `build-android`, a pure Python `build-python`) run on the first name of
`platforms`. Docker jobs run on the Linux names only.

## The macOS queue

Every job on `macos-latest` joins one concurrency group, `runner-macos-latest`, with
`queue: max`: such jobs run one at a time and wait rather than cancel each other. Other
runners run in parallel as usual. `.docs/design.md` explains why.

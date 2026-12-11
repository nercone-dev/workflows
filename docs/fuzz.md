# fuzz.yml

A short [cargo-fuzz](https://github.com/rust-fuzz/cargo-fuzz) run of every target of a
fuzz crate, for a schedule and for manual runs. The job is off until `fuzz-rust` is
`true`. Each target runs in its own job on Linux x86_64 with the nightly toolchain:
`cargo fuzz run <target> -- -max_total_time=<seconds>` in `rust-directory`, starting from
the target's corpus (`corpus/<target>/`) when there is one. A crash fails that target's
job, and the crashing input (`artifacts/<target>/`) is uploaded as the artifact
`fuzz-rust-<target>`.

| Input | Default | |
|---|---|---|
| `fuzz-rust` | `false` | Run the jobs; without it the workflow does nothing |
| `rust-directory` | `fuzz` | The cargo-fuzz crate, a workspace of its own |
| `rust-targets` | every binary target of the crate | Separated by spaces; a name the crate does not declare fails the run |
| `rust-seconds` | `120` | Seconds each target is fuzzed for |
| `lfs` | `false` | Check out Git LFS files |
| `submodules` | `false` | Check out submodules: `true`, or `recursive` for nested ones |
| `apt-packages` | | System packages the crate needs to build |

Call it from a workflow of its own, not from `test.yml`: a fuzz run looks for new inputs,
so it would fail a pull request over a bug the pull request did not bring. Keep the
inputs that once crashed as tests that run with `cargo test`, so they are checked on every
push.

```yaml
# .github/workflows/fuzz.yml
name: Fuzz
on:
  schedule:
    - cron: "17 3 * * 1"
  workflow_dispatch:
    inputs:
      seconds:
        description: Seconds to fuzz each target for
        type: number
        default: 120
permissions:
  contents: read
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
jobs:
  fuzz:
    uses: nercone-dev/workflows/.github/workflows/fuzz.yml@main
    with:
      fuzz-rust: true
      rust-seconds: ${{ inputs.seconds || '120' }}
```
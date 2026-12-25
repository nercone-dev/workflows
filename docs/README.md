# Using the shared workflows

A repository calls the shared workflows from its own `.github/workflows/`, always at `@main`:

| File in the repository | Triggers | Its jobs |
|---|---|---|
| `test.yml` | push to `main`, pull requests, `workflow_dispatch`, `workflow_call` | `build` ([build.yml](build.md)), `test` ([test.yml](test.md)), and any job of its own, such as a conformance suite |
| `release.yml` | a pushed `v*` tag and a published release; for Docker images, pushes to `main` and a schedule | `build` ([build.yml](build.md)), `test` (its own `test.yml`), `release` ([release.yml](release.md)), and, where a release runs the benchmarks, `bench` (its own `bench.yml`) |
| `bench.yml` | `workflow_dispatch`, `workflow_call` (only where there are benchmarks) | `build` ([build.yml](build.md)), `bench` ([bench.yml](bench.md)) |
| `fuzz.yml` | a weekly `schedule` and `workflow_dispatch` (only where there is a cargo-fuzz crate) | `fuzz` ([fuzz.yml](fuzz.md)) |

Only `build.yml` builds. The other workflows work on what it made in the same run, and fail
when it did not make it.

Further pages: [platforms.md](platforms.md), the platform names;
[layout.md](layout.md), the layout the repositories share.

## test.yml

```yaml
name: Test
on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:
  workflow_call:
    inputs:
      prebuilt:
        description: The calling workflow has run the Build, as release.yml does.
        type: boolean
        default: true
permissions:
  contents: read
concurrency:
  # github.workflow is the caller's name under workflow_call; "-test-" keeps the two apart.
  group: ${{ github.workflow }}-test-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
jobs:
  build:
    if: ${{ !inputs.prebuilt }}
    uses: nercone-dev/workflows/.github/workflows/build.yml@main
    with:
      platforms: x86_64-linux aarch64-macos
      build-rust: true
  test:
    needs: build
    if: ${{ !cancelled() && (needs.build.result == 'success' || needs.build.result == 'skipped') }}
    uses: nercone-dev/workflows/.github/workflows/test.yml@main
    with:
      platforms: x86_64-linux aarch64-macos
      test-rust: true
```

A run has one Build. `prebuilt` is only there when another workflow calls this one, and is
then `true` without being passed, so the workflow builds on a push and does not in a release.
The condition of `test` is needed because GitHub skips a job whose needed job was skipped.
`bench.yml` has the same `prebuilt`, `build` and condition.

## release.yml

```yaml
name: Release
on:
  push:
    tags: ["v*"]
  release:
    types: [published]
permissions:
  contents: read
concurrency:
  group: ${{ github.workflow }}-${{ github.event.release.tag_name || github.ref_name }}
  cancel-in-progress: false
jobs:
  build:
    uses: nercone-dev/workflows/.github/workflows/build.yml@main
    with:
      version-files: Cargo.toml
      platforms: x86_64-linux aarch64-macos
      build-rust: true
      rust-artifacts: target/release/tool
      build-rust-crates: true
  test:
    needs: build
    if: needs.build.outputs.skip != 'true'
    uses: ./.github/workflows/test.yml
  release:
    needs: [build, test]
    permissions:
      contents: write
    uses: nercone-dev/workflows/.github/workflows/release.yml@main
    with:
      version: true
      publish-rust: true
      package: true
      package-layout: |
        bin/ rust/tool
        README.md repo/README.md
    secrets:
      CRATES_IO_API_TOKEN: ${{ secrets.CRATES_IO_API_TOKEN }}
  bench:
    needs: release
    uses: ./.github/workflows/bench.yml
```

The Build of a release makes what its tests need, so it repeats the inputs of the one in
`test.yml`, and adds what is released. A repository whose only check is that it builds (Docker
images without tests) leaves out `test`.

### Two triggers for one release

A release runs for a `vX.Y.Z` tag that is pushed **and** for a GitHub release that is
published. Publishing a release in the web interface with a new tag sends both events; the
Build of the run for the push sees the published release, builds nothing and says so in its
output `skip`, and only the other run does the work. A published prerelease is skipped the same
way. `test` needs the condition on `skip`; the jobs after it are skipped with it.

A run can be repeated: jobs check out a tag by its name, so they work on the version commit
once the tag has been moved onto it, and what is published already is left alone.

## Common inputs

`build.yml`, `test.yml` and `bench.yml` take these:

| Input | Default | Meaning |
|---|---|---|
| `platforms` | `x86_64-linux` | Platforms that must pass, separated by spaces ([platforms.md](platforms.md)). Jobs that run once use the first that is not cross-built |
| `experimental-platforms` | | Platforms that run but may fail without failing the workflow |
| `lfs` | `false` | Check out Git LFS files |
| `submodules` | `false` | Check out submodules: `true`, or `recursive` for nested ones |
| `apt-packages` | | System packages for Ubuntu runners |
| `brew-packages` | | System packages for macOS runners |
| `choco-packages` | | System packages for Windows runners (CMake, NASM, Strawberry Perl and LLVM are also put on `PATH`, and `LIBCLANG_PATH` is set for LLVM) |
| `environment-variables` | | Environment variables for every job, one `NAME=value` per line, set after the system packages are installed. The runner's own variables and those that change how programs start (`PATH`, `LD_PRELOAD` and the like) are refused |

Give the Build the same values as the jobs that use it: a build is only valid on the platform
and with the packages it was made with. Lists are separated by spaces (or lines); inputs that
take one entry per line say so.

## Permissions

The shared workflows request no permissions of their own; their jobs get those of the
calling job. Grant in the caller what the enabled jobs need:

| Job | Needs |
|---|---|
| everything | `contents: read` |
| `version`, `package` | `contents: write` |
| `publish-docker` | `packages: write` |
| `test-codeql` | `security-events: write`, also in the job of a `release.yml` that calls `test.yml` |

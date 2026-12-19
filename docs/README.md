# Using the shared workflows

A repository calls the shared workflows from its own `.github/workflows/`:

| File in the repository | Triggers | Calls |
|---|---|---|
| `build.yml` | the same as `test.yml`, as its first job | `build.yml`, then `test.yml` with `build: true` |
| `test.yml` | push to `main`, pull requests, `workflow_dispatch`, `workflow_call` | `test.yml` (and any job of its own, such as a conformance suite) |
| `release.yml` | a pushed `v*` tag and a published release (or, for Docker images, pushes to `main` and a schedule) | its own `test.yml`, then `release.yml` |
| `bench.yml` | `workflow_dispatch` (only where there are benchmarks) | `bench.yml` |
| `fuzz.yml` | a weekly `schedule` and `workflow_dispatch` (only where there is a cargo-fuzz crate) | `fuzz.yml` |

Always call `@main`:

```yaml
jobs:
  test:
    uses: nercone-dev/workflows/.github/workflows/test.yml@main
    with:
      test-rust: true
```

The pages:

- [platforms.md](platforms.md): the platform names the `platforms` inputs take.
- [build.md](build.md): `build.yml`, and which artifacts it makes.
- [test.md](test.md): `test.yml`.
- [release.md](release.md): `release.yml`, the secrets, and how a release runs.
- [bench.md](bench.md): `bench.yml`.
- [fuzz.md](fuzz.md): `fuzz.yml`.
- [layout.md](layout.md): the layout the repositories share.

## Common inputs

Every workflow takes these:

| Input | Default | Meaning |
|---|---|---|
| `platforms` | `linux-x86_64` | Platforms that must pass, separated by spaces ([platforms.md](platforms.md)). Jobs that run once use the first. |
| `experimental-platforms` | | Platforms that run but may fail without failing the workflow |
| `build` | `false` | `test.yml`, `release.yml` and `bench.yml` only: the run has a Build ([build.md](build.md)); unpack its artifacts instead of preparing them |
| `lfs` | `false` | Check out Git LFS files |
| `submodules` | `false` | Check out submodules: `true`, or `recursive` for nested ones |
| `apt-packages` | | System packages for Ubuntu runners |
| `brew-packages` | | System packages for macOS runners |
| `choco-packages` | | System packages for Windows runners (CMake, NASM, Strawberry Perl and LLVM are also put on `PATH`, and `LIBCLANG_PATH` is set for LLVM) |
| `environment-variables` | | Environment variables for every job, one `NAME=value` per line, set after the system packages are installed: build settings such as a compiler's target list. The runner's own variables and those that change how programs start (`PATH`, `LD_PRELOAD` and the like) are refused |

`release.yml` also takes `dnf-packages`, for the manylinux containers `build-python`
builds native wheels in.

Lists are separated by spaces (or lines); inputs that take one entry per line say so.

## Permissions

The shared workflows request no permissions of their own; their jobs get those of the
calling job. Grant in the caller what the enabled jobs need:

| Job | Needs |
|---|---|
| everything | `contents: read` |
| `version`, `package` | `contents: write` |
| `build-docker`, `publish-docker` | `packages: write` |

## Release triggers

A release runs for a `vX.Y.Z` tag that is pushed **and** for a GitHub release that is
published; the caller lists both triggers:

```yaml
on:
  push:
    tags: ["v*"]
  release:
    types: [published]
```

Publishing a release in the web interface with a new tag sends both events; the run for
the push sees the published release and does nothing, so only one run does the work.
A published prerelease is skipped. The caller asks `actions/release` first, in a `plan`
job before its tests, so a run that is not needed does not run them; see
[release.md](release.md).

The `version` job moves the tag onto the commit that writes the version. Jobs check out a
tag by its name, so a second run for the same release, or a re-run, works on the tag as it
is now: the version commit, which needs no further change.

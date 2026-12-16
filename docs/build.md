# build.yml

Prepares, once per run, what the jobs of [test.yml](test.md), [release.yml](release.md) and
[bench.yml](bench.md) would otherwise each prepare for themselves, and uploads it as
artifacts. Those jobs unpack the artifact instead of building again, when they are told
that the run has a Build (`build: true`).

What is prepared is the environment, not the product:

| Artifact | Made by | Contents | Used by |
|---|---|---|---|
| `build-rust-PLATFORM-PROFILE` | `build-rust` | The Cargo target directory and the downloaded crates built with that profile. The first of `rust-profiles` (the tests') has everything, tests and `cargo clippy` included; the others (the release's) only what a release builds |
| `build-rust-PLATFORM-sets` | `build-rust` | What the feature sets build and lint, on the first platform only |
| `build-rust-PLATFORM-docs` | `build-rust` | What `cargo doc` builds, on the first platform only (`rust-docs`) | `test-rust`, `test-rust-features`, `test-rust-docs`, `test-ffi`, `test-python` (`python-native`), `build-rust`, `build-rust-docs`, `build-python` (native), `publish-rust`, `bench-rust` |
| `build-python-VERSION[-opensslLINE]-PLATFORM` | `build-python` | Python, uv's cache and the project's `.venv` | `test-python`, `bench-python` |
| `build-android` | `build-android` | The target directory of the Android crates, Gradle's caches and the build output of the modules | `test-android`, `build-android` |

A job unpacks only the artifact it needs: the tests the one of their profile, `test-rust-features` the
`sets` one, `test-rust-docs` the `docs` one, a release build the one of its profile. The artifacts of a
platform overlay one another in the same target directory.

Artifacts are kept for a day, which is enough for the run and its re-runs. A job that does
not find its artifact (the Build was not run, failed on an experimental platform, or a
re-run came after the artifact expired) prepares for itself exactly as it did before; the
download step then logs a notice. Docker images are not prepared: `build-docker` and
`test-docker` already share their layers through the GitHub Actions cache of buildx.

## Using it

Every caller's `test.yml` starts with the Build and tells the tests to use it: Build, Test and
Release are separate stages, and what the first prepares the others use.
The Build makes the tests faster; it does not gate them (`if: ${{ !cancelled() }}` on the test job),
so a Build that fails or waits for a scarce runner does not stop them from preparing for themselves. The inputs
that say what is built are the same ones the tests and the release take.

```yaml
jobs:
  build:
    uses: nercone-dev/workflows/.github/workflows/build.yml@main
    with:
      platforms: linux-x86_64 macos-aarch64
      build-rust: true
      # The tests' profile first; the release's only in a run for a release.
      rust-profiles: ${{ (github.ref_type == 'tag' || github.event_name == 'release') && 'dev release' || 'dev' }}
  test:
    needs: build
    if: ${{ !cancelled() }}
    uses: nercone-dev/workflows/.github/workflows/test.yml@main
    with:
      platforms: linux-x86_64 macos-aarch64
      build: true
      test-rust: true
```

The caller's `release.yml` calls its `test.yml`, so the Build of that run is the one the
release uses: give `release.yml` `build: true` too. A release run that has no Build
(`release.yml` called alone, say for Docker images on a schedule) just prepares for itself.

Leave macOS platforms out of the Build's `platforms`: GitHub's macOS runners are scarce, and a Build
that waits for one delays everything after it. Their jobs find no artifact and prepare for themselves.

Run the Build with the same `platforms`, `apt-packages` and the like as the jobs that use
it: an environment is only valid on the runner and with the system packages it was made with.

## Inputs

The common inputs ([README.md](README.md#common-inputs)) work as in the other workflows.

| Input | Default | |
|---|---|---|
| `build-rust` | `false` | Build on every platform, in `rust-directory` |
| `rust-profiles` | `dev` | Cargo profiles, separated by spaces; each is a job of its own, and they run side by side. The first is the tests' profile (`rust-profile` of `test.yml`), the others the release's (`rust-profile` of `release.yml`, usually `release`) |
| `rust-features` | `--all-features` | Given to every cargo command |
| `rust-feature-sets` | | As in `test.yml`; built on the first platform with the first profile, so `test-rust-features` finds them built |
| `rust-clippy` | `true` | Also `cargo clippy`, which makes artifacts of its own |
| `rust-clippy-args` | `-D warnings` | After `--` |
| `rust-docs` | `false` | Also `cargo doc` on the first platform |
| `build-python` | `false` | One environment per platform, Python version and OpenSSL version |
| `python-directory`, `python-versions`, `python-platforms` | as in `test.yml` | |
| `openssl-versions`, `openssl-repository`, `openssl-variable` | as in `test.yml` | |
| `build-android` | `false` | Needs `android-ndk` |
| `android-ndk`, `android-java`, `android-rust-targets` | as in `test.yml` | |
| `android-build-tasks` | `:app:assembleDebug :app:assembleRelease --stacktrace` | Gradle tasks that build what the tests and the release use |
| `android-rust-directory` | `.` | The Cargo workspace the Android build compiles |

## What is not prepared

- **Miri** (`test-rust-miri`) uses the nightly toolchain, which builds everything again.
- **Every feature alone** (`rust-each-feature`) compiles different units per feature and is
  split into partitions that run side by side; one job making all of them would take longer
  than they do. The feature *sets* are prepared.
- **Tools** such as cargo-hack and cargo-deny are installed from prebuilt binaries in a few
  seconds, about as long as unpacking them would take.
- Go, Swift and JavaScript jobs have no build environment of size.
- **macOS and manylinux in `release.yml`.** `build-rust` and `build-python` on macOS set
  `MACOSX_DEPLOYMENT_TARGET`, which Cargo's fingerprints do not include, and the manylinux
  container of `build-python` has other paths; they prepare for themselves.
- **The workspace itself.** A version commit of a release changes the version of the
  workspace crates, so they are built again; the dependencies, which are most of the time,
  are not.

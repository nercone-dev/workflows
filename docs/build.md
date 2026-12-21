# build.yml

The Build of a run. It builds, once and for every platform and architecture the later jobs use, what
the jobs of [test.yml](test.md), [release.yml](release.md) and [bench.yml](bench.md) would otherwise each build
for themselves, and uploads it as artifacts. Those jobs presuppose it: they unpack the artifact, and fail
when there is none. The caller has the Build as a job of its own workflow, and every job after it needs it.

What is prepared is the environment, not the product:

| Artifact | Made by | Contents | Used by |
|---|---|---|---|
| `build-rust-PLATFORM-PROFILE` | `build-rust` | The Cargo target directory and the downloaded crates built with that profile. The first of `rust-profiles` (the tests') has everything, tests and `cargo clippy` included; the others (the release's) only what a release builds |
| `build-rust-PLATFORM-sets` | `build-rust` | What the feature sets build and lint, on the first platform only |
| `build-rust-PLATFORM-wheel` | `build-rust` (`rust-wheels`) | What `cargo build --lib` makes in the manylinux container of a Linux platform, with the first profile | `build-python` of `release.yml` (native library, Linux) |
| `build-rust-PLATFORM-docs` | `build-rust` | What `cargo doc` builds, on the first platform only (`rust-docs`) | `test-rust`, `test-rust-features`, `test-rust-docs`, `test-ffi`, `test-python` (`python-native`), `build-rust`, `build-rust-docs`, `build-python` (native), `publish-rust`, `bench-rust` |
| `build-python-VERSION[-opensslLINE]-PLATFORM` | `build-python` | Python, uv's cache and the project's `.venv` | `test-python`, `bench-python` |
| `build-android` | `build-android` | The target directory of the Android crates, Gradle's caches and the build output of the modules | `test-android`, `build-android` |

A job unpacks only the artifact it needs: the tests the one of their profile, `test-rust-features` the
`sets` one, `test-rust-docs` the `docs` one, a release build the one of its profile. The artifacts of a
platform overlay one another in the same target directory.

Artifacts are kept for a day, which is enough for the run and its re-runs; re-run the whole workflow, the
Build included, after that. A job that does not find its artifact (the Build failed, or did not build
that platform) fails and names it. A platform that is listed in `experimental-platforms` may fail in the
Build, and its later jobs then fail too, which they may as experimental ones.

Docker images are not prepared: `build-docker` and `test-docker` already share their layers through the
GitHub Actions cache of buildx.

## Using it

The caller's `test.yml` and `release.yml` each start with a job `build` that calls `build.yml`, directly
in the workflow, and every other job of them needs it. A Build that fails fails what needs it: the jobs
after it do not prepare for themselves, there is one way to prepare them. Say in `platforms` and
`experimental-platforms` every platform any later job runs on, Windows benchmarks included, and give it
the same `apt-packages`, `python-versions` and the like as those jobs, since an environment is only
valid on the runner and with the system packages it was made with.

```yaml
# test.yml
jobs:
  build:
    uses: nercone-dev/workflows/.github/workflows/build.yml@main
    with:
      platforms: linux-x86_64 linux-aarch64 macos-x86_64 macos-aarch64
      build-rust: true
      rust-profiles: ${{ inputs.profile || 'dev' }}
  test:
    needs: build
    uses: nercone-dev/workflows/.github/workflows/test.yml@main
    with:
      platforms: linux-x86_64 linux-aarch64 macos-x86_64 macos-aarch64
      test-rust: true
      rust-profile: ${{ inputs.profile || 'dev' }}
```

The caller's `release.yml` has the Build too, and calls its own `test.yml` in the release profile; that
`test.yml` has an input (`build`, default `true`) that turns its own `build` job off, because the
release's Build is the one that serves both:

```yaml
# release.yml
jobs:
  plan: ...
  build:
    needs: plan
    if: needs.plan.outputs.skip != 'true'
    uses: nercone-dev/workflows/.github/workflows/build.yml@main
    with:
      platforms: linux-x86_64 linux-aarch64 macos-x86_64 macos-aarch64
      experimental-platforms: windows-x86_64 windows-aarch64   # the benchmarks'
      build-rust: true
      rust-profiles: release     # the tests' profile of this run, and the release's
      rust-wheels: true          # when the release builds wheels that carry a native library
  test:
    needs: build
    uses: ./.github/workflows/test.yml
    with:
      profile: release
      build: false
  release:
    needs: test
    uses: nercone-dev/workflows/.github/workflows/release.yml@main
```

The jobs unpack by artifact name, `build-rust-PLATFORM-PROFILE` and so on, so the Build must have
built the platforms and the profile they ask for: the release's `rust-profile` is the profile of the
Build's first `rust-profiles`.

A macOS platform is built with `MACOSX_DEPLOYMENT_TARGET` from [platforms.md](platforms.md) in every unit,
and the jobs that unpack it set the same: Cargo's fingerprints do not include it.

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
| `rust-wheels` | `false` | Also `cargo build --lib` in the manylinux container of every Linux platform, with the first profile; `dnf-packages` installs what it needs there |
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
- **`ffi-directory`** of `test-ffi`, a Cargo workspace other than `rust-directory`, which the Build does not build; the job
  prepares it with Swatinem's rust-cache.
- **The workspace itself.** A version commit of a release changes the version of the
  workspace crates, so they are built again; the dependencies, which are most of the time,
  are not.

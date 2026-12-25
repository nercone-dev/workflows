# build.yml

Builds everything a run needs, once per platform: what [test.yml](test.md) and
[bench.yml](bench.md) work on, and what [release.yml](release.md) publishes. The caller calls it
as the first job of its own workflow, and every job that uses the result needs it
([README.md](README.md)).

| Output | |
|---|---|
| `skip` | `true` when the run has nothing to do: another run handles the release, or it is a prerelease. Nothing is built then |
| `tag`, `version` | The tag of the release (`v1.2.3`) and its version (`1.2.3`); empty when the run is not for a release |

## The artifacts

| Artifact | Made by | Contents | Used by |
|---|---|---|---|
| `release-version` | `version-files` | The version, the files it was written into, and the commit they come from | every job that checks out the sources |
| `build-rust-PLATFORM` | `build-rust` | The Cargo target directory and the downloaded crates | `test-rust`, `test-rust-features`, `test-ffi`, `test-python`, `bench-rust` |
| `rust-PLATFORM` | `build-rust` with `rust-artifacts` | The files that are released | `package` |
| `rustdoc` | `build-rust-docs` | The documentation | `package` |
| `python-any`, `python-PLATFORM` | `build-python` | The sdist and wheel, or the wheel of a platform | `test-python`, `publish-python`, `package` |
| `build-android` | `build-android` | The target directory, Gradle's caches and the output of the modules | `test-android` |
| `android-unsigned` | `build-android` | The release APK, unsigned | `sign-android` |
| `docker+IMAGE+ARCH` | `build-docker` | The image, as an OCI archive | `publish-docker` |

`build-*` and the images are kept for a day, the other files for a week, and `release-version`
as long as the repository keeps artifacts. To re-run a run later than that, re-run all of its
jobs, not only the failed ones.

## The version

In a run for a release, the Build writes the version of the tag into `version-files` before
anything is built, so what is tested and released carries it. Every later job of the run gets
the same files. Nothing is committed: `version` of [release.yml](release.md) does that once the
tests have passed. The tag must be `vMAJOR.MINOR.PATCH`.

| File | What is written |
|---|---|
| `pyproject.toml` | `version` of `[project]`; `uv lock` when `uv.lock` is beside it |
| `Cargo.toml` | `version` of `[workspace.package]`, or else of `[package]`, and the `version` of the path dependencies in `[workspace.dependencies]` and in the dependency tables of the file (name each member's `Cargo.toml` too when it has its own); `cargo update --workspace`, once every file is written |
| `package.json` | `npm pkg set version=`; the lock file when there is one |
| `build.gradle.kts` | `versionName`, and `versionCode` = `MAJOR * 10000 + MINOR * 100 + PATCH` |

A file without the field, or of another kind, fails the job.

## Inputs

Besides the [common inputs](README.md#common-inputs):

| Input | Default | |
|---|---|---|
| `version-files` | | See above. Set it in the caller's `release.yml` only |
| `release-platforms` | all of them | The platforms `rust-artifacts` and native wheels are made for, when they are fewer than the tested ones |
| `dnf-packages` | | System packages for the manylinux containers |

### build-rust

On every platform, `cargo build --workspace --all-targets --locked --profile <rust-profile>
<rust-features>`, which is what the tests run. With `rust-artifacts`, then also
`cargo build --locked <rust-build-args>`, whose files are released.

| Input | Default | |
|---|---|---|
| `rust-directory` | `.` | The Cargo workspace or package. `Cargo.lock` must be committed |
| `rust-profile` | `dev` | The profile of the tests: the same as `rust-profile` of `test.yml`, and `release` for `bench.yml` |
| `rust-features` | `--all-features` | |
| `rust-build-args` | `--release --all-features` | All the arguments of the release's build, such as `--release -p tool` |
| `rust-artifacts` | | The files to release, as bash globs (below) relative to `rust-directory`; each must match. `target/release/libsoyokaze.@(so\|dylib)` matches the shared library of either OS. On a cross-built platform a path under `target/` is read as under `target/TARGET/` |
| `rust-targets` | | Further targets of the release's build, one `PLATFORM TARGET` per line (`x86_64-linux x86_64-unknown-linux-musl`), into `target/TARGET/PROFILE` |

### build-rust-docs

`cargo doc --workspace --no-deps --locked <rust-features>` with `RUSTDOCFLAGS=-D warnings`, on the
first platform: a broken intra-doc link fails the Build.

### build-rust-crates

`cargo publish --dry-run <rust-features> <rust-publish-args>` on the first platform: packages the
crates and builds them from the packages, so that a file missing from a package is found before
anything is published. Required by `publish-rust`, which only uploads.

### build-python

A pure Python package is built once with `uv build` (sdist and wheel), with `python-version`
(default `3.14`). With `python-native-library`, a wheel is built per platform instead: the library
is compiled with `rust-build-args`, copied into the package, and the wheel is tagged for the
platform ([platforms.md](platforms.md)). A Linux library is compiled in a manylinux container, for
which `dnf-packages` lists the system packages; the others come from `build-rust`, which must be on.

| Input | Default | |
|---|---|---|
| `python-directory` | `.` | The directory of `pyproject.toml` |
| `python-native-library` | | A bash glob relative to `rust-directory` |
| `python-native-destination` | | Where in `python-directory` the library goes, for example `src/soyokaze` |

### build-android

Gradle `android-build-tasks` (default `:app:assembleDebug :app:assembleRelease --stacktrace`) on
the first platform, and keeps `android-apk` (default `app/build/outputs/apk/release/*.apk`, exactly
one file).

| Input | Default | |
|---|---|---|
| `android-ndk` | | The NDK version; required |
| `android-java` | `21` | |
| `android-rust-targets` | `aarch64-linux-android armv7-linux-androideabi x86_64-linux-android` | |
| `android-rust-directory` | `.` | The Cargo workspace the application compiles |

### build-docker

Builds every image of `docker-images` (one `TARGET IMAGE` per line: the Dockerfile stage, then the
image name) on every Linux platform. Nothing is pushed, so it needs no permission and runs for
pull requests too. `docker-build-args` has one `KEY=VALUE` per line. With `docker-debian-suite` (for
example `trixie`), the state of that suite's archive and its security updates is passed as
`TRIXIE_PACKAGES_VERSION` (the suite's name in capitals), so a scheduled build picks up Debian's
updates instead of reusing the cache.

## Globs

Every glob input of the shared workflows is a bash glob with `extglob` (`@(so|dylib)`), but
without `globstar`: macOS runners have bash 3.2, which does not support it, so `**` matches like
`*`, within one directory. Name each directory level instead.

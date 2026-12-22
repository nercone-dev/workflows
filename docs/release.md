# release.yml

Writes the version into the sources, builds, packages and publishes. The caller runs its
tests first:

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
  plan:
    runs-on: ubuntu-latest
    outputs:
      skip: ${{ steps.release.outputs.skip }}
    steps:
      - id: release
        uses: nercone-dev/workflows/actions/release@main
  test:
    needs: plan
    if: needs.plan.outputs.skip != 'true'
    uses: ./.github/workflows/test.yml
  release:
    needs: test
    permissions:
      contents: write
    uses: nercone-dev/workflows/.github/workflows/release.yml@main
    with:
      version: true
      version-files: pyproject.toml
      build-python: true
      package: true
      release-files: python/*
      publish-python: true
    secrets:
      PYPI_API_TOKEN: ${{ secrets.PYPI_API_TOKEN }}
```

`plan.yml` is the same job as a shared workflow (`uses: nercone-dev/workflows/.github/workflows/plan.yml@main`; outputs `skip`, `tag`, `version`), for a caller that does not want to write it.

The `plan` job of the caller decides before the tests whether this run is needed (see
[README.md](README.md#release-triggers)): a run that another run handles, or a published
prerelease, skips the tests and the release.

The jobs of `release.yml` run in this order; a job whose input is `false` is skipped, and a failure stops
everything after it:

1. `version`
2. `build-rust`, `build-rust-docs`, `build-python`, `build-android`, `build-docker`
3. `publish-rust`, `publish-python`, `publish-docker`
4. `package`
5. `bench`

The registries come before the GitHub release: a release that could not be published to
crates.io or PyPI (a missing token, say) stops before anything is attached on GitHub.

`version`, `package`, `publish-rust`, `publish-python` and `build-android` need a run
for a release (a `vX.Y.Z` tag or a published release); the others also run for a push or
a schedule, as Docker images do.

## Secrets

Pass the secrets the enabled jobs use; the names are the same in every repository.

| Secret | Used by |
|---|---|
| `CRATES_IO_API_TOKEN` | `publish-rust` (a crates.io API token with the publish-update scope) |
| `PYPI_API_TOKEN` | `publish-python` (a PyPI API token, best scoped to the project) |
| `ANDROID_KEYSTORE_BASE64` | `build-android`: the keystore, base64 |
| `ANDROID_KEYSTORE_PASSWORD` | `build-android` |
| `ANDROID_KEY_PASSWORD` | `build-android` |

The key alias of the keystore is not a secret: set it as the repository (or organization)
variable `ANDROID_KEY_ALIAS`, used by `build-android`, and do not pass it in `secrets`.

PyPI's trusted publishing does not support publishing from a reusable workflow, so the
registries are published to with API tokens (crates.io too, so that both work the same
way). Docker images are pushed with the run's own token.

## version

Validates the tag (`vMAJOR.MINOR.PATCH`), writes `MAJOR.MINOR.PATCH` into every file of
`version-files`, commits "Release vX.Y.Z" to the default branch when anything changed, and
moves the tag onto that commit. Everything after it builds that commit.

| File | What is written |
|---|---|
| `pyproject.toml` | `version` of `[project]`; `uv lock` when `uv.lock` is beside it |
| `Cargo.toml` | `version` of `[workspace.package]`, or else of `[package]`, and the `version` of the path dependencies in `[workspace.dependencies]` and in the dependency tables of the file (name each member's `Cargo.toml` in `version-files` too); `cargo update --workspace`, once every file is written |
| `package.json` | `npm pkg set version=`; the lock file when there is one |
| `build.gradle.kts` | `versionName`, and `versionCode` = `MAJOR * 10000 + MINOR * 100 + PATCH` |

A file without the field, or of another kind, fails the job. The tag must point at the
tip of the default branch: the push of the version commit is a fast-forward or it fails,
since a release from an older commit would drop what came after it.

## build-rust

`cargo build --locked --profile <rust-profile> <rust-features> <rust-build-args>` on
every platform, in `rust-directory`, then keeps the files of `rust-artifacts`.

| Input | Default | |
|---|---|---|
| `rust-directory` | `.` | |
| `rust-profile` | `release` | |
| `rust-features` | `--all-features` | |
| `rust-build-args` | | For example `--lib` |
| `rust-targets` | | Further targets, one `PLATFORM TARGET` per line (`x86_64-linux x86_64-unknown-linux-musl`): built on that platform's runner after the native build, with the same arguments, into `target/TARGET/PROFILE`. A line for a platform that is not built fails the job. Put what the target needs in `apt-packages` and the like; `rust-artifacts` names the files |
| `rust-artifacts` | | bash globs (extglob) relative to `rust-directory`; each must match a file. `target/release/libsoyokaze.@(so\|dylib)` matches the shared library of either OS |

## build-rust-docs

`cargo doc --workspace --no-deps --locked`, packaged as `NAME-VERSION-rustdoc` archives
by `package`.

## build-python

A pure Python package is built once with `uv build` (sdist and wheel). With
`python-native-library`, a wheel is built per platform instead: the Rust library is built,
copied into the package, and the wheel is retagged for the platform
([platforms.md](platforms.md)); Linux wheels are built in manylinux containers, which need
their system packages in `dnf-packages`.

| Input | Default | |
|---|---|---|
| `python-directory` | `.` | |
| `python-native-library` | | A bash glob relative to `rust-directory` |
| `python-native-destination` | | Where in `python-directory` the library goes, for example `src/soyokaze` |

## build-android

Gradle `android-build-tasks` (default `:app:assembleRelease --stacktrace`), then signs
`android-apk` (default `app/build/outputs/apk/release/*.apk`, exactly one file) with the
`ANDROID_*` secrets into `NAME-vX.Y.Z.apk`. Without `ANDROID_KEYSTORE_BASE64` the job
fails, unless `android-unsigned` is `true`: then the APK is released unsigned, with a
warning. Needs `android-ndk`; `android-java` and
`android-rust-targets` are as in `test-android`.

## build-docker and publish-docker

`build-docker` builds every image of `docker-images` (one `TARGET IMAGE` per line) for
every Linux platform and pushes it by digest to `docker-registry` (default
`ghcr.io/OWNER`). `publish-docker` joins the platforms into one image tagged `latest`,
`sha-COMMIT` (12 characters) and, for a release, `MAJOR.MINOR.PATCH`.

`docker-build-args` has one `KEY=VALUE` per line. With `docker-debian-suite` (for example
`trixie`), the state of that suite's archive and its security updates is passed as
`TRIXIE_PACKAGES_VERSION` (the suite's name in capitals), so a scheduled build picks up
Debian's updates instead of reusing the cache.

## package

Assembles the release files and attaches them, with `SHA256SUMS`, to the GitHub release
of the tag, which is created (with generated notes) when it does not exist.

The builds are downloaded into a staging directory:

| Path | Contents |
|---|---|
| `rust/` | the `rust-artifacts` of a platform |
| `python/` | the wheels of a platform, or the sdist and wheel of a pure package |
| `rustdoc/` | the documentation |
| `android/` | the APK |
| `repo/` | the commit being released |

`package-layout` describes the archives, one entry per line: a destination, then one or
more sources (bash globs in the staging directory). A destination ending in `/` is a
directory that receives every match; any other is a file name, and its sources must match
exactly one file. Every source must match something, unless it is written `?SOURCE`: then it may
match nothing, and a line that matched nothing at all is left out (for what some platforms do not
build, such as `wheel/ ?python/*.whl` on a cross-built platform).

```yaml
package-layout: |
  lib/ rust/libsoyokaze.@(so|dylib)
  lib/ rust/libsoyokaze.a
  include/ repo/include/soyokaze.h
  wheel/ python/*.whl
  README.md repo/README.md
  LICENSE.md repo/LICENSE
```

When something is built per platform (`build-rust`, or `build-python` with a native
library), there is one archive per platform, `NAME-VERSION-ARCH-OS`, whose `rust/` and
`python/` are that platform's; otherwise there is one, `NAME-VERSION`. Each is written in
every format of `package-formats` (default `tar.gz tar.xz zip 7z`). `NAME` is `name`, or
the repository's name.

`release-files` are attached as they are, as globs in the staging directory, where
`python/` has the Python files of every platform: `python/*` for a Python package,
`android/*.apk` for an application. Every pattern must match something.

Every glob input of this workflow is a bash glob with `extglob` (`@(so|dylib)`), but
without `globstar`: macOS runners have bash 3.2, which does not support it, so `**`
matches like `*`, within one directory. Name each directory level instead.

A second run for the same release replaces the files it attaches.

## publish-rust and publish-python

`cargo publish --locked <rust-features> <rust-publish-args>` in `rust-directory` (`rust-publish-args: --workspace` publishes every member, dependencies first; the path dependencies between them need a `version`), and
`uv publish` of every `build-python` file. A version that is already on crates.io, or a
file already on PyPI, is skipped, so a second run for the same release does no harm.

## bench

Calls [bench.yml](bench.md) with the commit of the release: `bench-rust`,
`bench-python`, `bench-platforms` (default `platforms`),
`bench-experimental-platforms` (default none), `bench-args`, `bench-env`, `bench-script`,
`bench-timeout`, `python-versions` and `python-bench-command` are passed through.

# test.yml

Every check a repository runs on its pushes and pull requests, and before a release.
Besides the [common inputs](README.md#common-inputs), each job has its switch and its
settings. A job skips itself when the run is for a release that another run handles
([README.md](README.md#release-triggers)).

## test-rust

On every platform, in `rust-directory`: `cargo fmt --all --check`, then
`cargo clippy --workspace --all-targets --locked -- <rust-clippy-args>`, then
`cargo test --workspace --locked`, all with `--profile <rust-profile>` and
`<rust-features>`. `Cargo.lock` must be committed.

| Input | Default | |
|---|---|---|
| `rust-directory` | `.` | The Cargo workspace or package |
| `rust-profile` | `dev` | `release` from a release gate tests what is shipped (the Build prepares it: `rust-profiles` of [build.md](build.md)) |
| `rust-features` | `--all-features` | Given to every cargo command of every Rust job |
| `rust-fmt` | `true` | `false` skips `cargo fmt` |
| `rust-clippy` | `true` | `false` skips `cargo clippy` |
| `rust-clippy-args` | `-D warnings` | After `--` |
| `rust-include-ignored` | `false` | `true` also runs the tests marked `#[ignore]` (`cargo test -- --include-ignored`), for a project that uses `#[ignore]` only for tests that need a tool such as a C compiler, and has it installed (`apt-packages` and its siblings) |
| `rust-msrv` | `true` | `false` skips the MSRV check below |
| `rust-msrv-args` | `--workspace --all-targets --locked --all-features` | Arguments of the MSRV check |
| `rust-no-std-targets` | | Targets of the `no_std` check below; empty skips it |
| `rust-no-std-builds` | | One set of `cargo build` arguments per line, required with the targets |
| `rust-target-checks` | | Cross-target checks below, one per line; empty skips them |

Two more checks run once, on the first platform, because they do not depend on it:

- **MSRV**: `cargo hack check --rust-version <rust-msrv-args>` with
  `--profile <rust-profile>`. [cargo-hack](https://github.com/taiki-e/cargo-hack) builds
  each package with the toolchain of its own `rust-version` in `Cargo.toml`, so the
  version is declared in one place and the check cannot disagree with it. Packages need
  `rust-version`; set `rust-msrv` to `false` for a project that declares none. `rust-features`
  is not used: list the packages and features to check in `rust-msrv-args`.
- **no_std**: for every target of `rust-no-std-targets` (bare-metal ones such as
  `thumbv7em-none-eabihf`) and every line of `rust-no-std-builds`,
  `cargo build --locked --target <target> <line>`. It fails when a dependency needs the
  standard library.

**Cross-target checks** run on every platform, after the tests: for each line of
`rust-target-checks` whose first word is the job's platform,
`cargo clippy --locked --profile <rust-profile> --target <target> <arguments> -- <rust-clippy-args>`.
A line is `<platform> <target> <arguments>`, such as
`macos-aarch64 aarch64-apple-ios-sim -p app` or `linux-x86_64 aarch64-linux-android -p app`.
They check code that only compiles for other targets (mobile, another operating system)
with the runner that has its SDK. A line naming a platform that is not in `platforms`
fails the job.

## test-rust-features

On the first platform, in `rust-directory`. With `rust-feature-sets`, once for every
line, one after another: `cargo check --workspace --lib --locked`, then (unless `rust-clippy`
is `false`) `cargo clippy --workspace --all-targets --locked -- <rust-clippy-args>`, then
`cargo test --workspace --locked`, each with `--profile <rust-profile>` and the line's
arguments instead of `rust-features`.

`test-rust` builds with one set of features (by default all of them), where a `#[cfg]`
that is wrong for a smaller build never shows. The library is checked alone first
because dev-dependencies are unified into every test build and can turn on a feature of
a dependency that the library forgot to ask for. Targets that need features a set
leaves out should declare `required-features` in `Cargo.toml`, so they are skipped
rather than failing.

With `rust-each-feature`, every feature of every package is also built on its own:
`cargo hack check --workspace --lib --locked --each-feature`, with
`--profile <rust-profile>` and warnings denied. It finds a feature that compiles only
together with another one (a missing dependency in `Cargo.toml`, or an import used only
under another feature). `rust-feature-partitions` splits the single features into that
many parallel jobs (`--partition`), which is worth it for many features or a slow native
dependency; the feature sets run in the first of them.

| Input | Default | |
|---|---|---|
| `rust-feature-sets` | | One set of feature arguments per line; blank lines are ignored. Required unless `rust-each-feature` is `true` |
| `rust-each-feature` | `false` | Also build every feature alone |
| `rust-feature-partitions` | `1` | The number of parallel jobs |

```yaml
      test-rust-features: true
      rust-feature-sets: |
        --no-default-features
        --no-default-features --features tls
        --no-default-features --features full
```

## test-rust-miri

On the first platform, in `rust-directory`, on the nightly toolchain with Miri:
`cargo miri test <rust-miri-args>`. Miri reports undefined behaviour in `unsafe` code, so
list the tests that exercise it; Miri is slow, and tests that call into C or the operating
system do not run under it.

| Input | Default | |
|---|---|---|
| `rust-miri-args` | `--workspace --locked --all-features` | Arguments of `cargo miri test` |

## test-rust-docs

`cargo doc --workspace --no-deps --locked` with `RUSTDOCFLAGS=-D warnings`, on the first
platform: a broken intra-doc link fails.

## test-ffi

For a library with a C ABI, whatever it is written in. On `ffi-platforms` (Linux and
macOS; every platform when empty), relative to `ffi-directory` (`rust-directory` when
empty):

1. On the first platform: `ffi-header-command`, run with bash, which must fail when the C
   headers differ from the source they are generated from (such as `cbindgen --verify`,
   or a script's `--check`). Empty skips it.
2. Builds the library: `ffi-build-command` with bash, or for a Rust library
   `cargo build --lib` with `--profile <rust-profile>` and `<rust-features>`.
3. Compiles each C source of `ffi-sources` with `cc -std=c11 -Wall -Wextra`, runs it
   against the shared library, and again against the static library. Empty `ffi-sources`
   skips steps 2 and 3, for a project that only checks its headers.

For a Rust library the static link uses the native libraries rustc reports
(`--print native-static-libs`); none reported is an error, since the link would fail
obscurely. A library built by `ffi-build-command` gets `ffi-static-libs` as linker
arguments, if it needs any.

| Input | Default | |
|---|---|---|
| `ffi-platforms` | every platform | A subset of `platforms`; Windows is not supported |
| `ffi-directory` | `rust-directory` | The directory the paths below are relative to |
| `ffi-header-command` | | See above |
| `ffi-library` | | The library name, `soyokaze` for `libsoyokaze` (required with `ffi-sources`) |
| `ffi-sources` | `tests/ffi.c` | Each source is its own program |
| `ffi-include` | `include` | The header directory |
| `ffi-build-command` | | Builds the library; empty builds the Rust library |
| `ffi-library-directory` | Cargo's target directory | Where `lib<name>.so`, `.dylib` and `.a` are (required with `ffi-build-command`) |
| `ffi-static-libs` | | Linker arguments of the static link |

## test-python

On every platform and Python version (and OpenSSL version, when given), in
`python-directory`: `uv lock --check` when `uv.lock` exists, `uv build`, then
`python-test-command`.

| Input | Default | |
|---|---|---|
| `python-directory` | `.` | The directory of `pyproject.toml` |
| `python-versions` | `3.14` | Separated by spaces |
| `python-build` | `true` | `false` for a project that is not a package |
| `python-build-version` | the version under test | The Python `uv build` runs with, for a pure-Python package whose build backend does not run on every version under test; the tests still run on each version |
| `python-platforms` | every platform | Platforms the Python tests run on, a subset of `platforms` |
| `python-native` | `false` | Build the Rust library first, for a package that loads it |
| `python-native-command` | | Run in `rust-directory` with bash instead of `cargo build --lib`, for another profile, package or feature set |
| `python-test-command` | `uv run pytest` | Run with bash in `python-directory`; `PYTHON_VERSION` is the version under test, `RUNNER_OS` the platform; empty runs no tests |
| `openssl-versions` | | OpenSSL version lines (`3`, `4`, `3.5`) to test against; each adds a dimension to the matrix |
| `openssl-repository` | `nercone-rear/openssl` | Where the prebuilt OpenSSL comes from |
| `openssl-variable` | | Another variable that receives the library directory (`KAEDE_OPENSSL`) |

With `openssl-versions`, the latest release of each line is downloaded from
`openssl-repository` (assets `openssl-X.Y.Z-<linux|darwin>-<x86_64|aarch64>.tar.gz`,
checked against its `SHA256SUMS`), its `bin/` goes on `PATH`, and `OPENSSL_DIR`,
`OPENSSL_LIB_DIR` and `OPENSSL_CONF` point at it. On Linux the library directory is
registered with the loader ahead of the system's; on macOS it is `DYLD_LIBRARY_PATH`.

## test-go, test-swift, test-js

On the first platform:

- `test-go` (`go-directory`): `gofmt -l` must list nothing, then `go vet ./...` and
  `go test ./...`, with the Go version of `go.mod`.
- `test-swift` (`swift-directory`): `swift test`.
- `test-js` (`js-directory`): `npm ci` when `package-lock.json` exists, then `npm test`,
  with every version of `node-versions` (default `lts/*`).

## test-android

On the first platform: Java (`android-java`, default `21`), the Rust targets of
`android-rust-targets`, the NDK `android-ndk` (required), then the Gradle wrapper with
`android-test-tasks` (default `:app:testDebugUnitTest :app:assembleRelease --stacktrace`).
Gradle is run again when it failed only because a dependency repository could not be
reached (up to three times).

## test-docker

Builds every image of `docker-images` for every Linux platform, without pushing it.
`docker-images` has one image per line, `TARGET IMAGE`: the Dockerfile stage, then the
image name. `docker-build-args` has one `KEY=VALUE` per line.

## test-osv

OSV-Scanner over the repository; `osv-args` (one argument per line, default
`--recursive ./`) are its arguments.

## test-rust-deny

[cargo-deny](https://github.com/EmbarkStudios/cargo-deny) over the Cargo workspace or
package in `rust-directory`: `cargo deny <rust-deny-args> check`, through
`EmbarkStudios/cargo-deny-action@v2` on the stable toolchain. It reads RustSec's
advisories (vulnerable, unsound and unmaintained crates) and checks licenses, banned
crates and the sources of every dependency, as the repository's `deny.toml` says. The
job fails without `deny.toml` in `rust-directory`: without one cargo-deny allows no
license, so every dependency would fail.

| Input | Default | |
|---|---|---|
| `rust-deny-args` | `--all-features --locked` | Before `check`; `--all-features` checks optional dependencies too |

A `deny.toml` to start from; list in `allow` the licenses the graph really uses
(`cargo deny check licenses` names the rest), and ignore an advisory only by its ID,
with the reason beside it:

```toml
[graph]
all-features = true

[advisories]
ignore = []

[licenses]
allow = ["MIT", "Apache-2.0"]
confidence-threshold = 0.9
# Crates of the workspace that are not published need no license.
private = { ignore = true }

[bans]
multiple-versions = "warn"
wildcards = "deny"

[sources]
unknown-registry = "deny"
unknown-git = "deny"
allow-registry = ["https://github.com/rust-lang/crates.io-index"]
```

## test-codeql

[CodeQL](https://codeql.github.com/) over the repository on `ubuntu-latest`: the alerts
go to code scanning. It needs `codeql-languages`, and the caller must grant
`security-events: write` (to the calling job, or to the workflow) and must turn the
default setup off (Settings, Advanced Security, Code scanning), because GitHub refuses
results from a workflow while the default setup is on. A private repository needs
GitHub Advanced Security. A caller that does not set `test-codeql` needs no change.

| Input | Default | |
|---|---|---|
| `codeql-languages` | | Separated by commas, such as `rust,python` |
| `codeql-build-mode` | `none` | For every language; `autobuild` and `manual` for a language that has to be built |
| `codeql-paths-ignore` | | One glob per line, such as `tests`: not analyzed, and no alert is reported there |

The build mode applies to every language of one call. `none` does not work for Go and
Swift (CodeQL refuses it), and for Java and Kotlin it fails when the project needs its
build to be understood (an Android application built by Gradle, for one). Leave such a
language out, or call `test.yml` a second time for it with `autobuild` or `manual`.

```yaml
permissions:
  contents: read
  security-events: write

jobs:
  test:
    uses: nercone-dev/workflows/.github/workflows/test.yml@main
    with:
      test-codeql: true
      codeql-languages: rust,python
      codeql-paths-ignore: |
        tests
```

A call from a workflow that is itself called (a `release.yml` that calls the
repository's `test.yml`) also needs the permission in the calling job.

## Several projects in one repository

Call `test.yml` once per project, as separate jobs of the caller: for example one call for
the Python package at the root and one for a port in `ports/lython` with its own
`python-versions`.

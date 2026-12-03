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
| `rust-profile` | `dev` | `release` from a release gate tests what is shipped |
| `rust-features` | `--all-features` | Given to every cargo command of every Rust job |
| `rust-fmt` | `true` | `false` skips `cargo fmt` |
| `rust-clippy` | `true` | `false` skips `cargo clippy` |
| `rust-clippy-args` | `-D warnings` | After `--` |

## test-rustdoc

`cargo doc --workspace --no-deps --locked` with `RUSTDOCFLAGS=-D warnings`, on the first
platform: a broken intra-doc link fails.

## test-ffi

For a crate with a C interface, on every Linux and macOS platform: builds the library,
then compiles each C source with `cc -std=c11 -Wall -Wextra`, runs it against the shared
library, and again against the static library. The static link uses the native libraries
rustc reports (`--print native-static-libs`); none reported is an error, since the link
would fail obscurely.

| Input | Default | |
|---|---|---|
| `ffi-library` | | The library name, `soyokaze` for `libsoyokaze` (required) |
| `ffi-sources` | `tests/ffi.c` | Each source is its own program |
| `ffi-include` | `include` | The header directory |

## test-python

On every platform and Python version (and OpenSSL version, when given), in
`python-directory`: `uv lock --check` when `uv.lock` exists, `uv build`, then
`python-test-command`.

| Input | Default | |
|---|---|---|
| `python-directory` | `.` | The directory of `pyproject.toml` |
| `python-versions` | `3.14` | Separated by spaces |
| `python-build` | `true` | `false` for a project that is not a package |
| `python-native` | `false` | Build the Rust library (`cargo build --lib` in `rust-directory`) first, for a package that loads it |
| `python-test-command` | `uv run pytest` | Run with bash; empty runs no tests |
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

## Several projects in one repository

Call `test.yml` once per project, as separate jobs of the caller: for example one call for
the Python package at the root and one for a port in `ports/lython` with its own
`python-versions`.

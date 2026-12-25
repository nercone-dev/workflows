# release.yml

Publishes what the [Build](build.md) of the same run made, once the caller's tests have passed. It
builds nothing. [README.md](README.md#releaseyml) shows a caller.

The jobs run in this order; a job whose input is `false` is skipped, and a failure stops
everything after it:

1. `sign-android`
2. `package`, which assembles the release files
3. `version`, which also checks that the secrets are set
4. `publish-rust`, `publish-python`, `publish-docker`
5. the files of `package` are attached to the GitHub release

What can fail without having changed anything comes first: `version` is the first job that does. The
registries come before the GitHub release, so a release that could not be published to one of them
stops before anything is attached on GitHub.

All of them but `publish-docker` need a run for a release (a `vX.Y.Z` tag or a published release).

| Input | Default | |
|---|---|---|
| `name` | the repository's name | The base name of the release files |
| `lfs`, `submodules` | `false` | As in the [common inputs](README.md#common-inputs), for files `package-layout` takes from the repository |

## Secrets

Pass the secrets the enabled jobs use; the names are the same in every repository.

| Secret | Used by |
|---|---|
| `CRATES_IO_API_TOKEN` | `publish-rust` (a crates.io API token with the publish-update scope) |
| `PYPI_API_TOKEN` | `publish-python` (a PyPI API token, best scoped to the project) |
| `ANDROID_KEYSTORE_BASE64` | `sign-android`: the keystore, base64 |
| `ANDROID_KEYSTORE_PASSWORD` | `sign-android` |
| `ANDROID_KEY_PASSWORD` | `sign-android` |

The key alias of the keystore is not a secret: set it as the repository (or organization)
variable `ANDROID_KEY_ALIAS`, and do not pass it in `secrets`.

PyPI's trusted publishing does not support publishing from a reusable workflow, so the
registries are published to with API tokens (crates.io too, so that both work the same
way). Docker images are pushed with the run's own token.

## sign-android

Signs the APK of `build-android` with the `ANDROID_*` secrets into `NAME-vX.Y.Z.apk`. Without
`ANDROID_KEYSTORE_BASE64` the job fails, unless `android-unsigned` is `true`: then the APK is
released unsigned, with a warning.

## version

Commits the files the Build wrote the version into (`version-files` of
[build.yml](build.md#the-version), required) as "Release vX.Y.Z" to the default branch when anything
changed, and moves the tag onto that commit. The tag must point at the tip of the default branch:
the push of the version commit is a fast-forward or it fails, since a release from an older commit
would drop what came after it. When it fails for that reason, tag the tip: that starts a run of its
own. Re-running the jobs of the old run fails, because its Build is of another commit.

## publish-rust, publish-python and publish-docker

- `publish-rust`: `cargo publish --locked --no-verify <rust-publish-args>` in `rust-directory`
  (`rust-publish-args: --workspace` publishes every member, dependencies first; the path
  dependencies between them need a `version`). `build-rust-crates` of the Build has verified the
  packages: give it the same `rust-publish-args`.
- `publish-python`: `uv publish` of every file of `build-python`.
- `publish-docker`: joins the platforms of every image of `build-docker` into one, and pushes it to
  `docker-registry` (default `ghcr.io/OWNER`), tagged `latest`, `sha-COMMIT` (12 characters) and,
  for a release, `MAJOR.MINOR.PATCH`.

A crate version that is already on crates.io, or a file already on PyPI, is skipped and the rest is
published, so a second run for the same release does no harm, and finishes one that stopped halfway.

## package

Assembles the release files and attaches them, with `SHA256SUMS`, to the GitHub release
of the tag, which is created (with generated notes) when it does not exist.

The builds are downloaded into a staging directory:

| Path | Contents |
|---|---|
| `rust/` | the `rust-artifacts` of a platform |
| `python/` | the wheel of a platform, or the sdist and wheel of a pure package |
| `android/` | the APK |
| `repo/` | the commit being released |

`package-layout` describes the archives, one entry per line: a destination, then one or
more sources (bash globs in the staging directory). A destination ending in `/` is a
directory that receives every match; any other is a file name, and its sources must match
exactly one file. Every source must match something, unless it is written `?SOURCE`: then it may
match nothing, and a line that matched nothing at all is left out (for what some platforms do not
build, such as `wheel/ ?python/*.whl` on a cross-built platform). Programs keep their permission to be
executed.

```yaml
package-layout: |
  lib/ rust/libsoyokaze.@(so|dylib)
  lib/ rust/libsoyokaze.a
  include/ repo/include/soyokaze.h
  wheel/ python/*.whl
  README.md repo/README.md
  LICENSE.md repo/LICENSE
```

There is one archive per platform the Build made something for (`rust-artifacts`, or a native
wheel), `NAME-VERSION-PLATFORM`, whose `rust/` and `python/` are that platform's; when it made
nothing per platform there is one, `NAME-VERSION`. With `package-rust-docs`, the documentation of
`build-rust-docs` is archived as `NAME-VERSION-rustdoc`. Each is written in every format of
`package-formats` (default `tar.gz tar.xz zip 7z`).

`release-files` are attached as they are, as globs in the staging directory, where
`python/` has the Python files of every platform: `python/*` for a Python package,
`android/*.apk` for an application. Every pattern must match something.

A caller's own jobs can add files: they upload them with
`nercone-dev/workflows/actions/upload@main`, which puts an artifact in a directory of its own name,
and `package-artifacts` names those artifacts as a glob. With `package-artifacts: fonts-*`,
`release-files: fonts-*/*.tar.xz` attaches the archives of every artifact `fonts-NAME`.

The globs are those of [build.md](build.md#globs). A second run for the same release replaces the
files it attaches.

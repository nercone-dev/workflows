# Design

Why the shared workflows look the way they do, and what was considered and set aside.
How to use them is in [docs/](../docs/README.md).

## Workflows, jobs switched by inputs

There is one `build.yml`, one `test.yml`, one `release.yml` and one `bench.yml` (and
`fuzz.yml`, `plan.yml`), and every job in them is off until the input of the same name
is `true`. Each job does one thing for one kind of
project (`test-rust`, `build-python`, `publish-docker`), and its inputs say where the
sources are and what differs between projects.

*Set aside:*

- **One workflow per language** (`rust-test.yml`, `python-test.yml`): a project with
  several languages would call several workflows per stage, and the order inside a
  release (version before build before publish) could not be expressed across them.
- **Hooks**: a fixed set of jobs that each run a script of the repository when it exists
  (`.github/scripts/test.sh`). The job would then not say what it does, and the scripts
  would grow into per-repository copies of the same steps, which is what this repository
  removes. Scripts remain only where a project needs something no other has
  (`bench-script`, and whole workflows of its own such as soyokaze's `conformance.yml`).

Several projects in one repository (fwid's Python package and its Lython port) call
`test.yml` once each, rather than `test.yml` taking a list of projects, so each call keeps
the simple inputs.

## Build before the tests

Every job of `test.yml`, `release.yml` and `bench.yml` used to prepare its own environment:
install the toolchain, compile the dependencies of the Rust workspace (a native one such as
BoringSSL takes minutes), create the Python environment, fetch Gradle's dependencies. A
push ran that preparation once per platform for `test-rust`, again for `test-rust-features`,
`test-rust-docs`, `test-ffi` and `test-python`, and a release ran it again for every
build job. `build.yml` does it once for each combination the later jobs use, in parallel
per platform, and uploads the result as an artifact; the later jobs unpack it. Jobs that
share an artifact differ only in what they do on top of it.

**Artifacts, not caches.** `actions/cache` (and so Swatinem's rust-cache) is keyed by a hash
and filled when a job *ends*: jobs that start together, as these do, all miss. An artifact
belongs to the run and exists when the Build job has finished, which is exactly the order
the jobs run in; and a failed Build stops what would have run on a broken base. rust-cache
stays in the Build jobs, so that the next run's Build starts warm.

**The environment, not the product.** What is packed is the target directory with
dependencies and the downloaded crates, the virtual environment, Gradle's state; not the
tests' or the release's binaries. A release writes the version into the workspace crates
before it builds, so a finished binary of the tests could not be reused anyway, while the
dependencies, nearly all the time, can. The toolchains and the small prebuilt tools
(cargo-hack, cargo-deny) are installed as before: unpacking hundreds of megabytes costs
about what downloading them does. *Set aside:* packing `~/.rustup`.

**Modification times.** Cargo decides that a workspace crate is up to date by comparing the
time of its sources with the time of the build, and a checkout made by another job has the
time of that checkout. Unpacked as it is, the target directory therefore rebuilds every
crate of the workspace (measured with a two-crate workspace: the dependency is `Fresh`, the
crate `Dirty`). `actions/stamp` sets the time of every tracked file to the time of its
commit, before the Build builds and after a job unpacks; then the same commit is older than
its build, and the build is `Fresh`. Gradle compares content, so it needs no more than the
Cargo built through it does. The archive keeps the modification times (`tar`), which
`actions/upload-artifact` alone would not (it zips), and is compressed with zstd, so the
artifact is uploaded without further compression. Paths are absolute and the archive is
extracted with `-P`: Cargo's fingerprints and the virtual environment's scripts contain
the paths, which are the same on every runner of a platform. *Set aside:* `cargo
nextest archive`, which packs test binaries but not the dependencies of the other jobs,
and touching the *target* directory instead of the sources, which would make stale builds
look fresh.

**The Build is a job of the caller, and the jobs after it presuppose it.** The caller's `test.yml`
and `release.yml` each have a job `build` that calls `build.yml`, directly in the workflow, with
every platform and architecture the later jobs use (macOS and Windows included), and the jobs
after it `need` it. `test.yml` could have started the Build itself; the caller does it instead
because one Build serves the tests and the release of a run (the caller's `release.yml` has the
Build, and calls its `test.yml` with `build: false` so that it is not made twice), and because a
job of a reusable workflow cannot be told from outside to wait for another call's job. The cost
is that a caller repeats the inputs that say what is built (`platforms`, `apt-packages`,
`python-versions`): they must agree, since an environment is only valid on the runner and with
the system packages it was made with. *Set aside:* a Build left out for some platforms. GitHub's
macOS runners are scarce, and the Build used to leave them out, so their jobs prepared for
themselves; that made two ways to prepare a job, one of them untested whenever the Build covered
the platform, and macOS, the slowest to build on, did not profit. Every platform that is tested or
released is now built once, and by the Build only.

**The same environment in the Build and the jobs.** A job must find what it unpacks valid: the same
paths, and the same `MACOSX_DEPLOYMENT_TARGET`, which Cargo's fingerprints do not include
(`actions/reuse-rust` sets it). A Linux wheel is built in a manylinux container with other paths, so
the Build has a second job for it, made in that container (`rust-wheels`), for the release to unpack.

**Lean builds.** What is built is only what the jobs that unpack it use: the tests' profile has the
tests and clippy, the other profiles only what a release builds. In a first trial, a separate
documentation artifact made `test-rust-docs` unpack 1 minute of work as 7 minutes of download; the
cost of size is real, and it is now paid in one artifact per platform instead.

**One job per platform.** Every profile, and on the first platform the feature sets and the
documentation, are built by one job of a platform, and uploaded as one artifact,
`build-rust-PLATFORM`; the profiles share the downloaded crates and the build scripts, and a job
unpacks one artifact whatever it needs. An earlier version split a platform into a job per
profile (and one for the feature sets and the documentation) so that they ran side by side, because
the single job took 33 minutes on Linux and over an hour and a half on the Intel macOS runner on
soyokaze; the split was dropped because it made many artifacts to name and match between the
Build and the jobs, and on macOS the jobs queued behind one another anyway ("macOS runner
queue"). The exception is the wheels: a manylinux container is the environment of a whole job, so
the Linux library for a wheel is built by a job of its own, `build-rust-PLATFORM-wheel`.
*Set aside:* one job per feature set, whose shared dependencies would be built in each.

**Required, not tolerant.** The first version made `build` an input that was off by default, and a
job that found no artifact prepared for itself. That kept every caller working, but every job had two
paths, and the one that ran when the Build failed was seldom the one anyone had looked at. A job that
finds no artifact now fails, saying which: the Build failed or did not build that platform, or a re-run
came after the one-day retention (re-run the whole workflow). The download step of a missing artifact
fails and is allowed to (`continue-on-error`) so that the next step can say it: asking whether the
artifact exists first needs `actions: read`, which no caller grants (see "No permissions in the shared
workflows"). The one exception is `ffi-directory`, a Cargo workspace of its own, which the Build does
not build and `test-ffi` prepares with Swatinem's rust-cache.

**What is left out**, and why, is in [docs/build.md](../docs/build.md): Miri (nightly
builds everything again), every feature alone (different units per feature, and
partitions that run side by side), Docker (buildx already shares layers).

## cargo-deny, feature sets and fuzzing

These began in soyokaze and moved here once they were needed elsewhere; they suit any
Rust project.

**cargo-deny** (`test-rust-deny`) rather than cargo-audit: `test-osv` already reports known
vulnerabilities from lock files, so a second advisory-only scanner would add little.
cargo-deny also reads RustSec's unsound and unmaintained notices, and checks licenses
and sources, which nothing else here does. The policy is the repository's `deny.toml`,
not an input: which licenses a project may ship under, and which advisories it has read
and found not to apply, differ by project and need their reasons written beside them.
The action's image has its own toolchain, which can be older than an edition needs, so it
is told to use stable. *Set aside:* a shared `deny.toml` in this repository, which would
make one project's exception every project's.

**CodeQL** (`test-codeql`) is a job here rather than GitHub's default setup because the
default setup cannot exclude paths: test vectors and dummy credentials in `tests/` raised
alerts (hard-coded cryptographic values, cleartext logging) that can only be dismissed
one by one, and come back with every new test. A workflow takes `paths-ignore`. The job
declares no `permissions`: GitHub checks the permissions of every job of a called
workflow when the run starts, even for a job that is off, so a `security-events: write`
here would make every caller that has not granted it fail to start, among them callers
in other organizations and private repositories without Advanced Security. As it is, a
caller that does not turn the job on needs no change, and one that does grants the
permission itself. The configuration is written from an input to a file in the job's
workspace (`init` refuses one outside it), not read from the caller's repository, so a caller needs no file for it. *Set aside:* a
language matrix with a build mode per language, which the callers so far do not need
(every language they scan builds in `none` mode); a `codeql-build-mode` per language can
be added when one does.

**Feature sets** (`test-rust-features`) run one after another in one job on the first
platform, not as a matrix. The sets share most of their dependencies, so one job builds
them once (a native dependency such as BoringSSL takes minutes) and holds one runner;
features select code, not platform behaviour, and `test-rust` already covers every
platform with its own features. The sets are listed, not generated (cargo-hack's
`--feature-powerset`): the number of combinations grows quickly, and a project knows
which ones a user can meet.

**MSRV, no_std and Miri.** MSRV and `no_std` are steps of `test-rust`, not jobs: they
share its checkout, toolchain and cache. They run once, on the first platform, since the
minimum Rust version and the absence of a standard library do not depend on the operating
system. The MSRV check is on by default, because a declared `rust-version` that nothing
checks is wrong sooner or later; it takes the version from `Cargo.toml` (cargo-hack's
`--rust-version`) instead of an input, so there is one place to change. `no_std` is off
until `rust-no-std-targets` names targets, since most crates have none. The cargo
arguments of both are inputs: which packages keep an MSRV, which features build without
`alloc`, differ by project. The `no_std` builds are one loop over the targets, so the
dependencies are fetched once. *Set aside:* a matrix over targets, which would repeat that
setup per target for builds that take seconds. Miri (`test-rust-miri`) stays a job of its
own: it needs the nightly toolchain, and it is slow.

**Cross-target checks.** A UI framework or an app has code that compiles only for other
targets (iOS, Android, another desktop system), and building it needs the SDK of a runner
that can host it: an Apple target needs macOS with Xcode, an Android target the NDK. So the
checks are lines naming the platform whose runner runs each, and they are a step of
`test-rust` on that runner, sharing its checkout, toolchain and cache. They run `cargo
clippy`, which type-checks and lints without linking, since linking a mobile app needs the
platform's packaging; building and packaging belong to the project. A line for a platform
that is not tested fails rather than being skipped, so a typo cannot turn a check off.
*Set aside:* a separate job with its own target matrix, which would repeat the setup of
`test-rust` (system packages, toolchain, cache) per target; and `cargo build`, which
cannot link most mobile targets without the platform's tools.

**Every feature alone** (`rust-each-feature` of `test-rust-features`) uses cargo-hack rather
than a script of the repository: a script would have to be copied into every project that
wants the check. It is a switch of `test-rust-features`, which also tests the
combinations a project lists, because both answer the same question (does this feature
selection build) and share the toolchain and cache; but the number of single features
follows the packages and cannot be listed in the caller. The jobs are a matrix made by
`actions/plan` (`partitions`) for builds that take minutes (a native dependency), not one
job per feature. The feature sets are not split: they are few, and one job builds them
with shared dependencies.

**Ignored tests.** A test marked `#[ignore]` is skipped by `cargo test`, so it runs only if
someone remembers it. The usual reason is a tool the test needs (a C compiler), which a
CI runner has. `rust-include-ignored` makes `test-rust` run them, instead of a job that
lists tests by name and would drift from the code. It is off by default: another
project's `#[ignore]` may mean "slow" or "broken", and turning it on for every caller
would change what they run.

**`test-ffi` is not about Rust.** It verifies a library with a C ABI: the headers, then a C
program linked against the shared and static library. How the library is built
(`ffi-build-command`) and how the headers are generated (`ffi-header-command`) are the
caller's, because cbindgen, a script and a hand-written header all exist; Rust is only
the default. The header check is a step of this job and not a job of its own, since it is
the same question (is the C interface right) and the same project layout. It is the one
place a job runs a command of the repository, and it only decides pass or fail.
`ffi-platforms` and `python-platforms` let those jobs run on fewer platforms than the
Rust jobs, for a library whose loading is tested on some platforms only;
`python-native-command` lets `test-python` build the library with the project's own
cargo arguments. *Set aside:* a
generic "run these commands" job, which would be the hooks `Three workflows` rejects.

**Fuzzing** (`fuzz.yml`) is a workflow of its own, for a schedule and for manual runs,
not a job of `test.yml`: a fuzz run explores new inputs, so it would fail a pull request
over a bug the pull request did not bring, and it needs minutes per target to find
anything. One job per target keeps the run short and names the target that failed. The
targets are read from the fuzz crate with `cargo metadata` unless listed, so a new
target is fuzzed without changing the caller. It runs on Linux x86_64 only: what it finds
is in the code, not the platform, and those runners are the cheapest and most plentiful.

## Environment variables

Some builds are configured by environment variables rather than arguments: a GPU
compiler's list of target architectures, say, which differs between the runner (with no
GPU) and a developer's machine. A caller cannot set them for the shared workflows: the
`env` of a calling workflow is not passed to a called one (GitHub's reusable-workflow
documentation), so `environment-variables` passes them as an input, and the `setup`
action, which every job runs first, writes them to `GITHUB_ENV`. Names are checked, and
the runner's own variables and those that change how programs start (`PATH`,
`LD_PRELOAD`, `BASH_ENV` and the like) are refused, so the input cannot replace the tools
a job runs. *Set aside:* an input per tool (a `hip-arch`, a `cuda-arch`), which would make
this repository know every project's build settings.

## Callers use @main

Every repository calls `@main`, so a fix here reaches all of them at once; that is what
was asked for. The actions in `actions/` are also referenced at `@main` from the
workflows, so a workflow and its actions always come from the same branch. A change that
breaks callers breaks all of them at once, so change inputs compatibly: add inputs with
defaults that keep the current behaviour, and do not rename or remove one without
changing every caller in the same step.

## Plan job

Each workflow starts with a `Plan` job (the action `actions/plan`) that turns the inputs
into matrices with jq: the platforms ([docs/platforms.md](../docs/platforms.md)), the
Python × OpenSSL × platform product, the Node.js versions, the Docker images. Inputs are
lists separated by spaces, which read better in a caller than JSON; the plan rejects an
unknown or repeated platform name instead of letting a job fail later for an obscure
reason. The table of platforms lives only there.

The plan also reads the release of the run (the tag, its version, and whether this run
should do nothing; next section).

## Two triggers for one release

A release runs for a pushed `vX.Y.Z` tag and for a published GitHub release, because
both ways of releasing are used. Publishing a release in the web interface with a new tag
creates the tag, so GitHub sends a `release` event and a `push` event. The plan of the
push run asks whether the tag already has a published release; if so, it does nothing,
and the release run does the work. A release created by a workflow with the run's token
sends no event (GitHub does not start workflows from such events), so the release
`package` creates for a pushed tag does not start a second run.

The caller asks the same question before its tests. `release.yml` alone was not enough:
its plan runs after the caller's `test` job, so the run for the push ran the whole test
suite before finding out that it had nothing to do (seen in nercone-dev/soyokaze, 0.8.1:
both runs were created in the same second, and the push run waited in the caller's
concurrency group until the release run finished). The question is the action
`actions/release` (the tag, the version and `skip`), which the caller's `plan` job calls
and `actions/plan` uses too, so `release.yml` still decides for itself when a caller does
not ask. The run for the release is never skipped for a push, so the order in which the two
start does not matter: a release event exists only once the release is published, so by
the time the push run asks, the release is there. *Set aside:* leaving out the `push`
trigger (a tag pushed from the command line would not release), leaving out the `release`
trigger (a release made later from an existing tag would not release), and removing the
caller's concurrency group (two runs that do the work would then overlap instead of
queueing). The skipped run still queues in the group until the other run is finished,
and then ends in seconds.

Everything a release does is also safe to repeat, for a release published later from a
tag that was already released: `version` changes nothing when the version is already
written, `package` replaces its files, `publish-rust` treats "already exists" as done,
and `publish-python` skips files PyPI has (`uv publish --check-url`). A published
prerelease is skipped, as before.

The `version` job moves the tag, and actions/checkout (v7) fails when the tag it is to
check out no longer points at the commit of the event. Every checkout of the tag
therefore names it (`ref: refs/tags/...`), which checkout does not compare with the
event's commit: a re-run, or the second run of a release whose tag an earlier run has
moved, gets the version commit, finds the version already written and goes on from
there. *Set aside:* checking out the event's commit (`github.sha`): `version` would then
commit on top of the old commit, which no longer fast-forwards the default branch.

The registries are published to before the GitHub release is made (`package` needs
`publish-rust` and `publish-python`). A token that is missing or wrong then stops the
release before anything is attached on GitHub, instead of leaving a GitHub release whose
packages never reached the registry.

## version

The version comes from the tag only, and is written by the workflow, so the number in a
repository is whatever the last release said. Writing it is a fixed set of file kinds
(`pyproject.toml`, `Cargo.toml`, `package.json`, `build.gradle.kts`), each with a check
that the field was really written: a file without the field fails rather than releasing
the old number.

The tag must be at the tip of the default branch. The version commit is pushed as a
fast-forward and the push fails otherwise: building the tag's commit and pushing it over
a branch that has moved on would drop commits, and building the branch tip would release
commits the tag did not name. The tag is then moved onto the version commit, so the tag,
the commit and the published files agree.

`versionCode` of Android is `MAJOR * 10000 + MINOR * 100 + PATCH`, which grows with every
release as long as MINOR and PATCH stay below 100; the job fails otherwise rather than
produce a code that does not grow.

## Tokens instead of trusted publishing

PyPI's trusted publishing does not support publishing from a reusable workflow, so the
registries are published to with API tokens, crates.io too so both work alike. The names are
the same everywhere: `PYPI_API_TOKEN`, `CRATES_IO_API_TOKEN`, `ANDROID_KEYSTORE_BASE64`,
`ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_PASSWORD`. The key alias is not secret, so it is
read from the repository variable `ANDROID_KEY_ALIAS` (`vars`) instead; the called workflow
sees the caller's variables. Callers pass the secrets explicitly: `secrets: inherit` only works within one organization, and the callers
are in four. A secret that is not set reaches the workflow as an empty string, so a
missing signing keystore fails the release (unless `android-unsigned` says otherwise)
rather than publish an unsigned APK without anyone noticing.

## No permissions in the shared workflows

The shared workflows declare no `permissions`, so their jobs get those of the calling job.
A reusable workflow cannot raise what its caller grants, and a job that asks for more
stops the whole run before it starts, even when the job would be skipped. Declaring
`packages: write` for `build-docker` would therefore make every caller grant it. Instead
each caller grants what the jobs it enables need ([docs/README.md](../docs/README.md)).
For the same reason `test-osv` runs OSV-Scanner's action directly rather than Google's
reusable workflow, which asks for `security-events: write`.

The caller's release job grants `contents: write`, so every job of a release holds a
token that can push. Jobs that build, test or benchmark run code the workflows do not
control (build scripts, Gradle plugins, tools installed from registries), so their
checkouts do not keep the token (`persist-credentials: false`); only `version`, which
pushes, does. Lowering the permissions of those jobs instead would also work, but a job
that declares permissions makes every caller grant at least those.

## macOS runner queue

Every job that can run on `macos-latest` joins the concurrency group
`runner-macos-latest` with `queue: max`: they run one at a time and queue rather than
cancel each other. This keeps a repository from holding many macOS runners at once,
which are scarce. Other runners get a group unique to the run, job and matrix entry, so
they run in parallel. The group of a job that a caller may call twice (`test.yml`) also
includes the project directory, so the two calls do not wait on each other.

actionlint does not know `queue` yet and reports it; that report is expected.

## Bash globs

The glob inputs of `release.yml` (`rust-artifacts`, `python-native-library`,
`android-apk`, `package-layout`, `release-files`) are expanded by bash with `extglob` and
`nullglob`, not `globstar`. On macOS runners `shell: bash` is `/bin/bash`, bash 3.2,
which has no `globstar` (added in bash 4.0): `shopt -s globstar` fails there and stopped
the macOS builds of soyokaze's v0.8.1 release, while Linux passed. `build-rust` and
`build-python` run on every platform, and `build-rust-docs` and `build-android` on the
primary one, which may be macOS. Every glob is expanded without `globstar`, including
the Ubuntu-only `package`, so that one glob means the same on every job and runner.

Installing a newer bash with Homebrew on macOS would have kept `globstar`, but it adds
a download and a dependency on Homebrew to every macOS job for a feature no caller used.
Steps that may run on macOS must keep to bash 3.2 (no `globstar`, `mapfile`,
associative arrays or `${var,,}`).

## Artifacts in a directory of their own name

Every artifact of `release.yml` is uploaded through `actions/upload`, which puts its
files in a directory named after the artifact, and every download uses `merge-multiple`.
`package` relies on finding each build in `staging/NAME/` (`staging/python-any/`,
`staging/rust-x86_64-linux/`). `actions/download-artifact` creates that directory only
when it downloads more than one artifact: with exactly one, it extracts the artifact
into `path` itself (`artifacts.length === 1` in its `src/download-artifact.ts`), although
its log still says that a directory will be created. A pure Python package builds only
`python-any`, so its files landed in `staging/` directly, `python/` was empty, and
`release-files: python/*` stopped `package` in modern's v7.0.0 release, after PyPI had
already received the files. With the name inside the artifact, the layout no longer
depends on how many artifacts a run has. `package` downloads only the artifacts it
assembles (`rust-*`, `rustdoc`, `python-*`, `android`): an artifact uploaded without
`actions/upload`, such as one of the caller's own jobs or the `package` artifact of an
earlier attempt of the run, would otherwise spread its files over `staging/`.
*Set aside:* `gh run download`, which always creates a directory per artifact, because
it needs `actions: read`, which every caller would have to grant (the shared workflows
ask for no permissions of their own), and it does not check the artifact's digest as
`download-artifact` does; and moving the files in `package` after the download, which
would have to guess which artifact it got.

## Gradle retries

Gradle runs through `actions/gradle`, which runs it again (up to three times, a minute
and then two apart) when it failed only because a dependency repository could not be
reached. The first release of FirstAlert failed this way: its release job started with an
empty Gradle home and could not resolve a Gradle plugin, which the test jobs of
the same run had resolved minutes before from the same commit. Gradle reports an
unreachable repository and a missing artifact with the same message, so the action
cannot tell them apart: a dependency that is really missing fails after the last attempt,
a few minutes later than it would otherwise. A build or test failure is never retried.
*Set aside:* raising Gradle's own network retries, which do not cover a failure that ends
as "not found", and retrying every failure, which would run failing tests three times.

## OpenSSL builds

`actions/openssl` installs prebuilt OpenSSL from nercone-rear/openssl, choosing the
latest release of a version line (`3`, `4`, `3.5`) and checking the download against the
release's `SHA256SUMS`. On Linux its library directory is registered with the loader in
`/etc/ld.so.conf.d/00-openssl.conf`: the loader searches the directories in the order of
those files' names, and a later name (`openssl.conf` sorts after
`aarch64-linux-gnu.conf`) let Ubuntu's own `libcrypto.so.3` win on ARM runners.

## Docker images

`build-docker` pushes each platform by digest and `publish-docker` joins them into one
tag, so the platforms build in parallel on native runners instead of under emulation.
Scheduled builds exist to pick up Debian's updates; without a changing build argument the
layer cache would keep the old packages, so `docker-debian-suite` passes the state of the
archive (a hash of its package index and of its security updates) as
`<SUITE>_PACKAGES_VERSION`, the name the Dockerfiles of nercone-infra already use.

## Targets and the plan of a release

`rust-targets` (`release.yml`) and `rust-target-checks` (`test.yml`) take the same kind of
line, `PLATFORM TARGET [ARGUMENTS]`, and fail on a platform that is not built or tested, so
that a typo cannot turn a build off. The first came from VirtualCUBE, which built a static
(musl) guest agent in a job of its own for each architecture: the build is the same
`cargo build`, only for another target, and the platform's own runner is the right host for
it. It is a step of `build-rust` rather than a matrix over targets, which would repeat the
setup of every platform per target.

`plan.yml` is the `plan` job that every caller's `release.yml` wrote around
`actions/release`, as a shared workflow. A caller that needs more (VirtualCUBE uses the
tag and version in its own jobs) can still write its own.

What stays in the repositories because it is about one project: soyokaze's conformance
suites (h2spec, Autobahn, interoperability with nginx and curl), VirtualCUBE's Qt window,
its Windows driver and installer and the guest tools CD, and nercone-infra/openssl's build
of OpenSSL itself. Each is a build or a test of something only that project has; a shared
input for any of them would be a hook in disguise (see "Workflows, jobs switched by
inputs"), and the parts they have in common with other projects (checkout, toolchain,
packages, artifacts) are already shared.

## The Python that builds the package

`test-python` runs `uv build` with the Python under test by default, so that a package
that builds differently per version (a native extension, a build backend with markers) is
built as each version would build it. `python-build-version` builds with one version
instead. It came from fwid, whose pure-Python package keeps its sources in `src` next to
the Rust crate: only setuptools can map `src` to the import name `fwid` and still install
it in editable mode, and the `license = "MIT"` (PEP 639) that setuptools 77 and later
require cannot be read by the setuptools that run on Python 3.8 (75.3 and earlier). The
wheel is `py3-none-any`, so the one built with a newer Python has the same contents as the
one a release publishes, and the tests still install it on every version under test.

*Set aside:* `python-build: false` with a `uv build --python` of the caller's own in
`python-test-command`: every caller that needs it would write the same step, and the
build would no longer be the job's own check.

## Cross-built platforms

GitHub offers no runner for 32-bit x86, 32-bit ARM or RISC-V. A platform of the plan with
`cross: true` therefore uses the runner of a 64-bit platform of the same OS, and `actions/cross`
sets `CARGO_BUILD_TARGET` (plus the linker and, for ARM and RISC-V, a QEMU runner) in the job's
environment. *Chosen:* the environment, because every `cargo` command of every job then builds
for the target unchanged. *Set aside:* passing `--target` in each command (every job and every
caller input would need it, and `PROFILE_DIR` paths would still differ). The cost is that the
output moves to `target/TARGET/PROFILE`, which is why Python, the C ABI tests, Docker and
benchmarks, which read `target/PROFILE` or need a native interpreter or CPU, skip cross-built
platforms (the plan's `native` list) instead of running them under emulation. Jobs that run once use
the first platform that is not cross-built (`primary`). `actions/cross` installs g++ beside gcc because
crates that compile C++ (BoringSSL, through `boring-sys`) fail to build without it. It also registers
the emulator with binfmt_misc and sets `QEMU_LD_PREFIX`: a test that starts a built binary itself
bypasses cargo's runner, and failed to find the target's loader without them. A `package-layout`
source may be marked `?` for what a cross-built platform does not have, such as a wheel; *set aside:*
skipping every missing source on cross platforms, which would hide a library that was not built.
`build-rust` reads a `rust-artifacts` path under `target/` as under
`target/TARGET/` on a cross-built platform, so that one list serves every platform; *set aside:*
`target/?(*/)release/`, which these docs once advised and which never matched, since a bash
extglob cannot span a `/`. The release's Python wheels are built for the native platforms only.
RISC-V 32-bit is not offered: Rust has
only tier 3 targets for it and no Linux or Windows toolchain exists to link them on a runner.

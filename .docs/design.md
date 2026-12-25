# Design

Why the shared workflows look the way they do, and what was considered and set aside.
How to use them is in [docs/](../docs/README.md).

## What a caller looks like

Two things are fixed, and everything else follows from them:

- A caller always calls `build.yml` itself, directly in its own workflow.
- The caller's `release.yml` consists of this repository's `build.yml`, the caller's `test.yml`,
  this repository's `release.yml`, and in some repositories the caller's `bench.yml`.

So **only `build.yml` builds**. `test.yml` checks, `release.yml` publishes, `bench.yml` measures, and
each works on what the Build of the same run made. Before, `release.yml` built every artifact again
after the tests, `test.yml` built packages, documentation and images to see that they build, and
`release.yml` called the shared `bench.yml` with its own copy of every benchmark input. A release of
soyokaze (2.0.0) compiled the library twice more on an Intel Mac after the Build's 86 minutes, 43
minutes each time; and what was published had been compiled after the tests.

It also removed inputs: `release.yml` no longer needs platforms, system packages, profiles or
features, because it compiles nothing, and the benchmarks are described once, in the caller's
`bench.yml`, instead of there and in its `release.yml`.

*Set aside:*

- **One workflow per language** (`rust-test.yml`, `python-test.yml`): a project with several
  languages would call several workflows per stage, and the order of a release could not be
  expressed across them.
- **Hooks**: a fixed set of jobs that each run a script of the repository when it exists. The job
  would not say what it does, and the scripts would grow into per-repository copies of the same
  steps, which is what this repository removes. Scripts remain only where a project needs something
  no other has (`bench-script`, and whole workflows of its own such as soyokaze's
  `conformance.yml`).
- **The shared `test.yml` calling the Build itself**: a release would build twice, once for its
  tests and once for itself, since a job cannot wait for a job inside another call.

Every job is off until the input of the same name is `true`, and does one thing for one kind of
project; its inputs say where the sources are and what differs between projects.

## One Build per run

`test.yml` and `bench.yml` of a caller run on their own and as part of a release, and the release has
built already. Their input `prebuilt` says so. It exists only under `workflow_call` and defaults to
`true` there; for any other event `inputs.prebuilt` is empty, so the workflow builds. A caller's
`release.yml` passes nothing, and cannot forget it. *Set aside:* an input `build` with the default
`true`, which every `release.yml` had to set to `false` and which needed
`format('{0}', inputs.build) != 'false'` to tell a missing input from `false`; and asking
`github.event_name`, which is the event of the run and says nothing about who called.

A job whose needed job was skipped is skipped too, unless its `if` calls a status function, so the
jobs after a Build that may be skipped name the results they accept. The results are asked for by
name because a job that was cancelled alone (a matrix entry, a time limit) is neither a `failure()`
nor a `cancelled()` run: in soyokaze's 2.0.0 the Python build of one platform was cancelled, and the
release went on to publish without its wheel. What a call returns when every job in it was skipped
is not documented, so no caller relies on it: conet, whose only check is that its images build,
does not call its `test.yml` from its `release.yml`.

## The version is written once, by the Build

What a release publishes carries its version, so the version has to be in the sources before the
Build, and the tag must not move before the tests have passed. The Build's `plan` job therefore
writes the version (`actions/version`) without committing it, and uploads the files it changed as the
artifact `release-version`. `actions/checkout`, with which every job of every workflow starts, puts
them over the checkout. So the tests test the sources that are published, version included, and cargo
finds the unpacked build fresh; and `version` in `release.yml` only commits what is there.

The files are handed over as they are, not as a patch: copying them twice changes nothing, so a run
that is repeated after the tag has moved onto the version commit needs no special case. They belong
to one commit, though: when `version` fails because the default branch has moved on, and the tag is
put on the new tip, re-running the failed jobs would lay the old files over the new sources and
publish crates of one commit beside wheels of another. The artifact therefore names the commit, and
`actions/checkout` refuses any other than that one and the version commit made of it.

`version` compares the version in the artifact with the tag and fails when they differ or the
artifact is missing. Without the check, a release whose Build had no `version-files`, or whose
artifacts had expired, would go on with the old version, and `publish-rust` would take the "already
exists" of crates.io for a repeated run and report success.

*Set aside:* writing the version in every job, which would resolve lock files many times, possibly
differently; committing it first, which would leave a version commit and a moved tag behind every
release that fails its tests.

The version comes from the tag only, so the number in a repository is whatever the last release
said. Writing it is a fixed set of file kinds (`pyproject.toml`, `Cargo.toml`, `package.json`,
`build.gradle.kts`), each with a check that the field was really written: a file without the field
fails rather than releasing the old number.

The tag must be at the tip of the default branch. The version commit is pushed as a
fast-forward and the push fails otherwise: building the tag's commit and pushing it over
a branch that has moved on would drop commits, and building the branch tip would release
commits the tag did not name. The tag is then moved onto the version commit, so the tag,
the commit and the published files agree.

`versionCode` of Android is `MAJOR * 10000 + MINOR * 100 + PATCH`, which grows with every
release as long as MINOR and PATCH stay below 100; the job fails otherwise rather than
produce a code that does not grow.

## What the Build makes

It makes what more than one later job uses, and what is released.

- **`cargo build --workspace --all-targets`** on every platform, packed with the downloaded crates
  as `build-rust-PLATFORM`: `test-rust`, `test-ffi`, `test-python` and the benchmarks start from it.
- **What is released**, with `rust-build-args`: one input with all the arguments, because the
  release's features and packages differ from the tests' (ErtLM tests with every feature and
  releases one command with its own).
- **Documentation and crates** are jobs of their own, on one platform. `cargo doc` compiles its
  dependencies differently, so sharing a job with the build would save little.

It does not run clippy, build the feature sets or create Python environments, as it once did. Each of
those has a single user, so preparing it in another job moved the time and added an archive to
compress, upload and unpack; with the feature sets and the documentation, the x86_64 Linux Build of
soyokaze took 39 minutes, the ARM one without them 18, and every other job waited for it. Miri (nightly) and every feature alone compile
everything anew anyway.

**Crates are verified by the Build.** `cargo publish` packages the crates, compiles them from the
packages and uploads them. The first two happen in the Build (`--dry-run`) and the last in
`release.yml` (`--no-verify`): a file missing from a package now stops the run before the version is
committed, and `release.yml` needs no compiler and no system packages.

**Images are built into files.** `build-docker` writes an OCI archive, and `publish-docker` gives the
archives of an image to `docker buildx imagetools create`, which pushes them as one image. The same
job serves pull requests, which have no right to push, and the release; nothing reaches the registry
before the tests have passed. *Set aside:* pushing by digest from the Build, as `release.yml` did,
which needs `packages: write` for the Build and leaves untagged images behind when the tests fail.

**The APK is signed by `release.yml`**, so the signing key is only given to a job that runs nothing
of the project (no Gradle plugin, no build script).

**Artifacts, not caches.** `actions/cache` (and so Swatinem's rust-cache) is keyed by a hash
and filled when a job *ends*: jobs that start together all miss. An artifact belongs to the run and
exists when the Build has finished. rust-cache stays in the Build, so that the next run's Build
starts warm.

**Modification times.** Cargo decides that a workspace crate is up to date by comparing the
time of its sources with the time of the build, and a checkout made by another job has the
time of that checkout, so an unpacked build would be compiled again. `actions/checkout` sets the time
of every tracked file to the time of its commit, which is earlier than any build of it. The benchmarks
of a release run after the tag has moved onto the version commit, which is later than the build of the
same sources, so in a release the time is that of the commit the Build started from. The archive
keeps the times (`tar`), which `actions/upload-artifact` alone would not. Paths are absolute and the
archive is extracted with `-P`: cargo's fingerprints contain the paths, which are the same on every
runner of a platform. *Set aside:* one fixed time for every commit, with which a build restored from
the cache of an older commit would look fresh. For the same reason `fuzz.yml`,
which unpacks no build but restores a cache, checks out without this action.

**The same environment.** Cargo's fingerprints do not include `MACOSX_DEPLOYMENT_TARGET` and do
include `CARGO_INCREMENTAL`, so every job that unpacks a build sets both as the Build does. A Linux
library for a wheel is compiled in a manylinux container, with the paths and the C library of that
container, so it does not start from the runner's build; on other systems it does, which is why
`python` waits for `rust`.

A job that does not find its artifact fails. There is one way to prepare a job, not a second one that
nobody looks at.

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
generic "run these commands" job, which would be the hooks set aside above.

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

`build.yml`, `test.yml` and `bench.yml` start with a `Plan` job (`actions/plan`) that turns the inputs
into matrices with jq. Inputs are lists separated by spaces, which read better in a caller than JSON;
the plan rejects an unknown or repeated platform name instead of letting a job fail later for an
obscure reason. The table of platforms lives only there. A platform has one name, `ARCH-OS`; the
reverse was accepted as well for a while, which every place that compares names had to know.

`release.yml` has no matrix: it reads from the names of the artifacts which platforms and images there
are. A required platform that was not built has failed the Build, so what is there is what is
released, and an experimental one that failed is left out.

## YAML anchors

The jobs of a workflow start with the same steps. The first job names them (`&checkout`, `&setup`) and
the others refer to them (`*checkout`), which GitHub supports within one file. *Set aside:* one
composite action for all of them, which would need every input passed through at each use all the same.

## Two triggers for one release

A release runs for a pushed `vX.Y.Z` tag and for a published GitHub release, because
both ways of releasing are used. Publishing a release in the web interface with a new tag
creates the tag, so GitHub sends a `release` event and a `push` event. The Build of the
push run asks whether the tag already has a published release; if so, it does nothing,
and the release run does the work. A release created by a workflow with the run's token
sends no event (GitHub does not start workflows from such events), so the release
`package` creates for a pushed tag does not start a second run.

The question is `actions/release`, asked by the Build's `plan` job, and the answer is the output
`skip`, with which the caller stops before its tests. It must be asked before them: once only
`release.yml` asked, and the run for the push ran the whole test suite before finding out that it had
nothing to do (nercone-dev/soyokaze, 0.8.1). The run for the release is never skipped for a push, so
the order in which the two start does not matter: a release event exists only once the release is
published, so by the time the push run asks, the release is there. It is asked once per run:
`release.yml` does not ask again, since a release that is published while a run for a pushed tag is
testing would otherwise stop that run halfway; the run it starts waits in the caller's concurrency
group and finds everything done. *Set aside:* leaving out the `push`
trigger (a tag pushed from the command line would not release), leaving out the `release`
trigger (a release made later from an existing tag would not release), and a `plan` job in every
caller, which wrote the same ten lines in every repository.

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

The order in `release.yml` follows from what can be undone. Everything that can be found wrong in the
run itself comes first: signing the APK, assembling the archives (a wrong `package-layout` stopped
modern's v7.0.0 after PyPI had received it), a secret that is not set. Then the version commit and the
tag, in one atomic push, since a branch pushed without its tag could not be repeated. Then the
registries, where a version can never be replaced, and last the GitHub release, so that there is none
whose packages never reached the registry.

`cargo publish --workspace` refuses to upload anything when one crate of the workspace is already
published, so `publish-rust` leaves out the published ones and tries again. Taking "already exists"
for success, as it did, reported a release as complete whose first run had stopped between two crates.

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
`packages: write` for `publish-docker` would therefore make every caller grant it. Instead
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
they run in parallel. Two calls of the same workflow in one run share these groups, so a job
of the second waits for the same job of the first; nothing is cancelled.

actionlint does not know `queue` yet and reports it; that report is expected.

## Bash globs

The glob inputs (`rust-artifacts`, `python-native-library`, `android-apk`,
`package-layout`, `release-files`) are expanded by bash with `extglob` and
`nullglob`, not `globstar`. On macOS runners `shell: bash` is `/bin/bash`, bash 3.2,
which has no `globstar` (added in bash 4.0): `shopt -s globstar` fails there and stopped
the macOS builds of soyokaze's v0.8.1 release, while Linux passed. The Build
expands them on every platform. Every glob is expanded without `globstar`, including
the Ubuntu-only `package`, so that one glob means the same on every job and runner.

Installing a newer bash with Homebrew on macOS would have kept `globstar`, but it adds
a download and a dependency on Homebrew to every macOS job for a feature no caller used.
Steps that may run on macOS must keep to bash 3.2 (no `globstar`, `mapfile`,
associative arrays or `${var,,}`).

## Artifacts in a directory of their own name

Every artifact that is released is uploaded through `actions/upload`, which puts its
files in a directory named after the artifact, and every download uses `merge-multiple`.
`package` relies on finding each build in `staging/NAME/` (`staging/python-any/`,
`staging/rust-x86_64-linux/`). `actions/download-artifact` creates that directory only
when it downloads more than one artifact: with exactly one, it extracts the artifact
into `path` itself (`artifacts.length === 1` in its `src/download-artifact.ts`), although
its log still says that a directory will be created. A pure Python package builds only
`python-any`, so its files landed in `staging/` directly, `python/` was empty, and
`release-files: python/*` stopped `package` in modern's v7.0.0 release, after PyPI had
already received the files. With the name inside the artifact, the layout no longer
depends on how many artifacts a run has. An artifact also loses the permissions of its files, so `actions/upload` lists the executable ones
beside the directory, and `package` restores them. `package` downloads only the artifacts it
assembles: one uploaded without `actions/upload` would otherwise spread its files over
`staging/`. A caller whose own jobs make files for the release (nercone-dev/fonts) uploads them
with `actions/upload` too and names them in `package-artifacts`.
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

The platforms of an image build in parallel on native runners instead of under emulation, and
`publish-docker` joins them into one tag.
Scheduled builds exist to pick up Debian's updates; without a changing build argument the
layer cache would keep the old packages, so `docker-debian-suite` passes the state of the
archive (a hash of its package index and of its security updates) as
`<SUITE>_PACKAGES_VERSION`, the name the Dockerfiles of nercone-infra already use.

## Further targets

`rust-targets` (`build.yml`) and `rust-target-checks` (`test.yml`) take the same kind of
line, `PLATFORM TARGET [ARGUMENTS]`, and fail on a platform that is not built or tested, so
that a typo cannot turn a build off. The first came from VirtualCUBE, which built a static
(musl) guest agent in a job of its own for each architecture: the build is the same
`cargo build`, only for another target, and the platform's own runner is the right host for
it. It is a step of `build-rust` rather than a matrix over targets, which would repeat the
setup of every platform per target.

What stays in the repositories because it is about one project: soyokaze's conformance
suites (h2spec, Autobahn, interoperability with nginx and curl), VirtualCUBE's Qt window,
its Windows driver and installer and the guest tools CD, and nercone-infra/openssl's build
of OpenSSL itself. Each is a build or a test of something only that project has; a shared
input for any of them would be a hook in disguise (see "What a caller looks like"), and the parts they have in common with other
projects (checkout, toolchain, packages, artifacts) are already shared.

## One package, tested on every Python

A pure Python package is built once, with `python-version`, and `python-package` puts that wheel into
`dist/` for tests that install it. `test-python` used to build the package again with every Python
under test, and needed `python-build-version` for a package that does not build on all of them: fwid
keeps its sources in `src` next to the Rust crate, which only setuptools can map to the import name
`fwid`, and the `license = "MIT"` (PEP 639) that setuptools 77 and later require cannot be read by
the setuptools that run on Python 3.8. The wheel is `py3-none-any`, so testing the one that is
published on every version checks more than building one per version did. Whether the *sdist* builds
on every Python is not checked.

## Cross-built platforms

GitHub offers no runner for 32-bit x86, 32-bit ARM or RISC-V. A platform of the plan with
`cross: true` therefore uses the runner of a 64-bit platform of the same OS, and `actions/cross`
sets `CARGO_BUILD_TARGET` (plus the linker and, for ARM and RISC-V, a QEMU runner) in the job's
environment. *Chosen:* the environment, because every `cargo` command of every job then builds
for the target unchanged. *Set aside:* passing `--target` in each command (every job and every
caller input would need it). The cost is that the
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
extglob cannot span a `/`. Python wheels are built for the native platforms only.
RISC-V 32-bit is not offered: Rust has
only tier 3 targets for it and no Linux or Windows toolchain exists to link them on a runner.

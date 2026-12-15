# workflows

Shared GitHub Actions workflows of the nercone repositories: one `build`, one `test`, one `release`,
one `bench` and one `fuzz` for every project, whatever its languages. A repository keeps only thin
callers that say which jobs it needs and where its sources are.

| Workflow | Jobs |
|---|---|
| [`build.yml`](.github/workflows/build.yml) | `rust`, `python`, `android`: the environment the jobs below unpack instead of preparing it each |
| [`test.yml`](.github/workflows/test.yml) | `test-rust`, `test-rust-features`, `test-rust-miri`, `test-rust-docs`, `test-ffi`, `test-python`, `test-go`, `test-swift`, `test-js`, `test-android`, `test-docker`, `test-osv`, `test-rust-deny`, `test-codeql` |
| [`release.yml`](.github/workflows/release.yml) | `version`, `build-rust`, `build-rust-docs`, `build-python`, `build-android`, `build-docker`, `package`, `publish-rust`, `publish-python`, `publish-docker`, `bench` |
| [`bench.yml`](.github/workflows/bench.yml) | `bench-rust`, `bench-python` |
| [`fuzz.yml`](.github/workflows/fuzz.yml) | `fuzz-rust` (every target of a cargo-fuzz crate) |
| [`plan.yml`](.github/workflows/plan.yml) | `plan`: whether a run for a release has anything to do |

Every job is off until the input of the same name is `true`.

```yaml
# .github/workflows/test.yml of a Python package
name: Test
on:
  push:
    branches: [main]
  pull_request:
  workflow_call:
permissions:
  contents: read
jobs:
  test:
    uses: nercone-dev/workflows/.github/workflows/test.yml@main
    with:
      test-python: true
      python-versions: "3.10 3.11 3.12 3.13 3.14"
```

Callers always use `@main`, the latest version.

- [docs/](docs/README.md): how to call each workflow, every input, the secrets, and the
  layout the repositories share.
- [.docs/](.docs/design.md): why the workflows are built the way they are.

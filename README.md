# workflows

Shared GitHub Actions workflows of the nercone repositories: one `test`, one `release`
and one `bench` for every project, whatever its languages. A repository keeps only thin
callers that say which jobs it needs and where its sources are.

| Workflow | Jobs |
|---|---|
| [`test.yml`](.github/workflows/test.yml) | `test-rust`, `test-rustdoc`, `test-ffi`, `test-python`, `test-go`, `test-swift`, `test-js`, `test-android`, `test-docker`, `test-osv` |
| [`release.yml`](.github/workflows/release.yml) | `version`, `build-rust`, `build-rustdoc`, `build-python`, `build-android`, `build-docker`, `package`, `publish-rust`, `publish-python`, `publish-docker`, `bench` |
| [`bench.yml`](.github/workflows/bench.yml) | `bench-rust`, `bench-python` |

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

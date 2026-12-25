# workflows

Shared GitHub Actions workflows of the nercone repositories, whatever their languages. A
repository keeps only thin callers that say which jobs it needs and where its sources are.

| Workflow | What it does | Jobs |
|---|---|---|
| [`build.yml`](.github/workflows/build.yml) | Builds everything a run needs, once: what is tested and what is released | `build-rust`, `build-rust-docs`, `build-rust-crates`, `build-python`, `build-android`, `build-docker` |
| [`test.yml`](.github/workflows/test.yml) | Checks what the Build made | `test-rust`, `test-rust-features`, `test-rust-miri`, `test-rust-deny`, `test-ffi`, `test-python`, `test-go`, `test-swift`, `test-js`, `test-android`, `test-osv`, `test-codeql` |
| [`release.yml`](.github/workflows/release.yml) | Publishes what the Build made | `version`, `sign-android`, `publish-rust`, `publish-python`, `publish-docker`, `package` |
| [`bench.yml`](.github/workflows/bench.yml) | Benchmarks what the Build made | `bench-rust`, `bench-python` |
| [`fuzz.yml`](.github/workflows/fuzz.yml) | Fuzzes every target of a cargo-fuzz crate | `fuzz-rust` |

Every job is off until the input of the same name is `true`. Only `build.yml` builds, and a
caller always calls it itself:

```yaml
# .github/workflows/release.yml of a Python package
jobs:
  build:
    uses: nercone-dev/workflows/.github/workflows/build.yml@main
    with:
      version-files: pyproject.toml
      build-python: true
  test:
    needs: build
    if: needs.build.outputs.skip != 'true'
    uses: ./.github/workflows/test.yml
  release:
    needs: [build, test]
    permissions:
      contents: write
    uses: nercone-dev/workflows/.github/workflows/release.yml@main
    with:
      version: true
      publish-python: true
      package: true
      release-files: python/*
    secrets:
      PYPI_API_TOKEN: ${{ secrets.PYPI_API_TOKEN }}
```

Callers always use `@main`, the latest version.

- [docs/](docs/README.md): how to call each workflow, every input, the secrets, and the
  layout the repositories share.
- [.docs/](.docs/design.md): why the workflows are built the way they are.

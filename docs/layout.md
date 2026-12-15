# Repository layout

The repositories that use these workflows share one layout, so a person or a tool that
knows one knows them all, and the workflows' defaults fit without settings.

```
README.md            what it is and how to use it
LICENSE
docs/                documentation for users (developers who use a library included)
.docs/               documentation for developers: design, and why
.github/
  workflows/
    test.yml         calls nercone-dev/workflows' build.yml (where there is something to prepare), then its test.yml
    release.yml      calls the repository's test.yml, then release.yml
    bench.yml        calls bench.yml (only where there are benchmarks)
    fuzz.yml         calls fuzz.yml (only where there is a fuzz crate)
  scripts/           scripts the workflows run that are particular to the project
  dependabot.yml     every manifest, and GitHub Actions; daily, minor and patch grouped
```

## Sources

The project's main implementation is at the root, in its language's usual layout:

| Kind | Layout |
|---|---|
| Python package | `pyproject.toml`, `uv.lock`, `src/<module>/`, `tests/` |
| Rust crate or workspace | `Cargo.toml`, `Cargo.lock`, `deny.toml`, `src/` or `crates/<crate>/`, `tests/`, `benches/`, `examples/`, and `fuzz/` (a cargo-fuzz crate, its own workspace) |
| C interface of a crate | `include/<name>.h`, tested by `tests/ffi.c` |
| Android application | `app/`, the Gradle wrapper and settings, and the Rust workspace in `crates/` |
| Docker images | `Dockerfile` (one stage per image), `docker-compose.yml`, `.env.example` |

Implementations in other languages, ports and bindings alike, are in
`ports/<language>/`, each in that language's usual layout: `ports/python/` for the Python
binding of a crate, `ports/rust/`, `ports/go/`, `ports/js/` for ports of a Python
reference. Data they share, such as test vectors, is at the root (`testdata/`).

Version numbers are written by the release (`version-files`), not by hand: the version in
the repository is whatever the last release said.

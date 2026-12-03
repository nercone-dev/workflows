# bench.yml

Benchmarks, by hand or from `release.yml`. Shared runners are too noisy for a fixed
threshold, so nothing compares numbers; a benchmark that fails or panics fails its job.
Results are uploaded as artifacts (`bench-rust-PLATFORM`,
`bench-python-VERSION-PLATFORM`).

| Input | Default | |
|---|---|---|
| `ref` | the commit of the run | The commit to benchmark |
| `bench-rust` | `false` | `cargo bench --locked <rust-features> <bench-args>` in `rust-directory`, its output written to `$BENCH_RESULTS` |
| `bench-python` | `false` | `python-bench-command` (default `uv run pytest --benchmark-only`) in `python-directory`, with every version of `python-versions` |
| `bench-env` | | Environment variables of the benchmarks, one `KEY=VALUE` per line |
| `bench-script` | | A script of the repository, run with bash after the benchmarks |
| `bench-timeout` | `90` | Minutes a job may take |

## bench-script

Runs from the repository root, after the benchmarks of each job, with:

| Variable | |
|---|---|
| `BENCH_KIND` | `rust` or `python` |
| `BENCH_PLATFORM`, `BENCH_OS`, `BENCH_ARCH`, `BENCH_TARGET` | The platform ([platforms.md](platforms.md)) |
| `BENCH_RESULTS` | The file the benchmark output is in (for Python, where the command may write it) |
| `BENCH_OUTPUT` | A directory uploaded with the results; put further results there |

It can summarize the results into `$GITHUB_STEP_SUMMARY`, and run what a benchmark of
the project needs beyond its harness, such as a server under load.

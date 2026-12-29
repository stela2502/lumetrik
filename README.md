# benchmark-runner

Cross-platform Rust command profiler for Linux, Windows and macOS. Extract this directory into the benchmark repository. Build with `cargo build --release` from this directory. Commit the generated Cargo.lock for reproducibility.

```sh
cargo build --release --target x86_64-unknown-linux-musl
```
Requires the installed Rust target and MUSL linker. Native builds use `cargo build --release` (Windows executable has `.exe`).

From the benchmark repository root:

```sh
apptainer exec images/seurat.sif ./benchmark-runner/target/x86_64-unknown-linux-musl/release/benchmark-runner --output results/seurat -- Rscript workflows/seurat/analysis.R
```

Use the same runner for Python and sc-analysis, or execute it directly on the host. Output directory should be unique per run; existing output files are overwritten. Child stdout/stderr go directly to files, avoiding pipe deadlocks. No shell is inserted. Standard input is closed.

Outputs: command.json, system.json, resources.tsv, processes.tsv, stdout.log, stderr.log, summary.json. Memory units are bytes, elapsed time seconds, CPU percent may exceed 100 across cores. Linux PSS/USS/swap come from smaps_rollup; missing values are blank, and aggregate private metrics are blank if any process is unreadable. System memory is equivalent in purpose to free, not container-exclusive. RSS sum can double count shared pages. CPU and I/O samples are not lifetime totals; CPU first sample may be zero. Sampling is best effort, and short-lived or detached descendants can escape detection. Monitoring stops when the launched root exits; use commands that wait for their workers. Sampled peaks are lower bounds, and the RSS integral covers only intervals between nonempty samples. No claim of identical memory accounting across OSes. No cgroup or Windows Job Object containment yet. Polling adds overhead; measure it separately. The runner is excluded from process-tree metrics but not system-wide memory.

## Smoke tests

`cargo test` runs the integration tests. Native compilation and MUSL/Apptainer execution should be verified before publication.

## Tagged releases

Every push to main and pull request builds and tests the five native release
targets in GitHub Actions. A pushed tag `vX.Y.Z` must match the Cargo package
version. After all five targets pass, Actions publishes the tested executables,
SHA256 files, Rust toolchain/build metadata and a Linux amd64/arm64 OCI image.
Do not move a published tag: bump Cargo.toml and Cargo.lock for each new release.

For the first release, from the repository root:

```sh
git tag -a v0.1.0 -m "benchmark-runner 0.1.0"
git push origin v0.1.0
```

Wait until the GitHub Actions workflow and GitHub release are complete. On
Indigo, no Rust toolchain is required:

```sh
git pull
make runner
make verify APPTAINER=singularity
singularity exec --cleanenv images/lumrik-v1.6.0.sif \
  ./bin/benchmark-runner-v0.1.0-x86_64-unknown-linux-musl \
  --output results/lumrik-smoke -- sc-analyse --version
```

`make setup` also installs the pinned runner. Override `RUNNER_VERSION` when
deliberately using a different release. Keep the downloaded SHA256 provenance
file in Git; the first install trusts the published GitHub release checksum,
and subsequent installs compare it against the retained file.

A standalone OCI image is also available for simple workloads:

```sh
singularity pull benchmark-runner-v0.1.0.sif \
  docker://ghcr.io/stela2502/benchmark-runner:v0.1.0
singularity exec benchmark-runner-v0.1.0.sif benchmark-runner --version
```

For scientific benchmarking, prefer the static runner binary **inside each
tool's own container**, so it can observe that tool's child processes and the
tool's dependencies are available. The standalone image does not contain
Lumrik, R or Python. Use unique result directories and validate measurements
on an allocated compute node.

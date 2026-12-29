# Lumetrik

Lumetrik is a lightweight, cross-platform Rust process-tree resource profiler for reproducible computational benchmarking on Linux, Windows and macOS. Build from the repository root with `cargo build --release --locked`. The committed Cargo.lock is used for reproducibility.

```sh
cargo build --release --locked --target x86_64-unknown-linux-musl
```
Requires the installed Rust target and MUSL linker. Native builds use `cargo build --release` (Windows executable has `.exe`).

From an analysis project, use a downloaded static release executable (make it executable with chmod +x):

```sh
apptainer exec images/seurat.sif ./bin/lumetrik-v0.1.0-x86_64-unknown-linux-musl --output results/seurat -- Rscript workflows/seurat/analysis.R
```

Use the same runner for Python and sc-analyse, or execute it directly on the host. Output directory should be unique per run; existing output files are overwritten. Child stdout/stderr go directly to files, avoiding pipe deadlocks. No shell is inserted. Standard input is closed.

Outputs: command.json, system.json, resources.tsv, processes.tsv, stdout.log, stderr.log, summary.json. Memory units are bytes, elapsed time seconds, CPU percent may exceed 100 across cores. Linux PSS/USS/swap come from smaps_rollup; missing values are blank, and aggregate private metrics are blank if any process is unreadable. System memory is equivalent in purpose to free, not container-exclusive. RSS sum can double count shared pages. CPU and I/O samples are not lifetime totals; CPU first sample may be zero. Sampling is best effort, and short-lived or detached descendants can escape detection. Monitoring stops when the launched root exits; use commands that wait for their workers. Sampled peaks are lower bounds, and the RSS integral covers only intervals between nonempty samples. No claim of identical memory accounting across OSes. No cgroup or Windows Job Object containment yet. Polling adds overhead; measure it separately. The runner is excluded from process-tree metrics but not system-wide memory.

## Smoke tests

`cargo test` runs the integration tests. Native compilation and MUSL/Apptainer execution should be verified before publication.

## CI and release

GitHub Actions compiles and tests the native release targets on Linux (static
MUSL x86-64 and ARM64), Windows x86-64, and macOS (Intel; Apple Silicon temporarily disabled in CI).
Pushing a tag matching the version in Cargo.toml automatically publishes
versioned executables, SHA256 files, build metadata and a multi-architecture
Linux OCI image.

For the first release, from the repository root:

```sh
git tag -a v0.1.0 -m "lumetrik 0.1.0"
git push origin v0.1.0
```

For subsequent releases, update Cargo.toml and Cargo.lock before creating
the corresponding tag. Do not move an already published release tag.

On Linux x86-64, download the verified binary without installing Rust:

```sh
version=v0.1.0
asset="lumetrik-$version-x86_64-unknown-linux-musl"
base="https://github.com/stela2502/lumetrik/releases/download/$version"
curl --fail --location --remote-name "$base/$asset"
curl --fail --location --remote-name "$base/$asset.sha256"
sha256sum --check "$asset.sha256"
chmod +x "$asset"
"./$asset" --output results/smoke -- sleep 1
```

Save the published checksum with the experimental provenance. For use on
ARM64, replace the target with aarch64-unknown-linux-musl.

The standalone container image (enable public package visibility on GHCR
if needed for anonymous pulls):

```sh
singularity pull lumetrik-v0.1.0.sif \
  docker://ghcr.io/stela2502/lumetrik:v0.1.0
singularity exec lumetrik-v0.1.0.sif lumetrik --version
```

For benchmarks, use the released static Linux binary inside each target
application's own container. The standalone runner image does not contain
R, Python or Lumrik.

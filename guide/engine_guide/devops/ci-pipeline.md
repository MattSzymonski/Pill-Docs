# Continuous integration

## Summary

CI runs one script. `.github/workflows/ci.yml` checks out the repository on `windows-latest` and runs
`python devops/ci_cd/verify.py --keep-going`; the script holds the list of checks, so a step added there runs
in CI with no edit to the workflow. The same script is what a person runs before opening a pull request, so
CI and a local run execute the same commands.

The heavy end-to-end lanes - hot reload and the benchmark - are in `.github/workflows/nightly.yml`, which
drives real host processes and real builds.

## At a glance

| Question | Answer |
| --- | --- |
| What runs on a push? | `ci.yml`: the whole gate, on `main` and `golden` and on pull requests into them |
| What does the gate run? | `devops/ci_cd/verify.py`: formatting, clippy in every posture, licenses, unit tests, the lint suites, the renderer and host suites, the editor suites, rustdoc |
| How long does it take? | About a minute in `--quick` on a warm cache; the whole gate is dominated by the editor lane at about fifteen minutes |
| What runs overnight? | `nightly.yml`: the hot-reload suites and the benchmark, by hand until the schedule is turned back on |
| Where is the check list? | `devops/ci_cd/verify.py` only. The workflow names the script, never the individual commands |

## Which workflows are there?

Three, each with one job.

| Workflow | Runs on | What it does |
| --- | --- | --- |
| `ci.yml` | a push to `main` or `golden`, a pull request into either, or by hand | installs the toolchain the gate needs, then runs the whole gate |
| `nightly.yml` | by hand (the daily schedule is commented out) | builds the windowed host, runs `run_all.py --set nightly`, then the hot-reload benchmark, and uploads the logs |
| `cla.yml` | by hand | prints where the CLA is verified. The check itself is the CLA Assistant GitHub App, which reports `license/cla` |

### What does `ci.yml` install before it runs the gate?

Each tool is there because a step would otherwise quietly test less than it claims:

- **`rustfmt` and `clippy`** - the formatting and linting steps.
- **The `wasm32-unknown-unknown` target** - the `wasm-clippy` step type-checks the player and the web frontends for the browser.
- **`cargo-nextest`** - the two unit-test steps run through it when it is installed, and fall back to `cargo test` when it is not. CI installs it, so the fallback cannot quietly become the CI lane.
- **`cargo-about`** - the `licenses` step checks every dependency's license against `modules/about.toml`.

`Swatinem/rust-cache` caches `modules/`, which is the workspace, so a run does not rebuild the dependency
graph from scratch.

### Why one step instead of one job per check?

Because the check list lives in the script, and CI must not drift from it. The workflow has a single
`verify.py --keep-going` step, and the script prints each check as a collapsible log group plus a PASS/FAIL
table. Under GitHub Actions (`GITHUB_ACTIONS=true`) the table is also written to the job summary, so a run
shows every check without a log search.

`--keep-going` is right for CI and wrong for iterating: CI wants every failure in one run, and a person
fixing a change wants the first one and then a rerun.

## What does the gate check?

`python devops/ci_cd/verify.py --list` prints the steps and their commands; the table below groups them. All
cargo steps run from `modules/`, and all Python steps run from the repository root.

| Group | Steps | What they protect |
| --- | --- | --- |
| Formatting and lints | `fmt`, `clippy`, `coding-standards`, `suite-standards` | `cargo fmt --check`, then `clippy -D warnings` over every target; the comment and layout lint and the test-suite lint, each self-tested first |
| Feature postures | `check-development`, `check-shipping`, `check-rendering`, `wasm-clippy` | the engine compiles with the `development` feature, without default features for shipping, with `rendering`, and for `wasm32` |
| Dependencies | `licenses` | every dependency's license, against `modules/about.toml` |
| Unit tests | `test`, `test-development`, `test-shipping-engine`, `test-metrics` | the default lane with no `development` feature, the development lane, the shipping posture's refusal to migrate a layout, and the metrics posture |
| Workspace rules | `renderer-boundaries`, `engine-layout`, `keycode-mirror`, `asset-metadata`, `bundle-stub`, `engine-exports`, `engine-feature-drift`, `wrapper-entry-points` | only GPU modules link wgpu; the engine core never links the facade; the C# key table matches; no orphaned `.meta` and no duplicate guids; no shipping-bundle generation is committed; the engine DLL stays under the Windows export limit; host and module builds resolve the same engine features; a generated wrapper exports every entry point |
| Suites | `theme`, `renderer-chains`, `renderer-shaders`, `resource-layout`, `manager-settings`, `host-switches`, `extension-examples`, `log-contract` | the game UI's theme end to end; a committed `.pipeline` runs the frame; an edited `.hlsl` reaches the GPU; a resource survives, drops or rebuilds across a reload; a manager's settings are applied and kept; each host switch stops what it names; every extension example builds and runs headless; the log tokens the suites wait for exist |
| End to end | `editor` | `test_editor_revision.py`, then the built `pill_editor` runs `test_editor_egui.py`, `test_editor_tools.py` and `test_editor_reload_eviction.py` |
| Documentation | `doc` | `cargo doc --workspace --no-deps`, so a broken intra-doc link fails the gate |

### Why does the gate stop at the first failure even under `--keep-going`?

A failing quick step - formatting, clippy or one of the lints - ends the run. The slow steps after it cannot
say anything about a change that does not yet lint, and twenty minutes of them after a three-second
formatting failure is pure waste.

### What does `--changed` skip?

A step that declares source paths runs only when a changed file matches one of them. Today that is
`engine-feature-drift`: it resolves what the Cargo manifests produce, so a change that touches no manifest
cannot affect it and skips it.

## What does the nightly workflow run?

`.github/workflows/nightly.yml` is for lanes too slow to run on every push:

1. Builds the windowed host: `cargo build -p pill_standalone --features rendering`.
2. Runs the nightly suites: `python devops/tests/run_all.py --set nightly --keep-going`, and beside it the `nightly-allowed-to-fail` set, which carries a known drift and is captured rather than failing the run.
3. Runs the hot-reload benchmark, three iterations.
4. Uploads every `.log` the run wrote, so a later run still has this one's output to compare against.

The runner needs Rust stable, Python 3 and the .NET 10 SDK. The daily schedule is commented out; the workflow
runs from the Actions tab through `workflow_dispatch`.

## How do I run the gate myself?

Run from the repository root:

```powershell
python devops/ci_cd/verify.py --quick          # the inner loop: formatting, clippy, the lints
python devops/ci_cd/verify.py --list           # the steps and their commands
python devops/ci_cd/verify.py --only renderer-boundaries asset-metadata
python devops/ci_cd/verify.py --failed         # the steps that failed last time, plus the quick ones
python devops/ci_cd/verify.py                  # everything; the editor lane dominates
```
```bash
python devops/ci_cd/verify.py --quick
python devops/ci_cd/verify.py --list
python devops/ci_cd/verify.py --only renderer-boundaries asset-metadata
python devops/ci_cd/verify.py --failed
python devops/ci_cd/verify.py
```

`--quick` keeps only the steps marked quick. It is about a minute on a warm cache and catches most mistakes
before the full run. The editor lane never runs in `--quick`.

`--failed` reads `local/ci/verify-last-run.json`, which the previous run wrote, and reruns the steps that
failed plus the quick ones - the narrow rerun after a red gate.

### How do I read the result?

Every run ends with a PASS/FAIL table: each step, its status and how long it took. A step's own output is a
group above the table. The exit status is `0` when every selected step passed, `1` when any failed or was
skipped after a failure, and `2` on a usage error.

> **Example:** the gate fails in `renderer-boundaries`. Read that group, fix the module that gained a wgpu
> dependency, then rerun `python devops/ci_cd/verify.py --failed`. The rerun does the quick steps and
> `renderer-boundaries` - not the editor lane.

### What about the shell scripts and the Docker image?

They were retired. `devops/ci_cd/verify.py` replaced the shell suites (`run_basic_tests.sh`,
`run_examples_tests.sh`, `run_pill_launcher_tests.sh`, `common.sh`), the prebuilt `PillLauncher` and the
Docker CI image. There is now one list of checks, written in Python, that runs the same way on a laptop, on
the bench and on the runner.

## Where is this in the code?

| What | Where |
| --- | --- |
| The per-commit workflow | `.github/workflows/ci.yml` |
| The nightly workflow | `.github/workflows/nightly.yml` |
| The gate itself: the step list, `--quick`, `--only`, `--failed`, the PASS/FAIL table | `devops/ci_cd/verify.py` |
| Which suites the nightly set runs | `devops/tests/run_all.py` (the `SETS` table) |
| The settings nextest runs with | `modules/.config/nextest.toml` |
| The license inventory the `licenses` step reads | `modules/about.toml` |

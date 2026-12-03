# Profiling inside the engine

## Summary

Pill's profiling is a thin layer in `pill_core` over the Tracy client. Call sites use macros such as `profile_scope!`, which turn into nothing unless a Cargo feature enables them, and record nothing unless a Tracy viewer is connected. Every module reports through the one Tracy client inside `pill_core.dll/.so`, so the host, the extensions, the project and every hot patch appear on the same timeline.

A run that has no Tracy - a device image, or a console someone is reading - can print the frame breakdown instead: a few lines every few seconds, with the frame's time and each step's and system's share of it. See [What if there is no Tracy at all?](#what-if-there-is-no-tracy-at-all).

## At a glance

```text
 project / extension / hot patch DLL          pill_core.dll/.so (one copy per process)
 ┌───────────────────────────────┐            ┌──────────────────────────────────────┐
 │ let _zone = profile_scope!(…) │──calls───▶ │ TracyZone ─▶ DirectZone (#[inline(never)])
 │ profile_plot!(…)              │            │   └─▶ tracy-client ─▶ Tracy C client ─┼──TCP──▶ Tracy viewer
 └───────────────────────────────┘            │ TracyLayer (tracing)  metrics recorder│
                                              └──────────────────────────────────────┘
 pill_master_renderer DLL ── GPU timestamps ─▶ GpuTimeline (in pill_core) ───────────┘
```

| Source of data                         | Where it is produced                          | How it reaches Tracy                               |
| -------------------------------------- | --------------------------------------------- | -------------------------------------------------- |
| CPU zones                              | `profile_scope!`, `profile_scope_fine!`       | `TracyZone`, opened through the Tracy client       |
| Frames                                 | `Engine`'s update loop                        | `profile_frame_mark!` and the secondary frame marks |
| Plots of engine numbers                | `Engine::emit_frame_telemetry`                | `profile_plot!`                                    |
| `metrics` gauges and histograms        | `metrics::gauge!` and friends, any crate      | the `pill_core::metrics` recorder                  |
| GPU pass times                         | the renderer's `Profiler`                     | `GpuTimeline`                                      |
| Allocations (optional)                 | the global allocator                          | `tracy_client::ProfiledAllocator`                  |

## Why is profiling a compile-time feature?

Profiling is a compile-time feature so that a build without it carries no profiling code at all.

`pill_core/src/profiling/` is the shared front, and `tracy_backend.rs` in it is the Tracy half. With `profiling` or `profiling-minimal` the backend calls into `tracy-client`; without either feature a second version of the backend provides the same names as empty stubs, and the guard (`ScopeGuard`, once named `TracyZone`) is an empty struct the compiler drops. `init()` does nothing and every macro expands to nothing or to a stub call.

This matters for shipping mode. A shipped project has no Tracy code, no Tracy thread and no listening socket, and nobody has to remove profiling calls from the code before shipping.

`profiling` and `profiling-minimal` cannot be enabled together. `profiling/mod.rs` stops the build with a `compile_error!` when both are on, because each one selects a different set of Tracy capabilities.

## Why does a zone cost almost nothing while Tracy is closed?

A zone checks first whether anyone will receive it, and does no other work when nobody will.

Pill builds the Tracy client in on-demand mode (`tracy-client/ondemand`). In that mode the client collects nothing until a viewer connects. On top of that, every zone asks `lane_wanted()` before it does anything else. `lane_wanted()` returns `false` unless the Tracy client is running, a viewer is connected, and the zone's lane is switched on (see the next section).

Dynamic zone names are built inside a closure that only runs after that check passes:

```rust
let _zone = profile_scope!("system: {}", registered_system.name);
// expands to TracyZone::new_dynamic_lazy(|| format!("system: {}", ...), ...)
```

> **Example:** the scheduler opens one `system: <name>` zone for every ECS system in every update. With Tracy closed, each of those zones is one call to `lane_wanted()`, which returns `false`. No string is formatted and nothing is allocated. Once Tracy connects, the same call sites start formatting names and sending zones.

## What are the coarse and fine lanes?

Every zone belongs to one of two lanes, and each lane can be switched on separately from the normal log level.

| Lane   | `tracing` target  | Opened by              | On when                           |
| ------ | ----------------- | ---------------------- | --------------------------------- |
| coarse | `profile::coarse` | `profile_scope!`       | any build with Tracy enabled      |
| fine   | `profile::fine`   | `profile_scope_fine!`  | only with `profiling-fine`        |

The lanes exist because fine-grained zones disturb what they measure. A zone around a tiny loop body can cost more than the loop body itself. The fine lane keeps that detail available for an investigation without slowing down ordinary profiling.

The switch is a `tracing` filter. When the player sets up telemetry with the `profiling` feature, it calls `TelemetryBuilder::with_tracy(true)`, and with `profiling-fine` also `with_fine_profiling(true)`. The builder then adds a `tracing_tracy::TracyLayer` with its own filter. That filter turns on `profile::coarse` at `TRACE`, and `profile::fine` too when fine profiling was asked for. `lane_wanted()` asks `tracing::enabled!` about the lane's target, and the installed filters answer.

Two consequences follow from using a separate filter:

- The `logging:` level in `project_settings.yaml` does not affect profiling. A project that logs only warnings still gets every coarse zone.
- Ordinary log lines do not pass the Tracy layer's filter, so the log does not flood Tracy's message list.

## Why are zones not plain `tracing` spans?

A zone is opened through the Tracy client directly because a `tracing` span cannot change its name or text after it is created.

`tracing` fixes a span's name, and the fields Tracy shows, when the span is created. Pill's zones need more than that. `profile_scope!` accepts details that are attached after the zone opens, such as the entity count on the `frame` zone. These details reach Tracy as zone text, through `TracyZone::text`. The `TracyLayer` is still installed, but the engine does not open its zones as `tracing` spans. The layer's jobs are to start the Tracy client and to carry the lane filter.

## Why does every Tracy call go through `#[inline(never)]` functions?

The Tracy C functions exist only inside `pill_core.dll/.so`, and that DLL exports only Rust symbols. A call to Tracy's C API compiled into another DLL would fail to link.

In development mode, `pill_core` is a shared Rust `dylib`. It contains the Tracy C client, but its export table lists Rust functions only, not the C functions such as `___tracy_emit_zone_begin`. Most profiling calls are small and generic, so the compiler would happily inline them into whatever DLL uses them. If that happened in an extension or project DLL, the DLL would contain a direct call to a C symbol it cannot find, and linking would fail with `undefined symbol ___tracy_emit_zone_*`.

To prevent this, every call into Tracy's C API sits in a function in `pill_core` that is marked `#[inline(never)]`:

- `DirectZone::open` opens the zone.
- `DirectZone::text` adds zone text.
- `DirectZone::drop` closes the zone.
- `lane_wanted` checks the connection and the lane.

The `tracy_client::Span` inside `DirectZone` is wrapped in `ManuallyDrop` for the same reason. Without it, the span's drop code would be generated in whichever DLL ends the zone, and that drop code calls Tracy's C API. With `ManuallyDrop`, the span is only dropped inside `DirectZone::drop`, which lives in `pill_core`.

The macros themselves can be inlined anywhere. They only build arguments and call the `#[inline(never)]` functions.

## How do all modules share one Tracy connection?

The Tracy client handle lives in a `static` inside `pill_core.dll/.so`, and the engine core is loaded once per process.

The Tracy client starts when the player sets up telemetry: `TracyLayer::default()` calls `tracy_client::Client::start()`. Until then, `Client::running()` returns `None` and every zone stays empty. `pill_core::profiling::client()` keeps a second handle in a `OnceLock<Client>` for the plots, messages and secondary frame marks, and `Client::start()` returns the same running client again. Because every module links the same `pill_core.dll/.so`, there is only one client per process.

> **Example:** you hot reload the project while Tracy is connected. The host unloads the old project DLL and loads the new one. The new DLL's `profile_scope!` calls reach the same client in `pill_core.dll/.so`, so Tracy keeps one continuous capture across the hot reload. A hot patch behaves the same way: the patched function is compiled into a patch DLL, and its zones go through `pill_core` too.

## What does the engine record on its own?

The engine marks every update as a frame, opens zones for its own steps, and plots its internal counts.

**Frames.** Tracy groups data into frames. In `Engine`'s update loop:

- `profile_frame_mark!()` ends the main frame at the end of the update's work.
- `profile_secondary_frame_mark!("scripts")` and `profile_secondary_frame_mark!("commands")` mark the end of the script step and the deferred-command step. Tracy shows them as two extra frame sets.
- `profile_non_continuous_frame!("engine init")` covers engine start-up once.
- `profile_thread!("main")` names the main thread.

The `frame` zone wraps the update's work but not the wait for the frame budget. `Engine::wait_for_frame_budget` runs after the zone ends, so a capped frame rate does not look like slow work.

**Zones.** The main ones are the `frame` zone, `update scripts`, `execute commands`, the scheduler's batch zones, and one `system: <name>` zone per ECS system. That last zone carries the ECS system's last run tick and its average duration as zone text.

**Zone colors.** Tracy colors a zone by its thread unless the zone sets its own color, so all work on one thread looks the same. The `system: <name>` zone of an ECS system the project registered (`SystemOwner::PROJECT`) is drawn in `PROJECT_SYSTEM_ZONE_COLOR`, a blue, so the project's code stands out from the engine's and the extensions' work. Any call site can choose a color with `profile_scope!(color = 0xRRGGBB, "name {}", value)`. `DirectZone::open` sets it with `Span::emit_color` right after opening the zone, inside `pill_core`, and color `0` (`DEFAULT_ZONE_COLOR`) is never sent, so the viewer keeps its own choice. Query iteration (`query/iter.rs`), archetype changes and command application add their own zones.

**Plots.** `Engine::emit_frame_telemetry` sends one value per update to Tracy plots, including `entity_count`, `archetype_count`, `frame_time_us`, `memory_estimate_kb`, `component_types`, `resource_count`, `registered_systems`, `execution_batches` and `commands_executed`.

**Parallel use.** After the ECS systems run, `emit_parallel_utilization_plots` turns the systems' durations, the update's wall time and the Rayon thread count into two plots:

- `parallel_utilization_pct` - how much of the available thread time the ECS systems used.
- `batch_packing_pct` - how evenly the ECS systems of each parallel batch share their work.

Plots, zone text, messages and thread names need full `profiling`. `profiling-minimal` records zones and frame marks only.

## What if there is no Tracy at all?

A device image has no Tracy, and most desktop runs have no viewer attached. The
same zones can still be measured: the scope recorder turns every zone into a
node of one per-frame tree, written to the metrics export, and every single
zone into a span line in a second file.

### The switch

`engine.scope_profiling` in `project_settings.yaml` is a table: one `level:`
and any number of `targets:`, each a module path and a level.

```yaml
engine:
  scope_profiling:
    level: standard                          # every zone (off | standard | detailed)
    targets:                                 # per module path, applied last
      pill_engine_core::ecs::query: detailed
      pill_physics: detailed
      pill_renderer: off
```

The three levels:

| Level      | Records                                                             |
|------------|---------------------------------------------------------------------|
| `off`      | nothing                                                             |
| `standard` | the coarse lane: the frame, each system, each renderer stage        |
| `detailed` | both lanes, including the per-entity zones (the fine lane)          |

A target names a module path - what `module_path!()` returns - and covers that
module and everything below it, matched at a `::` boundary, so `pill_renderer`
covers `pill_renderer::renderer` and never `pill_renderer_api`. The longest
matching target wins, and a call site no target matches takes `level`. Two
targets for one module are not needed: the longer path is the one that applies.
A table that names only targets records everything at `standard` except what
the targets say.

The value is read once, before the engine starts. The run logs what it applied:

```text
scope profiling | level=standard targets=1
scope profiling | target=pill_renderer level=off
```

A project that writes neither a level nor a target is unconfigured: the
recorder stays off and Tracy keeps its own gate. Once the table names a level
or a target, it is the only gate for both backends, so `pill_renderer: off`
draws no Tracy zone for that module either. `detailed` on a module is the same
as `standard` in a build without `profiling-fine` or `metrics`, because the
fine call sites do not exist there.

Each call site resolves its level once and caches it, tagged with the
configuration's generation, so entering a zone costs one atomic load and an
unchanged table is never re-resolved; a replaced table is picked up on the next
entry, and a hot-reloaded image starts with fresh call sites and resolves
again.

The level can also come from the environment:
`PILL__ENGINE__SCOPE_PROFILING__LEVEL` overrides `level:` (the value is a row
of the settings schema like any other), and the older
`PILL__ENGINE__SCOPE_PROFILING` is still read as the level when the new one is
absent, with a warning naming the new variable. Targets are file-only, the way
`host.logging.targets` is: a table cannot be set from one variable.

A build without the `metrics` feature records nothing; asking it for a level
logs one warning that nothing will be recorded into the export.

### What is recorded

The coarse lane holds zones that run a bounded number of times per frame: the
frame phase, each system, each renderer stage. The fine lane holds the
per-entity zones - the component and resource accessors, the structural
changes and the per-archetype query zones - which run once per call or per
entity and would otherwise drown the frame.

A node is `(parent node, call site, name)`. A call site's identity is its name,
function, file and column, not its line, so a module reload or a hot patch that
moves a zone keeps its node. Each thread keeps its own stack and its own
totals; the end-of-frame step merges them once, after the `frame` zone has
closed. A zone that ends out of order - what a managed invocation that leaves
one open produces - closes the zones above it first. A node with no enclosing
zone is a root, tagged by the kind of thread it opened on: the frame thread, or
another one. The other threads' roots are summed as CPU time.

### The outputs

With `PILL_METRICS_EXPORT=<file>`, the export the frame metrics already use
gains three kinds of line:

```text
{"t":1.25,"kind":"scope_node","node":17,"parent":4,"name":"system: curl_noise",
 "function":"…","file":"…","line":2470,"lane":"coarse","root":"frame"}
{"t":1.25,"kind":"scope","node":17,"inclusive_ms":[2.1,2.0],"self_ms":[1.9,1.8],"calls":[1,1]}
{"t":1.25,"metric":"profile.overhead_ms","kind":"histogram","values":[0.02]}
```

A `scope_node` line is written once per node; each `scope` line carries one
inclusive, self and calls value per frame the flush covered;
`profile.overhead_ms` is the measured cost of recording the frame's zones. The
export's format version stays 1 because readers already keep kinds they do not
know.

Every system that ran is exported as `ecs.system_time_ms{system=<name>}`,
scopes on or off, so a per-system breakdown never needs the recorder.

`PILL_SPAN_EXPORT=<file>` writes the span stream: a header, a `call_site` table
and a `thread` table written once each, then one line per zone:

```text
{"kind":"span","s":7,"n":12,"p":6,"th":0,"b":1000,"e":250000}
```

`s` is the span, `n` its node, `p` its parent span, `th` its thread and `b`/`e`
its start and end in nanoseconds. The writer drains a bounded per-thread buffer
on its own thread; when the buffer is full the span is dropped and a running
`dropped` total is written, so a recording thread never waits on the file.

### What it costs

A zone reads one clock on entry and one on exit while recording, and one shared
lock is never taken on the zone path: each thread writes only its own totals.
On the pills demo (100,000 entities), with five three-second windows a side:

| Posture  | Frame time, scopes off | Frame time, scopes standard | Verdict |
| -------- | ---------------------- | ------------------------- | ------- |
| headless | 28.8 ms                | 27.3 ms                   | within noise |
| windowed | 35.0 ms                | 36.0 ms                   | +3.0%, within noise |

The worst frame of the windowed run regressed by 19%, which is the tail the
recorder's per-zone cost lands in; decimation is the follow-up once that
matters. A cycle counter measured against the platform clock changed no metric
significantly, so the recorder reads `pill_core::platform::Instant`.

### Reading the tree

Pill Lab's `pills_iteration` and `pills_windowed` record the tree: one metric
per node, one tree breakdown per node whose phases are its children plus its
own work, one breakdown per root thread kind, and the per-system breakdown.
`--no-scopes` runs the same benchmark with the recorder off, and a comparison
across the two warns that its verdicts cross measurement levels.

## How do `metrics` values reach Tracy?

The `metrics` feature installs one recorder that forwards gauges and histograms to Tracy plots.

`pill_core::metrics::install_metrics` installs a process-wide `metrics::Recorder`. After that, `metrics::gauge!`, `metrics::counter!` and `metrics::histogram!` from any crate record into it. The player records `engine.frame_time_ms` and `engine.fps`, and the engine records `ecs.entities`, `ecs.archetypes`, `ecs.systems` and `ecs.components`.

The recorder keeps no copy of the values. A value reaches a Tracy plot when a viewer is connected and is dropped otherwise.

Tracy needs a plot name with a `'static` lifetime, but metric names are built at runtime. The recorder therefore leaks one `PlotName` per metric name and caches it, so each name is leaked once, not once per value.

## How does GPU time reach Tracy?

The renderer measures its passes with GPU timestamp queries and sends the results to a `GPU` timeline in Tracy.

GPU profiling only runs when `PILL_GPU_PROFILE` is set, because the queries cost GPU time in every update. When it is set and the device supports `TIMESTAMP_QUERY` and `TIMESTAMP_QUERY_INSIDE_ENCODERS`, the renderer creates a `Profiler` (`pill_master_renderer/modules/runtime/gpu/src/profiler.rs`).

The profiler records each update's queries into one slot of an eight-slot ring, and reads a slot back only after the GPU has finished with it. No update waits for a readback. If a slot is still waiting when its turn comes again, that update records no queries rather than overwrite results that have not been read.

The Tracy side follows the viewer's connection:

1. When a viewer connects, the profiler reads a starting GPU timestamp and creates a `GpuTimeline` named `GPU`. Reading that timestamp submits work and waits for it, so it stalls once per connection.
2. Each pass becomes a `GpuTimelineSpan`. When its timestamps arrive, the span uploads them to the timeline.
3. When the viewer disconnects, the profiler drops the timeline and discards the spans still waiting. Those spans belong to a timeline the viewer no longer knows.

Independently of Tracy, the renderer also logs pass times and shader invocation counts every 120 updates while `PILL_GPU_PROFILE` is set.

## Exceptions and limitations

**`profiling-memory` works only when everything is linked into one executable.** It installs `tracy_client::ProfiledAllocator` as the `#[global_allocator]` in `pill_engine_core`, so Tracy's memory view sees every allocation. A global allocator is generic code that calls Tracy's C API directly, so each DLL that links it gets its own copy. In development mode, the extension and project DLLs cannot link those C calls, for the same reason described above. The feature therefore only links into a build where everything is one image, which in practice means shipping mode. Every allocation is recorded; `PROFILING_MEMORY_ALLOCATIONS_SAMPLING_FREQUENCY` (10) only sets how deep a callstack is kept for each one.

**`profiling-verify` is for checking the instrumentation.** It adds `tracy-client/verify`, which checks that zones open and close correctly. It costs about 50% overhead, so its timings are not useful.

**The editor can be profiled too.** `pill_editor` declares its own `profiling` and `profiling-fine` features, which forward to `pill_player` and `pill_development_host` exactly as `pill_standalone`'s do. The feature lives on the editor on purpose: an editor host anchors every module and project build to its own package, and `host_posture_features` passes whichever level the running binary was built with, so the shell, the extensions and the project resolve the same graph and report to the one client. The editor's own UI refresh path carries zones - one per dock tab (`tab: <name>`), the egui pass, the tessellation, and the overlay's paint and present - and marks one named secondary frame, `UI refresh`, per redraw. It is a secondary frame because the engine already marks a primary frame per world frame, and the editor runs exactly one of those per redraw.

**The web build has no Tracy.** The web build does not enable a profiling feature, so every profiling call in a page compiles to the no-op stubs.

**System-wide data needs administrator rights.** `profiling` enables Tracy's sampling, context switch and system tracing. Windows only allows Tracy to collect context switches and system-wide samples when the process runs as administrator. On Linux Tracy reads them through the kernel's perf events, which need root or a relaxed `kernel.perf_event_paranoid` setting (for example `sudo sysctl kernel.perf_event_paranoid=-1`). Without that, zones, frames and plots still work.

**The viewer must match the client.** `tracy-client` 0.18.4 bundles the Tracy 0.13.1 client (`tracy-client-sys` 0.28.0). Only a 0.13.x viewer can connect.

## Configuration

**Features**, from the frontend down to the engine core:

| Crate                   | Feature            | Turns on                                                                       |
| ----------------------- | ------------------ | ------------------------------------------------------------------------------ |
| `pill_standalone`       | `profiling`        | `pill_player/profiling`, `pill_development_host?/profiling`                    |
| `pill_standalone`       | `profiling-fine`   | the same with `profiling-fine`                                                 |
| `pill_standalone`       | `metrics`          | `pill_player/metrics`, `pill_development_host?/metrics`                        |
| `pill_editor`           | `profiling`        | `pill_player/profiling`, `pill_development_host/profiling`                     |
| `pill_editor`           | `profiling-fine`   | the same with `profiling-fine`                                                 |
| `pill_player`           | `profiling`        | `pill_engine/profiling`, `pill_core/tracy`                                     |
| `pill_development_host` | `profiling`        | `pill_engine/profiling`, `pill_core/tracy`, `pill_player/profiling`            |
| `pill_engine`           | `profiling`, `profiling-fine`, `profiling-minimal`, `profiling-memory`, `profiling-verify`, `metrics` | the matching `pill_engine_core` features |
| `pill_engine_core`      | `profiling`        | `tracy-client` with sampling, context switches, system tracing, on-demand, code transfer, callstack inlines and the crash handler; `pill_core/profiling`, `pill_core/tracy` |
| `pill_core`             | `profiling`        | the zones, plots, messages and threads in `profiling/`                         |
| `pill_core`             | `tracy`            | the `tracing_tracy::TracyLayer` in the telemetry stack                         |

The `?` in `pill_development_host?/profiling` means the feature applies to the host only when the host is part of the build, so `profiling` also works in shipping mode, where `pill_standalone` does not compile the host.

**Feature agreement across DLLs.** In development mode, a `profiling` host and its modules must use the same engine features, because the engine core's exported symbol names include a hash of the resolved features. The host passes its own engine features to every module and project build it starts (`apply_cargo_host_overrides`), so this happens automatically. Building modules by hand with different features fails at load time with "procedure could not be found" on Windows, or `undefined symbol: …` on Linux.

**Files:**

- `modules/engine/pill_core/src/profiling/` - the macros, `ScopeGuard`, the Tracy backend's zone, the lane check, frame marks, `GpuTimeline` and the parallel-utilization plots.
- `modules/engine/pill_core/src/telemetry.rs` - `TelemetryBuilder::with_tracy`, `with_fine_profiling` and the Tracy layer's filter.
- `modules/engine/pill_core/src/metrics.rs` - the `metrics` recorder and its forwarding to Tracy plots.
- `modules/engine/pill_engine_core/src/frame_breakdown.rs` - the console frame breakdown's accumulator and the block it formats.
- `modules/engine/pill_engine_core/src/engine.rs` - the update loop's frames, zones and plots, and the breakdown's step readings.
- `modules/engine/pill_engine_core/src/lib.rs` - the `profiling-memory` global allocator.
- `modules/engine/pill_engine_core/src/config.rs` - `PROFILING_MEMORY_ALLOCATIONS_SAMPLING_FREQUENCY`.
- `modules/hosting/pill_player/src/telemetry.rs` - where the player turns on the Tracy lanes and installs the `metrics` recorder.
- `modules/hosting/pill_player/src/runtime.rs` - the `Heartbeat` line and the frame breakdown that follows it.
- `modules/editor/pill_editor/Cargo.toml` - the editor's `profiling` and `profiling-fine` features.
- `modules/editor/pill_editor/src/runner/frame.rs` - the `UI refresh` secondary frame, one per redraw.
- `modules/editor/pill_editor/src/overlay.rs`, `modules/editor/pill_editor_core/src/boundary.rs` and the shell crate's `shell.rs` - the editor's four UI zones.
- `modules/extensions/pill_master_renderer/modules/runtime/gpu/src/profiler.rs` - GPU queries, the readback ring and the `GPU` timeline.
- [Profiling (user guide)](../../user_guide/advanced/profiling.md) - how to profile a project.

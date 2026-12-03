# Extensions: optional modules a project chooses

## Summary

An extension is an optional module that adds one feature to Pill, such as physics, audio, splines or the renderer. A project picks the extensions it wants by name under `modules:` in its `project_settings.yaml`, and the host builds, loads and hot-reloads each one as its own DLL, exactly like the project.

This page covers what is specific to extensions: how they are organized, found, used and shipped. How any module is loaded and reloaded is in [modules.md](modules.md).

## At a glance

| Question                                  | Answer                                                                                                  |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Where does an extension live?             | In its own folder, `modules/extensions/<extension>/`, or under a group folder, `modules/extensions/<group>/<extension>/`. |
| How does a project turn one on?           | It enables the crate's entry under `modules:` in `project_settings.yaml`.                               |
| How does a project use its types?         | It adds the extension's crate to its own `Cargo.toml` as a normal dependency.                           |
| What can an extension add?                | Components, resources and managers, systems, asset types, settings rows, and its own asset files.    |
| Does an extension have to be registered anywhere? | No. The host finds it by its folder; there is no list to edit.                                  |
| Can it add editor tools?                  | Yes, in an optional `<extension>_editor` crate in `modules/editor/` that only the editor loads.         |
| What happens in shipping mode?            | It is linked into the executable, and its asset files are packed with the project's.                    |

```
 project_settings.yaml                      modules/extensions/
 ─────────────────────                      ───────────────────
 modules:                                   pill_physics/
   pill_physics:      ── the host finds ──►  modules/runtime/         (the crate)
     enabled: true                           modules/editor/          (optional)
                                            examples/stacked_boxes/  (optional)
                                            generated/               (written by the host)
                                            pill_audio/
                                              ...
```

## Why are features extensions instead of part of the engine?

Features are extensions so a project pays only for what it uses.

A project that needs no physics does not load `pill_physics`, does not compile rapier, and has no physics components in its world. The engine core stays small: it holds the ECS, the asset store and the hot reload machinery, and nothing feature-specific.

Splitting features into modules also keeps hot reload fast. When you edit the audio extension, only the audio DLL is rebuilt. The engine core, the project and the other extensions are not touched.

> **Example:** `stacked_boxes`, the physics example project, enables only `pill_physics` and sets
> `host.renderer: none`. It runs headless with a rigid-body simulation and nothing else: no renderer, no audio,
> no splines.

## What does an extension folder hold?

Each extension has one folder under `modules/extensions/`, or under a group folder there. The folder holds the extension's crates in its `modules/` folder, and a few optional folders beside it:

```
modules/extensions/pill_physics/
  modules/
    runtime/                    ← the runtime crate, `pill_physics` (a plain Rust library)
      Cargo.toml
      build.rs                  ← writes the hot patch function list
      src/pill_physics.rs       ← crate root, named after the crate
      res/                      ← optional: the extension's own asset files
    editor/                     ← optional: the editor crate, `pill_physics_editor` (the collider tool)
  examples/stacked_boxes/       ← optional: runnable example projects
  generated/                    ← written by the host, never by hand
    host_module_pill_physics/
    host_module_pill_physics_editor/
```

The folder names the crates it holds: the crate in `modules/runtime/` is named after the folder, and the crate in `modules/editor/` is named after the folder with `_editor` added. The host checks this at start-up and stops with an error naming the crate when a name does not match, so a path always tells you which crate it holds. The rendering extension is the exception: its crates sit one level deeper, because one folder holds the data and the shared logic the renderers link - `rendering/pill_rendering_core/modules/runtime/data` and `.../runtime/core` - and `modules/runtime/` itself is not a crate.

### What is a group folder?

A directory under `modules/extensions/` that has **no `modules/` folder of its own** is a **group**: its direct children are extension folders. `extensions/rendering/` is the only group today, and it holds the renderer, its data crate and its shared logic:

```
modules/extensions/
  pill_physics/                 ← an extension folder
    modules/runtime/
  rendering/                    ← a group folder: no modules/ of its own
    pill_rendering_core/        ← an extension folder, in a group
      modules/runtime/data/     ← crate `pill_rendering`
      modules/runtime/core/     ← crate `pill_rendering_core`, a library the renderers link
    pill_renderer/
      modules/runtime/          ← crate `pill_renderer`
    pill_embedded_renderer/
      modules/runtime/          ← crate `pill_embedded_renderer`
  pill_audio/
  pill_spline/
  pill_test/
```

- **A group never nests.** One level is the deepest the host and the workspace manifest look, so a group inside a group is not found.
- **A folder starting with `_` is bookkeeping**, at either level, and is skipped. `extensions/_workspace_anchor/` exists only so the workspace manifest's globs always match something.
- **A grouped extension's path carries its group**: its folder is `rendering/pill_renderer`, and the paths the host reports keep that prefix.

**Why groups?** So related crates can live together without inventing a flat name for each. The renderer became four crates that belong to one feature - the data, the shared logic and two renderers - so the group says so, and `extensions/rendering/` reads as one thing in the tree.

**What else changes for a grouped extension?** Nothing the project sees. Its `modules:` entry is its package name (`pill_renderer`), not its path. Its examples are found at `examples/<name>/` inside its own folder, exactly like an ungrouped one.

A few conventions are the same in every extension crate:

- **`crate-type = ["rlib"]`.** The crate is a plain library. The host builds the DLL from a generated wrapper crate in `generated/`, so the project can also depend on the crate. [modules.md](modules.md#why-is-the-module-crate-not-a-dll-itself) explains why.
- **The crate root is named after the crate** (`src/pill_physics.rs`), not `lib.rs`. A Windows debugger matches breakpoints by file name when a DLL is loaded at runtime. With hundreds of `lib.rs` files in the dependency graph, it would find hundreds of wrong candidates. `gdb` and `lldb` on Linux also resolve a `file:line` breakpoint by file name, so the convention helps there too.
- **`build.rs` calls `pill_hot_scan`.** It writes a list of every function a hot patch can reach. Without that inventory, an edit to a plain function, one no attribute marks, falls back to a full hot reload instead of a patch. Not every crate has one: `pill_rendering`, `pill_rendering_core` and `pill_embedded_renderer` have no build script, so a change to one of their functions reloads the module.
- **Engine access goes through `pill_engine`**, the crate every module uses to reach the engine. An extension never names `pill_engine_core` directly.

## How does a project use an extension?

A project uses an extension in two places, and they do different jobs.

**`modules:` in `project_settings.yaml` decides what runs.** It tells the host to build and load the extension's DLL, so its systems run every update and its resources exist in the world.

```yaml
modules:
  pill_physics:
    enabled: true
```

An entry is off unless it says `enabled: true`, so the line is what turns the extension on.

**`Cargo.toml` decides what the project's code can name.** If the project's own code reads a `RigidBodyComponent` or calls `cast_ray`, it needs the crate as a dependency:

```toml
[dependencies]
pill_engine = { path = "../../../../engine/pill_engine" }
pill_physics = { path = "../../pill_physics" }
```

A project can list an extension without depending on it. In that case the extension runs, but the project's code cannot see its types. The reverse does not work: depending on the crate without listing it compiles the types into the project, but no physics system ever steps the bodies.

> **Example:** `stacked_boxes` spawns a ground plane and a stack of boxes, each with a `RigidBodyComponent` and a `ColliderComponent`. The project names these types, so it depends on `pill_physics`. The bodies fall because `modules:` loads `pill_physics`, whose system steps the simulation every update.

The renderer's data crate is the one dependency with a special rule: a project depends on it with `default-features = false`. The host and every module must resolve the same features, and the data crate's default features would add to them. See [modules_linking_in_pill.md](hosting/modules_linking_in_pill.md).

## Why are an extension's components shared?

An extension's components are **shared** so the project and the extension agree on them, even though each one compiled its own copy of the type.

When the project depends on `pill_physics`, the physics crate's code is compiled into the project's DLL as well as into the physics DLL. Rust gives the two copies of `RigidBodyComponent` different type ids. Without extra help, the project's query and the physics system would look for two different component types.

So the components an extension exposes are marked `shared`. A shared component's identity is a hash of its name, not its Rust type id. Every DLL computes the same hash, so both copies refer to the same column in the world.

```rust
#[component(persistable, shared)]
#[derive(Debug, Clone, Copy)]
pub struct RigidBodyComponent { /* ... */ }
```

A shared component has a cost: when its layout changes, every module that compiled the old layout must be rebuilt before it can read it again. Until then, that module's queries match nothing and log the refusal once. [components.md](../concepts/components.md) covers identity in detail.

## How does the host find an extension?

The host finds an extension by its folder. There is no list of extensions to edit anywhere.

The workspace manifest includes every `extensions/*/modules/*` and `extensions/*/*/modules/*` crate, and lists the two rendering crates one level deeper explicitly. The host indexes every extension crate by the package name its `Cargo.toml` declares, then looks up each name under `modules:` in that index:

1. A crate in the folder of its own name wins: `pill_physics` is found in `pill_physics/modules/runtime/`.
2. Otherwise, the first folder in name order that holds a crate with that name. This is how `pill_rendering` is found in `rendering/pill_rendering_core/modules/runtime/data/`.

Folders starting with `_` are skipped at both levels. A folder with no `modules/` of its own is a group, and its children are searched as extension folders, so `rendering/pill_renderer` is a candidate folder exactly like `pill_physics`.

The host refuses the settings file before building anything when an entry:

- is not a valid crate folder name,
- ends in `_editor` (editor crates are never listed; see below),
- appears twice, or
- matches no folder.

> **Example:** a project lists `pill_phisics`. The host stops at start-up with an error naming `pill_phisics` as an extension with no folder. Nothing is built and nothing is loaded.

## In what order do extensions load?

Extensions load in the order `modules:` lists them, after the renderer's data crate.

The renderer's data crate always loads first, because other extensions and the project may use its components, such as `TransformComponent`. If a project also lists the data crate, it loads once, not twice.

The order matters in one visible place. A shared component is registered by every module that links it, but the C# mirror file declares it only once. The first module in load order that exposes the component keeps it in its mirror file. Because the order comes from the project's settings, it stays the same from run to run.

## What can an extension add?

An extension can add anything a project can add. It declares each item where the item is defined, and the extension's entry point registers it on every load.

| What                 | How it is declared                                  | Example                                         |
| -------------------- | --------------------------------------------------- | ----------------------------------------------- |
| Components           | `#[component]`, usually `shared`        | `RigidBodyComponent`, `ColliderComponent`       |
| Systems          | `#[system]` on a free function                      | the physics step                                |
| Resources            | `#[resource]`, inserted in `register`   | `PhysicsEvents`                                 |
| Managers             | a resource with `#[pill(manager)]`                  | `PhysicsManager`, which owns the rapier world   |
| Asset types          | `#[asset]`                              | `Sound` in `pill_audio`                         |
| Settings             | declared with `#[derive(PillSettings)]`, registered in `register` | `modules.pill_physics.physics` in `project_settings.yaml` |
| Asset files          | a `res` folder declared as the module's root        | the default material in `pill_rendering` |

`register` must be safe to run again, because it runs on every hot reload. An extension inserts a value only when the world does not already hold one.

> **Example:** `pill_physics`'s `register` inserts a `PhysicsManager` only if the world has none. On a reload the old manager is kept, so every body keeps its position and velocity. A fresh manager would drop them all.

An extension should keep its third-party libraries out of anything the project sees. `pill_physics` names rapier only inside its manager and its system. Its components, events and queries hold plain numbers, so a project, a saved scene and the C# mirror never depend on rapier.

## How does an extension ship its own asset files?

An extension ships asset files in its own `res` folder, and the host mounts that folder **read-only** into the asset store.

The extension declares the folder as its root in `register` and names every file it relies on. If one of those files is missing, the host stops and reports the extension and the path, instead of failing later when something tries to load it. The host checks the roots again after every module has loaded.

The files are read-only because they belong to the extension, not to the project. The editor lists them under an `extensions` root, where nothing can be created, renamed, moved, deleted or rewritten.

> **Example:** `pill_rendering` ships `res/materials/pill.pbr.material`, the engine's default material. A project can use it by path without copying it into its own `res`.

In shipping mode there is no extension folder to mount. The build packs every linked extension's `res` into the asset pack, next to the project's `res`. When the project and an extension have a file with the same path, the project's file wins.

## How is an extension tuned?

An extension whose manager needs tuning declares its settings as **rows in the project's settings file**, under
its own entry.

Physics, for example, declares `PhysicsSettings` for the group `physics` of the module `pill_physics`. The
project's file then holds the values:

```yaml
modules:
  pill_physics:
    enabled: true
    physics:
      gravity_y: -9.81
      fixed_timestep: 0.016666668
```

**Why rows in the project file instead of an asset?** Because a setting is a value the project decides, not
content a person authors per level. Keeping them in `project_settings.yaml` means one file names what runs and
how it is tuned, and the same resolution, override and checking rules apply to an extension's values as to the
engine's.

**How does the extension see its values?** The crate derives `PillSettings` on a struct and registers it in
`register`, so the values survive a reload: the engine hands the manager a typed struct built from the resolved
values, not the manager's own type.

A value the extension cannot use is refused by name, and the manager keeps its current values. A value that
cannot change without a restart, such as the audio extension's sink counts, is refused with that reason.

How a manager declares and reads its settings is described in
[resources.md](../concepts/resources.md#manager-resource).

## How does an extension add editor tools?

An extension adds editor tools in a second crate, in its folder's `modules/editor/`, named `<extension>_editor`. Only the editor loads it. No other build ever compiles it: not standalone, not shipping, not web.

Editor tools live in their own crate so they never reach a project build. A project would otherwise compile and ship editor UI it never shows.

The editor handles editor crates on its own:

- It loads a folder's editor crate after that folder's runtime crates.
- It reloads the editor crate whenever one of those runtime crates reloads, because the editor crate reads their types.
- A project never lists an editor crate. `modules:` refuses names ending in `_editor`.

A folder that holds **only** an editor crate is an **editor-only extension**. The editor loads it in every project.

The editor's own shell, the docked egui UI, is not an extension. It is `pill_editor_shell` in `modules/editor/`, beside the editor executable and its shared core. The editor still builds, loads and hot-reloads it like any other module: the host loads every crate directly under `modules/editor/` that carries the `editor_frontend` tag below, after every extension.

An editor crate can name the editor it was written for in its `Cargo.toml`:

```toml
[package.metadata.pill]
editor_frontend = "egui"
```

The editor then loads the crate only when that editor is running.

## How does an extension carry example projects?

An extension carries examples under `examples/<name>/`, each one a complete project: `project_settings.yaml`, a `Cargo.toml` or a `.csproj`, `src/` and `res/`. The example lists its extension under `modules:` like any other project.

Examples are found by their path. There is no list to update: `extensions/*/examples/*` and `extensions/*/*/examples/*`, each entry a directory holding its own `project_settings.yaml`. `test_extension_examples.py` builds every example it finds and runs it headless. It waits for a log line that carries the example's folder name in brackets, so each example must print one when it is ready.

> **Example:** `pill_physics/examples/stacked_boxes` logs `[stacked_boxes] ready: 5 boxes above a fixed ground plane` once its scene is set up. The suite fails if that line never appears.

An example is never a workspace member. The host generates its `host_project_*` crate when it runs it, like any other project.

## What behaves differently?

The rules above apply to every extension. A few extensions have extra rules:

- **The renderer is two extensions in one group.** `pill_rendering` holds the components, assets and material vocabulary, and loads in every run, headless too. `pill_renderer` is the GPU module: it loads only in a windowed run and is the only crate that talks to the GPU. Projects depend on the data crate, never on the GPU module. The project picks the renderer with `host.renderer` instead of `modules:`, and `host.renderer: none` loads neither crate. A second renderer, `pill_embedded_renderer`, draws the same frame on the processor and names the same data crate.
- **The renderer's GPU module is never unloaded after a reload,** and a reload of its data crate rebuilds the GPU module in the same update. [modules.md](modules.md#what-behaves-differently) explains why.
- **`pill_test`** is a small extension the test suites use, with an editor crate that exercises the editor's callbacks. It is not a feature to build on.
- **`extensions/rendering/`** holds older renderers. The workspace excludes it, and the host never searches it.
- **`extensions/_workspace_anchor/`** is not an extension. It keeps the `extensions/*/generated/*` workspace glob from matching nothing, because Cargo fails on an empty glob.

## How do I add a new extension?

Add a folder and a crate. Nothing else needs to change.

1. Create `modules/extensions/pill_<feature>/modules/runtime/` with a `Cargo.toml` whose package is named `pill_<feature>`, that sets `crate-type = ["rlib"]`, names the crate root `src/pill_<feature>.rs`, depends on `pill_core` and `pill_engine`, and has a `build.rs` that calls `pill_hot_scan::generate_function_inventory()`.
2. In the crate root, put `#[pill_module(register = register)]` on the `init` function, and write a `register` that is safe to run on every reload.
3. Declare components, systems, resources and asset types where they are defined. Mark components a project will name as `shared`.
4. List `pill_<feature>` under `modules:` in a project, and add the crate to the project's `Cargo.toml` if the project's code names its types.
5. Optionally, add an example under `examples/<name>/` that logs `[<name>] ready` when it is set up.

The host generates the wrapper crate in `generated/` the next time it starts.

## Where is this in the code?

| What                                                       | Where                                                                       |
| ---------------------------------------------------------- | --------------------------------------------------------------------------- |
| Finding an extension's folder, checking `modules:`, load order | `modules/hosting/pill_development_host/src/config.rs` (`resolve_extensions`, `find_extension_crate`, `validate_extension_crate_names`, `module_names_with_renderer_data`) |
| Finding and filtering editor crates                        | `config.rs` (`resolve_editor_crates`, `EDITOR_CRATE_SUFFIX`)                |
| Loading one extension and reloading it                     | `modules/hosting/pill_development_host/src/extension.rs`                    |
| The workspace globs that make an extension a member        | `modules/Cargo.toml` (`extensions/*/modules/*`, `extensions/*/*/modules/*`, `extensions/*/generated/*`, `extensions/*/*/generated/*`) |
| Declaring a module's `res` folder                          | `pill_engine::asset_store::declare_module_root`                             |
| Packing extensions' `res` for shipping                     | `pill_assets::write_asset_pack_with_roots`                                  |
| The C# mirror an extension generates                       | `generated/<crate>_Components.g.cs` in the crate's own folder, for example `modules/extensions/rendering/pill_rendering_core/modules/runtime/data/generated/` |
| Running every example                                      | `devops/tests/test_extension_examples.py`                                   |
| A small, complete extension to read                        | `modules/extensions/pill_physics/`, `modules/extensions/pill_spline/`       |
| How every module is loaded and reloaded                    | [modules.md](modules.md)                                                    |

# How gizmos are drawn

## Summary

A **component gizmo** is a drawing a component declares for itself: the curve of a spline, the wireframe of a collider. You write one function that draws one component, and the gizmo pass calls it every update for every entity that carries that component. The result is plain lines that the renderer draws over the scene.

No component and no module owns a system for this. One pass, installed by a host, calls every declared gizmo into one shared buffer. That buffer becomes the world's debug drawing, and the renderer draws all of it in a handful of draw calls per view. The renderer never knows which component drew which line.

An editor crate can also draw a component type's gizmo differently for its own session, without the component changing: that is a **gizmo override**, described below.

A component gizmo is display only: you cannot click it. What you click in the editor are **gizmo handles**, a separate kind of drawing that only the editor produces.

## At a glance

```text
 #[component(gizmo = draw_spline_gizmo)]     the macro generates a wrapper, __pill_gizmo_Spline
        │  the module loads
        ▼
 GizmoRegistry (world resource)              one entry per component type that has a gizmo,
        │                                    plus one per override an editor crate registered
        │  every update: post_project phase, order -1
        ▼
 component_gizmos (one system)               calls each wrapper; each wrapper calls your
        │                                    function once per entity, into one buffer
        ▼
 DebugDraw (world resource)                  plain lines and labels, each marked editor_only or not
        │  the renderer's `rendering` system, order 0
        ▼
 RenderFrame.debug (DebugFrame)              one update of plain data
        │
        ▼
 the renderer's overlay pass, per view       every debug line of a view in one draw call
```

|                         | Component gizmo                                   | Gizmo handle                                           |
| ----------------------- | ------------------------------------------------- | ------------------------------------------------------ |
| Who draws it            | any component, through `#[component(gizmo = ...)]` | only the editor executable (`pill_editor`)             |
| What it is for          | showing a component's shape                       | something you click and drag                           |
| Clickable               | no                                                | yes, through the renderer's pick buffer                |
| Examples                | the spline's curve, the collider's wireframe      | the transform gizmo, a tool's points and faces         |
| Drawn in                | every development-mode run                        | the editor's Scene views                               |

## What is a gizmo, and what is a gizmo handle?

A gizmo is drawing that helps a developer see a component, but is not part of the project's image.

> **Example:** a `Spline` has no mesh, so nothing in the scene shows where it runs. Its gizmo draws the curve, a square mark on each control point, and the tangent arms. A `ColliderComponent` is invisible to the renderer too, and its gizmo draws the collider's shape as a green wireframe.

A **component gizmo** is declared on the component type and drawn by the contract's gizmo pass. It reads the component and draws lines; it cannot change the world, and it cannot be picked.

A **gizmo handle** is a line, triangle or point that carries a handle id. The renderer draws it like any other line, and it also writes the handle id into its pick buffer, so a click on it is answered with that id. Only the editor executable draws handles: the transform gizmo's arrows and rings, and the points a tool reports. A tool's handles are described in [Extending the editor inside the engine](../editor/extending_editor.md).

> **Example:** with the Spline tool active, the editor shows two layers at the same places. The crosses at the control points come from the spline's component gizmo and do nothing when clicked. The round handles drawn over them come from the Spline tool, and dragging one moves the point. On the next update, the component gizmo draws the curve from the moved point.

The editor's own drawing is **editor-only**: drag guides, gizmo handles, and every component gizmo while the editor runs. A drawn item carries an `editor_only` flag, and a renderer draws those items only on editor views, never on the project's own view. A development host's single surface is a game's, so its gizmos are plain debug lines instead; that is the `GizmoVisibility` choice the host makes when it installs the pass.

## Why is there one pass instead of one system per gizmo?

So that every gizmo draws into one buffer, and the buffer reaches the renderer once.

The pass collects every shape into a single `GizmoDraw` buffer and moves it into `DebugDraw` after the last gizmo ran. One system per component type would need one buffer each, or would write into `DebugDraw` many times per update.

Everything a gizmo draws becomes line segments, except labels (text) and point marks (a filled shape sized in pixels, which every renderer draws as a screen-space quad).

A single pass also keeps the cost of a gizmo out of the scheduler. Declaring a gizmo adds an entry to a list, not a system, so the number of systems does not grow with the number of gizmo types. A build that never installs the pass, such as a shipping build, pays nothing for the declarations.

## Why does the pass live in the renderer contract, and not in the editor?

So that a gizmo works wherever a developer looks at the project, and the contract names no editor type.

The pass lives in `pill_renderer_api::gizmos` and knows nothing about the editor. It reads one neutral resource, `GizmoSelection`, for what is selected and hovered, and the editor executable keeps it up to date. Because of that, `pill_standalone` in development mode can draw gizmos too, without linking any editor code.

It is in the contract rather than in the engine core for the same reason the frame is: gizmos are drawing, and the contract is the one crate that holds the drawing vocabulary every renderer has to understand. The engine core names no drawing type at all.

The renderer names no component either. By the time anything reaches it, a gizmo is line segments and text labels in `DebugDraw`, the same resource any system can draw debug lines into.

## How do I give a component a gizmo?

Declare the function on the component, and write the function next to it:

```rust
#[component(persistable, shared, gizmo = draw_spline_gizmo)]
#[repr(C)]
#[derive(Debug, Clone, Copy)]
pub struct Spline { /* ... */ }

/// Draws one spline: the curve, its control points and its tangents.
pub fn draw_spline_gizmo(spline: &Spline, context: &GizmoContext<'_>, draw: &mut GizmoDraw) {
    // ...turn the spline's points into world space with context.to_world(), then:
    draw.polyline(&curve, CURVE_COLOR);
}
```

Nothing registers it by hand. The module's entry point registers the component and its gizmo on every load and reload. Add `gizmo_when = "selected"` to draw only for the entities the editor has selected.

`GizmoContext` is what the function knows about its entity:

| Method                                        | Returns                                                  |
| --------------------------------------------- | -------------------------------------------------------- |
| `entity`, `selected`, `hovered` (fields)      | the entity, and whether the editor selected or hovers it |
| `transform()`, `translation()`, `rotation()`, `scale()` | the entity's transform, or the identity without one |
| `to_world()`                                  | the transform as a row-major matrix                      |
| `get_component::<T>()`                        | another component of the same entity                     |
| `get_component_of::<T>(entity)`               | a component of any entity                                |
| `get_resource::<T>()`                         | a resource                                               |

`GizmoDraw` is what the function draws into. Everything it draws becomes line segments, except labels:

| Method                               | Draws                                                                    |
| ------------------------------------ | ------------------------------------------------------------------------ |
| `line`, `polyline`, `line_loop`      | one segment, a chain of segments, or a closed loop                       |
| `circle`, `sphere`, `box_outline`    | shapes, as segments                                                      |
| `point(position, size, shape, color)`| a filled mark, `size` **pixels** wide on screen in every view             |
| `label(position, text, color)`       | text at a world position, drawn over the scene                           |

A component gizmo's `point` keeps its size on screen: the mark is pixels, not world units, because a far path's control point should read the same as a near one. It is also not pickable - a click passes through it to whatever is behind. The handles a reader can grab are the ones a tool reports, and those draw themselves.

## How does an editor crate override a component's gizmo?

Annotate a draw function with `#[gizmo_override]` in the crate's `register`, and the editor draws that instead of, or on top of, the component's own:

```rust
#[gizmo_override(type = Spline, mode = Replace, order = 500)]
fn spline_curve(spline: &Spline, context: &GizmoContext<'_>, draw: &mut GizmoDraw) {
    // ...draw the curve the way this session wants to see it
}

pub fn register(engine: &mut Engine) -> u32 {
    pill_renderer_api::gizmos::override_gizmos(
        engine.world_mut(),
        env!("CARGO_PKG_NAME"),
        &[spline_curve_override()],
    );
    0
}
```

The macro generates `spline_curve_override()`, the plain declaration the registry keeps, and the per-entity walk it calls. The arguments:

| Argument               | Means                                                                                     |
| ---------------------- | ----------------------------------------------------------------------------------------- |
| `type = <component>`   | required; the component whose gizmo this draws                                            |
| `mode = Replace\|Add`  | required; `Replace` draws instead of the declared gizmo, `Add` draws on top of it          |
| `when = Always\|Selected` | which entities it draws for; the default is `Always`                                   |
| `order = <n>`          | which override wins when two name one type: the highest number, then the last owner by name |

`override_gizmos` is called from `register`, so a reload replaces the owner's declarations in one step. An editor crate that stops overriding gives the declared gizmo back, because an owner's list is replaced even when it is empty.

The person's switches win over everything: a type the Preferences tab hid draws nothing, override included. An override of a type no loaded module declares still draws if it wins, which is how an editor crate shows a component the project itself no longer declares.

## What happens when a module loads?

The module's entry point finds the gizmos its image declares and publishes them into the world's `GizmoRegistry`. Nothing scans for exported functions.

1. **At compile time, the macro generates a wrapper and a descriptor.** `#[component(gizmo = draw_spline_gizmo)]` generates a private function, `__pill_gizmo_Spline`, that walks the entities carrying a `Spline` and calls your function for each one. It also submits a `PillComponentDescriptor` into an `inventory` collection; its `gizmo` field is a `GizmoDeclaration { type_name, owner, when, draw }`, where `owner` is the declaring package and `draw` is the wrapper.
2. **The operating system's loader runs the module's constructors.** `inventory::submit!` compiles to a static and a small constructor in the DLL's initializer section. When the host maps the DLL, the loader runs it, and the descriptor joins the collection. The host counts the collection just before mapping (`DeclarationBaseline::current()`), so the entry point can tell which entries this image added.
3. **The entry point collects the gizmos.** The host calls the module's exported `pill_module_init` (or `pill_module_register` on a reload). It reaches `register_all_components`, which keeps the entries this image added and registers each component.
4. **Each owner publishes its whole list.** For every owner the image declares a gizmo for, the entry point calls `pill_renderer_api::gizmos::publish_owner(world, owner)`. That one call collects every declaration the image carries for that owner out of the `inventory` collection and replaces what the owner published before, which may be nothing at all. The registry copies each declaration into an owned `GizmoEntry` - the type name and owner as `String`s, the `when` choice, the `draw` pointer, and a `drew_last_frame` counter - and keeps its entries sorted by type name.

Two things follow from publishing an owner's whole list at once. A reload replaces the owner's function pointers in one step, and an owner that stops declaring a gizmo loses its entry instead of keeping a pointer into the retired image.

The names are copied because a retired module image is unloaded once two newer generations of it exist. A borrowed string would then point at freed memory. The `draw` pointer cannot be copied that way, so a reload replaces it instead (see [What happens on a hot reload?](#what-happens-on-a-hot-reload)).

## What happens every update?

The gizmo pass runs once per update, calls every wrapper once, and every wrapper calls its gizmo function once per entity.

1. **The pass starts after the project's work is done.** It runs in the `post_project` phase at order −1. The project's systems, the scripts and both command flushes have already run, so it draws the final state of the update. The renderer's `rendering` system runs right after it, at order 0.
2. **It reads what may draw.** If the registry holds no declaration and no override, or the person switched gizmos off, it resets the counts and stops. Otherwise it builds a `GizmoFrame` from `GizmoSelection`, and for each registered type asks the registry what draws: the declaration, the override that wins, both, or nothing because an editor hid the type.
3. **It calls each wrapper once, into one `GizmoDraw` buffer.** Every declaration draws first, then every override that won, so an `Add` override lands on top of the drawing it adds to.
4. **Each wrapper calls the gizmo function once per entity.** It walks the archetypes that hold the component, builds a `GizmoContext` for each entity, skips unselected entities when the gizmo is `ForSelected`, and calls your function. It returns how many entities it drew for, which becomes the entry's `drew_last_frame`.
5. **The buffer becomes debug drawing.** `flush_into` turns every segment into a one-update, depth-tested `DebugDraw` line, and every label into a `DebugDraw` label. The pass's `GizmoVisibility` decides the flag: `EditorOnly` marks every item `editor_only`, and `Everywhere` marks none.
6. **Next update, it starts again from nothing.** The renderer collects one-update lines and drops them, so every gizmo is redrawn from the current component data.

> **Example:** the world holds 4 entities with a `Spline` and 2 with a `ColliderComponent`, and one entity has both. The pass calls two wrappers. The spline wrapper calls `draw_spline_gizmo` 4 times; the collider wrapper calls `draw_collider_outline` 2 times. The entity with both components is drawn by both, because it has two different shapes to show. All 6 calls add segments to the same buffer.

## How does the renderer draw the lines?

The renderer draws all debug lines of one view in one draw call. It does not know about gizmos.

1. **It collects one update of debug drawing.** Its `rendering` system calls `DebugDraw::collect_frame` and stores the result in `RenderFrame.debug`, a `DebugFrame` from `pill_renderer_api`. Collecting drops the one-update items.
2. **It decides, per view, whether editor-only items draw there.** The renderer asks the frame whether the view is an editor view - a surface drawn through one of the editor's own cameras - and filters through `DebugFrame::visible_lines` and `visible_labels`, which drop every `editor_only` item on any other surface. The rule lives in the contract rather than in the overlay, so every renderer applies the same one. That is why the spline's curve shows in the editor's `Scene` view, and not in its `Game` view.
3. **It turns lines into geometry.** Each line is projected on the processor and widened into a screen-space quad, with an anti-aliased edge.
4. **It issues at most four draw calls per view for debug geometry**, one per kind: depth-tested lines, on-top lines, on-top triangles, on-top points. Every component gizmo line is depth-tested, so all of them, from every entity and every component, go into one draw call. Labels are text, and are drawn separately with the renderer's bitmap font.

## Which builds draw gizmos?

Only builds that run on the development host. The development host is the only code that installs the gizmo pass.

| Build                                      | The pass                                     | What you see                                              |
| ------------------------------------------ | -------------------------------------------- | --------------------------------------------------------- |
| The editor (`pill_editor`)                 | installed with `GizmoVisibility::EditorOnly`  | gizmos on Scene views only, never on the Game view        |
| `pill_standalone`, development, windowed   | installed with `GizmoVisibility::Everywhere`  | gizmos in its one window                                  |
| `pill_standalone`, development, headless   | installed                                    | nothing: there is no renderer                             |
| Shipping and web builds                    | not installed                                | nothing; the declarations are registered but never called |

A headless run inserts `DebugDraw` switched off, because no renderer would ever collect it: every drawing call records nothing, so the pass's lines are dropped instead of piling up until the run ends. A windowed development run switches it on when the renderer attaches, and `set_enabled` can flip it at any time.

## Can I click a gizmo?

No. A component gizmo's lines go through `DebugDraw::line` and end up in `DebugFrame.lines`, which the renderer draws and never writes into its pick buffer.

Clickable drawing goes through `DebugDraw::gizmo_line`, `gizmo_triangle` and `gizmo_point`, which carry a handle id. The renderer draws those into `DebugFrame.gizmo_lines`, `gizmo_triangles` and `gizmo_points`, and also into the pick buffer as `PICK_HANDLE_BIT | handle`. Only the editor executable draws them.

> **Example:** you press on a spline point with the Spline tool active. The editor sends a pick request for that pixel. One or two updates later the answer comes back with the handle bit set. The editor maps the handle id back to "entity, control point 2", selects that element, and puts the transform gizmo on it. Dragging calls the tool, which writes the new position into the `Spline` component as one undo step. The component gizmo never knows it was involved: on the next update it draws the curve from the new data.

## What happens on a hot reload?

The reloading module publishes its gizmos again, and each owner's entries are replaced with the new image's pointers.

`publish_owner` works per owner, the package that declared the component:

1. It drops every entry that owner published before, whatever the arriving image declares.
2. It adds the owner's declarations from the arriving image, keeping the `drew_last_frame` count of a type it still declares.
3. It sorts the registry again.

Because step 1 runs whether or not the owner declares anything now, an owner that stops declaring a gizmo loses its entry. No entry survives its image's retirement, so no pointer is ever called after the code it names is unmapped.

`GizmoRegistry` is inserted by the host before any module registers, so a reload never drops it. It is also `PlayState::Keep`, so Play and Stop leave it alone.

### Which module's pointer does an entry hold?

The one that published it last. An artifact publishes the gizmos of every crate it links, not only its own. `pill_spline_editor` links `pill_spline`, so in the editor it publishes the `Spline` gizmo again after `pill_spline` does. Entries are merged by type name and replaced per owner, so the spline is drawn once, but its `draw` pointer can point into `pill_spline_editor`'s DLL.

That is also why deleting a gizmo is safe. The image that no longer declares it publishes an empty list for its owner, which drops the entry in the same step that replaces the rest of that owner's entries.

## Does the gizmo pass run in parallel?

No. It never runs beside another system, and inside itself it uses one thread.

Two separate rules keep it alone. The `post_project` phase always runs sequentially, on the calling thread, because it is where the update's results are drawn. The pass also declares access to the whole world, so the scheduler would not run it next to anything else even in a parallel phase.

It cannot move to an earlier, parallel phase. It has to see the update's final state, after the scripts and the second flush, and it has to finish before `rendering` collects `DebugDraw`.

Inside, the pass is one loop that writes into one `&mut GizmoDraw`. Splitting it across the shared Rayon pool, with one buffer per task merged in a fixed order, would be possible, because gizmo functions only read. It would require every gizmo function to be safe to call from a worker thread, and it would only pay off with many gizmo entities.

## What does the pass cost?

The rendering is already batched. The cost is on the processor, in how the pass gathers its data and how many times each line is copied:

- **Repeated lookups per entity.** The wrapper already walks the archetype, but it still calls `world.get_component::<T>(entity)` for each entity, which looks the entity's location, archetype and column up again. `GizmoContext::to_world()` then reads the transform three times, once each through `rotation()`, `scale()` and `translation()`. That is four full lookups per entity per update.
- **Why not a query.** The wrapper only receives `&World`, and a `Query` is built from `&mut World`. The world is shared because every wrapper borrows it at once, and because `GizmoContext` gives the same `&World` to the gizmo function.
- **A selection test that grows with the selection.** `GizmoFrame::is_selected` is a `Vec::contains`.
- **Several copies of every line.** A segment is copied from `GizmoDraw` into `DebugDraw`, cloned into the `DebugFrame`, and expanded into six vertices by the overlay.
- **Geometry built per view.** The overlay projects and widens every line on the processor separately for each view, so three Scene views do that work three times.
- **No caching.** A spline nobody touches is still sampled and drawn again every update.

## How do I switch gizmos on and off?

In the editor, through two settings that `GizmoRegistry` holds:

| Control                                   | Command it queues                          | Effect                                              |
| ----------------------------------------- | ------------------------------------------ | --------------------------------------------------- |
| The floating toolbox's gizmo switch       | `EditorCommand::SetGizmos { enabled }`     | turns the whole pass off; it draws nothing          |
| One row per type in the Preferences tab   | `EditorCommand::SetGizmoTypeVisible { type_name, visible }` | hides or shows one component type's gizmo |

Neither records an undo step. A component's own settings can decide too: the collider's wireframe draws only while the physics setting `debug_draw` is on - `modules.pill_physics.physics.debug_draw` in the project's settings file.

## Which log lines show what the pass did?

The editor's scripted channel answers `dump gizmos` with one summary line and one line per registered gizmo, under `engine::editor`:

| Log line         | Fields                                                    | Means                                                                    |
| ---------------- | --------------------------------------------------------- | ------------------------------------------------------------------------ |
| `[test] gizmos`  | `count`, `hidden`, `enabled`, `surfaces`                  | how many gizmos are registered, how many types are hidden, whether the pass draws |
| `[test] gizmo`   | `gizmo_type`, `owner`, `when`, `visible`, `drew`, `source`, `source_owner` | one entry; `drew` is how many entities it drew for in the last update, and `source` says whether the declared gizmo, an override, both, or nothing (`hidden`) draws |

`source = declared+override` names the override's owner in `source_owner`; `source = declared` leaves it empty. Overrides that draw for a type nothing declares have no entry of their own in this list.

`drew = 0` with `visible = true` means the gizmo is registered but found no entity, or drew only for selected entities while none was selected.

## Where is this in the code?

| What                                                          | Where                                                                                           |
| ------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `GizmoRegistry`, `GizmoDeclaration`, `GizmoDraw`, the pass     | `modules/rendering/pill_renderer_api/src/gizmos.rs`                                             |
| `DebugDraw`, `DebugFrame`, `DebugStyle`, the handle primitives | `modules/rendering/pill_renderer_api/src/debug_draw.rs`                                         |
| The generated wrapper and the descriptor                      | `modules/engine/pill_engine_macros/src/lib.rs` (the `#[component]` and `#[gizmo_override]` expansions) |
| Publishing each owner's declarations                          | `modules/engine/pill_engine/src/component_registry.rs` (`register_all_components`)              |
| Registering an editor crate's overrides                       | the crate's own `register` (`pill_renderer_api::gizmos::override_gizmos`)                       |
| Installing the pass and its visibility                        | `pill_renderer_api::gizmos::install`; the editor and `pill_development_host/src/runtime.rs` call it |
| Inserting `DebugDraw` and `GizmoRegistry`                     | `modules/hosting/pill_player/src/runtime.rs` (`insert_debug_resources`)                         |
| Collecting `DebugDraw` into `RenderFrame.debug`               | `modules/extensions/rendering/pill_renderer/modules/runtime/src/frame.rs`                       |
| Drawing lines and handles, the editor-only filter             | `modules/extensions/rendering/pill_renderer/modules/runtime/src/overlay/`                       |
| A real gizmo and the override that replaces it                 | `pill_spline/modules/runtime/src/gizmo.rs` (`draw_spline_gizmo`), `pill_spline/modules/editor/src/pill_spline_editor.rs` (`spline_curve`) |
| `dump gizmos`                                                 | `modules/editor/pill_editor/src/runner/scripted_channel.rs`                                     |

## Where to read next

- [Extending the editor inside the engine](../editor/extending_editor.md): tools, their elements and handles, and how editor modules reload.
- [How the editor works](../editor/editor_implementation.md): the editor frame, picking and the transform gizmo.
- [Rendering](../levels/rendering.md): surfaces, views and the overlay pass.
- [Hot reloading](../levels/hosting/hot_reloading.md): what a reload keeps, and when a retired image is unloaded.

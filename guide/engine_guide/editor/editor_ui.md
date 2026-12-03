# Editor UI architecture

## Summary

The editor's UI is **one egui pass per update**, run by a hot-reloadable module, the **shell module** (`pill_editor_shell`). egui calls one run of the UI code a **pass**: your code describes the whole UI once, and egui works out what was clicked and what to draw. The **editor executable** (`pill_editor`) never draws a tab itself. It gives the shell the input from the editor's own windows, and after the pass it paints what the shell produced, on its own GPU device, into a transparent layer above the scene views.

The executable and the shell never call each other. They exchange **plain data** through world resources whose types live in the shared `pill_editor_core` DLL: `EguiShellInput` goes in, and `EguiShellFrame` comes out. Every piece of UI state that must outlive one pass, such as the egui context, the dock layout and an open dialog, lives in one resource from that DLL, `EguiShellState`. That is why you can hot reload or hot patch the shell while its tabs, windows and selection stay on screen.

This page is for engine developers who change the editor's UI. It assumes you have read [How the editor works](editor_implementation.md), at least Stages 2, 3 and 8, and [User interface, Stage 8](../levels/user_interface.md#stage-8-how-is-the-editor-s-ui-different). Those pages name the parts. This page explains what happens inside them, and which rules shell code must follow.

## At a glance

The editor's UI is many small parts, and each one does a single job. This section names each part in a sentence or two and says which other parts it works with. The rest of the page explains them one by one.

### Which crates take part?

| Part                | Kind          | Owns                                                                                                                                   | Reloads?                    |
| ------------------- | ------------- | -------------------------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| `pill_editor`       | Executable    | The windows, the editor's GPU device, the overlay and its `egui-wgpu` renderer, the OS clipboard, the cursor, the IME, the shortcuts | No: restart                 |
| `pill_editor_shell` | Editor module | The `egui_shell` ECS system: one egui pass with the menu bar, the dock, every tab, the dialogs, the toasts and the command palette      | Yes: hot reload and hot patch |
| `pill_editor_core`  | Shared DLL    | The one copy of egui, `egui_dock` and epaint; the boundary types; `EguiShellState`; the dock model; the input bridge; the theme record | No: restart                 |

In short: the executable owns everything on the screen, the shell owns the code that describes the UI, and the shared DLL owns the types and the state that both of them use.

### Which concepts does the UI use?

Each group builds on the groups before it.

**egui's own parts**

- **egui context** (`egui::Context`): the object where egui keeps everything between passes: the fonts, the textures, and a small memory for each widget, such as a scroll position. The editor has one context for the main window and one for each popped-out tab.
- **Pass**: one run of the UI code against one context. egui takes the input, the code describes every widget, and egui returns the shapes to draw. The shell runs one main pass in every update, plus one pass for each popped-out tab.
- **Meshes and texture changes**: the drawing data a pass ends with. Meshes are triangle lists (`ClippedPrimitive`). Texture changes (`TexturesDelta`) list the images to create, update or free, such as the font atlas or an asset preview. They are the only drawing data that leave the shell.

**One editor update**

- **Update**: one turn of the editor's loop. The executable runs it as a fixed list of phases, and the shell's pass is a single step inside one of them.
- **Phases**: first the executable publishes the shell's input. Then the **service phase** applies the edits queued in the previous update, and only after that is the snapshot published, so the tabs see the result of those edits. The **run phase** is the world update, and the shell's ECS system runs inside it. The **consume phase** answers what the pass asked for, and the **present phase** places the windows and paints.

**The boundary between the executable and the shell**

- **Boundary resources**: the world resources the two sides use to exchange data, instead of calling each other. Their types live in `pill_editor_core`. They hold only plain data, never a function, a closure or a GPU handle, because a reload can replace the shell's code before the executable reads the data.
- **`EguiShellInput`**: the main window's events, size, scale and focus, for the coming pass. The executable writes it, and the input bridge turns it into egui's input.
- **`EditorSnapshot`**: a copy of the world data the tabs draw, such as the entity list and the selected entity's components, plus the merged theme. The executable captures it before the pass. The shell's ECS system reads resources only and queries no entities, so during a pass the tabs show the world as it was at the start of the update.
- **`EguiShellFrame`**, called **the frame** on this page: everything one pass produced. That is the meshes and texture changes, a rectangle for each viewport, the areas the UI covers, the cursor shape and the requests for the executable.
- **`EguiShellState`**, the **session**: the contexts, the dock and everything the tabs remember between passes, such as an open dialog. Its type lives in `pill_editor_core`, so a reload of the shell does not lose it.

**How the shell asks for a change**

A tab cannot change anything outside the UI while it draws. It records what it wants, and the kind of request decides who applies it and when:

- **Edit** (`EditorCommand`, queued in `PendingEditorCommands`): a change to the project, such as a field value or a new entity. The executable applies it in the service phase of the next update and records it for undo.
- **Shell request** (`ShellRequests`): something only the executable can do, such as undo, redo or bringing a tab to the front. It travels on the frame and is answered in the consume phase of the same update.
- **Deferred request** (`FrameRequests`): a change to the dock, such as popping a tab out. The dock is being drawn during the pass, so `settle_pass` makes the change right after the pass ends.
- **Selection** (`EditorSelection`): both sides read and write it directly, without a request.

**The dock and its tabs**

- **Dock** (`EditorDock`): the `egui_dock` tree that says which tab sits where, plus the list of popped-out tabs. It lives in the session, and quitting through **File > Quit** saves it to a file.
- **Tab** (`EditorTab`): a tab's identity, such as `Scene(0)`, `Inspector` or `Module(3)`. A tab is in one place at a time: docked, in a floating dock window, or popped out into its own OS window, with its own context.
- **Tab viewer** (`EditorTabViewer`): the object `egui_dock` calls to draw each tab during the pass. It forwards every call to a function that can be hot patched.

**The scene behind the UI**

- **Viewport child window**: every Scene and Game tab is backed by a real OS child window, where the renderer module draws the scene. The tab's body stays an empty hole and reports its rectangle on the frame (`scene_rects`, `game_rect`). The executable then moves the child window into the hole.
- **Overlay**: the transparent layer above the child windows, where the UI's pixels go. How it is made depends on the platform: `Composition` on Windows, `Floating` on Linux (X11), and the opaque `Window` mode as a fallback.
- **Overlay regions**: the rectangles where UI is drawn over a viewport, such as an open menu. The overlay receives no clicks, so the OS sends a click there to the scene's child window. The executable forwards the click to egui, and checks these regions so the scene does not act on it too.

**Input and painting**

- **Routing**: the executable finds out which window each event came from. Events from the editor's own windows go to the shell, moved into the main window's coordinates. Events from the Game view go to the project.
- **Input bridge** (`input::raw_input`): turns the engine's input events into egui's `RawInput`, and pixels into egui's logical points.
- **Shortcuts**: the executable maps a key chord to a command itself, as soon as the key event arrives. The menus and the command palette run the same commands, from the same registry.
- **Painter**: the executable's `egui-wgpu` renderer, on the editor's own GPU device. It applies the frame's texture changes and draws its meshes into the overlay. Each pop-out window has a painter of its own.

**Changing the UI while it runs**

- **Generation**: one load of the shell's DLL. A hot reload starts a new generation, which finds the session in the world.
- **Claim**: the first pass of a new generation clears egui's per-widget memory, because the old values can hold code from the previous DLL.
- **Hot patch**: replaces the code of single functions inside the loaded DLL. No new generation starts, so nothing is cleared.
- **Theme generation**: a number the executable raises each time the merged theme changes. When the shell sees a new number, it installs the theme on every context.
- **Safe mode**: when no shell is loaded, no frame exists, and the executable draws a small panel of its own.

What each kind of change keeps:

| Change     | Shell code                       | Session (`EguiShellState`)                 | egui's per-widget memory | Executable, windows, GPU device |
| ---------- | -------------------------------- | ------------------------------------------ | ------------------------ | ------------------------------- |
| Hot patch  | The changed functions are replaced | Kept                                     | Kept                     | Kept                            |
| Hot reload | A new DLL, a new generation      | Kept                                       | Cleared by the claim     | Kept                            |
| Restart    | Loaded again                     | Created again; the dock comes from the saved layout, or from the recovery file after an unclean exit | Empty | Created again |

### How do the concepts work together?

One editor update, as seen from the UI:

```text
 pill_editor (executable)              world resources               pill_editor_shell (module)
 ────────────────────────              (types in pill_editor_core)   ──────────────────────────
 events from the editor's windows
   │ sorted by window, shifted into
   │ main-window coordinates
   ▼
 publish the input ──────────────────► EguiShellInput ─────────┐
 service phase: apply the edits ◄───── PendingEditorCommands   │
   the last pass queued                                        │
 publish the snapshot ───────────────► EditorSnapshot ─────────┤
                                                               ▼
 run phase: the world update ─────────────────────────────► `egui_shell` ECS system
                                                               │ raw_input()
                                                               │ menu bar, dock, tabs,
                                                               │ dialogs, toasts, palette
                                                               │ frame_from_output()
                                                               │ settle_pass()
 consume phase ◄───────────────────── EguiShellFrame ◄─────────┤
   undo, redo, tab, quit                                       │
 present phase                        PendingEditorCommands ◄──┘ (new edits, for the next update)
   move the child windows to the
   viewport rectangles, then paint
   the meshes into the overlay
```

The same update in words:

1. **Input.** The executable routes the events of its windows into `EguiShellInput`, applies the edits the previous pass queued, and captures `EditorSnapshot`.
2. **Pass.** During the world update, the shell's ECS system runs one pass in the session's main context. The dock decides which tabs are drawn, and each tab draws from the snapshot.
3. **Requests.** A tab that wants a change records it as an edit, a shell request or a deferred request, or it writes the selection.
4. **Settle.** `settle_pass` applies the deferred requests, runs the pop-outs' passes, and finishes the frame.
5. **Output.** The executable answers the shell requests, moves the scene's child windows into the holes the frame reported, and paints the meshes into the overlay.
6. **Loop.** The next update's service phase applies the edits, and that update's snapshot shows their result.

---

## Why is the UI split across three crates?

Because egui keeps state and code alive between passes, and a DLL that hot reload replaces must not own any of it.

- **The tab bodies are the code you change most**, so they live in a module. The host can hot reload or hot patch it while the editor keeps running.
- **The egui context must outlive the shell.** The context holds the fonts, the textures and egui's memory of every widget. If the shell's DLL owned it, every reload would lose the open windows and text fields, and the context's drop code would run from a DLL that is no longer loaded. The context is a field of `EguiShellState`, whose type `pill_editor_core` defines, so the next shell generation finds the same context in the world.
- **Both sides must use the same egui types.** The shell hands egui's own triangle lists (`ClippedPrimitive`) and texture changes (`TexturesDelta`) to the executable. That works only when both sides were compiled against one egui. `pill_editor_core` re-exports `egui`, `egui_dock` and the UI kit, and its manifest pins the union of the features every user needs. The shell and the executable never depend on egui directly.
- **Windows and GPU objects must outlive every module**, so the executable owns them, and the painter that draws the UI with them.

> **Example:** you change a label in the Inspector's code and save. The host rebuilds the shell and loads the new DLL in place of the old one. The next pass finds `EguiShellState` in the world, with the same context, the same dock and the asset dialog you had open. The Inspector draws with your new label, in the same place, on the next update.

---

## What crosses between the executable and the shell?

Only world resources that hold plain data. No function from the shell's DLL, no GPU handle and no reference into either side ever crosses.

### Which resources make up the boundary?

| Resource                   | Written by                                | Read by                         | Holds                                                                                          |
| -------------------------- | ----------------------------------------- | ------------------------------- | ---------------------------------------------------------------------------------------------- |
| `EguiShellInput`           | The executable, in the publish phase      | The shell                       | The main window's size, scale and focus, the time, the routed events, the cursor, paste text, scene badges, the marquee |
| `EguiPopoutInputs`         | The executable, as each event arrives     | The shell                       | One `EguiShellInput` per popped-out tab                                                        |
| `EditorSnapshot`           | The executable, in the publish phase      | The shell                       | The data the tabs draw, and the merged editor theme                                            |
| `EditorSelection`          | Both                                      | Both                            | The shared selection                                                                           |
| `EditorNotices`            | The executable                            | The shell                       | What the host reported (toasts) and the Problems rows                                          |
| `PendingEditorCommands`    | The shell, the scripted channel, panels   | The executable, next update     | Queued edits                                                                                   |
| `PanelRegistry`, `PanelCommands` | The executable, module panels       | The shell, the executable       | The panels editor modules registered, and what they asked for                                  |
| `EditorClipboard`          | Both                                      | Both                            | The shell's clipboard request and the text the executable read back                           |
| `EguiShellFrame`           | The shell                                 | The executable, same update     | The pass's output                                                                              |
| `EguiShellState`           | The shell, plus a few executable jobs     | Both                            | The session: the context, the dock, and the state the tabs keep                                |

The executable reaches into `EguiShellState` only for jobs that need its own side: it uploads finished asset previews into the context, activates or undocks a tab for the scripted channel and for the shell's requests, applies the recovery document after a crash, and saves the dock when the editor quits.

### Who creates these resources?

The shell's `register` function creates them, on **every** load. Each one is registered, and inserted only when the world has none yet. A reload therefore keeps every value the previous generation left.

`EguiShellState::new()` runs only on the very first load. It creates the egui context, installs the editor's theme on it, and loads the saved dock with `layout::load_or_default()`.

The executable never creates the boundary resources. It writes `EguiShellInput` only when the resource exists, and it treats a missing `EguiShellFrame` as "no shell is loaded", which switches the editor into [safe mode](#what-does-the-editor-draw-when-the-shell-is-not-loaded).

### What is in `EguiShellFrame`?

`EguiShellFrame` is everything one pass produced. The rest of this page calls one such value **the frame**, after its type.

| Field                                  | What the executable does with it                                                            |
| -------------------------------------- | ------------------------------------------------------------------------------------------- |
| `meshes`, `textures`, `pixels_per_point` | Paints the triangles after applying the texture changes                                   |
| `scene_rects`, `game_rect`             | Moves each viewport's child window to its rectangle, or hides it when the slot is `None`   |
| `overlay_regions`                      | Keeps them, so a click inside one is never treated as a scene click                         |
| `wants_pointer`, `wants_keyboard`      | Logs a change; `wants_keyboard` also turns the IME on                                       |
| `cursor_icon`, `clipboard_text`        | Sets the cursor shape, writes egui's copy to the OS clipboard                               |
| `ime_allowed`, `ime_rect`              | Turns the IME on or off and places its candidate window                                     |
| `drag_out`                             | Starts an OS drag of that asset file, so it can be dropped into Explorer                    |
| `requests`, `quit_requested`           | Answers them in the consume phase (see [the three request channels](#why-are-some-requests-applied-after-the-pass)) |
| `repaint_after`                        | Counts as a reason to draw the next update at once                                          |
| `popout_frames`                        | Opens, closes and paints one OS window per popped-out tab                                   |

### Why does only plain data cross?

Because the executable paints after the pass, and by then the code that built the frame may be gone. A hot reload can replace the shell between two updates, and the executable keeps running.

`frame_from_output` enforces this. It tessellates egui's shapes and keeps only `Primitive::Mesh` entries. A paint callback is dropped, because a callback is code compiled into the shell's DLL. Texture changes travel as egui's `TexturesDelta`, which the executable's `egui-wgpu` renderer applies. Requests are small enums and indices, never closures.

The frame does carry egui's own types, such as `ClippedPrimitive` and `CursorIcon`. That is allowed, because those types come from the one egui inside `pill_editor_core`, not from the shell. The rule is about **ownership**, not about egui: nothing that crosses may hold code or a type that the reloadable DLL owns.

---

## What happens in one shell pass?

`egui_shell_update` is an ECS system declared with `run_phase = "post_project"` and `run_in_edit_mode = true`. It runs after the project's own ECS systems in every update: while editing, while playing, and while the project is paused. It takes its resources, returns without doing anything when one is missing, and calls `shell::run_frame`.

`run_frame` works through these steps, in this order:

1. **Install the theme if it changed.** When `snapshot.theme_generation` differs from `state.applied_theme_generation`, the shell installs the snapshot's theme on the main context and on every popped-out window's context.
2. **Remap module panel tabs, once per session.** A saved layout names panel tabs by registry slot. The dock maps each slot back through the panel ids it saved, so a panel finds its tab again.
3. **Turn host notices into toasts**, before the dock draws, so a reload that happened in this update is on screen in this update.
4. **Claim the egui contexts**, on the first pass of a new shell generation only ([why](#why-is-egui-s-data-map-cleared-after-a-reload)).
5. **Build egui's input** from `EguiShellInput` with `input::raw_input`.
6. **Follow Play and Stop.** Entering Play remembers the tab in front and asks for the Game tab. Stop asks for the remembered tab again. The project's `focus_game_on_play` editor setting turns this off.
7. **Split the session into separate borrows** and build `EditorTabViewer`, the `egui_dock::TabViewer` that draws every tab. Its `scene_rects` list is sized from the dock before the pass, so a scene view added this update already has a slot.
8. **Run one egui pass.** Inside `Context::run_ui` the shell draws, in this order: the menu bar, the `DockArea`, the asset dialog, the About window, the toasts, the command palette, and the windows module panels asked for. The palette is drawn after the dock, the dialogs and the toasts, so it sits above them.
9. **Convert the output** with `frame_from_output`, then move the viewer's `scene_rects`, `game_rect` and `overlay_regions` onto the frame.
10. **Settle the pass.** The shell discards the texture changes of the frame it is about to replace, then runs `settle_pass`, which applies the requests the pass deferred and returns the final `EguiShellFrame`.
11. **Record the timing** for the Statistics tab, and log `[editor] egui frame` every 210 passes or when a pass took 16 ms or more.

Every tab body runs through `tab_body`. It times the tab for the Statistics tab, opens a profiler zone named after it, and switches text wrapping to truncate, because a tab never scrolls sideways.

> **Example:** you click the `Camera` row in the Entities tab.
>
> 1. **Before the update**, the main window reports the pointer move and the button events. They go to `shell_events`, and the publish phase copies them into `EguiShellInput`.
> 2. **During the pass**, `raw_input` turns them into egui events and the dock draws the Entities tab. When the release arrives, the row's `clicked()` returns `true`, and `select_entity_click` writes the new selection into `EditorSelection` and logs `[editor] selection changed`.
> 3. **In the same pass**, the Inspector still shows the previous entity. It draws `snapshot.detail`, which the executable captured before the pass.
> 4. **In the next update**, the publish phase captures the camera's components into a new snapshot and publishes the selection as the renderer's outline. The Inspector now shows the camera, and the scene views draw its outline.

### Why are some requests applied after the pass?

Because while `DockArea::show_inside` runs, `egui_dock` holds the dock mutably, and every tab is drawn from inside that borrow. A tab menu that wants to pop its own tab out cannot change the dock tree while it is being drawn from it.

So the shell has three ways to ask for something, and each one is applied at a different moment:

| Channel                  | Type                                          | Applied by                   | When                                    | Used for                                                                 |
| ------------------------ | --------------------------------------------- | ---------------------------- | --------------------------------------- | ------------------------------------------------------------------------ |
| Edits                    | `EditorCommand` batches in `PendingEditorCommands` | The executable's drain   | Next update, before the snapshot        | Anything undoable: fields, entities, components, assets, preferences, the gizmo tool |
| Asks for the executable  | `ShellRequests`, carried on `EguiShellFrame`  | The executable               | Same update, after the world update     | Undo or redo from the menu, bringing a tab to the front, opening a Problems row |
| Dock and window asks     | `FrameRequests`, local to the shell           | The shell's `settle_pass`    | Same update, right after the pass       | Pop out, redock, a new scene view; the drag-out path and the quit request travel on the frame |

> **Example:** you choose **Window > New Scene View**.
>
> 1. During the pass, the menu item sets `deferred.new_scene_view`. The dock is borrowed, so nothing else happens yet.
> 2. Right after the pass, `settle_pass` adds `Scene(2)` to the focused tab group and sets `requests.pending_tab` to it. The log says `[editor] scene view added`.
> 3. In the consume phase, the executable activates that tab.
> 4. In the next update the dock draws `Scene 3`, its tab reports a rectangle in slot 2, and the present phase opens a third child window and renderer surface there.

> **Example:** you move an entity, then choose **Edit > Undo**.
>
> 1. During the pass, the menu item pushes `HistoryRequest::Undo` into `requests.history`. The shell never walks the history itself: that belongs to the executable's side of the update.
> 2. `settle_pass` moves the request onto the frame.
> 3. In the consume phase of the same update, the executable drains the request and calls `drain::step_history`. That pops the newest undo step and queues its inverse batch in `PendingEditorCommands`, as a batch that is applied but not recorded again.
> 4. In the next update, the service phase applies the batch, the snapshot shows the old position, and the tabs and the scene views draw it.

### In which order does `settle_pass` work?

The order is fixed, because later steps depend on earlier ones:

1. Drop the egui context of any tab that is no longer popped out.
2. Run one more pass for each popped-out tab, in its own context, with the same viewer. This is the only step that draws.
3. Pop out the tab a tab menu asked for. It moves after the popped-out passes, so it is still drawn in the dock for the rest of this update.
4. Redock a floating surface's tabs. This follows the pop-out, because both change the dock tree.
5. Add the new scene view, or bring the existing one to the front.
6. Clear a module window's answer, once a pass has read it.
7. Clear the scripted channel's panel window request, once its panel has drawn.
8. Queue one toast for each module panel that just went over its time budget. The budget is complete only after every pass that timed a panel.
9. Move `ShellRequests`, the drag-out path and the quit flag onto the frame, in one take.

---

## How is the dock organised?

The dock is an `egui_dock` tree of `EditorTab` values, wrapped in `EditorDock` and kept in `EguiShellState`. `egui_dock` handles the splits, the tab bars and the dragging. The editor adds its tab set, its default layout, pop-out windows and versioned saving.

### What is a tab?

`EditorTab` is an enum: `Scene(u8)`, `Game`, `Entities`, `Systems`, `Inspector`, `Assets`, `Console`, `Problems`, `Statistics`, `Preferences` and `Module(u16)`. Each tab has a display title and a **wire name** that the logs, the scripted channel and the pop-out windows use: `scene`, `scene2`, `game`, `inspector`, `module:3`. `EditorTab::from_wire` parses a wire name back.

The enum is written into the saved layout. **Adding or changing a tab is a layout schema change:** raise `LAYOUT_SCHEMA_VERSION` (13 today), and add a rule to `migrate` if older layouts should survive instead of resetting.

### How does a tab get drawn?

`EditorTabViewer` implements `egui_dock::TabViewer`. Its methods do almost nothing themselves. Each one forwards to a free `#[pill_hot_fn]` function: `tab_title`, `tab_body`, `tab_context_menu` and `tab_button`. The reason is hot patching, explained [below](#how-is-the-shell-hot-patched).

- **The viewport tabs stay transparent.** `clear_background` returns `false` and `scroll_bars` returns no scroll bars for `Scene` and `Game`, so their bodies stay empty holes.
- **The active tab's underline is painted in `tab_button`.** `egui_dock` draws one line colour under every tab, so the shell paints the accent itself, only under each group's active tab.
- **Tab bars have no collapse button and no close-all button**, so a tab group closes exactly when its last tab closes.
- **A module panel's tab** takes its title from `PanelRegistry`, and `draw_module_panel` calls the panel's draw function only while its module is loaded. [Extending the editor](extending_editor.md#how-does-the-editor-keep-a-reloaded-module-s-registrations-safe) explains the liveness markers.

### Where can a tab live?

A tab can be in one of three places, and only one at a time. A tab drawn by two surfaces in one pass would break egui's rule that each widget belongs to one layer.

| Place                    | How it gets there                                     | Drawn by                                  | egui context                    | OS window                          |
| ------------------------ | ----------------------------------------------------- | ----------------------------------------- | ------------------------------- | ---------------------------------- |
| Docked                   | The default layout, or dragged there                  | The main pass                             | The main one                    | The main window                    |
| A floating dock window   | `egui_dock`'s own **Eject**, or the scripted undock   | The main pass, as a separate dock surface | The main one                    | The main window (an egui window inside it) |
| Popped out               | **Pop Out** in the tab's menu                         | Its own pass, in `settle_pass`            | Its own, in `popout_contexts`   | Its own                            |

A popped-out tab leaves the dock tree and joins `EditorDock::popouts`, so a save remembers it. It needs its own egui context because it is drawn in another window, with its own coordinates, its own input record in `EguiPopoutInputs`, and its own widget memory. The window has a **Redock** button at the top, because there is no tab bar around it. The last docked tab can never be popped out, because a redock needs a tab group to return to.

> **Example:** you right-click the Inspector's tab and choose **Pop Out**.
>
> 1. The tab menu sets `deferred.tab_popout`. Step 3 of `settle_pass` removes the Inspector from the dock tree and adds it to `popouts` (`[editor] popout moved`).
> 2. In the next update, step 2 of `settle_pass` creates a context for the Inspector, installs the theme on it, and runs its pass, which produces a `PopoutFrame`.
> 3. The present phase finds a frame for a tab that has no window yet. It opens one (`[editor] popout opened`) and paints the frame into it.
> 4. From then on, events from that window go into the Inspector's record in `EguiPopoutInputs`, in the window's own coordinates. The main window's pass never sees them.
> 5. You click **Redock**. The pop-out's pass puts the Inspector back into the focused tab group (`[editor] popout returned`) and builds no frame for it. The present phase finds no frame for that window any more and closes it (`[editor] popout closed`).

### How are scene views numbered?

A scene tab's index pairs it with one child window, one renderer surface and one orbit camera, for the whole session. A new view takes **the highest index in use plus one**, never the number of views. A view closed in the middle therefore never gives its index, with its window and camera, to a new tab. Closing the view with the highest index does free that index, and the next new view takes it over.

> **Example:** you open `Scene 3`, so the dock holds the indices 0, 1 and 2. You close `Scene 2` (index 1) and choose **Window > New Scene View**. The highest index in use is still 2, so the new tab is `Scene 4`, index 3, with a new window, surface and camera. Index 1's window stays hidden for the rest of the session. Had you closed `Scene 3` instead, the new view would have taken index 2 again, with that view's window and camera.

`scene_view_count` is the highest index plus one, and it counts popped-out views too. One editor opens at most `SCENE_VIEWS_MAX` (8) scene views.

### How is the layout saved?

The dock is saved to `editor_egui_layout.yaml` in the editor's state folder, by `request_quit`. **File > Quit**, the scripted channel's quit and the test deadline all go through it. It writes the registry's panel ids first, so the next run can map the module tabs back, and then deletes the recovery file described below.

Before writing, `EditorDock::settled` replaces the placeholder rectangles of nodes that were never drawn. `egui_dock` starts them at plus and minus infinity, and YAML would write those as values that cannot be read back.

On load, a document with the current schema is used as it is. An older one that `migrate` knows is upgraded and written back (`[editor] layout migrated`). Anything else falls back to the default layout (`[editor] layout reset`). A missing file is a normal first run and logs nothing.

While the editor runs, it also writes `editor_egui_recovery.yaml` with the dock and the selection. Every 120 updates it builds a short key from the number of dock surfaces, the number of panel ids and the selection, and it writes the file when that key changed. Moving a tab or a splitter does not change the key, so the recovery file can hold an older arrangement than the one on screen. `request_quit` deletes the file. Finding it at startup means the last run did not end through `request_quit`, so the editor restores that dock and selection (`[editor] recovered editor state after an unclean exit`).

---

## How do the scene views show through the UI?

Each viewport tab leaves a hole and reports where the hole is. The executable then moves a real OS child window, where the renderer draws the scene, to exactly that place, under the transparent UI layer.

1. **The tab measures its body.** `scene_body_rect` returns the tab body's rectangle in logical points. A scene tab writes it into `scene_rects[view]`, and the Game tab into `game_rect`. A tab that is not the active one in its group is not drawn, so its slot stays `None`.
2. **The executable places the windows.** In the present phase it opens any view the list asks for, then converts each rectangle to physical pixels and clamps it to the window. With the composition overlay, each view's window is grown by 16 logical points (`COMPOSITION_VIEW_OVERSHOOT`), so no gap shows between the scene and the tab's edges. A `None` slot hides that view's window.
3. **The shell draws over the hole.** The fps chip, the floating toolbox, the entity badges and the marquee are drawn in the scene tab's body, and they appear above the scene because the UI layer is above the child window.

> **Example:** you drag the splitter between the Entities column and the center tab group to the right.
>
> 1. Hovering the splitter already made egui ask for a resize cursor, which the executable set.
> 2. Your press can land on the `Scene` child window, because that window is grown past the tab body and the splitter sits in the grown margin. `scene_point_is_ui` sees that the point is outside the tab body and treats it as UI, so no pick starts. The press still reaches egui, which starts the splitter drag.
> 3. In every update of the drag, `egui_dock` lays the tree out with the new split, and the `Scene` tab reports a narrower rectangle.
> 4. The present phase of that same update moves and resizes the child window to the new rectangle, before the overlay paints. The view follows the splitter without lagging an update behind.

### Why must everything drawn over a viewport claim its rectangle?

Because the UI layer receives no input. The overlay is a composition layer, or a window that ignores the pointer, so the OS delivers a click over a scene view **to the scene's child window**, even where a menu is drawn on top.

The executable handles this in two steps:

- It forwards the click to the shell, shifted into the main window's coordinates, so egui sees it and the menu item works.
- Before the scene acts on the same click, `scene_point_is_ui` checks whether the point is inside one of the pass's `overlay_regions`, or in the grown margin outside the tab body. If it is, no pick, gizmo grab or marquee starts.

> **Example:** you right-click a tile in the Assets tab, and the menu opens far enough up that it hangs over `Scene`. You click **Rename**. The OS sends the press to the `Scene` child window. The executable passes it to the shell, and egui runs the menu item. Then the scene's own press handler asks `scene_point_is_ui`. The menu drew through `context_menu`, which added its rectangle to `overlay_regions`, so the answer is yes: no pick is queued, and the selection does not change.

**Rule for new UI:** anything that can appear over a viewport must add its rectangle to `overlay_regions`. If it does not, a click on it also selects whatever is behind it. The shell has one helper per case:

| Helper             | Use it for                                                                   |
| ------------------ | ---------------------------------------------------------------------------- |
| `claim_pointer`    | Any rectangle you drew yourself: a dialog, the About window, a chip          |
| `context_menu`     | A right-click menu; it logs the click and claims the open menu               |
| `mark_menu_region` | A menu you opened another way                                                |
| `floating_popup`   | A picker under a field; it also reports a press outside it, so it can close  |

The dock's own tab menu is the one exception: `tab_context_menu` pushes its `ui.min_rect()` itself, because `egui_dock` draws that menu's border and background.

The executable does not use egui's `wants_pointer` to route scene clicks. It only logs when the claim changes. The rectangles decide.

---

## How does input reach egui?

The executable decides which window an event came from, and only events from the editor's own windows reach the shell. [How the editor works, Stage 7](editor_implementation.md#stage-7-where-does-a-click-or-a-key-press-go) explains this focus rule from the user's side. Here is the path inside the code.

### Which events does the shell receive?

1. **Find the source window.** `window_event` checks whether the event came from the main window, a scene view's child window, the Game view's child window, or a popped-out tab's window. An event from any other window is dropped.
2. **Translate it.** `translate_window_event` turns a winit event into the engine's `InputEvent`s.
3. **Shift the pointer.** A child window reports positions relative to its own corner. `offset_pointer` adds the window's placed origin, so every position is in the main window's client coordinates, which is where the shell laid out its UI.
4. **Route it.** An event from a popped-out window goes into that tab's record in `EguiPopoutInputs`. An event from the Game window goes to the engine's input, so the project's ECS systems see it. Every other event goes to `shell_events`.
5. **Publish it.** In the publish phase, `EguiShellInput.events` becomes the current modifier state, followed by everything in `shell_events`. When the list holds a paste chord, the executable reads the OS clipboard once and sets `paste_text`. `cursor` carries the last known pointer position.

> **Example:** the scale factor is 1.5, and the `Scene` child window is placed at (480, 150) physical pixels inside the main window. You move the pointer to (60, 30) in that child window's own pixels.
>
> 1. The scene's own handler keeps the child-local (60, 30), which is what a pick uses.
> 2. `offset_pointer` adds the window's origin, so the event says (540, 180) in the main window's physical pixels.
> 3. The event is routed to the shell, because a scene view's window is one of the editor's own windows.
> 4. The bridge divides by the scale factor, so egui sees the pointer at (360, 120) logical points, which is inside the `Scene` tab's body where the shell laid it out.

### How does the bridge turn engine events into egui events?

`pill_editor_core::input::raw_input` replays the list in order and builds egui's `RawInput`:

- **Units.** The engine reports positions and pixel scrolling in physical pixels, and egui wants logical points, so they are divided by the scale factor. The screen size is already in points.
- **Carried state.** egui expects every button and key event to carry the pointer position and the modifiers. The engine reports those as separate events, so the bridge remembers the latest of each while it replays.
- **A button needs a position.** A button event that arrives before any known position is dropped, because egui could not tell which widget it hit. That is why `cursor` seeds the position: a release often arrives with no move in front of it.
- **Mapping.** Ctrl becomes both `ctrl` and `command` in egui's modifiers. The Super key, the side mouse buttons and keys egui has no name for are dropped. Keypad digits map to the normal digits.
- **Ignored events.** Raw mouse motion, focus changes and gamepad events are for the game and the cameras, not for the UI.
- **Paste.** `paste_text` is appended last, as an `Event::Paste`.

> **Example:** you press Ctrl+V in an Inspector text field. winit reports a modifier change and then the V key. The executable sees the paste chord in the shell's list, reads the clipboard text and sets `paste_text`. The bridge replays the modifier change, the key press with `ctrl` set, and then the `Paste` event, and egui's text field inserts the text.

### What does the executable do with egui's answers?

- **Cursor.** It sets the winit cursor to the icon egui asked for. The resize shapes matter as much as the hand: without them, the wide grab area around a dock splitter is invisible.
- **Copy.** egui's own copy, for example selected text in a field, goes through the same clipboard writer the editor's structured copy uses.
- **IME.** It allows text composition while egui wants the keyboard, because the candidate window belongs to the focused text field.
- **Drag out.** A tile dragged past the window's edge becomes an OS drag of that file.

### Where are keyboard shortcuts handled?

In the executable, not in egui. `window_event` passes every key press from any of the editor's windows to `gizmo_shortcut`, which calls `run_bound_command`. That function first lets the active tool take the key, then asks `CommandRegistry::resolve` which command the chord is bound to, from the keymap preset plus the overrides in `keybindings.yaml`. Until the keybindings file has been read once, no shortcut runs.

The shell draws its menus and the command palette from the same registry, and the palette runs a row through `run_menu_action`, the same call a menu item makes. So a shortcut, a menu item and a palette row all end in the same command. Shortcuts do not check egui's keyboard focus yet; see [Exceptions and limitations](#exceptions-and-limitations).

> **Example:** with the Unity keys, which the editor uses when there is no keybindings file, you press `E` while the `Scene` view has focus.
>
> 1. The event loop handles the key event before the next update. `run_bound_command` resolves `e` to `editor.tool_rotate` and logs `[editor] shortcut ran`.
> 2. `set_gizmo_tool` does not change the gizmo directly. It queues a `SetGizmoTool` command, the same edit the toolbox row and the View menu queue, and logs `[editor] gizmo tool`.
> 3. The key event also goes to the shell as usual. No text field has focus, so egui does nothing with it.
> 4. In the next update, the service phase applies the command, the toolbox draws its Rotate row as active, and the scene views draw the rotation handles.

---

## How is the UI painted?

The executable paints the UI after the world update, on its own GPU device, with `egui-wgpu`. The renderer module, which draws the scene, never sees it.

### What does the present phase do?

`present_ui` runs these steps in order:

1. Keep the floating overlay window over the editor's client area (outside Windows only).
2. Take the `EguiShellFrame` out of the world with `std::mem::take`. When there is none, build the safe-mode frame instead.
3. Place or hide each scene view's window and the Game view's window, and keep `overlay_regions` and `scene_rects` for the next update.
4. Apply the cursor, the IME state, a drag out and egui's copied text.
5. Present the pop-outs: open a window for each new popped-out tab, close the ones that are gone, place popped-out scene views, and paint each pop-out's frame.
6. Paint the main frame through the overlay.
7. Clear the pop-outs' event lists, so no event is replayed in a second pass.

### What are the overlay modes?

The overlay is where the UI's pixels go. Its mode decides whether the scene can show through the UI.

| Mode (`OverlayMode`) | Platform     | How it sits above the scene                                                                                     | Transparent? | Chosen when                                           |
| -------------------- | ------------ | --------------------------------------------------------------------------------------------------------------- | ------------ | ----------------------------------------------------- |
| `Composition`        | Windows      | A DirectComposition visual on a topmost target over the main window; wgpu draws into it through `SurfaceTargetUnsafe::CompositionVisual` (DX12 only) | Yes          | The default on Windows                                |
| `Floating`           | Linux (X11)  | A separate undecorated window, transparent, ignoring the pointer, kept over the client area and shown only while the editor has focus | Yes          | The default on Linux                                  |
| `Window`             | Every platform | The main window's own surface; the child windows sit above it                                                 | No           | `PILL_EDITOR_NO_OVERLAY=1`, or the overlay was refused |

**Why DirectComposition on Windows?** A normal swapchain on the main window cannot be transparent over a child window. A composition visual on a topmost target can: the desktop compositor blends it above every child surface, pixel by pixel. The composition device is created only in the executable, through the `windows` crate. If a shared DLL created it, every hot patch of that DLL would import `dcomp.dll`.

**Why the `Window` mode looks different.** In this mode the scene's child windows are drawn above the UI. A menu that opens over a viewport is hidden behind the scene, and the views are not grown, because a grown window would cover the tab bar.

**Why X11 on Linux?** Every view is a child window placed inside the main window. Wayland allows neither child windows nor placement by the client, so a docked view would float wherever the compositor put it. When an X display is available, the editor therefore removes `WAYLAND_DISPLAY` before the event loop starts and runs through XWayland. `PILL_EDITOR_WAYLAND` keeps the native backend, for sessions where every view is popped out.

When no overlay could be created at all, not even the `Window` one, the executable retries the composition overlay every 120 updates (Windows only).

### What happens inside `OverlaySurface::render`?

1. **Skip empty updates.** With no meshes, the first empty update clears the surface and presents once, so old content disappears. Later empty updates do no GPU work at all.
2. **Apply the texture changes**: every new or patched image first, then the freed ones.
3. **Get the next swapchain image.** A "suboptimal" image is still drawn. Any other failure is logged, and the next update tries again.
4. **Record and present.** Upload the vertex and index buffers, clear to fully transparent (or to a dark neutral in the `Window` mode), draw the meshes, submit, present.

The overlay draws in `Bgra8UnormSrgb`. In the two transparent modes it uses premultiplied alpha, where each colour is already multiplied by its alpha: that is the form `egui-wgpu` draws in and the compositor blends.

### Why must every texture change be applied or cleared?

Because epaint checks, in debug builds, that a `TexturesDelta` holding updates is never dropped unapplied, and panics when one is. Three places in the UI path protect against it:

- `run_frame` calls `discard_unapplied_textures` on the frame it is about to replace. A reload can run a pass while the previous frame is still waiting to be drawn.
- `OverlaySurface::render` clears the delta when it skips an empty update.
- A popped-out tab that is redocked during its own pass clears its delta, because no window will paint it.

**Rule for new code:** never drop an `EguiShellFrame` or a `TexturesDelta` that may hold updates. Apply it, or call `clear()` on it.

### How do images reach the UI?

| Image                 | Created by                                                                  | Reaches the GPU as                     |
| --------------------- | --------------------------------------------------------------------------- | -------------------------------------- |
| Fonts                 | egui, in the context, from the fonts the theme installed                   | egui's font atlas, through the delta   |
| The brand mark        | `EguiShellState::mark_texture`, once per session                            | A texture the context owns             |
| Asset previews        | The renderer module draws one off-screen; the executable loads the pixels into the shell's context | A texture in `state.previews`, sent in the next pass's delta |

Asset previews show that **the two GPU devices never share a texture.** The renderer module draws a tile's preview on its own device and copies the pixels back to memory (`PreviewResults`). The executable then calls `load_texture` on the shell's context, and the next pass sends the image to the executable's device like any other egui texture. Only one preview is in flight at a time, and only tiles the grid drew in this pass are asked for.

> **Example:** you open a folder of textures in the Assets tab, with previews turned on.
>
> 1. During the pass, the grid draws one tile per file and records each tile it drew with `previews.push_visible`. A tile with no preview yet shows its type icon.
> 2. In the consume phase, `apply_asset_previews` picks the first drawn tile that still wants an image and asks the renderer for its preview.
> 3. In a later update, the renderer draws the preview off-screen on its own device and returns the pixels in `PreviewResults`.
> 4. The executable calls `load_texture` on the shell's context, stores the handle in `state.previews`, logs `[editor] preview ready`, and asks for the next tile.
> 5. The next pass carries the new image in its `TexturesDelta`. The overlay's renderer uploads it, and the tile draws the preview instead of the icon.

### Why does each pop-out window have its own renderer?

Because egui numbers its textures per context. Every context's font atlas, for example, is texture 0 of that context. A pop-out has its own context, so the executable gives each pop-out window its own `egui_wgpu::Renderer` and its own surface, in the `Window` mode. One shared renderer would mix up the textures of different contexts.

---

## When does the UI redraw?

The editor draws an update only when something asks for one; [How the editor works](editor_implementation.md#does-the-editor-draw-every-frame) covers the idea. The UI adds three reasons to draw:

- **Input to the editor's windows** sets the input demand as soon as the event arrives.
- **egui's own repaint request.** `frame_from_output` takes the earliest `repaint_delay` any viewport asked for, ignoring egui's "never" value, and stores it in `repaint_after`. The executable only checks whether a request was made, so a delayed request is drawn at once.
- **A changed snapshot.** The executable compares each new `EditorSnapshot` with the last one field by field. Its `frame_index` and the console's lines are left out, so an idle editor whose console is filling does not draw every update; the 250 ms idle poll draws those lines instead.

`PILL_EDITOR_CONTINUOUS_REDRAW=1` draws every update, which is what you want when you measure the shell's cost.

---

## How does the shell survive a hot reload?

A new generation of the shell finds all of its long-lived state in the world, and the only thing it throws away is egui's per-widget memory.

### What is a shell generation?

Each load of the shell's DLL is one **generation**. A hot reload unloads generation N and loads generation N+1. Static variables in the shell's DLL start fresh in the new generation. World resources stay, because their types belong to `pill_editor_core`, which never reloads.

### What does a new generation keep?

Everything in `EguiShellState`. Its fields fall into four groups, and a new field belongs in the group whose owner it shares:

| Group             | Fields                                                                                                   | Why it is kept                                                  |
| ----------------- | -------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| The reload handle | `context`, `dock`, `mark`, `popout_contexts`, `applied_theme_generation`, `panels_remapped`              | A new generation must find them exactly where the last one left them |
| Pass state        | The asset dialog, the preferences draft, the toolbox, the project browser, the Inspector, the menu bar, the toasts, the palette, the panel windows, the previews | So a redraw continues where it was                              |
| Measurements      | `frame_index`, `stats`, `panel_budget`                                                                   | The Statistics tab and the log read them                        |
| Requests          | `requests`, `pending_panel_window`, `console_filters`                                                    | An ask in flight must not be lost                               |

The selection, the snapshot, the notices and the command resources are separate resources, and `register` claims them again on every load in the same way.

### Why is egui's data map cleared after a reload?

Because values in it can hold code from the old DLL. egui keeps small per-widget values in `Memory::data`, a map of typed values: a scroll position, a text field's cursor, `egui_dock`'s own saved state. Each value is stored together with the code that clones and drops it. egui's generic functions are compiled into the crate that calls them, so a value stored by a shell widget can carry drop code and a vtable compiled into the shell's DLL.

After a reload the host does not unload the old DLL at all: every generation stays mapped for the rest of the process, and the current one stays mapped through the quit (see [Why does the host keep old DLLs loaded?](../levels/hosting/hot_reloading.md#why-does-the-host-keep-old-dlls-loaded)). A value that kept an address into a released DLL would jump into memory that is no longer mapped the next time egui cloned or dropped it, and the editor would crash - which is what the bounded graveyard used to do.

So the first pass of every generation clears the map, while the previous generation's DLL is still loaded and the old values' drop code can still run:

- `claim_shell_context` keeps its "already claimed" flag in a `static` of the shell's DLL. A new generation's static starts as `false`, so the claim runs exactly once per generation and does nothing on later passes.
- The flag cannot live in `pill_editor_core` with the rest of the session: the core outlives every generation, so its flag would stay set after the first one.
- The clearing itself is `EguiShellState::claim_generation`. It clears the main context and every pop-out context, and the log says `[editor] shell context claimed`.

Only that map is cleared. The fonts, the textures and the rest of the context stay.

> **Example:** you are scrolled halfway down the Assets grid, with the cursor in an Inspector text field. You save an edit that needs a hot reload. On the next update the dock, the tabs, the open folder and the selection are all where they were. The Assets grid is scrolled back to the top and the text cursor is gone, because both lived in egui's data map.

### What must shell code never do?

**Never store your own types or closures in an egui context.** That covers:

- `Context::data` and `Context::data_mut`, and the map's own methods such as `insert_temp`, `get_temp` and `insert_persisted`.
- `Context::set_request_repaint_callback`.
- `Context::on_begin_pass` and `Context::on_end_pass` (egui plugins).
- Any shape that carries an `egui::PaintCallback`.

The claim does not make these safe. A callback is not kept in the data map, so the claim would not remove it, and a value stored later in the same generation is still a dangling value after the next reload.

Keep long-lived state in `EguiShellState` instead, in the group it belongs to, or in another world resource whose type lives in a shared DLL. `test_coding_standards.py` flags these calls, but see [Exceptions and limitations](#exceptions-and-limitations) for where it looks. A line that must touch the map on purpose carries the `egui-state-ok` marker, and only a test that plants a previous generation's value uses it.

### How is the shell hot patched?

Most edits to a tab's code are hot patches, not reloads. [Hot function patching](../levels/hosting/hot_function_patching.md) explains the three routes. The shell uses all of them:

| What you edit                                                     | Route          | Platforms                |
| ----------------------------------------------------------------- | -------------- | ------------------------ |
| The `egui_shell` ECS system                                       | `engine-slot`  | Every platform           |
| One of the 12 `#[pill_hot_fn]` functions: the five tab bodies (`entities_tab`, `systems_tab`, `inspector_tab`, `assets_tab`, `preferences_tab`), `scene_context_menu`, `toolbox_overlay`, `draw_module_panel`, and the `TabViewer` bodies `tab_title`, `tab_body`, `tab_context_menu`, `tab_button` | `artifact-slot` | Every platform |
| Any other function                                                | `prologue`, through the function inventory the build script writes | Windows x86-64 only; elsewhere the edit reloads |

A patch crate compiles one function body in a crate of its own. It copies the edited file's top-level `use` lines and adds `use pill_editor_shell::*;`. Everything that body names must therefore be reachable from outside the crate, which gives the shell its rules:

1. **Everything is `pub`**: every function, constant and module in `shell/`, and every field of `EditorTabViewer`.
2. **Every file under `shell/` opens with two absolute globs**: `use pill_editor_shell::shell::prelude::*;` and `use pill_editor_shell::shell::*;`. A `super::` path would point at nothing in the patch crate. Files that do not need the second glob keep it with `#[allow(unused_imports)]`.
3. **`shell.rs` re-exports each module's items**, in one block per module, in the order the modules are declared, and the crate root re-exports `shell::*`. `test_coding_standards.py` checks the order.
4. **No body lives in an `impl` whose header contains `<` or `where`.** The scanner cannot address those methods, so `impl TabViewer for EditorTabViewer<'_>` only forwards, and the real body is a `#[pill_hot_fn] pub fn` beside it.
5. **`run_frame` names helpers through the package path**, such as `pill_editor_shell::shell::settle_pass`.

A body that names something private fails to compile as a patch, and the host falls back to a hot reload.

> **Example:** you change the text of a row in `entities_tab` and save. The host finds one changed function, compiles it as a patch and points `entities_tab`'s dispatch slot at the new code. Nothing reloads, so the claim does not run and even the scroll positions stay. If you change `scroll_bars` inside the `impl TabViewer` block instead, the scanner cannot address it, and the same save becomes a hot reload.

---

## How does the theme reach every egui context?

The executable resolves the theme, the snapshot carries it, and the shell installs it on each of its contexts when the theme's generation number changes.

1. **The executable merges the layers.** `watch_theme` merges the code default (`style::default_theme`), the user's file named by the `theme` preference, and the project's layer under `res/editor/`, in that order, with `style::merge_layers`. A layer with an invalid value is skipped and named in the log, and the other layer still applies. The fonts the layers name are resolved too. Any change increases the theme generation.
2. **The snapshot carries the result**: `theme`, `theme_generation`, `theme_layers` and `theme_fonts`.
3. **The shell installs it** when the generation differs from `applied_theme_generation`, with `style::apply_theme`, on the main context and on every pop-out context. A context created later, such as a new pop-out or the safe-mode panel, calls `style::apply`, which installs the theme that is already recorded.
4. **`apply_theme` records the theme** in a process-wide value inside `pill_editor_core`, and installs egui's style and fonts through the UI kit. It logs `[editor] theme applied` once per new theme, not once per context, and `[editor] fonts installed` when fonts changed.

> **Example:** you change `accent` in your project's `res/editor/editor.theme` and save.
>
> 1. The host's asset watcher reimports the file, because the project layer is loaded through the project's asset store.
> 2. On a later update, `watch_theme` sees the new content in the service phase. It merges the code default, the user's file and the project layer again, and records a new generation.
> 3. The publish phase puts the merged theme and the new generation on the snapshot.
> 4. The shell's pass sees a generation it has not installed. Before it draws anything, it calls `apply_theme` on the main context and on every pop-out context, and the log says `[editor] theme applied` with the merged layers. The fonts did not change, so they are not installed again.
> 5. The same pass draws with the new accent. Nothing was reloaded or restarted.

Because the record lives in the shared DLL, a reloaded shell finds the theme already installed, and it does not install the fonts again.

**Fonts** are installed in this order: the fonts a theme layer names, then the vendored Inter (text) and JetBrains Mono (code and numbers), then egui's defaults. Phosphor's icon fonts get families of their own and never join a text family, because Phosphor's regular face also maps the lowercase Latin letters, to empty glyphs.

**Colours** always come from the theme. Shell code asks for a role, such as `style::text()`, `style::panel()` or `style::accent()`, and never writes a colour value. `test_coding_standards.py` refuses `Color32::` literals in the editor's UI code, apart from a short list of places whose job is colour maths. The dock's look comes from `style::dock_style`, and `style::play_tint` tints the menu bar and the tab bars while a play session runs, more strongly while it is paused.

[User interface, Stage 6](../levels/user_interface.md#stage-6-how-do-themes-work) explains the `.theme` files themselves and the path rules for `res/editor/`.

---

## What does the editor draw when the shell is not loaded?

A small **safe-mode** panel. When `present_ui` finds no `EguiShellFrame`, for example because the shell failed to build on startup, it calls `fallback_frame` instead.

The fallback is drawn with the executable's own `fallback_context`, styled with the same recorded theme. It lists the build problems that stopped the shell, each with its `file:line`, and a **Retry** button that calls `retry_shell_module`. That asks the host to load the shell again, so a fix made while the editor is in safe mode takes effect without a restart. The scripted line `safe_mode retry` runs the same retry. The log says `[editor] safe mode` once.

The scene keeps rendering behind the panel, because nothing else in the update depends on the shell.

> **Example:** you start the editor while the shell has a compile error.
>
> 1. The shell's first load fails, so its `register` never runs and no `EguiShellFrame` exists. The present phase draws the safe-mode panel instead, listing the error with its `file:line` (`[editor] safe mode`).
> 2. You fix the error and trigger the retry. Today that is the scripted `safe_mode retry` line, because the button does not receive clicks yet (see [Exceptions and limitations](#exceptions-and-limitations)).
> 3. `retry_extension` asks the host to build and load the shell again (`[editor] safe mode retry requested`). Once it loads, its `register` creates the boundary resources and `EguiShellState`, and logs `[editor] pill_editor_shell loaded`.
> 4. From then on the shell's pass runs inside the world update, `present_ui` finds an `EguiShellFrame`, and the dock replaces the panel.

---

## How does the browser editor differ?

`pill_web_editor` runs the same shell code against the same boundary types, so the tabs look and behave the same. What changes is everything the executable does around the pass:

| Question                       | `pill_editor` (native)                                   | `pill_web_editor` (browser)                                     |
| ------------------------------ | -------------------------------------------------------- | --------------------------------------------------------------- |
| How is the shell loaded?       | As a DLL, with hot reload and hot patch                  | Linked into the wasm module; it never reloads                   |
| Where is the UI drawn?         | In the overlay above the scene's child windows           | On a transparent UI canvas above the scene canvas, with its own wgpu device |
| Which events reach the shell?  | Only events from the editor's own windows (the focus rule) | Every event on the UI canvas, which the engine also receives  |
| Clipboard                      | The OS clipboard, through the executable                 | None: `paste_text` is always empty                              |
| Scene badges and the marquee   | Yes                                                      | Not yet                                                          |
| Popped-out tabs                | Each in its own OS window                                | Not drawn: only the main frame's meshes are painted             |
| Quit                           | Ends the run                                             | Ignored, because a page cannot close itself safely              |
| Scripted channel               | `PILL_EDITOR_TEST_COMMANDS`                              | `window.pillEditor.command(...)`; row rectangles are always logged |

---

## Exceptions and limitations

- **Shortcuts ignore egui's keyboard focus.** The executable resolves a chord from the raw key event of any editor window, the Game window included, before the event is routed, and it does not check `wants_keyboard`. With the Unity preset, `w` is bound to Translate, so typing a `w` into an Inspector text field can also switch the gizmo tool.
- **The safe-mode panel receives no input events.** `fallback_frame` builds its `RawInput` with only the screen rectangle, so its Retry button cannot be clicked with the mouse yet. The scripted `safe_mode retry` line reaches the same retry.
- **The egui-state check does not cover the shell.** The check in `test_coding_standards.py` applies to paths under `extensions`, `examples` and `devops/tests/projects`. The shell lives in `modules/editor/pill_editor_shell/`, so its own code relies on review and on the claim.
- **Closing the main window does not save the layout.** Its close button ends the event loop directly, without `request_quit`. The layout file keeps the previous save and the recovery file stays, so the next start restores the recovery file's arrangement, as after a crash. That arrangement can be older than the last one on screen.
- **A hot reload loses egui's per-widget memory**: scroll positions, a text field's cursor and other values in `Memory::data`. A hot patch keeps them.
- **The IME candidate window is not placed yet.** `EguiShellFrame::ime_rect` exists, but the shell never fills it.
- **Pop-out windows are opaque.** They use the `Window` overlay mode. A popped-out scene view gets its own top-level window, placed at the tab's rectangle in screen coordinates, because a child window cannot move to another monitor.
- **Limits:** 8 scene views, 8 module panel windows, 5 toasts at a time (each up for 240 passes). A module panel whose body takes more than 4 ms for 120 passes in a row gets one toast and a `(slow)` mark on its tab.
- **Platforms:** the editor is developed and tested on Windows. Linux uses the `Floating` overlay on X11; see [Editor inside the engine](editor.md) for the state of other systems.

---

## Where is each part in the code?

| What                                                          | Where                                                                                     |
| ------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| The shell's registration and its ECS system                   | `modules/editor/pill_editor_shell/src/pill_editor_shell.rs`                               |
| `run_frame`, `EditorTabViewer`, the pop-out passes            | `modules/editor/pill_editor_shell/src/shell.rs`                                           |
| The claim on the egui contexts                                | `modules/editor/pill_editor_shell/src/shell/claim.rs`                                     |
| `settle_pass`, `FrameRequests`                                | `modules/editor/pill_editor_shell/src/shell/settle.rs`                                    |
| Viewport rectangles, chips, badges, the marquee               | `modules/editor/pill_editor_shell/src/shell/views.rs`                                     |
| Overlay region helpers, context menus, popups                 | `modules/editor/pill_editor_shell/src/shell/chrome.rs`                                    |
| The shared imports of every shell file                        | `modules/editor/pill_editor_shell/src/shell/prelude.rs`                                   |
| The function inventory for patching                           | `modules/editor/pill_editor_shell/build.rs`                                               |
| The loadable wrapper the host generates                       | `modules/editor/generated/host_module_pill_editor_shell/`                                 |
| The boundary types and `frame_from_output`                    | `modules/editor/pill_editor_core/src/boundary.rs`                                         |
| `EguiShellState` and its parts                                | `modules/editor/pill_editor_core/src/session.rs`                                          |
| `ShellRequests`                                               | `modules/editor/pill_editor_core/src/requests.rs`                                         |
| The input bridge                                              | `modules/editor/pill_editor_core/src/input.rs`                                            |
| The tabs, the default dock, saving and recovery               | `modules/editor/pill_editor_core/src/layout/`                                             |
| The theme record, palette roles, dock style                   | `modules/editor/pill_editor_core/src/style.rs`                                            |
| The command registry and keybindings                          | `modules/editor/pill_editor_core/src/commands.rs`                                         |
| The menu bar model                                            | `modules/editor/pill_editor_core/src/menubar.rs`                                          |
| The redraw decision                                           | `modules/editor/pill_editor_core/src/cadence.rs`                                          |
| Window routing, shortcuts, shell requests, quit               | `modules/editor/pill_editor/src/runner/mod.rs`                                            |
| The update's phases, `EguiShellInput` publishing              | `modules/editor/pill_editor/src/runner/frame.rs`                                          |
| Presenting, placing the views, pop-out windows, safe mode     | `modules/editor/pill_editor/src/runner/windows.rs`                                        |
| The overlay surface and DirectComposition                     | `modules/editor/pill_editor/src/overlay.rs`                                               |
| Asset previews into the shell's context                       | `modules/editor/pill_editor/src/runner/assets_pipeline.rs`                                |
| The browser editor                                            | `modules/editor/pill_web_editor/src/lib.rs`                                               |
| The egui-state and colour checks                              | `devops/tests/test_coding_standards.py`                                                   |

## Which log lines show what the UI did?

All of them are logged under `engine::editor`.

| Log line                                    | Means                                                                          |
| ------------------------------------------- | ------------------------------------------------------------------------------ |
| `[editor] pill_editor_shell loaded`         | A shell generation registered; the end-to-end suite waits for it               |
| `[editor] shell context claimed`            | A new generation cleared egui's data map; `entries` says how much was there    |
| `[editor] egui shell rows`                  | Every 212 passes: the shell sees the snapshot; `frames` keeps counting across reloads |
| `[editor] egui frame`                       | Every 210 passes, or a pass of 16 ms or more; `ui_us` is the pass's cost       |
| `[editor] egui input claims changed`        | egui started or stopped wanting the pointer or the keyboard                    |
| `[editor] cursor icon`                      | The cursor shape egui asked for changed                                        |
| `[editor] theme applied` / `[editor] fonts installed` | A new theme, or new fonts, were installed                            |
| `[editor] scene view added`                 | A new scene tab joined the dock                                                |
| `[editor] popout moved` / `opened` / `returned` / `closed` | A tab left the dock, got its window, came back, or lost its window |
| `[editor] layout saved` / `migrated` / `reset` | The dock was saved on quit, upgraded on load, or replaced by the default    |
| `[editor] module panel over budget`         | A module panel stayed over 4 ms for 120 passes                                 |
| `[editor] composition overlay unavailable; drawing the UI on the window surface` | The overlay fell back to the `Window` mode       |
| `[editor] safe mode`                        | No shell is loaded; the executable draws its fallback panel                    |

## Where to read next

- [How the editor works](editor_implementation.md): the editor's parts, its update phases, commands and undo.
- [Extending the editor](extending_editor.md): editor modules, module panels and their liveness markers.
- [User interface](../levels/user_interface.md): egui in Pill, the project's UI and the theme files.
- [Hot reloading](../levels/hosting/hot_reloading.md) and [Hot function patching](../levels/hosting/hot_function_patching.md): what a reload keeps, and how a single function is replaced.
- [Editor inside the engine](editor.md): building and running the editor, and its environment variables.

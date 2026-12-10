# Pill Engine - Rendering architecture proposal

This document proposes the target architecture of Pill's renderer. Its central idea is that the renderer keeps its own copy of the scene between frames, so the work it does each frame follows what changed, not what exists.

This is a considered proposal, not a first sketch: brainstorming and research into how current engines and GPUs render stand behind it ([appendix 1](#appendix-1-evidence-from-other-engines), [appendix 2](#appendix-2-rendering-trends)). It aims for an architecture that meets these requirements:

## 0.1 Architecture requirements

- is as fast as possible for a general-purpose engine, which can't assume what its scenes contain;
- is extensible at its first level: projects can customise the rendering pipeline, and advanced vendor technologies, such as NVIDIA's DLSS and hardware ray tracing, can be integrated as layers on top;
- stays as backend-agnostic as possible, with wgpu at its core;
- shares its rendering logic with a minimal software rasteriser for devices with no GPU, such as the ESP32.

## 0.2 How to read it

The document covers:

- how the renderer keeps scene data between frames and updates only what changed ([5.1](#51-scene-data), [5.2](#52-keeping-in-sync-with-the-ecs), [5.4](#54-upload)),
- how it decides what to draw, for each camera and each shadow map ([5.3](#53-visibility)),
- how it draws, lights and shadows each frame ([5.5](#55-drawing-and-lighting) to [5.7](#57-ray-tracing)),
- how it rebuilds everything after a hot reload or a lost GPU device ([5.8](#58-hot-reload-and-robustness)),
- how the same structure serves the ESP32 software renderer ([5.9](#59-esp32)),
- the order in which it is built ([section 6](#6-roadmap)),
- the topics whose approach is still open ([section 7](#7-to-be-considered)).

It is written for programmers who know general game-engine and GPU ideas but not Pill's internals. Every Pill-specific term is explained where it first appears, and the main ones are collected in the [glossary](#3-glossary).

- [Section 1](#1-pill-in-a-few-words) describes Pill as it is today. Everything after it describes the target design, in the present tense, whether or not it is built yet. The one exception is the ESP32 software renderer, whose working parts are described and marked as already implemented ([5.9.1](#591-how-it-works-today-already-implemented)).
- [Section 2](#2-the-design-in-short) gives the design in one sentence, in a short summary and in nine principles, [section 3](#3-glossary) the vocabulary and [section 4](#4-one-frame-end-to-end) the flow of one frame.
- [Section 5](#5-core-design) is the committed design. Each of its parts opens with a bold summary, so reading only those gives the design in brief.
- Six parts of section 5 end with a **Possible improvements** subsection: [scene data](#511-possible-improvements), [keeping in sync with the ECS](#526-possible-improvements), [visibility](#532-possible-improvements), [upload](#542-possible-improvements), [drawing and lighting](#558-possible-improvements) and [shadow maps](#565-possible-improvements). They show the directions the design can grow in, not commitments: each option is adopted only when a measurement shows it is worth its complexity, as its "Adopt when" line says.
- [Section 6](#6-roadmap) gives the order in which the design is built.
- [Section 7](#7-to-be-considered) lists the topics whose approach is not decided yet. Their discussion openings are starting points, not decisions.
- Numbers marked "not measured" are estimates.
- Every option and open topic states its **Platforms**: *all* (every target, the ESP32 included), *all GPU backends* (Vulkan, DirectX 12, Metal and WebGPU in browsers) or *native GPU backends* (the same without browsers).
- Two appendices give background: [evidence from other engines](#appendix-1-evidence-from-other-engines) and [current rendering trends](#appendix-2-rendering-trends).

## 0.3 Reference example

To make things concrete, the document keeps returning to one scene, a small town:

- 10,000 buildings, trees and lamp posts that never move,
- 200 cars that drive around every frame,
- a garage door that opens now and then.

---

# 1. Pill in a few words

This section covers the parts of the engine the renderer depends on.

- **Engine and languages.** Pill is a game engine written in Rust. Game code is written in Rust or C#.
- **ECS.** Game state lives in an ECS (entity component system):
  - An *entity* is just an id.
  - *Components* are plain data attached to an entity. Two matter here: `TransformComponent` (position, rotation and scale in the world, with no parent-child hierarchy) and `MeshRendererComponent` (which mesh to draw, with which material). Components have a fixed C-compatible layout (`#[repr(C)]`), are saved in scene files and are shared with C# game code.
  - *Systems* are functions that run every frame and read or change components.
  - Entity ids are reused after an entity is destroyed, and each reuse raises the id's *generation* number, so an old and a new entity with the same id can be told apart.
- **Archetype tables.** The ECS stores all entities that have exactly the same set of components together in one table, called an *archetype*. Each component type is a column and each entity is a row. Each table also keeps the list of entity ids it holds. Removing an entity moves the table's last entity into the gap, which is called a *swap-remove*.
- **Change stamps.** The ECS has a counter, the *tick*, that advances as each frame runs. Whenever a system takes write access to a component, the ECS stamps that component with the current tick. A system can then ask for "only the entities whose transform was written since I last ran". Two details matter later:
  - The stamp is set on write *access*, even if the value written is the same as before.
  - The ECS does not record removals. Once an entity or component is gone, nothing says it was ever there.
- **The renderer is a reloadable module.** During development the renderer is a separate library (a DLL) that the engine can swap while the game keeps running, so renderer code can be edited without a restart. Anything the renderer keeps in its own memory is lost or invalid after such a reload. Smaller edits can be *patched* instead: the development host replaces the body of a changed function or system in place, and the module and its memory stay.
- **Targets.**
  - The GPU renderer runs through wgpu 30, a Rust graphics library, on Vulkan, DirectX 12, Metal and WebGPU (browsers).
  - A separate software renderer runs on the ESP32, a small microcontroller with no GPU, and draws on a small display panel.
  - Ray-traced shadows and reflections run on raw backends (like Vulkan), through raw API calls next to wgpu. They keep one bottom-level acceleration structure per mesh, built when the mesh appears or changes, and build the top-level structure from scratch every frame over all drawn instances.
- **The render chain is data.** The list of passes a frame runs is stored as assets. A pipeline asset lists pass assets, and each pass has settings such as what it draws (geometry, a full-screen effect or the sky), its output target, extra output targets, blending, face culling and whether it writes depth. The depth comparison is fixed: geometry passes keep a pixel only where it is nearer than the stored depth (`Less`). The PBR chain runs lit geometry, sky, bloom, tone mapping and a lens pass (grain, grading and vignette).
- **Materials.** Pill's default materials are PBR (physically based) materials, with a base colour, a normal map, and metallic and roughness values. A material has no alpha mode: blending and depth writes are settings of the pass (`blend`, `depth_write`), not of the material.
- **Shaders.** They are written in HLSL and translated to WGSL, the shader language wgpu uses.
- **Physics.** The physics extension (`pill_physics`) answers ray queries for entities that have colliders.
- **Pill Lab and the pills demo.** Pill Lab is Pill's benchmark tool. The pills demo is a stress scene of 100,000 objects ("pills") that all move every frame.

---

# 2. The design in short

## 2.1 In one sentence

A renderer whose scene lives on the GPU in one retained copy that is updated only where the ECS changed and rebuilt from it at any moment, drawing through a pipeline projects compose from passes over per-view lists of visible slots, lighting in a clustered forward pass whose prepass feeds the advanced features layered on top (ray tracing, DLSS, screen-space effects), and running the same logic from wgpu down to a software rasteriser on devices with no GPU.

## 2.2 In a few sentences

The renderer keeps the scene as one fixed slot per drawable and writes only what changed: a car that moved costs one matrix, a building that stands still costs nothing. Slots are grouped into bins - sets that share a mesh, material and drawing order, and go out as one draw each - and those bins, their order and the lookups behind them are rebuilt only when something appears, disappears or changes its look, never because something moved. The ECS stays the only source of truth, so everything the renderer holds is a throwaway cache, rebuilt through the ordinary "drawable added" path whenever a reload, a device loss or a level load wipes it. Content is never tagged static or moving; the renderer decides from how recently a slot moved.

Every view writes the slots it can see into a list, and drawing reads matrices through that list, whether culling ran on the CPU or the GPU and whether wgpu or the ESP32 rasteriser does the drawing. Lighting stays clustered forward, so every material keeps its own shader and each pixel visits only the lights near it, while one prepass hands depth, normals, roughness and motion vectors to the advanced features. The rendering pipeline is scriptable: projects compose the frame from passes of their own, the advanced features sit in that composition as optional layers.

## 2.3 In nine principles

The design in nine principles, each linked to the sections that carry it out.

**Note:** keep the [reference example](#03-reference-example) in mind while reading. The principles below and the rest of the document keep returning to it, and the glossary shows each term "In the town".

1. **Per-frame cost follows what changed, not what exists.** Each drawable owns a fixed slot in one GPU array of matrices, so a car that moved costs one matrix write and a building that didn't move costs nothing. Grouping, sorting and GPU resource lookups run only when something is added, removed or changes its appearance ([5.1](#51-scene-data), [5.2](#52-keeping-in-sync-with-the-ecs)).
2. **The ECS stays the only source of truth.** The renderer's data is a derived copy that can be rebuilt from the ECS at any time ([5.2](#52-keeping-in-sync-with-the-ecs)).
3. **All renderer data is a throwaway cache.** The renderer's CPU and GPU data is discarded on every renderer reload, GPU device loss (the driver resets and all GPU memory is gone) or level load, and then rebuilt from the ECS ([5.8](#58-hot-reload-and-robustness)).
4. **Rebuilding uses the normal "drawable added" code.** A full rendering data rebuild simply adds every drawable again. Every reload during development therefore tests that code, so it cannot quietly break ([5.8](#58-hot-reload-and-robustness)).
5. **Nobody tags content.** Whether a drawable counts as static or moving is decided automatically, from whether it moved within the last few frames. Static drawables are uploaded only when they change, moving ones in one block every frame ([5.2.5](#525-classifying-static-and-dynamic), [5.4](#54-upload)).
6. **Drawing reads lists of visible slots.** Each view, a camera or a shadow map, tests what it can see and lists the visible slot numbers, and draws read their matrices through that list. The lists have one format whether the CPU or the GPU tests visibility, and whether the GPU renderer or the ESP32 software renderer draws ([5.3](#53-visibility), [5.9](#59-esp32)).
7. **Clustered forward rendering, with a prepass that feeds advanced features.** Objects are lit while they are drawn, and each pixel loops only over the lights of its own cluster, so many lights stay affordable while every material keeps its own shader and transparent objects get the same lighting ([5.5.2](#552-why-forward-and-not-deferred)). Before lighting, a prepass writes depth and surface data (normals, roughness, motion vectors) once. The lit pass then lights each pixel once, and ray tracing, denoisers, screen-space effects and upscalers such as DLSS all read that same data instead of producing their own ([5.5](#55-drawing-and-lighting), [5.7](#57-ray-tracing), [7.11](#711-temporal-anti-aliasing-and-upscaling)).
8. **A core that runs everywhere, extras where the hardware allows.** The core design runs on every GPU backend, browsers included, and its structure carries over to the ESP32. Advanced features like ray tracing or DLSS are layers on top that can switch on only where the backend and the GPU support them ([5.7](#57-ray-tracing), [7.11](#711-temporal-anti-aliasing-and-upscaling)).
9. **Simplest first, measure before optimizing.** Every option waits for a measurement that justifies it, named in its "Adopt when" line ([section 5](#5-core-design)).

**Keywords:** retained render data, persistent GPU scene, instance buffer, stable slots, instancing, bins, static and dynamic parts, change ticks, entity-list diffing, swap-remove, frustum culling, distance and screen-size culling, visible lists, GPU culling, two-phase occlusion culling, depth pyramid, scatter upload, clustered forward rendering, depth prepass, thin G-buffer, motion vectors, "equal" depth test, cascaded shadow maps, shadow atlas, PCF, hardware ray tracing, acceleration structures, denoising, TAA, DLSS, FSR, hot reload, GPU device loss, software rendering, ESP32, wgpu, WebGPU

---

# 3. Glossary

| Term                                 | Meaning                                                                                                                                                                                                                                                                                                          | In the town                                                                                       |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Drawable                             | An entity the renderer draws: it has a `TransformComponent` and a rendering component, and is not hidden. The rendering component is usually a `MeshRendererComponent`, the case this document describes, but it can be another kind, such as a sprite renderer or a particle system.                            | Every building, tree, lamp post and car.                                                          |
| Instance buffer                      | One large GPU array holding one transform matrix (48 bytes) per drawable. Shaders read each object's position, rotation and scale from it.                                                                                                                                                                       | 10,200 matrices (for buildings, trees, lamp posts, cars).                                         |
| Slot                                 | A drawable's fixed position in the instance buffer. It is given when the drawable appears, kept while it moves, and freed when it is removed or hidden.                                                                                                                                                          | A car keeps the same slot while it drives.                                                        |
| `slot_of_entity`                     | The lookup table from entity to slot (CPU data). It also stores each entity's *generation* number ([section 1](#1-pill-in-a-few-words)), so a new entity with a reused id never gets the old entity's slot.                                                                                                      |                                                                                                   |
| Bin                                  | A group of drawables that share the same mesh, material, shader, rendering order (a number on the material that decides which materials draw first) and `cast_shadows` flag. Each bin is drawn with one draw call per view and pass.                                                                             | All oak trees with the same bark material.                                                        |
| Rendering order                      | A number on the material that decides which materials draw first. It is part of the bin key ([5.2.2](#522-bins-and-structural-changes)).                                                                                                                                                                         |                                                                                                   |
| Static part, dynamic part            | The instance buffer is split in two. The static part holds drawables that haven't moved for a while; the dynamic part holds drawables that moved recently. Every bin has a range of slots in each part.                                                                                                          | Buildings are in the static part, cars in the dynamic part of the bins.                           |
| Promotion, demotion                  | Moving a drawable's slot from the dynamic part to the static part once it has been still for K frames (promotion), and back on the first frame it moves (demotion). K is a small number of frames whose value is still open.                                                                                     | The garage door is demoted when it opens and promoted K frames after it stops.                    |
| CPU copy                             | The CPU's own copy of the instance buffer's matrices. Changes are written there first and then uploaded.                                                                                                                                                                                                         |                                                                                                   |
| Previous-matrix array                | A second GPU array holding each dynamic slot's matrix from the previous frame, kept while motion vectors are on ([5.1](#51-scene-data)).                                                                                                                                                                         |                                                                                                   |
| Bounds                               | A box around a drawable in world space, computed from its mesh's own bounding box, used to test quickly whether it can be seen.                                                                                                                                                                                  |                                                                                                   |
| View                                 | Anything that renders the scene from one viewpoint: the main camera, an editor viewport, or a shadow map ([5.6](#56-shadow-maps)). Each view runs its own visibility test.                                                                                                                                       |                                                                                                   |
| Visible list                         | For one view, the slots that passed the visibility test, grouped by bin.                                                                                                                                                                                                                                         | Only the streets in front of the camera.                                                          |
| Move-only update                     | What happens to a drawable that only moved: its matrix and bounds are recomputed, and nothing else.                                                                                                                                                                                                              | The 200 cars, every frame.                                                                        |
| Structural change                    | Any change other than moving: a drawable added or removed, hidden or shown, given a different mesh or material (which moves it to another bin), or moved between the static and dynamic parts. These cost more, but they are rare.                                                                               | A tree is cut down (mesh change); a car is repainted (material change).                           |
| Full rendering data rebuild          | Throwing away all of the renderer's retained data and adding every drawable again.                                                                                                                                                                                                                               |                                                                                                   |
| Light block                          | A small block of data every lit shader reads: up to four directional lights (light from far away, like the sun) and the ambient light (a flat base light everywhere).                                                                                                                                            | The sun.                                                                                          |
| Light grid                           | The 3D grid of clusters for one camera view, filled every frame with the lights that reach each cluster ([5.5.7](#557-clustered-lighting)).                                                                                                                                                                      |                                                                                                   |
| Cluster                              | One cell of a 3D grid that divides a camera's view into small boxes. Each cell lists the lights that reach it ([5.5.7](#557-clustered-lighting)).                                                                                                                                                                |                                                                                                   |
| Prepass                              | The first geometry pass of each camera view. It draws all opaque objects without lighting and writes the depth and the surface data ([5.5.6](#556-prepass-depth-and-surface-data)).                                                                                                                              |                                                                                                   |
| Surface data                         | Per-pixel facts about the nearest opaque surface, written by the prepass into screen-sized textures: its depth, its direction (the *normal*), its roughness and its motion vector. A deferred renderer stores a fuller version of this, called a G-buffer; this small one is sometimes called a *thin G-buffer*. | For each pixel: how far away the wall is, which way it faces, how shiny it is.                    |
| Motion vector                        | How far, on screen, the surface under a pixel moved since the previous frame.                                                                                                                                                                                                                                    | Pixels on a driving car have long motion vectors; pixels on a building move only with the camera. |
| Temporal anti-aliasing and upscaling | Passes that combine the current frame with earlier ones, lined up through motion vectors. TAA smooths edges; DLSS and FSR also build a sharp full-resolution image from a lower-resolution render.                                                                                                               |                                                                                                   |
| Denoiser                             | A pass that cleans up ray-traced results computed with few rays per pixel, by blending neighbouring pixels and earlier frames, guided by the surface data.                                                                                                                                                       |                                                                                                   |
| Acceleration structure               | The GPU's search structure over all scene geometry, used to find what a ray hits. It is built from every slot ([5.7.2](#572-ray-tracing)).                                                                                                                                                                       |                                                                                                   |

---

# 4. One frame, end to end

Each frame, after the game's systems have run, the renderer brings its own data up to date with the ECS and then draws. These are the steps in order, with what each one does in the town.

1. **Find out what changed since the last frame** ([5.2](#52-keeping-in-sync-with-the-ecs)).
   - **Moved:** drawables whose transform carries a change stamp newer than the renderer's last update. In the town, these are the 200 cars.
   - **Static or dynamic:** each drawable is classified by whether it moved within the last K frames.
   - **Removed:** the ECS doesn't report removals, so the renderer compares each archetype table's entity list with the one it saw last frame.
   - **Hidden or shown:** the renderer compares each changed drawable's `hidden` flag with whether it owns a slot.
2. **Apply the structural changes** ([5.2.2](#522-bins-and-structural-changes)). Removals come first, then additions.
   - Free the slots of removed and hidden drawables, and give slots to new and shown ones. A slot is one place in the instance buffer, inside its bin's range: the range's last drawable fills a freed slot, and new ones go at the end.
   - Move drawables whose mesh or material changed to their new bin.
   - Move drawables between the static and dynamic parts. A drawable that moved this frame is demoted here, before step 3 writes its new matrix, so a moved drawable is always in the dynamic part when its matrix is written.
   - When motion vectors are on, send the dynamic part, as it now stands, to the previous-matrix array. It holds last frame's matrices, already in this frame's slots, and step 3 is about to overwrite them ([5.5.6](#556-prepass-depth-and-surface-data)).
   - In the town, a cut-down tree frees its slot, a new car gets one, and a repainted car changes bin.
3. **Update the drawables that moved** ([5.2.1](#521-move-only-update)). Recompute the matrix and bounds of each moved drawable, in parallel, into the CPU copy. In the town, these are the 200 cars.
4. **Prepare the lights** ([5.5.7](#557-clustered-lighting)). Directional and ambient lights go into the light block, and point and spot lights go into a light list. Then each camera's light grid is filled.
5. **Decide what each view can see** ([5.3](#53-visibility)). Keep the drawables that are inside the view and close and big enough. The result is each view's visible list. In the town, these are the streets in front of the camera.
6. **Upload to the GPU** ([5.4](#54-upload)):
   - the dynamic part of the instance buffer, in one block,
   - from the static part, only the slots that changed,
   - each view's visible list,
   - the light data.
7. **Draw** ([5.5](#55-drawing-and-lighting) to [5.7](#57-ray-tracing)). First the shadow maps of spot and point lights, once per frame. Then, for each camera view:
   1. the cascades of the directional lights,
   2. the prepass, which writes depth and surface data,
   3. ray tracing and other effects that read the surface data,
   4. the lit opaque pass,
   5. the sky,
   6. transparent objects,
   7. temporal anti-aliasing or upscaling,
   8. post-processing.

---

# 5. Core design

## 5.1 Scene data

**The renderer keeps one GPU array of matrices for the whole scene (the instance buffer). Each drawable owns a fixed place in it (its slot), so moving an object rewrites only its own 48 bytes.**

- **Instance buffer and slots.**
  - Each drawable gets a slot in the instance buffer when it appears and keeps it while it lives.
  - When a car moves, only its slot is rewritten. The other 10,199 matrices on the GPU are left untouched.
- **Bins: why drawables are grouped.**
  - The GPU can draw many copies of the same mesh with the same material in one draw call (instancing), which is much cheaper than one call per object.
  - A bin collects the drawables that can share a draw call: same rendering order, shader, material, mesh and `cast_shadows` flag ([5.2.2](#522-bins-and-structural-changes)).
  - Each bin's slots sit next to each other in the buffer, so one draw call covers them.
  - In the town, the 10,200 drawables fall into five bins, so each view and pass needs at most five draw calls instead of 10,200:

    | Bin        | Shared mesh and material | Drawables |
    | ---------- | ------------------------ | --------- |
    | houses     | house mesh, brick        | 5,000     |
    | oak trees  | oak tree mesh, bark      | 4,000     |
    | lamp posts | lamp post mesh, metal    | 1,000     |
    | red cars   | car mesh, red paint      | 120       |
    | blue cars  | car mesh, blue paint     | 80        |

- **The static part and the dynamic part.**
  - Every bin owns two contiguous ranges of slots, one in each part. In the town:

    ```
    static part                               dynamic part
    | houses    | oak trees | lamp posts |    | red cars        | blue cars |
    | H H H · · | T T T · · | L L ·      |    | R R R R R · · · | B B B · · |
    ```

    Each letter is one slot holding one matrix, and · is free room at the end of a range. Empty ranges are left out: no house has moved, and no car has stood still long enough to join the static part.

  - The dynamic part is uploaded whole every frame. That is cheap, because it is one contiguous block and most of it changed anyway.
  - The static part is uploaded only where something changed.
  - [5.2](#52-keeping-in-sync-with-the-ecs) explains how a drawable ends up in one part or the other.
- **`slot_of_entity`.** A dense array indexed by the entity's id, giving the drawable's slot. It is CPU data only and is never uploaded to the GPU. It also stores the id's generation number, so an entity that reuses the id of a destroyed one never reaches the old slot.
- **The CPU copy.** The CPU keeps its own copy of the matrices.
  - It makes a swap-remove simple, because the matrix of the last slot can be read from it.
  - It lets uploads be large contiguous blocks.
  - The ESP32 renderer and the snapshot debug mode ([5.8](#58-hot-reload-and-robustness)) also read it.
- **Bounds.** Each mesh asset stores a bounding box around its vertices, computed when it is cooked. Whenever a drawable's matrix is computed, that box is carried into the world with the matrix, and the axis-aligned box enclosing the result becomes the slot's bounds. The boxes sit in their own array, one per slot (24 bytes), so the visibility test reads only that array and never touches meshes.
- **Previous matrices.** While motion vectors are on, a second GPU array holds each dynamic slot's matrix from the previous frame. Motion vectors are computed from it ([5.5.6](#556-prepass-depth-and-surface-data)).
  - It covers only the dynamic part. A drawable in the static part has been still for K frames, and one that moves is demoted on that same frame ([5.2.5](#525-classifying-static-and-dynamic)), so a static slot's previous matrix always equals its current one.
  - The vertex shader therefore uses the current matrix as the previous one for any slot below the start of the dynamic part.
- **How a draw finds its matrices:** through each view's visible list, explained in [5.3](#53-visibility).

### 5.1.1 Possible improvements

Each option changes what a slot stores. Slots, bins and the two parts stay as they are.

#### 5.1.1.1 Per-instance custom data

- **What:** give each slot a few values next to its matrix, such as a colour tint, the fade value of distance culling ([5.3.1](#531-the-visibility-test)) or custom shader inputs. Objects that differ only in those values then share one material and one bin. In the town, the red and blue cars become one bin with a colour per car.
- **How:**
  - The values sit in a second array indexed by slot, for example four floats (16 bytes) per slot, laid out like the matrices. Swap-removes, promotions and growing ranges move them along with the matrix.
  - Game code sets them through a component next to the `MeshRendererComponent`. A change is found by its change stamp, like a moved transform ([5.2.1](#521-move-only-update)), and rewrites only that slot, with no bin change.
  - The material's shader reads them by slot number, as it reads the matrix, and decides what they mean.
- **Adopt when:** scenes have many bins that differ only in small material values, such as colour variants. Every value moved out of the material removes bins and draw calls.
- **Platforms:** all.
- **Reload:** the array is renderer data, rebuilt from the components like the matrices ([5.8](#58-hot-reload-and-robustness)).
- **Evidence:** Unreal's custom primitive data and per-instance custom data, and the material property overrides of Unity's Entities Graphics, work this way.

#### 5.1.1.2 Compressed transforms

- **What:** store each slot's transform in fewer than 48 bytes: the position as three 32-bit floats, the rotation as a quaternion in 16-bit values and the scale, about 24 to 32 bytes in all. The instance buffer, the CPU copy, the previous-matrix array and the dynamic upload shrink by a third to a half. With 100,000 moving drawables, that is 1.6 to 2.4 MB less upload per frame.
- **How:**
  - The vertex shader rebuilds the matrix from these values, a few dozen arithmetic operations per vertex.
  - The position stays 32-bit, because 16-bit values lose precision quickly away from the origin. Only the rotation and the scale are packed.
  - The CPU copy stores the same format, so uploads stay plain copies.
  - Shear, which parent transforms with non-uniform scale can produce, cannot be stored.
- **Adopt when:** uploads or the vertex shader's memory reads are a measured cost, for example in the pills demo.
- **Platforms:** all GPU backends. The ESP32 keeps full matrices: it reads the CPU copy directly and uploads nothing, so it gains nothing.
- **Reload:** a reload that changes the format needs nothing extra, because everything is rebuilt anyway ([5.8](#58-hot-reload-and-robustness)).
- **Evidence:** Unreal 5's GPU Scene has a compressed format for instance transforms.

## 5.2 Keeping in sync with the ECS

**Each frame, the renderer finds out what changed in the ECS since its last update and changes only that. A move is the common case and is cheap: it rewrites one slot and leaves the bins alone. Every other change is a *structural change*: it changes which bin a drawable belongs to, or where in its bin it sits. Structural changes cost more, but their total cost grows with the number of changes, not with the size of the scene.**

| Change                                | In the town               | How the renderer notices                                                                                                               | What it does                                          |
| ------------------------------------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| Moved                                 | The 200 cars, every frame | The transform's change stamp is newer than the renderer's last update ([5.2.1](#521-move-only-update))                                 | Recomputes the matrix and bounds in the same slot     |
| Added                                 | A new car spawns          | The entity arrives in an archetype table's entity list and owns no slot ([5.2.4](#524-detecting-additions-and-removals))               | Finds or creates its bin and gives it a slot there    |
| Removed                               | A tree is cut down        | The entity left a table's entity list and arrived in no other drawable table ([5.2.4](#524-detecting-additions-and-removals))          | Frees its slot; the bin's last drawable fills the gap |
| Given another mesh or material        | A car is repainted        | `MeshRendererComponent`'s change stamp                                                                                                 | Moves it to the bin for its new key                   |
| Hidden or shown                       | A car parks in a garage   | `MeshRendererComponent`'s change stamp, then the `hidden` flag compared with whether it owns a slot ([5.2.3](#523-hiding-and-showing)) | Handles it as a removal or an addition                |
| Started moving, or still for K frames | The garage door           | The transform's change stamp compared with the tick K frames ago ([5.2.5](#525-classifying-static-and-dynamic))                        | Moves it between its bin's static and dynamic ranges  |

Structural changes are applied first, then moves ([section 4](#4-one-frame-end-to-end)).

### 5.2.1 Move-only update

- A drawable has moved when its `TransformComponent` carries a change stamp newer than the renderer's last update.
- For each one, the renderer:
  1. finds its slot through `slot_of_entity`,
  2. recomputes its matrix into the CPU copy, and its bounds next to it.
- That is all. Its bin doesn't change, so there is no GPU resource lookup and no sorting. Matrices are computed in parallel.
- Nothing needs to be marked for upload. A drawable that moves is demoted to the dynamic part before its matrix is written ([5.2.5](#525-classifying-static-and-dynamic)), and the dynamic part is uploaded whole every frame.

### 5.2.2 Bins and structural changes

- **What a bin is.** A bin groups the drawables that can share one draw call. They have the same *bin key*: rendering order, shader, material, mesh and the `cast_shadows` flag ([5.6.3](#563-casters-and-bins)). Each bin owns two contiguous ranges of slots, one in the static part and one in the dynamic part ([5.1](#51-scene-data)).
- **A bin holds the GPU resources its drawables share.** When a bin is created, the renderer looks up its pipeline, material and mesh buffers once. Adding a drawable to an existing bin is only a lookup of the bin by its key, in a hash map from key to bin.
- **Every structural change changes bin membership:**
  - **Added:** the drawable's bin is found by its key, or created if this is the first drawable with that key. The drawable gets the next free slot at the end of the bin's dynamic range, and its matrix is written there. New drawables always start in the dynamic part.
  - **Removed:** a bin's range must have no gaps, so the range's last drawable moves into the freed slot (a *swap-remove*). Its entry in `slot_of_entity` is updated and its new slot is marked as changed.
  - **Another mesh, material or rendering order:** the key changed, so the drawable is removed from its old bin and added to the bin for its new key. It stays in its part: a repainted building goes into the new bin's static range, because it didn't move.
  - **Promotion or demotion:** the drawable is removed from one of its bin's ranges and added to the other.
- **Asset edits.** The shader and rendering order come from the material asset, so an edit that changes them moves every drawable using that material to the bin for its new key. A re-imported mesh changes the bounds of every drawable in its bins, and those bounds are recomputed.
- **A bin's life.**
  - **Created:** when the first drawable with a new key arrives. Bins are drawn in a fixed sorted order ([5.5.4](#554-drawing-bins)), so the order is re-sorted then.
  - **Grows:** when one of its ranges is full. The range moves to a larger free space, the way a growing `Vec` (Rust's resizable array) moves to a larger allocation. Its matrices and bounds are copied there, its drawables' `slot_of_entity` entries are updated, and the new range is uploaded.
  - **Removed:** when its last drawable leaves. Its ranges are freed and the order is re-sorted.
- **Order within a frame:** removals are processed before additions, so a bin reuses the room its removals freed before it has to grow.
- **In the town.** The red cars' dynamic range through four changes, each line starting from the one above it:

  ```
                                    slot  12040 12041 12042 12043 12044 12045 12046 12047
  start                                 | R1    R2    R3    R4    R5    ·     ·     · |
  R2 removed: R5 fills its slot         | R1    R5    R3    R4    ·     ·     ·     · |
  R6 added at the end                   | R1    R5    R3    R4    R6    ·     ·     · |
  R3 repainted blue: R6 fills its slot  | R1    R5    R6    R4    ·     ·     ·     · |
  R4 parked for K frames: promoted      | R1    R5    R6    ·     ·     ·     ·     · |
  ```

  The range never has gaps. R3 goes to the end of the blue cars' dynamic range, and R4 to the end of the red cars' static range.

### 5.2.3 Hiding and showing

- **What it is for.** Game code and editor as well can hide a drawable without destroying it, for example a car parked inside a garage, through the field `hidden: bool` on `MeshRendererComponent`.
- **Hiding is a removal, showing is an addition.** A hidden drawable gives up its slot and leaves its bin. It then costs nothing: no matrix updates, uploads, visibility tests, shadows or ray tracing, and a full data rebuild skips it. Showing it again puts it back into its bin with a new slot.
- **How the renderer notices.** Changing the field stamps `MeshRendererComponent`. For each drawable with a new stamp, the renderer compares the flag with `slot_of_entity`:
  - **Hidden, owns a slot:** remove it.
  - **Visible, owns no slot:** add it.
- The table comparison of [5.2.4](#524-detecting-additions-and-removals) cannot see a hide, because a hidden entity stays in its table.
- The field is `hidden` rather than `visible` so that its default value, `false`, means visible.
- Hidden is not the same as off-screen: the visibility test never frees slots ([5.3](#53-visibility)).

### 5.2.4 Detecting additions and removals

- **The problem.** The ECS doesn't report when an entity is destroyed or loses a component.
- **Comparing entity lists.** For each archetype table that holds drawables, the renderer keeps a copy of the table's entity list from the last frame and compares it with the current one:
  - **Same list:** nothing entered or left, so the table is skipped. That is one plain memory comparison, about 0.8 MB for the pills demo's 100,000 entities, estimated at tens of microseconds (not measured).
  - **Different list:** the renderer walks both. Entities only in the old list left that table, and entities only in the new list arrived in it.
- **Leaving a table is not always a removal.** Adding or removing any component, even one the renderer doesn't care about, moves an entity to another table. So the renderer first collects what left and what arrived across all tables, and only then decides, using `slot_of_entity`:
  - **Arrived, already owns a slot:** it only changed tables. Nothing happens, and it keeps its slot, its bin and its part.
  - **Arrived, owns no slot:** an addition, unless it is hidden.
  - **Left, arrived in no other drawable table:** a removal. This covers a destroyed entity and one that lost its `MeshRendererComponent`, which moves to a table without drawables.
- **After a reload.** No entity lists are saved, so every drawable counts as arrived and owning no slot, and is added. This is how the full rendering data rebuild happens ([5.8](#58-hot-reload-and-robustness)).
- **Cost:** a few bytes of id per entity, and only in tables whose list changed.
- **ECS support could make this cheaper** ([5.2.6.2](#5262-a-change-journal-from-the-ecs)).
- **Background:** [Appendix 1](#appendix-1-evidence-from-other-engines).

### 5.2.5 Classifying static and dynamic

- **Why it matters.** The static part is uploaded only where it changes; the dynamic part is uploaded whole every frame. With each drawable in the right part, both uploads stay cheap.
- **How it works.**
  - The renderer remembers the ECS tick of each of its last K updates in a small ring buffer. Its oldest entry is "the tick K frames ago".
  - Each drawable's transform stamp is compared with that entry. A newer stamp means it moved within the last K frames, so it belongs in its bin's dynamic range. An older stamp means it has been still for K frames, so it belongs in its bin's static range.
- **Demotion is immediate, promotion waits.** A drawable that starts moving is demoted on that same frame. One that stops is promoted only after K still frames, so objects that move now and then don't jump back and forth. New drawables start in the dynamic part. The value of K is open ([7.12](#712-smaller-open-questions)).
- **In the town:** cars stay dynamic and buildings stay static. The garage door is demoted on the frame it starts opening and promoted K frames after it stops.
- **Cost:** one comparison per drawable per frame, and one ring-buffer update. Nothing changes in how the ECS writes stamps.
- **Caveat:** the ECS stamps a component on write *access*, not on an actual change. A system that takes write access to transforms without changing them keeps those drawables dynamic, so systems should write transforms only when the value really changes. Which systems don't is open ([7.12](#712-smaller-open-questions)).

### 5.2.6 Possible improvements

Each option cuts the work of finding and applying changes, in a case the committed design handles less well.

#### 5.2.6.1 Skipping unchanged tables

- **What:** skip whole archetype tables in which no transform was written since the renderer's last update, instead of checking every drawable's stamp for moves and classification. In the town, the tables of the 10,000 buildings, trees and lamp posts are skipped, and only the cars' tables are read.
- **How:**
  - The ECS keeps one "last written" tick per table, or per component column, raised whenever a system takes write access to a transform in it.
  - A table whose tick is older than the renderer's last update has nothing that moved. If the tick is also older than the tick K frames ago, nothing in it is waiting for promotion either ([5.2.5](#525-classifying-static-and-dynamic)), so the table is skipped entirely.
  - It helps only when still and moving drawables sit in different tables: a table holding both is read whole.
- **Adopt when:** the per-drawable stamp checks are a measured cost in mostly still scenes. When everything moves, as in the pills demo, it gains nothing.
- **Platforms:** all.
- **Reload:** the ticks live in the ECS. The first frame after a reload reads every table anyway, because it adds every drawable ([5.8](#58-hot-reload-and-robustness)).
- **Evidence:** Unity's Entities Graphics compares a version per chunk column, and Bevy offers opt-in summaries of its per-row change ticks.

#### 5.2.6.2 A change journal from the ECS

- **What:** the ECS records which drawables were spawned, destroyed, or had their transform or `MeshRendererComponent` written, in a list the renderer drains once per frame. It replaces the entity-list comparison ([5.2.4](#524-detecting-additions-and-removals)) and the per-drawable stamp checks, so the cost follows the number of changes, not the number of drawables.
- **How:**
  - The ECS appends an entity the first time in a frame it is spawned, destroyed or written. A flag per entity keeps it in the list only once, and each entry carries the entity's generation, so a reused id is never mistaken for the old entity.
  - The renderer handles each entry like the matching row of the change table in [5.2](#52-keeping-in-sync-with-the-ecs).
  - Promotion still checks stamps, but only in the dynamic part, which the renderer already holds. The static part is never scanned.
  - Lighter steps toward it: a counter per table that grows whenever an entity enters or leaves, so unchanged tables skip the list comparison, and a queue of destroyed entities, which lists removals directly.
- **Adopt when:** stamp checks and list comparisons are a measured cost in large, mostly still scenes, and changing the ECS is acceptable. It is the largest of these options, because every write path of the ECS must feed the journal.
- **Platforms:** all.
- **Reload:** the journal lives in the ECS. The first frame after a reload drains it and ignores it, because the rebuild adds every drawable anyway ([5.8](#58-hot-reload-and-robustness)).
- **Evidence:** Unity's GPU Resident Drawer drains an engine change journal once per frame. Unreal and Godot keep deduplicated lists of changed objects.

#### 5.2.6.3 Batched structural changes

- **What:** apply a frame's additions and removals per bin, in bulk and in parallel, instead of one at a time. When a level loads 10,000 drawables, each bin gets one bulk append instead of thousands of single additions, each with its own hash lookup.
- **How:**
  - Changes are first grouped by bin key, so each key is looked up once.
  - Each bin reserves room for all its additions at once, so it grows at most once per frame ([5.2.2](#522-bins-and-structural-changes)).
  - Bins own separate ranges, so their batches run in parallel. Creating bins, growing ranges and re-sorting the bin order touch shared data, so they run once, before the parallel step.
  - Within each bin, removals still come before additions.
- **Adopt when:** level streaming or mass spawns make structural changes a measured cost.
- **Platforms:** all. On single-core devices only the grouping helps.
- **Reload:** the rebuild after a reload is one large batch of additions, so it gets faster too ([5.8](#58-hot-reload-and-robustness)).
- **Evidence:** Unreal's instanced static meshes add and update instances in bulk (`AddInstances`, `BatchUpdateInstancesData`).

## 5.3 Visibility

**Every frame, each view tests the drawables against what it can see and builds its own list of visible slots. This only decides what gets drawn; it never gives out or takes away slots.**

### 5.3.1 The visibility test

- **Views.** Each view gets its own result, but all views read the same instance buffer and bounds. Views are:
  - the main camera,
  - each editor viewport,
  - each shadow map ([5.6](#56-shadow-maps)).
- **Off-screen drawables keep their slots, and their matrices keep updating.** Three reasons:
  - The dynamic part is uploaded as one block anyway, so skipping off-screen objects would cost more than it saves.
  - Their matrices would be out of date the moment they come into view.
  - An object outside the camera's view can still cast a shadow into it.
- **The frustum test.**
  - The *frustum* is the pyramid-shaped volume a camera sees.
  - The test checks every slot's bounds against it, one after another, split into chunks that run in parallel. It uses no spatial tree.
  - Estimated 0.1-0.5 ms per 100,000 drawables on one thread, before running in parallel (not measured).
- **Too far or too small.** The same loop also skips drawables that wouldn't matter on screen:
  - **Maximum draw distance:** each bin has one, set for example from its mesh asset, and unlimited by default.
  - **Minimum size on screen:** each view has one. A drawable's size on screen in pixels is half its bounding box's diagonal divided by its distance to the camera, scaled by the camera's field of view and the screen height. Drawables below a set number of pixels are skipped.
  - Each check costs one extra comparison per slot. They help in every scene except one where everything is close and large, like the pills demo.
  - Objects pop in and out at the limit. If that is visible, they can fade out over a short distance band, which needs a per-object fade value in the shader.
- **The result.** For each bin, a list of visible slot numbers (4-byte integers). All bins' lists are packed into one GPU buffer per view, the *visible-list buffer*, with one section per bin.
- **How a draw uses the list.**
  - The visible-list buffer is bound as a per-instance vertex buffer, so each instance of a bin's draw receives one slot number from the bin's section. The vertex shader reads the matrix from the instance buffer at that slot.
  - The instance buffer is bound as a storage buffer (wgpu's `STORAGE` usage, which lets shaders read it as an array).
- **Ray tracing ignores the visible lists.**
  - Rays need objects behind and beside the camera and beyond its draw distance.
  - So the ray-tracing acceleration structure (the GPU's search structure over all scene geometry, used to find what a ray hits) is built from every slot, not from a view's visible list.
- **When nothing is off-screen.** In the pills demo, for example, the test and a 0.4 MB list upload per view are wasted work on top of the matrix updates and uploads. Measure it against a build without the test.

### 5.3.2 Possible improvements

Each option makes the visibility test cheaper or moves it to the GPU. All of them produce the same visible lists, so nothing downstream changes.

#### 5.3.2.1 Testing groups of objects at once

- **What:** test groups of 64 slots against the view with one combined box, so a group outside the view is rejected, and one inside accepted, in one check. The one-by-one test costs drawables times views, which adds up in large static scenes with several views.
- **How:**
  - Each bin's static range is sorted along a *Morton curve* (an order that keeps objects that are close in space close in the list), so each group covers a small area. Group boxes are stacked in levels (64 slots, then 64 groups, and so on), forming an *implicit BVH*: a tree stored as flat arrays, with the same layout on the GPU.
  - Newly promoted slots are appended unsorted, and the range is re-sorted every so often. A re-sort costs one contiguous upload of the range and a `slot_of_entity` update per moved slot.
  - The dynamic part keeps the one-by-one test, because keeping moving objects sorted costs more than it saves.
- **Adopt when:** the one-by-one test is a measured cost in large static scenes. With 90% of 100,000 static objects off screen it cuts the checks 5 to 30 times (not measured); with everything on screen, as in the pills demo, it gains nothing.
- **Platforms:** all. On the ESP32 every skipped test matters more.
- **Reload:** the groups are rebuilt from slot bounds through the normal add and promotion code.
- **Evidence:** Unreal 5.6 culls instanced meshes in chunks of 64 the same way.

#### 5.3.2.2 A full spatial tree (BVH or octree)

- **What:** a separate spatial index over the slots, such as a BVH (a tree of groups, each node's box enclosing its children) or a loose octree (fixed cells, doubled in size so objects on a border don't get stuck near the root). Visibility walks the tree, so its work follows what is visible, not the total number of objects.
- **Trade-off:** static content suits a tree well, because it is built once. Moving content doesn't: every move updates a leaf, with pointer chasing and little parallelism, which at 100,000 moving objects can cost more than the one-by-one test.
- **Adopt when:** spatial queries beyond visibility are needed that physics' ray queries ([section 1](#1-pill-in-a-few-words)) don't answer, such as mouse picking or finding which objects a light touches, or worlds are too large even for group tests.
- **Platforms:** all.
- **Reload:** the tree is renderer data, dropped on reload and rebuilt as the drawables are added again ([5.8](#58-hot-reload-and-robustness)).
- **Evidence:** Godot keeps a BVH for lights and shadow queries, but its developers call its dynamic BVH "not very good" for 10,000 moving objects, and its main camera uses a plain one-by-one test.

#### 5.3.2.3 Reusing visibility while the camera stands still

- **What:** while neither the camera nor the static part changed, reuse last frame's visible lists for the static part and test only the dynamic part.
- **How:**
  - A "static part version" counter grows with every change to the static part: a promotion, demotion, removal, hide or show, bin change, re-imported mesh or re-sort. Comparing it, the camera matrix and the culling settings with last frame's is one check per view.
  - The cached static lists are packed into the view's visible-list buffer every frame, next to the fresh dynamic results.
  - Testing against a slightly enlarged view lets small camera moves reuse the lists too, at the price of a few extra objects drawn at the edges.
- **Adopt when:** the static visibility test is a measured cost with still cameras: editor viewports, menus, fixed cameras on the ESP32. It saves nothing while the camera moves.
- **Platforms:** all.
- **Reload:** the cached lists are renderer data, dropped on reload ([5.8](#58-hot-reload-and-robustness)), so the first frame tests everything.
- **Evidence:** Unity's Entities Graphics keeps each group's level of detail until the camera moves past a grace distance, a similar idea.

#### 5.3.2.4 GPU culling

- **What:** move the visibility test to a compute shader, so the CPU does no per-object work for drawing. The data format stays the same, stable slots and per-view lists of visible slot numbers; only the producer of the lists changes. This is why CPU visibility writes slot numbers rather than copies of matrices.
- **How:**
  - One dispatch per view, one GPU thread per slot. A visible slot adds its number to its bin's section through a per-bin *atomic counter*, a counter many GPU threads can increase safely at the same time.
  - Each bin draws with `draw_indexed_indirect`, which reads its instance count from that counter, so the GPU decides how many objects each draw covers. Starting a draw inside the list needs wgpu's `INDIRECT_FIRST_INSTANCE`; without it, the list is bound at each bin's offset.
  - Bounds come either from the same uploads as the matrices, or from the slot's matrix and its mesh's box, computed in the shader.
- **Caveats:** statistics and debugging need a delayed read-back, because the CPU no longer knows what is drawn. Bins with nothing visible still issue empty draws; with many bins they are compacted first, or `MULTI_DRAW_INDIRECT_COUNT` lets the GPU decide the number of draws.
- **Adopt when:** CPU visibility is a measured cost, for example many views (shadow cascades) times many objects, or when [GPU occlusion culling](#5325-gpu-occlusion-culling) is wanted.
- **Platforms:** all GPU backends; browsers have compute shaders and indirect draws (`DownlevelFlags::INDIRECT_EXECUTION`). The ESP32 keeps the CPU test, which produces the same lists.
- **Reload:** nothing is kept between frames.
- **Evidence:** Frostbite reports stalls of up to about 1.5 ms per frame from empty indirect draws.

#### 5.3.2.5 GPU occlusion culling

- **What:** skip objects inside the view but hidden behind other geometry, like a house behind another house.
- **How:**
  - A *depth pyramid*, a chain of ever-smaller copies of the depth buffer in which each pixel keeps the farthest depth below it, tells with one lookup whether an object's box is completely covered.
  - Objects are first tested against last frame's pyramid and drawn. A new pyramid is built from that depth, and the rejected objects are tested again, so an object that just came into view is not drawn a frame late.
  - The prepass provides the depth, so it is the pass drawn in two rounds; the lit pass draws once over both rounds' lists ([5.5.6](#556-prepass-depth-and-surface-data)). Transparent objects can be hidden but never hide anything.
  - It builds on GPU culling, because occlusion results never return to the CPU.
- **Adopt when:** with GPU culling in place, much GPU time goes into objects that end up hidden, as in dense cities and interiors. In open scenes and the pills demo it is pure overhead, a fraction of a millisecond per view (not measured).
- **Platforms:** all GPU backends. The ESP32 needs portals or a small CPU-side occlusion test instead.
- **Reload:** the pyramid is GPU data. After a reload, a window resize or a camera cut there is none, so the first round lets everything through for one frame, which is still correct.
- **Evidence:** Bevy, Unreal and Unity's GPU Resident Drawer all do this. In Bevy it cuts the meshes drawn in the Bistro scene from 1,591 to 585.

## 5.4 Upload

**Every frame, the CPU sends the changed data to the GPU. The dynamic part goes up in one block; the static part only where it changed.**

### 5.4.1 What is uploaded each frame

- **Background.** wgpu's `write_buffer` call copies a block of CPU memory into a GPU buffer. Each call has a fixed overhead, so a few large calls are better than many small ones. wgpu applies these writes at the start of the next GPU submission, before that submission's commands run.
- **Dynamic part:** one call every frame for the whole part, with no checking of what changed.
- **Static part:** only the slots whose contents changed this frame. A drawable that moves is demoted first, so these changes come from structural changes: a swap-remove filling a freed slot, a promotion, a re-sort. Neighbouring changed slots are merged into one call (a *run*), so one call is made per run.
- **Previous matrices:** while motion vectors are on, the dynamic part once more, as it is before this frame's moves are written, into the previous-matrix array. It is sent between the structural changes and the matrix update ([section 4](#4-one-frame-end-to-end)). Nothing is sent for the static part ([5.5.6](#556-prepass-depth-and-surface-data)).
- **Visible lists:** one call per view, 4 bytes per visible drawable.
- **Light data:** the light block, the local light list and each camera view's cluster arrays, one call each ([5.5.7](#557-clustered-lighting)).
- **Rule of thumb for any part:** if less than about 15% of it changed, upload only the changed slots; above that, upload the whole part (not measured).

### 5.4.2 Possible improvements

Each option cuts upload cost in a case the committed design handles less well.

#### 5.4.2.1 Build the dynamic part straight into upload memory

- **What:** compute the dynamic part's matrices directly into wgpu's staging memory (`queue.write_buffer_with` or `StagingBelt`), instead of into the CPU copy followed by a `write_buffer` that copies them again. At 100,000 pills that saves writing about 4.8 MB per frame, a few hundred microseconds (not measured).
- **How:**
  - The staging memory is write-only in wgpu 30 (`WriteOnly<[u8]>`), because it may be slow to read back. The parallel matrix computation writes into it as an array of `Instance`, which is sound because `Instance` is `Pod`.
  - Without a CPU copy of the dynamic part, the previous matrices for motion vectors are copied on the GPU at the end of each frame, and slots moved by structural changes need their previous matrices fixed up.
  - The ESP32 path and the snapshot debug mode also read the CPU copy, which is why it stays the default.
- **Adopt when:** a Pill Lab comparison on the pills demo shows a visible frame-time win. If uploads are still costly after that, a ring of reused upload buffers also removes the per-call allocation.
- **Platforms:** native GPU backends. In browsers every upload passes through the browser's own copy, so the saving is lost.
- **Reload:** nothing is kept between frames.
- **Evidence:** Wicked Engine writes into persistently mapped buffers.

#### 5.4.2.2 Scatter upload on the GPU

- **What:** upload all changed static slots as one packed block of (slot number, matrix) pairs, and let a small compute shader write each matrix into its slot. Each `write_buffer` call has a fixed cost, estimated at 5-20 µs (not measured), so thousands of scattered changes in one frame add up; a scatter costs one call plus 52 bytes per slot.
- **How:**
  - The shader runs one GPU thread per pair at the start of the frame's GPU work, before any drawing, and wgpu inserts the barrier. The instance buffer is already a storage buffer ([5.3](#53-visibility)), so the draw shaders don't change.
  - The packet buffers keep their size between frames, and nothing is dispatched when nothing changed.
- **Adopt when:** a real scene produces about 100 or more separate changed static runs per frame, for example thousands of objects each nudged once. With automatic classification the static part usually sees only a few runs, which separate writes handle just as well. A Pill Lab benchmark of N `write_buffer` calls against one scatter confirms the crossover first.
- **Platforms:** all GPU backends. On the ESP32 a scatter is just writes into the CPU copy.
- **Reload:** the packet buffers are GPU data, recreated after a reload ([5.8](#58-hot-reload-and-robustness)).
- **Evidence:** Unreal's GPU Scene, Unity's `ScatterUpdateTransformMain`, Bevy's sparse upload and rend3's `scatter_copy` work this way. Bevy's sparse upload cuts its instance-buffer writes on a million cubes from 12.4 ms to 0.876 ms.

## 5.5 Drawing and lighting

**Pill uses clustered forward rendering with a prepass that writes depth and surface data.**

### 5.5.1 The approach in three parts

The three parts of the name:

- **Forward rendering:** an object's pixels are lit while the object is drawn, inside its material's shader. The alternative, *deferred* rendering, first writes every pixel's full material data (colour, surface direction, roughness, metallic and so on) into several screen-sized textures, called a G-buffer, and computes lighting afterwards in a separate pass.
- **Prepass with depth and surface data:** all opaque objects are drawn first, without lighting. For each pixel this records the nearest surface's depth (distance from the camera), its direction, its roughness and its motion since the last frame. The prepass has two jobs:
  1. **Light each pixel once.** The lit pass then runs its expensive shader only where an object's depth matches the stored depth exactly. Without the prepass, a pixel covered by several surfaces may be lit several times (*overdraw*), and all but the last result are thrown away.
  2. **Feed advanced features.** Every later pass knows, per pixel, which surface is visible, which way it faces, how rough it is and how it moved. Ray tracing, denoisers, screen-space effects and temporal upscalers such as DLSS need exactly this ([5.7](#57-ray-tracing), [7.11](#711-temporal-anti-aliasing-and-upscaling)).
- **Clustered lighting:** the camera's view is divided into a 3D grid of small boxes (*clusters*). Once per frame, each cluster gets a list of the lights that reach it. A pixel then loops only over the lights of its own cluster, not over every light in the scene. This keeps many lights affordable.

### 5.5.2 Why forward and not deferred

- Every material keeps its own shader and pipeline.
- Transparent objects get the same lighting as opaque ones. Deferred needs a separate forward path for them.
- Memory traffic is lower. The prepass writes about 8 bytes of surface data per pixel, once. A deferred G-buffer stores the full material in several textures and reads all of them back for lighting. Data that needs the full material, such as the albedo DLSS Ray Reconstruction reads, comes out of the lit pass instead, which evaluates the material anyway ([7.11](#711-temporal-anti-aliasing-and-upscaling)).
- Advanced features get their per-pixel inputs from the prepass. Unity's HDRP does the same in forward mode: its prepass always writes depth and a buffer holding normals and roughness.
- Deferred's main strength, many lights at a low cost, is exactly what clustering brings to forward.

### 5.5.3 Pass order per camera view

The uploads come first ([section 4](#4-one-frame-end-to-end)). Shadow maps of spot and point lights don't depend on the camera, so they are drawn once per frame, before any camera view, each with its own visible list ([5.6](#56-shadow-maps)). Then each camera view runs:

1. **Cascades:** the directional lights' shadow maps, which follow this camera, depth only, each with its own visible list ([5.6.2](#562-cascades-for-directional-lights)).
2. **Prepass:** opaque bins, then alpha-tested bins (see below). Writes depth and the surface data.
3. **Passes that read the surface data before lighting:** ray-traced shadows and reflections ([5.7](#57-ray-tracing)), and screen-space effects such as ambient occlusion. Each writes a screen-sized result that the lit pass reads.
4. **Lit opaque pass:** draws only where the depth matches exactly, and writes no depth. When a denoiser or upscaler needs it, it also writes the material's albedo.
5. **Sky:** fills the pixels no object covered.
6. **Transparent bins:** glass, smoke and the like, drawn from back to front ([5.5.5](#555-transparent-bins)).
7. **Temporal anti-aliasing or upscaling (TAA, DLSS):** combines this frame with earlier ones ([7.11](#711-temporal-anti-aliasing-and-upscaling)). With an upscaler, every step above runs at a lower render resolution, and the steps below run at the display resolution.
8. **Post-processing:** bloom, tone mapping and other full-screen effects.

### 5.5.4 Drawing bins

- Each material has an alpha mode: *opaque*, *alpha-tested* (cut-out holes, like leaves or fences) or *transparent* (blended over what is behind it). The alpha mode decides which passes draw the material's bins ([5.5.3](#553-pass-order-per-camera-view)).
- Bins are drawn in a fixed sorted order. The order is re-sorted only when bins are created or removed, never per object. Transparent bins need an order by distance instead, which is open ([5.5.5](#555-transparent-bins)).
- Each bin makes one draw call per view and pass, covering its section of that view's visible list. Visible slots from both of its ranges (static and dynamic) share that one section. A bin with nothing visible is skipped.
- Opaque bins are drawn twice per camera view, by the prepass and by the lit pass, both from the same visible lists.

### 5.5.5 Transparent bins

- **What they are.** Bins whose material's alpha mode is transparent: glass, smoke, water and the like, blended over what is behind them. They are ordinary bins, with slots, visible lists and one draw per view and pass ([5.5.4](#554-drawing-bins)).
- **When they draw.** After the lit opaque pass and the sky (step 6 of the [pass order](#553-pass-order-per-camera-view)), so what is behind them is already on screen.
- **No prepass and no depth writes.** They skip the prepass ([5.5.6](#556-prepass-depth-and-surface-data)). They test against the opaque depth, so a wall hides the glass behind it, but write no depth, so one transparent object never hides another.
- **Same lighting.** They are lit while they are drawn, through the same light clusters as opaque objects ([5.5.7](#557-clustered-lighting)). Deferred rendering would need a separate path for them ([5.5.2](#552-why-forward-and-not-deferred)).
- **Order is open.** Blending needs back-to-front order, but bins draw in a fixed order with one draw each, so overlapping transparent objects can blend in the wrong order. How to sort them per view is open ([7.1](#71-depth-sorting-and-transparency)).
- **Effects on other passes:**
  - **Temporal passes.** They write no motion vectors. The transparent pass marks the pixels it covered in a mask instead, so upscalers trust their history less there ([5.5.6](#556-prepass-depth-and-surface-data)).
  - **Occlusion culling.** They can be hidden, but never hide anything ([5.3.2.5](#5325-gpu-occlusion-culling)).
  - **Shadows.** They sample the shadow maps directly, even with a screen-space shadow mask, which covers only pixels in the prepass depth ([5.6.5.4](#5654-screen-space-shadow-mask)). Whether they cast shadows is open ([7.1](#71-depth-sorting-and-transparency)).

### 5.5.6 Prepass: depth and surface data

- **What it draws.** It draws every opaque bin from the view's visible list before any other geometry.
- **It starts the frame's depth.** As the first pass to use the frame's depth buffer, it clears it, and every later pass keeps what is there.
- **What it writes:**

  | Output               | Format                            | Contents                                                                                                                                                                                                           | Read by                                                                                                                                                                                                         |
  | -------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | Depth                | `Depth32Float`, 4 bytes per pixel | Distance from the camera                                                                                                                                                                                           | The lit pass's "equal" test, the sky, ray tracing (rebuilds each pixel's position from it), ambient occlusion, fog, occlusion culling, upscalers                                                                |
  | Normal and roughness | `Rgb10a2Unorm`, 4 bytes per pixel | The surface direction after the normal map, packed into two 10-bit channels (*octahedral encoding*, a way to store a direction in two numbers); the roughness after its texture in the third channel; 2 spare bits | Ray-traced reflections (which way to trace, and whether the pixel is worth tracing), ray-traced shadows (where the ray starts), ambient occlusion, screen-space reflections, denoisers, DLSS Ray Reconstruction |
  | Motion vector        | `Rg16Float`, 4 bytes per pixel    | How far the pixel's surface moved on screen since the last frame, as an x and y offset                                                                                                                             | TAA, DLSS, FSR, motion blur, denoisers (to line up earlier frames' results)                                                                                                                                     |

- **Only what is read gets written.** The normal-roughness and motion outputs are extra targets of the prepass, declared through the pass's `extra_targets` setting. The chain writes an output only when a later pass reads it. A frame without ray tracing, screen-space effects or temporal passes writes depth only. At 1080p each extra output is about 8 MB written per frame.
- **It needs the material, not just positions.**
  - The normal and roughness come from each material's normal map and metallic-roughness texture, so the prepass draws each bin through its own material.
  - Each material shader has a second, small prepass entry point that samples only those textures and does no lighting. In the PBR shader, both entry points share the code that reads the textures. A material whose shader has no prepass entry point is an open question ([7.12](#712-smaller-open-questions)).
  - When only depth is written, all opaque bins draw through one shared, position-only pipeline instead, without switching pipeline or material between bins. Shadow maps use the same pipeline.
- **The lit pass uses an "equal" depth test.** It draws a pixel only where its depth equals the stored depth, and writes no depth itself. Its expensive fragment shader therefore runs once per pixel, for the nearest surface only.
- **Exact match required.** The "equal" test works only if both passes compute exactly the same depth for the same vertex, down to the last bit.
  - Both passes use the same vertex code for the position, and the same camera matrices, including the jitter described below.
  - The position output is marked *invariant* (`@invariant` in WGSL, the shader language wgpu uses). Without that, the GPU compiler may compute the same formula slightly differently in two shaders.
  - Whether the HLSL-to-WGSL translation keeps this marker is an open question ([7.12](#712-smaller-open-questions)).
- **Motion vectors.**
  - The vertex shader computes each vertex's screen position twice, with this frame's matrices and with last frame's, and the fragment shader writes the difference.
  - Last frame's camera matrix, without jitter, is kept per view. Last frame's object matrix comes from the previous-matrix array ([5.1](#51-scene-data)) for slots in the dynamic part. For a slot in the static part it is the current matrix, because static slots don't move.
  - **Keeping the previous matrices.** Each frame, right after the structural changes and before the moved drawables' new matrices are written ([section 4](#4-one-frame-end-to-end)), the dynamic part of the CPU copy is uploaded into the previous-matrix array in one `write_buffer` call. `write_buffer` copies the data into staging memory at once, so the matrix update can overwrite the CPU copy straight after.
    - At that moment the CPU copy holds last frame's matrices, already in this frame's slots. Swap-removes, bin changes and demotions therefore carry their previous matrices along with no extra code. A demoted drawable brings its old static matrix into its new dynamic slot.
    - A new or shown drawable has its matrix written during the structural changes, so its previous matrix equals its current one and it shows no motion on its first frame.
    - The upload runs on every rendered frame, also when nothing moved. "Previous" means the matrix drawn in the last rendered frame, not the one from the last game tick. When the game runs two ticks between frames, the previous matrix still matches the last rendered frame. When the editor redraws a paused scene, the motion is zero.
    - **Cost:** the dynamic upload doubles while motion vectors are on, and the static part costs nothing. If the doubled upload shows up in measurements, two dynamic parts can alternate, so last frame's upload serves as this frame's previous matrices. Slots moved by structural changes then need their previous matrices fixed up.
    - **This relies on classification.** If classification is turned off, moved drawables stay in the static part, and the previous-matrix array must cover the static part too.
  - **Jitter.** Temporal passes shift the camera by a fraction of a pixel every frame, so successive frames sample different points inside each pixel. Motion vectors are computed without that shift, so they describe only real motion.
  - **History resets.** After a full rendering data rebuild or a camera cut, motion vectors are meaningless for one frame. The temporal passes are told to discard their history for that frame; DLSS and FSR both take a reset flag.
  - **A teleport resets only its own slot.**
    - Without special handling, a teleported object shows one frame of motion across the screen, and smears.
    - Resetting the whole history would throw away anti-aliasing for every pixel because of one object.
    - Instead, the object's previous matrix is set to its current one for that frame, with one small `write_buffer` call after the matrix update. wgpu applies writes in the order they are made, so it replaces the snapshot's value. The object shows no motion, and the temporal pass treats the pixels it uncovered as new.
    - The renderer cannot tell a teleport from a fast move, so game code marks it explicitly. How it marks it is open ([7.12](#712-smaller-open-questions)).
  - **Transparent objects write no motion vectors.** They write no depth. The transparent pass instead marks the pixels it covered in a mask, so upscalers trust their history less there. FSR calls this the reactive mask.
  - Skinned or vertex-animated meshes also need their previous vertex positions ([7.7](#77-skinning-and-animation)).
- **Alpha-tested materials.** Their holes are cut by dropping the pixels where a texture's alpha value is low ([5.5.4](#554-drawing-bins)).
  - Their prepass entry point samples the alpha and drops the cut-out pixels.
  - The lit pass then doesn't need to drop pixels itself: the "equal" test already rejects the holes. This keeps the GPU's early depth test, which skips shading before the fragment shader runs, working in the lit pass.
- **Transparent bins skip the prepass.** They draw later and write no depth ([5.5.5](#555-transparent-bins)).
- **Cost.**
  - Every visible opaque vertex is processed twice, and each extra output adds memory traffic.
  - Lighting each pixel once pays off when surfaces overlap and lighting is expensive. It costs when meshes are dense and overlap is low. The pills demo (100,000 small meshes, simple shading) is its worst case and must be measured.
  - Whenever ray tracing, a denoiser, TAA or an upscaler is on, the prepass is required, because they read its surface data.
- **Turning it off:** it is an ordinary pass in the render chain, so disabling it means setting `enabled: false` on it and setting the lit pass to the normal depth test (`Less`) with depth writes. Features that read the surface data can't run then.
- **In the render chain:**
  - `PassSettings` has a depth-test setting. `Less` is the default; the lit pass uses `Equal`. With `Less`, the lit pass rejects every pixel the prepass writes, because its depth is equal, not less.
  - A geometry pass can declare no colour output, through the `PassTarget` variant `DepthOnly`, used by depth-only prepasses and shadow maps.
  - The PBR chain runs the pass `pill.pbr.pass.prepass` before `pill.pbr.pass.opaque`, with the normal-roughness and motion outputs as extra targets.
  - The PBR shader has a prepass entry point, and a position-only shader serves depth-only drawing.

### 5.5.7 Clustered lighting

- **Not clustered: directional and ambient lights.** Directional lights (light from far away, like the sun; up to four) and the ambient light (a flat base light everywhere) go into the *light block*, a small block of data every lit shader reads. They light every pixel anyway.
- **Clustered: point and spot lights.**
  - A point light is like a light bulb, shining in all directions. A spot light is a cone, like a torch.
  - They come from `PointLightComponent` and `SpotLightComponent`.
  - Each frame they are written into one GPU list of local lights. Each entry holds position, range, colour, intensity, spot angles and a shadow-map entry.
  - Scenes have at most hundreds of such lights, so rewriting the list every frame is cheap and needs no slots.
- **The light grid.**
  - Each camera view gets its own light grid. Shadow maps need none, because they write depth only.
  - The screen is cut into tiles, for example 16 × 9, and the camera's depth range into slices, for example 24. That gives 3,456 clusters.
  - The slices grow with distance: thin near the camera, deep far away.
  - The first slice reaches a few metres out, because the camera's near plane is very close.
- **Assigning lights to clusters (on the CPU).**
  1. For each light, the renderer projects its bounding sphere (or its cone's bounds) into the view, and finds which slices and tiles it overlaps.
  2. It appends the light's number to those clusters.
  3. A counting pass and a filling pass then produce two compact arrays per view: for each cluster, where its lights start and how many there are, and one flat list of light numbers. Each array is uploaded in one call.
  - The cost grows with the number of lights times the clusters each touches, not with the number of objects. Estimated well under a millisecond for a few hundred lights (not measured).
- **Shading.**
  - The lit shader finds its pixel's cluster from the pixel's position on screen (the tile) and its depth (the slice).
  - It loops over that cluster's lights, then adds the directional lights from the light block.
  - The light list and cluster arrays are bound for the lit shaders. The cluster loop lives in the shared lit shader code (`lit_common.hlsl`).
- **Capacity.** The list of light numbers has a fixed capacity. If a frame needs more, the lights that don't fit are dropped and a warning is logged once, as for directional lights beyond the fourth.
- **Shadows.** The assignment also reveals which lights touch the view at all. Shadow maps use this to skip lights that can't affect the picture ([5.6](#56-shadow-maps)). Each light's entry says where its shadow map lies in the shadow atlas.
- **Other local effects:** the same grid can also list other things that shading reads: decals, reflection probes, fog volumes.

### 5.5.8 Possible improvements

Each option makes drawing or lighting cheaper in a case the core design handles less well.

#### 5.5.8.1 GPU light assignment

- **What:** a compute shader per view fills the light clusters instead of the CPU. It produces the same arrays, so the lit shaders don't change.
- **How:** one GPU thread per cluster, testing every light, is fine up to a few hundred lights; beyond that, one thread per light writes into the clusters with atomic counters. With this frame's prepass depth, the pass can also skip depth slices that hold no geometry.
- **Adopt when:** CPU light assignment is a measured cost, for example with thousands of lights or many camera views, or together with [GPU culling](#5324-gpu-culling).
- **Platforms:** all GPU backends. The ESP32 keeps its per-object light lists.
- **Reload:** nothing is kept between frames.

#### 5.5.8.2 Prepass cost optimization

- **What:** make the prepass cheaper where drawing every opaque object twice costs more than it saves, as in the pills demo ([5.5.6](#556-prepass-depth-and-surface-data)).
- **How:**
  - **Front-to-back order.** The prepass draws opaque bins roughly nearest first, sorted by each bin's nearest visible slot, so the early depth test rejects more hidden pixels. It helps alpha-tested and normal-mapped materials, whose prepass samples textures. The lit pass keeps its fixed order ([5.5.4](#554-drawing-bins)).
  - **Occluders only.** Only drawables that are large on screen go into the prepass. The rest draw in the lit pass with `Less` and depth writes, through a second pipeline per bin. Pixels covered only by small objects then have no surface data, so this works only while no feature reads it.
- **Adopt when:** the prepass is a measured cost: front-to-back order when its fragment work dominates, occluders only when its vertex work does and no feature reads the surface data.
- **Platforms:** all GPU backends. The ESP32 has no prepass by default ([5.9](#59-esp32)).
- **Reload:** nothing is kept between frames.
- **Evidence:** Unreal's early depth pass can be limited to large occluders (`r.EarlyZPass 1`), and Unity sorts opaque objects roughly front to back (`SortingCriteria.CommonOpaque`).

#### 5.5.8.3 Lighting cost optimization

- **What:** keep light assignment and the lit shader's light loop cheap as lights multiply, while assignment stays on the CPU.
- **How:**
  - **Reusing light assignment.** If the camera didn't move and the local light list equals last frame's byte for byte, the clusters are kept. This helps editor viewports and fixed cameras.
  - **Light budget.** Lights fade out before a maximum distance instead of popping. Each cluster keeps only its most important lights up to a limit, and when the list is full ([5.5.7](#557-clustered-lighting)) the least important lights are dropped first.
  - **Depth-bounded clusters.** Last frame's depth range per screen tile lets assignment skip empty clusters, with a margin because that depth is a frame old. [GPU light assignment](#5581-gpu-light-assignment) uses this frame's depth instead.
- **Adopt when:** light assignment or the light loop is a measured cost, for example with hundreds of lights, lights popping at the capacity limit, or scenes with large gaps in depth.
- **Platforms:** all. On the ESP32, reuse and the budget apply to its per-object light lists. Depth-bounded clusters need the prepass, so they run on GPU backends only.
- **Reload:** the reused cluster arrays are renderer data, dropped on reload ([5.8](#58-hot-reload-and-robustness)).
- **Evidence:** Unreal and Unity HDRP lights fade out with distance. Forward+ (Harada et al., 2012) culls lights per screen tile using the tile's depth range.

## 5.6 Shadow maps

**Shadow maps are Pill's main way of drawing shadows; ray-traced shadows are an optional feature on top. Every shadow map is a view, culled and drawn like a camera.**

### 5.6.1 Shadow maps as views

- **What a shadow map is.** The scene is rendered from the light's point of view, writing only depth. When the lit pass shades a pixel, it compares the pixel's distance from the light with the depth stored in the shadow map. If something closer to the light is stored there, the pixel is in shadow.
- **Which lights:** directional lights get cascaded shadow maps; spot and point lights get the same model with their own projections. Each light's `casts_shadows` field turns its shadows on.
- **Every shadow map is a view.** It is culled like the camera, produces the same per-bin visible lists, and draws through the same slot lookup in the instance buffer.
  - A directional light gets one view per cascade (typically 2-4; see below).
  - A spot light gets one view.
  - A point light gets six views, one per side of a cube around it, or one cube pass.
  - Spot and point light views don't depend on the camera, so they are drawn once per frame and shared by every camera view. Cascades follow one camera, so each camera view gets its own ([5.5.3](#553-pass-order-per-camera-view)).
- **Lights are checked before objects.** A light gets shadow maps only if its `casts_shadows` is set and its light reaches at least one camera view. A point light's cube side that cannot affect any camera view is skipped. Directional lights always reach every view.

### 5.6.2 Cascades for directional lights

- **Why cascades.** A single shadow map for the sun would spread its pixels over the whole visible distance, so nearby shadows would be blurry. Cascades split the camera's view range into slices, near to far, and give each slice its own shadow map: near slices are small and sharp, far slices large and coarse.
- **Split.** The slice distances are usually a blend of evenly spaced and logarithmically spaced values. Each cascade gets a box-shaped (orthographic) projection fitted around its slice.
- **Stability.** The box is fitted to a sphere around the slice and moved only in whole shadow-map pixels. Without this, shadow edges shimmer while the camera moves or turns.
- **What a cascade must include.** The cascade's box is stretched toward the light, up to the edge of the scene.
  - A tall building between the sun and the slice can throw its shadow into the slice, even though it is outside both the camera's view and the box.
  - Such objects fall in front of the shadow map's near plane. Clamping their depth flattens them onto that plane instead of cutting them off (*pancaking*).
  - In wgpu this is `PrimitiveState::unclipped_depth`, available behind the `DEPTH_CLIP_CONTROL` feature. Whether every target has it, browsers included, is open ([7.12](#712-smaller-open-questions)).
- **A tighter test (caster-receiver):** an object's bounds are swept along the light's direction, and the object is kept only if that swept volume touches the part of the camera's view the cascade covers.
- **Too small or too far:**
  - "Too small" is measured in shadow-map pixels, so small objects drop out of the far, coarse cascades.
  - "Too far" is measured from the camera, because an object far from the camera casts its shadow far from the camera.

### 5.6.3 Casters and bins

- **The `cast_shadows` field.** A `cast_shadows: bool` field on `MeshRendererComponent`, `true` by default, decides whether a drawable casts shadows.
  - The component has a hand-written `Default` that sets `cast_shadows: true` and `hidden: false`. A derived `Default` would set every `bool` to `false`.
- **The flag is part of the bin grouping.** A shadow map draws only the bins of shadow casters and skips the others without testing a single slot. The flag changes rarely, so a change is an ordinary move to another bin.
- **Fewer draws than the camera.** A depth-only shadow pass needs only the mesh, plus the material when the material has cut-out holes or moves vertices. A shadow view can therefore merge bins that differ only in an opaque material and draw them per mesh through the position-only pipeline. Drawing per bin is still correct, so this merge is an optimization.
- **Hidden drawables cast no shadow.** They own no slot. A "shadow only" mode, drawn into shadow maps but not by the camera, is not part of the design and needs a separate flag.

### 5.6.4 Rendering shadow maps

- **Atlas.** All shadow maps share one large depth texture, an *atlas* (or an array of textures for the cascades), laid out every frame from the list of lights with shadows. Each view renders into its own rectangle. The render chain has a shadow pass that runs once per shadow view and writes its rectangle.
- **Artifacts.**
  - *Shadow acne* (a surface wrongly shadowing itself in stripes) and *peter-panning* (shadows detached from their object) are handled with a depth bias on the shadow pipeline. The bias is a constant plus a part that grows with the surface's slope (wgpu's `DepthBiasState`).
  - The lit shader also offsets its lookup along the surface direction.
- **Soft edges.** PCF (percentage-closer filtering) is the default: a few samples around the pixel, averaged, through a comparison sampler (`SamplerDescriptor::compare`). Softer filters can replace it ([5.6.5.3](#5653-shadow-quality-improvements)).
- **Light block.** For each directional light it carries `casts_shadows`, the cascade matrices and the atlas rectangles.
- **Ray-traced shadows.** When they are on for a light, its shadow maps are skipped and the traced result is used instead. Both read the same `casts_shadows` flag.
- **Cost.** Shadow maps multiply the visibility work. Four cascades plus a few shadowed spot and point lights can mean 10-20 views per frame, which is where [testing groups of objects](#5321-testing-groups-of-objects-at-once) and [GPU culling](#5324-gpu-culling) earn their place. On the GPU, shadow passes are often the largest drawing cost after the main pass.

### 5.6.5 Possible improvements

Each option makes shadows cheaper or better in a case the core design handles less well.

#### 5.6.5.1 Caching static shadow casters

- **What:** draw a light's static objects once into a cached shadow map. Each frame copies it and draws only the moving objects on top; the static and dynamic parts provide the two groups for free.
- **How:** the cache is redrawn when the light changes, or when the static part changes inside the light's reach, checked with the "static part version" of [reusing visibility](#5323-reusing-visibility-while-the-camera-stands-still). Still spot and point lights cache well. Cascades follow the camera, so their cache survives only while the camera stands still.
- **Adopt when:** shadow passes are a significant measured GPU cost. It costs one cached map per light or cascade.
- **Platforms:** all GPU backends.
- **Reload:** cached maps are GPU data, dropped on reload ([5.8](#58-hot-reload-and-robustness)), so the first frame draws every map in full.
- **Evidence:** Unreal (Virtual Shadow Map caching) and Unity HDRP (cached shadows) both do this.

#### 5.6.5.2 Shadow cost optimization

- **What:** spend shadow-map texels and redraws where they show.
- **How:**
  - **Resolution by importance.** Each spot and point light's atlas rectangle is sized by how much of the screen it affects, with a margin so it doesn't flicker between sizes. Lights below a threshold fade their shadows out and get no map.
  - **Lower update rates.** The farthest cascade and distant lights are redrawn only every second or fourth frame, staggered across frames. Each map keeps the matrix it was drawn with, and moving objects in it lag slightly.
  - **Cascades fitted to the visible depth.** Fitting the splits to the nearest and farthest visible depth, instead of the camera's whole range, sharpens every cascade, most of all indoors. The depth reaches the CPU a frame late, or the cascades are set on the GPU, which needs [GPU culling](#5324-gpu-culling).
- **Adopt when:** shadow passes or atlas space are a measured problem: many shadowed lights, shadow passes still costly after caching, or blurry near shadows indoors.
- **Platforms:** all GPU backends.
- **Reload:** shadow maps are GPU data ([5.8](#58-hot-reload-and-robustness)), so the first frame after a reload or a camera cut redraws every map.
- **Evidence:** Godot sizes its shadow atlas slots by screen coverage, Unity HDRP lets each light choose how often its shadows update, and depth-fitted cascades are sample distribution shadow maps (Lauritzen, 2011).

#### 5.6.5.3 Shadow quality improvements

- **What:** fix what shadow maps show poorly: small contact shadows, and edges that are equally soft everywhere.
- **How:**
  - **Contact shadows.** A short ray march through the prepass depth towards the light catches the gaps the depth bias leaves where objects touch the ground, and small casters dropped from far cascades. It runs at step 3 of the [pass order](#553-pass-order-per-camera-view) and adds to the shadow map, never replacing it.
  - **Soft shadows.** *PCSS* (percentage-closer soft shadows) widens the filter with the distance between blocker and receiver, so shadows are sharp at contact and soft further away. *Filterable shadow maps* (exponential variance or moment shadow maps) can be blurred like textures, but leak light where casters overlap.
- **Adopt when:** the image asks for it, after measuring the per-pixel cost: contact shadows when objects look as if they float, soft shadows when PCF's uniform edge looks wrong.
- **Platforms:** all GPU backends.
- **Reload:** nothing is kept between frames beyond the shadow maps.
- **Evidence:** Unreal and Unity HDRP have contact shadows, as does Days Gone (Bend Studio). PCSS comes from NVIDIA (Fernando, 2005), moment shadow maps from Peters and Klein (2015).

#### 5.6.5.4 Screen-space shadow mask

- **What:** resolve the sun's shadow once per pixel in a full-screen pass after the prepass, writing a screen-sized *shadow mask* (how lit each pixel is, from 0 to 1) that the lit pass reads.
- **How:**
  - Cascade choice, filtering and contact shadows all happen in that pass, so their code leaves every material shader.
  - Ray-traced shadows already write such a mask ([5.7.2](#572-ray-tracing)), so the lit shader no longer knows where shadows come from, and a light can switch between the two without material changes.
  - Spot and point lights, and transparent objects (which are not in the prepass depth), keep sampling the shadow maps directly.
- **Adopt when:** shadow maps and ray-traced shadows need to swap per light, or soft and contact shadows make the shadow code too large to repeat in every lit shader. It costs one full-screen pass and about 2 MB at 1080p.
- **Platforms:** all GPU backends.
- **Reload:** the mask is per-frame data.
- **Evidence:** Unity's built-in render pipeline resolves directional shadows into a screen-space mask the same way.

## 5.7 Ray tracing

**Ray-traced passes and their denoisers read the prepass's surface data, as do screen-space effects. Ray tracing is an optional feature on top of the core design; the prepass makes sure its inputs exist.**

### 5.7.1 What each feature reads

| Feature                        | Reads                                         | Platforms                                                                     |
| ------------------------------ | --------------------------------------------- | ----------------------------------------------------------------------------- |
| Ray-traced shadows             | depth, normal                                 | Ray-tracing hardware, through a layer per backend (Vulkan, DirectX 12, Metal) |
| Ray-traced reflections         | depth, normal, roughness                      | Ray-tracing hardware, through a layer per backend (Vulkan, DirectX 12, Metal) |
| Denoiser for traced results    | depth, normal, roughness, motion vectors      | all GPU backends, which one is open ([7.12](#712-smaller-open-questions))     |
| Screen-space ambient occlusion | depth, normal                                 | all GPU backends                                                              |
| Screen-space reflections       | depth, normal, roughness, last frame's colour | all GPU backends                                                              |

### 5.7.2 Ray tracing

- **wgpu is the core; ray tracing is a layer on top.**
  - **What wgpu lacks.** wgpu 30 cannot create ray-tracing pipelines. Its ray queries (tracing rays from an ordinary shader, `EXPERIMENTAL_RAY_QUERY`) are experimental and Vulkan only.
  - **The layer may stay thin.** Ray-tracing pipelines are merged into wgpu's main branch since November 2026, after wgpu 30 ([wgpu PR #10144](https://github.com/gfx-rs/wgpu/pull/10144)). They come through wgpu's own validated, feature-gated API, with shader binding tables, and are confirmed on Vulkan; other backends are not stated yet. Once a wgpu release with them is adopted, traced passes can be plain wgpu code, and the layer shrinks to what wgpu still lacks, such as vendor extensions like RTX Mega Geometry's cluster structures ([7.8](#78-maintaining-the-acceleration-structure)). So the layer described here may never need to be significant.
  - **The layer.** The rest of the frame stays plain wgpu and runs on every backend. Ray tracing is backend-specific code that reaches the native API under wgpu through `as_hal`, on the same device and inside the same command encoders. Each backend with hardware ray tracing has its own layer: Vulkan, DirectX 12 (DXR) and Metal.
  - **Only where it works.** At startup the renderer checks the backend and the GPU. Without a matching layer, ray tracing is off and shadow maps are used.
  - **A narrow seam.** A layer reads the prepass outputs and the slots, and writes screen-sized results the lit shader reads. The lit shader doesn't know who produced them, so a layer can be added, or replaced by plain wgpu code when wgpu covers ray tracing, without touching the core. The layer must leave every resource in the state wgpu expects, because wgpu doesn't see what native code does. DLSS ([7.11](#711-temporal-anti-aliasing-and-upscaling)) is added the same way.
- **Traced passes start from the prepass.** They run at step 3 of the [pass order](#553-pass-order-per-camera-view). Each pixel's position is rebuilt from the depth, and its direction and roughness are read from the normal-roughness output. So:
  - each pixel traces only its shadow or reflection ray, because the visible surface is already known,
  - rays start from exactly the surface the lit pass shades, with the normal map applied,
  - reflections skip sky pixels and pixels too rough to show a sharp reflection.
- **Results.** Each traced pass writes a screen-sized result (a shadow mask, a reflection colour) that the lit shader reads per pixel.
- **Denoising.** Soft shadows and glossy reflections need several rays per pixel, or one ray and a denoiser. A denoiser reads depth, normals, roughness and motion vectors, all from the prepass. DLSS Ray Reconstruction is the denoiser on NVIDIA GPUs ([7.11](#711-temporal-anti-aliasing-and-upscaling)); which one runs on other GPUs is open ([7.12](#712-smaller-open-questions)).
- **The acceleration structure.** It is built from every slot ([5.3](#53-visibility)). How it is kept up to date is open ([7.8](#78-maintaining-the-acceleration-structure)).
- **With an upscaler.** Rays are traced at the upscaler's lower render resolution ([7.11](#711-temporal-anti-aliasing-and-upscaling)), which reduces the number of rays by the same factor as the pixels.

## 5.8 Hot reload and robustness

**Everything the renderer keeps, on the CPU and on the GPU, is a throwaway cache that the ECS can always rebuild. Nothing is kept across a reload or a lost GPU device: the first frame after either starts from empty data and rebuilds everything through the normal "added" code.**

- **Everything is dropped on reload.**
  - The CPU data (`slot_of_entity`, the bins, the CPU copy, the bounds, the saved entity lists of [5.2.4](#524-detecting-additions-and-removals) and the tick ring buffer) and the GPU data (the instance buffer, the previous-matrix array, the visible lists, the temporal history and every other GPU buffer or texture) all belong to the renderer module.
  - All of it is discarded on every renderer reload, GPU device loss or level load. Device loss and level loads leave the CPU data intact, but they take the same path, so one rebuild covers all three.
  - The old module drops its data before it is unloaded, because the code that frees that data is unloaded with it.
- **A lost device is recovered like a reload.**
  - *Device loss* happens when the driver resets, the GPU hangs or is removed, or the system sleeps. A lost device accepts every call, draws nothing and raises no error. The only signal is a callback the renderer installs when it creates the device, which records the loss for the next frame.
  - The renderer is a separate module, and the host can already drop it and build a new one against the same window. Recovery takes that path without swapping the module: on the recorded loss, the host drops the renderer and builds a new one. The new renderer creates its own device and surface, and the GPU copies of meshes, textures and shaders are created again from the asset storage.
  - The frame after the loss is then the same rebuild as after a reload, so there is no separate recovery code ([principle 4](#2-the-design-in-short)).
  - **Retries.** While the driver is still resetting, creating the new device can fail. The window stays undrawn and the host retries after a short delay, not every frame; after a few failures it ends the run and logs the reason.
  - **The GPU may change.** The new device may come from another GPU, for example after an external GPU is unplugged. The renderer checks the GPU's features again, as at startup, so ray tracing and DLSS switch off when the new GPU lacks them ([5.7](#57-ray-tracing)).
  - **Everywhere.** No module swap is involved, so a shipped game recovers the same way. In browsers, WebGPU reports the loss through the device's `lost` promise, which wgpu passes to the same callback.
  - **Testing.** wgpu's `Device::destroy` loses a device on demand, so a test or a debug command triggers the whole recovery without a real driver reset.
- **The rebuild is a normal frame.**
  - With no saved entity lists, the change detection of [5.2.4](#524-detecting-additions-and-removals) sees every drawable as arrived and owning no slot. Each one is added through the normal "added" code, and hidden ones are skipped by the usual rule.
  - There is no separate rebuild code, so every reload during development exercises the same code as a spawn ([principle 4](#2-the-design-in-short)).
  - Temporal passes reset their history on that frame ([5.5.6](#556-prepass-depth-and-surface-data)).
- **Cost of a rebuild.** Every drawable is added once: a bin lookup, a slot, a matrix, and one full upload, estimated at milliseconds to tens of milliseconds for 100,000 drawables (not measured). Every drawable starts in the dynamic part, so the whole instance buffer is uploaded as dynamic until promotion moves still drawables to the static part K frames later. A reload itself takes seconds, so this is small next to it.
- **Patches keep everything.** A patch replaces a function body in place ([section 1](#1-pill-in-a-few-words)), so the module, its CPU data and its GPU data all stay, and nothing is rebuilt.
- **Per-frame data needs nothing.** The light grid, the light number list and the local light list are rebuilt from the ECS every frame anyway. The prepass is an ordinary pass whose GPU pipeline is rebuilt like any other.
- **Snapshot debug mode.** In this mode the renderer also rebuilds the whole frame from the ECS every frame, keeping nothing between frames, and compares the result with the kept data. Any difference is a drawable the update path missed.
- Each option states how it behaves on reload.

## 5.9 ESP32

**The ESP32 software renderer uses the same structure, minus the uploads: there is no GPU, so the CPU copy is what it draws from.**

### 5.9.1 How it works today (already implemented)

**Already implemented.** Everything in this subsection exists in the code and runs today. The rest of 5.9 describes how the retained design carries over to it.

- **A renderer with no GPU.** The software renderer (`pill_software_renderer`) implements the same renderer contract as the GPU renderer and draws the same components, assets and materials, through the frame building both share (`pill_rendering_core`). It links no wgpu and no windowing library.
  - It draws at the display's resolution, 240 × 240 by default for an ST7789 panel, into an RGB565 framebuffer. Pixels are stored in the byte order the display reads, so a driver sends the buffer to the display by DMA as it is.
  - On a desktop the window shows the same frame scaled up, so a preview looks like the device.
- **The rasterizer.** One pass draws every instance of the frame, with no batching. Each vertex is transformed once, triangles are clipped at the near plane and filled row by row, and a 16-bit depth buffer keeps the nearest surface. The pixel loop of an untextured triangle uses only integers, because on a chip without a floating-point unit every float operation is a library call. At 240 × 240 the framebuffer and the depth buffer take 225 KiB together.
- **Per-device configs.** Each embedded device has a config folder (`modules/frontends/pill_embedded/res/embedded_device_configs`, with ESP32-C6 and ESP32-S3 boards today). Its `pill_software_renderer.yaml` states what the processor can do: the allowed shading methods and the default one, pass kinds, offscreen targets and where their memory lives, RAM budgets, double buffering, filtering, mipmaps, skybox support and shader features (derivatives, `discard`, storage buffers). A project may choose within those limits, but it cannot claim a capability the chip lacks. For example:
  - the ESP32-C6 boards, which have no floating-point unit: flat and Gouraud shading only, geometry passes only, 8 KiB of texture RAM, so textures are read from flash;
  - the ESP32-S3 board with PSRAM: per-pixel shading, full-screen passes at half resolution or less, RGBA8 offscreen targets in PSRAM, bilinear filtering and mipmaps.
- **Shading methods.** Three, cheapest first:
  - *flat*: once per triangle, from its face normal, with Lambert lighting from the frame's directional lights plus ambient, the same light block the GPU renderer reads;
  - *Gouraud*: the material's shader once per vertex, with the colours blended across the triangle;
  - *per pixel*: the material's shader once per pixel, with perspective-correct values from the vertices. A shader that reads derivatives runs in 2 × 2 blocks of pixels, as on a GPU.
  - A material can name the cheapest method it still looks right at, which lowers the device's default for it. The build's capability check can plan a higher method for one material, still within the device's limits.
- **The capability check.** At build time the shader translator's `check` command reads the project's materials, passes and shaders, compares them with the target's config, and reports each requirement as ok, degraded or refused. A degradation is one of a fixed list of fallbacks, for example a skybox becomes a clear colour, bilinear filtering becomes nearest, or a shading method is capped. Some fallbacks apply by default and the rest only where the target opts in; a target set to `refuse` fails the build instead.
- **From HLSL to Rust.** Shaders are written once, in HLSL, for both renderers:
  1. Cooking compiles the HLSL to WGSL with `slangc`. The GPU renderer uses the same WGSL.
  2. The shader translator (`pill_shader_translator`) parses the WGSL with naga and writes one Rust module per shader: its structs, its vertex and fragment stages, and how often each expression runs (per draw, per instance, per vertex or per pixel).
  3. The generated code computes with a small `no_std` maths library (`pill_shader_runtime`) whose functions give the same bits on every platform, so a picture doesn't change between the desktop preview and the device.
  - The built-in shaders (unlit, lambert, simple_lit, toon) are generated ahead of time and checked in, and tests compare them byte for byte with the translator's output. A shipping build generates code for the project shaders its plan keeps. The device links neither naga nor a shader compiler.
- **Shader edits without a build.** During development, a shader whose text no longer matches its generated code runs through an interpreter (`pill_dev_interpreter`) over the same naga IR and the same maths library. Device builds leave it out.
- **Textures.** Each texture is converted to RGB565 once per content version, not every frame. A texture that doesn't fit the RAM budget is sampled from flash.
- **What it doesn't do yet.** It keeps no scene data between frames and tests no visibility: every frame it reads the whole frame and draws every instance. The slots, bins and visible lists below are what the retained design adds.

### 5.9.2 The retained design on the ESP32

- **Same data, no uploads.** Matrices are written in place into the CPU copy, the visibility test produces the same per-bin visible lists, and the software renderer walks them.
- **Skipping objects matters more here.** Skipping a whole off-screen object saves transforming every one of its vertices on the CPU. Screen-size culling matters even more, because a small panel makes objects smaller than a pixel quickly.
- **Static objects cost nothing per frame.** They keep their bounds and sort order, so per-frame work follows the moving and visible objects only.
- **Lighting.** It is forward, with the same light data, but without a light grid. With a few lights and a small panel, the CPU picks for each drawable the lights whose range reaches its bounds. This per-object light list also suits lighting computed per vertex instead of per pixel.
- **No prepass by default.** In a software renderer the prepass means drawing everything twice in order to light each pixel once. With simple lighting on a small panel that likely loses, so it stays off unless a measurement shows otherwise.
- **No surface data, ray tracing or temporal upscaling.** They all need a GPU.
- **Options on the ESP32:**
  - [Testing groups of objects](#5321-testing-groups-of-objects-at-once) and [reusing visibility for still cameras](#5323-reusing-visibility-while-the-camera-stands-still) help here too; fixed cameras are common on a device.
  - The [scatter upload](#5422-scatter-upload-on-the-gpu) becomes plain writes into the CPU copy.
  - GPU culling, occlusion culling and GPU light assignment need a GPU. Occlusion culling on the ESP32 needs portals or a small CPU-side occlusion test instead.

---

# 6. Roadmap

## 6.1 Phases

Phases are numbered in the intended order. The "Needs" column shows which phases must come first, so independent ones can move earlier or run in parallel.

| Phase                                      | What it delivers                                                                                                                                                                                                                                                                                                                            | Needs                                                     | How it is checked                                                                                                                                       |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Keep scene data between frames**      | Slots, bins, static and dynamic parts, the tick ring buffer, move-only updates, structural changes including `hidden`, removal detection, uploads, full rendering data rebuild on reload, the snapshot debug mode ([5.1](#51-scene-data), [5.2](#52-keeping-in-sync-with-the-ecs), [5.4](#54-upload), [5.8](#58-hot-reload-and-robustness)) | -                                                         | The snapshot debug mode shows no differences; the pills demo's frame time is measured                                                                   |
| **2. Visibility on the CPU**               | Per-view visible lists, each mesh asset's bounding box and each slot's world box, the vertex shader reading matrices by slot number, distance and size culling, the acceleration structure built from all slots ([5.3](#53-visibility))                                                                                                     | 1                                                         | Culling on and off, on the pills demo and on a scene with many off-screen objects                                                                       |
| **3. Prepass with depth and surface data** | The depth-test setting in `PassSettings`, the `DepthOnly` target, the materials' alpha mode, the prepass in the PBR chain with its normal-roughness output, the PBR shader's prepass entry point, the invariant position output ([5.5.6](#556-prepass-depth-and-surface-data))                                                              | 2                                                         | No missing pixels under the "equal" test; a debug view shows the same normals and roughness the lit pass computes; prepass on and off on the pills demo |
| **4. Clustered lighting**                  | Point and spot light components, the local light list, light assignment on the CPU, the cluster loop in the lit shaders ([5.5.7](#557-clustered-lighting))                                                                                                                                                                                  | -                                                         | The cost of light assignment with a few hundred lights                                                                                                  |
| **5. Shadow maps**                         | Cascades for directional lights, then spot and point lights; `cast_shadows` in the bin grouping; the shadow atlas ([5.6](#56-shadow-maps))                                                                                                                                                                                                  | 2, 3 (depth-only passes), and 4 for spot and point lights | Cascades without shimmering; the GPU cost of the shadow passes                                                                                          |
| **6. Ray tracing from the prepass**        | Traced shadows and reflections that start from the prepass's depth, normal and roughness; reflections skip sky and rough pixels ([5.7.2](#572-ray-tracing))                                                                                                                                                                                 | 3                                                         | A debug view shows rays starting on the drawn surfaces; rays per frame are counted                                                                      |
| **7. Motion vectors and TAA**              | The previous-matrix array and its upload, the motion-vector output, camera jitter, history resets, teleport marking, the TAA pass ([5.5.6](#556-prepass-depth-and-surface-data), [7.11](#711-temporal-anti-aliasing-and-upscaling))                                                                                                         | 1, 3                                                      | A debug view of motion vectors; no smearing behind the moving cars; motion-vector cost on the pills demo                                                |
| **8. DLSS**                                | DLSS Super Resolution through `dlss_wgpu` on Vulkan; then Ray Reconstruction as the denoiser for traced effects, with the lit pass's albedo outputs ([7.11](#711-temporal-anti-aliasing-and-upscaling))                                                                                                                                     | 7, and 6 for Ray Reconstruction                           | Image comparison against TAA; frame time at the lower render resolution                                                                                 |

---

# 7. To be considered

Topics to consider beyond the core design, whose approach still has to be defined. Each topic says what is open and which parts of the design it touches.

## 7.1 Depth sorting and transparency

Transparent objects must be drawn from back to front, so that each one blends over what is behind it ([5.5.3](#553-pass-order-per-camera-view)). But bins are drawn in a fixed order with one draw call each ([5.5.4](#554-drawing-bins)), so overlapping transparent objects come out in bin and slot order, not by distance.

Discussion openings (only ideas, definitely not all possible topics to consider):

- **Sorting per view.** Each view sorts its visible transparent slots by distance every frame, for example by the centre of each slot's bounds. Only visible transparent objects are sorted, and there are usually few.
- **Draws after sorting.** Sorted slots no longer come grouped by bin, so one draw per bin no longer works for them. Consecutive slots from the same bin can share one draw, so the number of draws depends on how mixed the transparent objects are.
- **Order-independent transparency.** Weighted blended or stochastic transparency needs no sort and keeps one draw per bin. Both are approximations: weighted blending only estimates the order, and stochastic transparency is noisy until temporal anti-aliasing smooths it. Does it replace the sort, or become an option next to it?
- **Objects the sort can't order.** Sorting whole objects fails for two objects that pass through each other, and for the overlapping faces of one large object, such as a glass building. Those need sorting per triangle or order-independent transparency.
- **With GPU culling.** When the GPU builds the visible lists ([5.3.2.4](#5324-gpu-culling)), the CPU no longer knows which transparent objects are visible. The sort then moves to the GPU too, or transparent bins keep the CPU visibility test.
- **Shadows.** A shadow map stores only depth, so a transparent object that casts shadows casts a solid one. Do transparent bins cast no shadows by default, solid ones, or partial ones, for example through stochastic transparency in the shadow pass ([5.6](#56-shadow-maps))?
- **Opaque front-to-back order.** Opaque bins need no order for correctness: thanks to the prepass and the "equal" depth test, the lit pass shades each pixel once in any order. Ordering them to save prepass work is an option ([5.5.8.2](#5582-prepass-cost-optimization)).
- **Platforms:** all. Sorting on the CPU works on every target, the ESP32 included. Stochastic transparency needs temporal anti-aliasing, so it runs on GPU backends only.
- **Reload:** nothing to keep. The sort is per-frame data, rebuilt every frame like the light grid ([5.8](#58-hot-reload-and-robustness)).

## 7.2 Global illumination

The design lights surfaces only directly, from the lights themselves plus a flat ambient light ([5.5.7](#557-clustered-lighting)). Light that bounces off other surfaces (*indirect light*) is missing, so interiors and areas in shadow look flat.

Discussion openings (only ideas, definitely not all possible topics to consider):

- **ReSTIR GI.** Ray-traced bounce light that reuses good light paths between neighbouring pixels and earlier frames, so about one ray per pixel is enough. It starts from the prepass like the other traced passes ([5.7.2](#572-ray-tracing)) and needs a denoiser and motion vectors. Ray-tracing hardware only.
- **Probe-based GI (DDGI).** A 3D grid of probes, each storing the light arriving from every direction. A few rays per probe per frame update them, blended with earlier frames, and shading reads the nearest probes, so the cost per pixel is low. The updates need ray tracing or a slower software fallback, and probe placement and light leaking through thin walls need care.
- **Surface and radiance caches.** Lighting stored on surfaces or in world space and reused by many pixels and frames, like Lumen's surface cache or the radiance caches of path tracers, including neural ones.
- **Radiance cascades.** Probes at several resolutions, fine near the camera and coarse far away. Path of Exile 2 uses them in screen space.
- **Screen-space GI.** Bounce light from what is already on screen, using the prepass and last frame's colour. It runs on every GPU backend but misses anything off-screen.
- **Fallback per platform:** what GPUs without ray-tracing hardware, browsers and the ESP32 get, for example the flat ambient light plus screen-space ambient occlusion.
- **Reload and warm-up:** GI data is a throwaway GPU cache like everything else ([5.8](#58-hot-reload-and-robustness)), so after a reload or level load the indirect light starts empty and builds up over several frames. Methods that keep their history in screen space, such as ReSTIR GI and screen-space GI, also restart after a camera cut.

## 7.3 Virtualized geometry

Technology like Unreal's Nanite draws very dense geometry by splitting meshes into small clusters of triangles and picking, every frame, only the clusters and detail levels the screen can show. The core design has no level of detail: every visible drawable is drawn with its full mesh ([5.5.4](#554-drawing-bins)).

Discussion openings (only ideas, definitely not all possible topics to consider):

- **Classic level of detail first.** A few simplified meshes per asset, with each drawable picking one by its size on screen ([7.6](#76-classic-level-of-detail)). It may be enough without clusters.
- **Clusters and their hierarchy.** Cooking splits each mesh into clusters of about 128 triangles and builds simplified versions of groups of them, so different parts of one mesh can use different detail levels.
- **Culling and drawing per cluster.** The cluster, not the slot, becomes the unit that is culled and drawn. Slots still own the matrices, but visible lists hold clusters. That is too much work for the CPU, so it needs [GPU culling](#5324-gpu-culling) and [GPU occlusion culling](#5325-gpu-occlusion-culling).
- **Rasterizing tiny triangles.** GPUs handle pixel-sized triangles poorly, so Nanite rasterizes them in a compute shader. In wgpu that needs 64-bit atomics, and mesh shaders are experimental.
- **Shading.** GPUs shade pixels in 2×2 blocks, so forward shading of pixel-sized triangles wastes most of its work. Virtualized geometry usually goes together with a visibility buffer, which changes the forward design ([5.5.2](#552-why-forward-and-not-deferred)).
- **Streaming.** Only the clusters needed at the current detail stay in GPU memory, and the rest are loaded from disk on demand.
- **Shadows and ray tracing.** Shadow maps draw clusters too; Unreal pairs Nanite with virtual shadow maps. The acceleration structure can't hold full detail cheaply, so it is built from a coarser level, and differences between the traced and the drawn geometry can cause wrong self-shadowing. Per-cluster acceleration structures (RTX Mega Geometry) can't be reached through wgpu.
- **What it doesn't cover:** transparent materials. Skinned meshes, vertex-deforming materials and alpha-tested foliage need extra support in the cluster path; without it, they keep the normal path.
- **Platforms:** native GPU backends. Browsers have neither mesh shaders nor 64-bit atomics, and the ESP32 has no GPU. Bevy has an experimental version on wgpu, its "virtual geometry" feature.

## 7.4 Many shadowed lights (stochastic direct lighting)

Clustered lighting shades every light that reaches a pixel ([5.5.7](#557-clustered-lighting)), and every shadowed light costs a shadow-map view ([5.6](#56-shadow-maps)). Both costs grow with the number of lights, so scenes with hundreds of shadowed lights are out of reach. Stochastic direct lighting keeps the cost per pixel about the same however many lights there are. This is direct light only; light bouncing off surfaces belongs to global illumination ([7.2](#72-global-illumination)).

Discussion openings (only ideas, definitely not all possible topics to consider):

- **MegaLights (Unreal).** Each pixel picks a few lights at random, weighted by how much each one likely contributes, and traces a shadow ray only to those. A denoiser then cleans up the noisy result. Every light gets ray-traced soft shadows, area lights included.
- **ReSTIR DI.** The research method behind this family. Each pixel keeps its best light samples and reuses good ones from neighbouring pixels and earlier frames, so a few rays per pixel find the lights that matter among thousands.
- **Where it fits.** It starts from the prepass like the other traced passes ([5.7.2](#572-ray-tracing)) and writes a screen-sized result that the lit pass reads. Does it replace clusters and shadow maps, or only take the lights they can't afford, while the sun keeps its cascades?
- **Picking lights.** Choosing lights by their likely contribution needs a structure over all lights, for example the light grid ([5.5.7](#557-clustered-lighting)) or a tree of lights, rebuilt or updated every frame.
- **Denoising and temporal data.** It needs motion vectors and a denoiser, such as DLSS Ray Reconstruction ([7.11](#711-temporal-anti-aliasing-and-upscaling)), so it builds on phases 6, 7 and 8 ([6.1](#61-phases)).
- **Fallback:** GPUs without ray-tracing hardware, browsers and the ESP32 keep clustered lighting and shadow maps, with fewer shadowed lights.
- **Reload:** its history is screen-space GPU data, so it restarts after a reload or camera cut, like the temporal passes ([7.11](#711-temporal-anti-aliasing-and-upscaling)).

## 7.5 GPU-driven rendering scheduling

The CPU records every draw: one per bin, view and pass, each binding its own material and mesh ([5.5.4](#554-drawing-bins)). [GPU culling](#5324-gpu-culling) lets the GPU decide how many objects each draw covers, but the CPU still records one draw per bin. With thousands of bins, several views (shadow cascades) and two passes per camera view, recording draws becomes a CPU cost of its own. In GPU-driven rendering, the GPU decides what is drawn and the CPU records a small, fixed number of commands.

Discussion openings (only ideas, definitely not all possible topics to consider):

- **Bindless resources.** All textures and material data sit in large arrays that shaders index by number, instead of one bind group per material. Draws no longer need their own bindings, so bins that share a shader can share one draw. Ray tracing needs this too, because a ray can hit any material and must reach its textures. wgpu supports it through binding arrays (`TEXTURE_BINDING_ARRAY`, `SAMPLED_TEXTURE_AND_STORAGE_BUFFER_ARRAY_NON_UNIFORM_INDEXING` and related features), on Vulkan, DirectX 12 and Metal. Does the bin key then shrink to shader, rendering order and `cast_shadows`?
- **One buffer for all meshes.** A draw that covers several meshes needs their vertices and indices in shared buffers, at known offsets, instead of separate buffers bound per bin. That buffer needs its own allocation, growth and compaction as meshes are loaded, unloaded and re-imported.
- **Multi-draw indirect.** One `multi_draw_indexed_indirect` call issues the draws of many bins from a GPU buffer, and with `MULTI_DRAW_INDIRECT_COUNT` the GPU also decides how many draws there are. The CPU then records about one call per shader, view and pass. Each draw must still find its own material and visible-list section, for example through `first_instance` or the `draw_index` shader input (`SHADER_DRAW_INDEX`, on Vulkan, not on DirectX 12 or Metal).
- **Fewer shader switches.** Different shaders still need separate pipelines, so each shader still costs at least one call. Fewer, more general shaders, or shading by material number in a later pass (a visibility buffer, [7.3](#73-virtualized-geometry)), reduce that further.
- **Beyond indirect draws.** Mesh shaders let the GPU generate geometry per cluster ([7.3](#73-virtualized-geometry)), and are experimental in wgpu. Work graphs and Vulkan's device-generated commands let the GPU also switch shaders and launch work by itself; wgpu has neither.
- **Scheduling across views and passes.** Culling all views in one dispatch, and overlapping culling with drawing on a second GPU queue (async compute). wgpu exposes one queue per device, so overlap depends on what the driver does by itself.
- **Debugging and statistics.** The CPU no longer knows what is drawn. Draw counts and per-bin statistics need a read-back from the GPU, delayed by a frame or more ([5.3.2.4](#5324-gpu-culling)).
- **Platforms:** native GPU backends. Browsers have indirect draws, but WebGPU has neither binding arrays nor multi-draw indirect. The ESP32 has no GPU and keeps the CPU path.
- **Reload:** the resource arrays and the shared mesh buffer are GPU data, rebuilt on reload like everything else ([5.8](#58-hot-reload-and-robustness)). Bins are rebuilt too, so the array indices they store are assigned again by the normal "added" code.

## 7.6 Classic level of detail

The design has no level of detail: every visible drawable is drawn with its full mesh, however small it is on screen ([5.5.4](#554-drawing-bins)). A distant tree with 20,000 triangles covering a few pixels costs as much vertex work as a close one, and its tiny triangles waste pixel work too. In the classic workflow, each mesh asset has a few simplified versions (*levels*), and each drawable picks one per view by its size on screen.

Discussion openings (only ideas, definitely not all possible topics to consider):

- **Making the levels.** Generated when the mesh is cooked, by an automatic simplifier such as meshoptimizer's, or authored by hand and imported. Godot 4 generates them on import this way. Each asset sets how many levels it has, how much each one reduces, and at which screen sizes they switch. Re-importing the mesh regenerates them.
- **Choosing a level.** By the drawable's size on screen, the same number the visibility test already computes for its minimum size ([5.3.1](#531-the-visibility-test)), against the asset's thresholds and a global quality bias. The choice is made per view, so shadow views can pick coarser levels than the camera.
- **How it fits bins.** Two ways:
  - the level is part of the bin key, so crossing a threshold is a structural change that moves the drawable to another bin ([5.2.2](#522-bins-and-structural-changes)). Simple, but a moving camera makes many objects change bin every frame,
  - a bin holds all levels of its mesh, and the visibility test writes each visible slot into its bin's section for the chosen level, with one draw per bin and level. The level then stays out of structural changes and is decided per view and frame, like visibility.
- **Popping.** Switching levels makes the object visibly jump. A margin around each threshold (*hysteresis*) stops objects flickering between two levels. A *dithered cross-fade* draws both levels for a few frames, each covering part of the pixels in a pattern that TAA blends smoothly, but it needs per-slot transition state.
- **The prepass and the "equal" test.** The prepass and the lit pass must draw the same level of a slot, or the lit pass's "equal" depth test fails ([5.5.6](#556-prepass-depth-and-surface-data)). Both read the same visible lists, so this holds when the level is chosen once per view. A dithered cross-fade must dither the same way in both passes.
- **Shadows and ray tracing.** A shadow drawn from a coarser level than the camera's can shadow the surface wrongly. The acceleration structure either uses one fixed level for every instance, or the level each instance shows, which needs an acceleration structure per level and updates whenever levels change ([5.7.2](#572-ray-tracing)).
- **Fewer draws, not only fewer triangles.** Far away, *impostors* (flat images of the object facing the camera) replace whole meshes, and *hierarchical LOD* merges groups of distant objects into one combined mesh, as in Unreal's HLOD. Both need an offline build step per area of the level.
- **Memory.** All levels stay in GPU memory, or the detailed ones are loaded only when objects come near. Simplified levels can reuse the full mesh's vertices with a smaller index list each, which saves memory.
- **Relation to virtualized geometry.** Classic levels may be enough on their own, or be a first step towards clusters ([7.3](#73-virtualized-geometry)).
- **Platforms:** all. It matters most on the ESP32, where the software renderer transforms every vertex on the CPU and a small panel makes most objects small.
- **Reload:** the levels are part of the cooked mesh asset and reload with it. Chosen levels are either per-frame data, or stored in the bins if the level is part of the bin key.

## 7.7 Skinning and animation

The core design moves every mesh rigidly: one matrix per slot places the whole mesh. Animated meshes change shape every frame: skinned meshes (characters bent by a skeleton of bones), meshes with morph targets (faces blending between sculpted shapes) and vertex-animated meshes (cloth, swaying foliage, materials that move vertices). An animation system decides the pose each frame, and the renderer turns it into posed vertices. That touches slots, bounds, the prepass, motion vectors, shadows and ray tracing.

Discussion openings (only ideas, definitely not all possible topics to consider):

- **Where poses come from.** An animation system plays and blends clips for each animated drawable every frame and produces its bone matrices. It runs as an ECS system on the CPU, or in a compute pass on the GPU. The renderer needs only the final bone matrices.
- **Bones in the ECS.** Transforms have no parent-child hierarchy ([section 1](#1-pill-in-a-few-words)). Bones are either entities with their own transforms, which needs a hierarchy, or an array of bone matrices inside a skeleton component. Attaching an object to a bone, such as a sword to a hand, needs one of the two.
- **Morph targets.** Per-vertex offsets blended by weights that change every frame. They need the weights per drawable and the offsets per mesh, and fit the same compute pass as skinning.
- **Where skinning runs.** Either in the vertex shader of every pass that draws the mesh (the prepass, the lit pass and every shadow view), or once per frame in a compute pass that writes the posed vertices into a buffer all passes read. The compute pass skins each vertex once instead of once per pass, and also feeds ray tracing.
- **Bone data.** Each skinned drawable needs its bone matrices on the GPU every frame, in its own range of a bone buffer uploaded like the dynamic part. How are those ranges allocated, and how does a slot find its range?
- **Bins.** Skinned drawables share a mesh but not a pose. Instancing still works if each instance finds its bones through its slot; otherwise they are drawn one by one.
- **Bounds.** The mesh's cooked box doesn't enclose a posed mesh. Bounds come from the bones, for example a box around each bone enclosing the posed skeleton, or from a fixed, enlarged box per asset.
- **Motion vectors.** They need each vertex's previous position, not only the previous matrix: last frame's bone matrices kept next to the current ones, or last frame's posed vertex buffer.
- **The "equal" test.** The prepass and the lit pass must pose each vertex bit for bit the same way ([5.5.6](#556-prepass-depth-and-surface-data)). Compute skinning gets this for free, because both passes read the same posed vertices.
- **Ray tracing.** The acceleration structure needs the posed geometry, so each skinned drawable gets its own geometry in it, rebuilt or refitted every frame ([7.8](#78-maintaining-the-acceleration-structure)).
- **Static and dynamic.** A character that stands still keeps its transform but changes its pose every frame. Classification follows the transform ([5.2.5](#525-classifying-static-and-dynamic)), so pose changes are tracked separately.
- **Cost with distance.** Distant characters can update their pose less often, or use fewer bones, which ties into level of detail ([7.6](#76-classic-level-of-detail)).
- **Crowds.** Many characters playing the same animations can bake them into textures (*vertex animation textures*) that the vertex shader plays per instance. That keeps instancing and needs no bones on the CPU.
- **Platforms:** all. On the ESP32, skinning runs on the CPU for every vertex, which makes it expensive there.
- **Reload:** bone buffers and posed vertex buffers are GPU data, rebuilt on reload like everything else ([5.8](#58-hot-reload-and-robustness)). The animation state itself lives in the ECS, outside the renderer.

## 7.8 Maintaining the acceleration structure

Ray tracing reads an acceleration structure built from every slot ([5.7.2](#572-ray-tracing)). It has two levels: a *bottom level* per mesh, holding its triangles, and one *top level* with an *instance* per slot, each holding the slot's matrix and a reference to its mesh's bottom level. Rebuilding the top level from scratch every frame is the simplest way to keep it current, but its cost grows with every slot in the scene, even when only the 200 cars moved. The static and dynamic parts ([5.1](#51-scene-data)) suggest cheaper ways.

Discussion openings (only ideas, definitely not all possible topics to consider):

- **Full rebuild every frame.** The baseline. The tree is always the best one for tracing and needs no bookkeeping, but its GPU cost grows with the number of slots, not with the number that moved.
- **Instance records follow the slot layout.** The top level reads one *instance record* per slot: its matrix, its bottom level, a mask and a material index. Laid out by slot, the static part's records change only with structural changes, like the instance buffer ([5.4.1](#541-what-is-uploaded-each-frame)), and only the dynamic part's records are rewritten every frame. A compute shader can also write the records from the instance buffer, so the CPU never writes them.
- **Two top levels.** A static top level, rebuilt only when the static part changes, and a small dynamic one rebuilt every frame. Each ray then traces both and keeps the nearer hit, so it costs about two traversals instead of one.
- **Updating instead of rebuilding.** Vulkan and DirectX 12 can update a top level in place when only matrices changed, if it was built with updates allowed. That is cheaper than a build, but the tree gets worse as objects move away from where they were at the build, and adding or removing instances still needs a rebuild. So it is rebuilt every few frames, or whenever a structural change happens.
- **Partitioned top level.** NVIDIA's partitioned acceleration structures (part of RTX Mega Geometry, the Vulkan extension `VK_NV_partitioned_acceleration_structure`) split one top level into partitions that are rebuilt separately. That maps straight onto the static and dynamic parts: static partitions stay untouched and only the dynamic one is rebuilt. NVIDIA only.
- **Instance masks for shadows.** Each instance carries an 8-bit mask that rays filter on. Shadow rays skip instances whose drawable has `cast_shadows` off, so ray-traced shadows follow the same flag as shadow maps ([5.6.3](#563-casters-and-bins)).
- **Bottom levels.** One per mesh, built when the mesh appears or is re-imported, and compacted afterwards to save memory. Skinned meshes need one per drawable, refitted every frame ([7.7](#77-skinning-and-animation)), and level-of-detail meshes one per level ([7.6](#76-classic-level-of-detail)).
- **Frames in flight.** The GPU may still trace last frame's top level while this frame's is built, so top levels are kept in a ring, one per frame in flight. An in-place update or a partitioned rebuild has to respect that ring too.
- **What goes in.** Every slot, off-screen ones included, because rays reach behind the camera ([5.3.1](#531-the-visibility-test)). Very large worlds can leave out distant objects, or use coarser levels for them.
- **Platforms:** native GPU backends, on GPUs with ray-tracing hardware, through each backend's layer ([5.7.2](#572-ray-tracing)).
- **Reload:** both levels are GPU data, rebuilt on reload like everything else ([5.8](#58-hot-reload-and-robustness)). Rebuilding every bottom level makes the first frame after a reload slower.

## 7.9 Virtual textures and runtime virtual textures

The core design binds each material's textures whole, with all their detail levels (*mip levels*) in GPU memory. Texture memory then grows with the content, not with what the screen shows, which limits large worlds with many unique textures. *Virtual texturing* splits textures into small tiles and keeps in memory only the tiles that recent frames needed. *Runtime virtual texturing* uses the same machinery for textures the GPU draws itself, such as a terrain blended with its roads and decals.

Discussion openings (only ideas, definitely not all possible topics to consider):

- **Streaming virtual textures.** Each texture is cut into tiles of, for example, 128 × 128 texels at every mip level. The tiles in use sit in one large *physical cache* texture, and a *page table* maps each texture's tiles to their place in the cache. Memory then follows the screen, not the content. id Software's MegaTexture (Rage) and Unreal's Streaming Virtual Texturing work this way.
- **Feedback.** The renderer has to learn which tiles the frame needs. A pass writes, per pixel, the tile and mip level it samples into a small buffer (for example at 1/16 of the screen size), which the CPU reads back a frame or more later and turns into load requests. The prepass already samples each material's textures, so it is a natural place to write it ([5.5.6](#556-prepass-depth-and-surface-data)). If a material's textures share one tile layout, one request per pixel covers all of them.
- **Missing tiles.** A tile arrives a few frames after it is first needed. Until then the shader falls back to the nearest coarser mip in the cache, so detail sharpens after a camera cut. The coarsest mips of every texture stay in the cache permanently.
- **Sampling cost and filtering.** Every sample needs two dependent lookups, first the page table and then the cache. Tiles need a border of extra texels so that bilinear and anisotropic filtering don't read a neighbouring tile, and blending between two mips may need two page-table lookups. wgpu has no hardware sparse textures (Vulkan sparse residency, DirectX 12 reserved resources), so the indirection is done in the shader.
- **Bins and bindless.** When all materials read one physical cache through one page table, materials no longer need their own texture bindings. That ties into bindless resources and bins that share a draw ([7.5](#75-gpu-driven-rendering-scheduling)).
- **Asset pipeline.** Cooking cuts textures into compressed tiles with their borders and stores them in a layout that can be streamed from disk. Re-importing a texture regenerates its tiles and invalidates them in the cache. Streaming loads tiles in the background, like the clusters of virtualized geometry ([7.3](#73-virtualized-geometry)).
- **Runtime virtual textures.** Tiles are not loaded from disk but drawn by the GPU when requested. For example, a terrain's material layers, roads and decals are blended once into a virtual texture laid over the terrain from above, and the terrain shader then reads one texture instead of blending every layer per pixel. Objects standing on the terrain can read it too, to blend into the ground. Unreal's Runtime Virtual Texturing works this way, and Far Cry 4 used a similar adaptive virtual texture for its terrain.
- **Keeping drawn tiles valid.** A drawn tile stays valid until something in its area changes, such as a decal added or the terrain painted. Only static drawables draw into it, and a change in the static part invalidates the tiles it overlaps, like caching static shadow casters ([5.6.5.1](#5651-caching-static-shadow-casters)). Moving objects can't be part of it.
- **Shadows and ray tracing.** Shadow passes of alpha-tested materials sample textures too. Rays hit surfaces off screen whose tiles no pixel requested, so traced reflections see coarse mips unless they also write feedback ([5.7.2](#572-ray-tracing)).
- **When it pays.** Large worlds with many unique textures, and terrain. Scenes whose textures fit in memory gain nothing and still pay the extra lookup.
- **Platforms:** all GPU backends. It needs only ordinary textures, shaders and a read-back; in browsers, tiles are fetched over the network instead of read from disk. The ESP32 has neither the memory nor the texture counts to gain from it.
- **Reload:** the physical cache, the page table and the feedback buffer are GPU data, rebuilt on reload like everything else ([5.8](#58-hot-reload-and-robustness)). Every tile is requested again, so textures start coarse and sharpen over a few frames, and runtime virtual texture tiles are drawn again.

## 7.10 Virtual shadow maps

The core design gives each shadowed light a rectangle in one atlas, and the sun a few cascades ([5.6](#56-shadow-maps)). Each map has a fixed resolution, so detail near the camera is limited, and the cascades are redrawn every frame. *Virtual shadow maps* give each light one very large virtual shadow map, for example 16,384 × 16,384 texels, cut into pages. Only the pages that visible pixels need are drawn, and drawn pages are cached until something in them changes. Unreal 5 draws all its shadows this way.

Discussion openings (only ideas, definitely not all possible topics to consider):

- **Pages and the page table.** Pages are, for example, 128 × 128 texels. Drawn pages sit in one physical pool texture, and a page table maps each virtual page to its place in the pool. This is the same machinery as virtual textures ([7.9](#79-virtual-textures-and-runtime-virtual-textures)), so the two can share code.
- **Marking the needed pages.** After the prepass, a pass projects every visible pixel into each light's virtual map and marks the page it falls on, at the resolution it needs, finer near the camera. Only marked pages are drawn. Unlike texture feedback, this runs on the GPU within the frame, so no page arrives late.
- **Clipmaps for the sun.** The directional light uses a set of virtual maps centred on the camera, each covering twice the area of the previous one, instead of cascades fitted to the camera's view. Moving the camera scrolls them in whole pages, so drawn pages stay valid.
- **Caching.** A drawn page stays valid until something in it changes: the light moves, a static drawable in the page's area changes, or a dynamic drawable moves through it. The static and dynamic parts ([5.1](#51-scene-data)) give this split for free, as in [caching static shadow casters](#5651-caching-static-shadow-casters): static content is drawn once, and only pages that moving objects touch are redrawn.
- **Drawing pages.** Each page needs the objects that overlap it, so culling and drawing per page mean many small views every frame. That needs [GPU culling](#5324-gpu-culling) and GPU-driven drawing ([7.5](#75-gpu-driven-rendering-scheduling)). Unreal pairs virtual shadow maps with Nanite, whose clusters make drawing into many pages cheap ([7.3](#73-virtualized-geometry)).
- **Sampling and filtering.** Every lookup goes through the page table first. Filtering across page borders and soft shadows need care, and a page missing at the needed resolution falls back to a coarser one.
- **Memory.** The pool has a fixed size. When it is full, the least recently used pages are dropped first. A camera cut can mark more pages than one frame can draw.
- **Relation to the options.** Resolution by importance, lower update rates and caching ([5.6.5](#565-possible-improvements)) each give part of the benefit with far less machinery, so they are measured first.
- **Platforms:** native GPU backends in practice. Drawing many pages needs multi-draw indirect, which WebGPU lacks ([7.5](#75-gpu-driven-rendering-scheduling)). The ESP32 has neither the memory nor the GPU for it.
- **Reload:** the page pool and the page tables are GPU data, dropped on reload like everything else ([5.8](#58-hot-reload-and-robustness)). The first frame after a reload draws every needed page, which makes it slower.

## 7.11 Temporal anti-aliasing and upscaling

The core design already produces what temporal passes read: the prepass writes motion vectors, and the camera is jittered by a fraction of a pixel every frame ([5.5.6](#556-prepass-depth-and-surface-data)). *Temporal anti-aliasing* (TAA) blends each frame with earlier ones to smooth edges. *Temporal upscalers*, such as NVIDIA's DLSS and AMD's FSR, render at a lower resolution and build the full-resolution image from earlier frames, which makes every pass before them cheaper. They are layers on top of the core design, and which of them run on which GPUs is still open.

Discussion openings (only ideas, definitely not all possible topics to consider):

- **How they work.** The pass keeps a *history* image of earlier frames, moves it along the motion vectors to line it up with the current frame, and blends the two. Because of the jitter, each frame samples different points inside each pixel, so the history gathers detail over several frames. TAA does this at the display resolution; upscalers build the full-resolution image from a lower-resolution render.
- **Where in the frame.** The pass runs after transparent objects and before post-processing (step 7 of the [pass order](#553-pass-order-per-camera-view)). With an upscaler, every pass before it runs at the lower render resolution, traced passes included ([5.7.2](#572-ray-tracing)), and bloom, tone mapping and the like run at the display resolution on the upscaled image.
- **Inputs.** All of them read data the frame already produces:
  - TAA and motion blur: colour, depth and motion vectors.
  - DLSS Super Resolution: the same, plus the frame's jitter.
  - DLSS Ray Reconstruction: the same, plus normal, roughness, diffuse albedo and specular albedo; optionally reflection motion vectors and hit distances.
  - FSR: colour, depth, motion vectors and a reactive mask, the transparent pass's mask of pixels whose history it should trust less ([5.5.6](#556-prepass-depth-and-surface-data)).
- **TAA as the baseline.** It runs on every GPU backend, browsers included, as an ordinary full-screen pass in the render chain.
- **DLSS through `dlss_wgpu`.** wgpu has no built-in DLSS support. The `dlss_wgpu` crate, made for Bevy but usable on its own, wraps DLSS Super Resolution and Ray Reconstruction for wgpu on Vulkan. It targets wgpu 30, the version this renderer uses ([section 1](#1-pill-in-a-few-words)). It needs NVIDIA's DLSS SDK at build time and extra Vulkan extensions when the device is created, requested the same way as the ray-tracing extensions ([5.7.2](#572-ray-tracing)). A shipped game carries NVIDIA's DLSS libraries next to it.
- **Ray Reconstruction as the denoiser.** DLSS Ray Reconstruction upscales and denoises traced effects in one pass, so on NVIDIA GPUs it replaces a separate denoiser ([5.7.2](#572-ray-tracing)). Its albedo inputs (the surface's colour, split into the part that scatters light and the part that reflects it) need the full material, which the prepass doesn't evaluate. The lit pass evaluates it anyway, so it writes the albedo as extra outputs at no extra geometry cost, and only while Ray Reconstruction is on.
- **Upscaling beyond NVIDIA and Vulkan.** `dlss_wgpu` covers Vulkan only, and DLSS runs only on NVIDIA GPUs. Can AMD's open-source FSR 3 be ported, by cooking its shaders the way Pill cooks its own, for other GPUs and browsers? Until then, other GPUs get TAA.
- **Platforms:** TAA on all GPU backends; DLSS on NVIDIA RTX GPUs with Vulkan; FSR on all GPU backends, if it is ported. The ESP32 has no surface data and none of them ([5.9](#59-esp32)).
- **Reload:** the history image is GPU data, discarded on reload like everything else ([5.8](#58-hot-reload-and-robustness)). The first frame after a reload, a camera cut or a full rendering data rebuild starts with an empty history ([5.5.6](#556-prepass-depth-and-surface-data)).

## 7.12 Smaller open questions

Narrower questions, each tied to one part of the design.

- **Invariant marker.** Does the HLSL-to-WGSL translation keep the invariant marker on the position output? The lit pass's "equal" depth test depends on it ([5.5.6](#556-prepass-depth-and-surface-data)).
- **The value of K.** How many still frames does a drawable wait before it is promoted to the static part ([5.2.5](#525-classifying-static-and-dynamic))?
- **Marking teleports.** How does game code tell the renderer that a transform jumped rather than moved ([5.5.6](#556-prepass-depth-and-surface-data))? For example, a marker component next to the transform, or a "teleported at" stamp on the transform that the renderer compares with its last update.
- **Custom materials in the prepass.** What does the prepass draw for a material whose shader has no prepass entry point ([5.5.6](#556-prepass-depth-and-surface-data))? For example, a generic entry point that writes the mesh's own normal and the material's roughness value.
- **Normal precision.** Are two 10-bit channels precise enough for sharp reflections on smooth surfaces, or does the normal need a wider format ([5.5.6](#556-prepass-depth-and-surface-data))?
- **Denoising without NVIDIA.** Soft traced shadows and glossy reflections need a denoiser, and DLSS Ray Reconstruction covers only NVIDIA GPUs. Do other GPUs get a denoiser of Pill's own, or keep one ray per pixel and sharp results ([5.7.2](#572-ray-tracing))?
- **Unnecessary transform writes.** Which systems take write access to transforms without changing them? They keep drawables in the dynamic part for no reason ([5.2.5](#525-classifying-static-and-dynamic)).
- **Component layout.** `MeshRendererComponent` carries `hidden` and `cast_shadows` next to its mesh and material. Scene files and C# game code share its layout ([section 1](#1-pill-in-a-few-words)), so all of them must agree on these fields and their defaults ([5.6.3](#563-casters-and-bins)).
- **Depth clamping on every target.** Is `DEPTH_CLIP_CONTROL`, which shadow pancaking needs, available on every GPU backend, browsers included ([5.6.2](#562-cascades-for-directional-lights))?

---

# Appendix 1: Evidence from other engines

The full research is in [Persistent render data in other engines](persistent_render_data_approaches_research.md). It opens with a [summary](persistent_render_data_approaches_research.md#summary), walks [the four major engines](persistent_render_data_approaches_research.md#the-four-major-engines) and the shipping engines beyond them, lines them up in [comparison tables](persistent_render_data_approaches_research.md#how-the-engines-line-up), and collects the reusable ideas under [techniques beyond the four](persistent_render_data_approaches_research.md#techniques-beyond-the-four). Raw per-engine notes are in [research_notes](renderer_world_sync/research_notes/Render%20extraction%20in%20other%20engines/). Evidence for each option is listed with the option itself. For the committed design:

- **Testing visibility one object at a time** ([5.3](#53-visibility)): [Godot's main camera test](persistent_render_data_approaches_research.md#godot-keeps-a-server-side-instance-per-handle-but-rewrites-visible-instance-data-every-frame) works the same way, running on several threads above 1,000 objects.
- **Draws reading matrices through a list of slot numbers** ([5.3](#53-visibility)): [Unity's BatchRendererGroup](persistent_render_data_approaches_research.md#unity-replaced-per-camera-rebuilds-with-a-change-journal-and-chunk-mirrors), [Assassin's Creed Unity's offset stream](persistent_render_data_approaches_research.md#1-gpu-driven-pipelines-the-scene-stays-resident-and-the-cpu-streams-only-what-changed) and [Bevy's per-bin instance indices](persistent_render_data_approaches_research.md#bevy-spent-five-releases-turning-a-snapshot-into-ochanges-extraction) use the same model.
- **Hidden objects leaving the visibility data** ([5.2](#52-keeping-in-sync-with-the-ecs)): [Godot takes hidden instances out of its culling arrays](persistent_render_data_approaches_research.md#godot-keeps-a-server-side-instance-per-handle-but-rewrites-visible-instance-data-every-frame).
- **Sweeping objects along the light to find shadow casters** ([5.6](#56-shadow-maps)): [Unreal](persistent_render_data_approaches_research.md#unreal-patches-a-persistent-gpu-scene-and-caches-draw-commands-per-primitive) and [Unity](persistent_render_data_approaches_research.md#unity-replaced-per-camera-rebuilds-with-a-change-journal-and-chunk-mirrors) both find shadow casters this way.
- **Detecting removals by comparing entity lists, and rebuilding through the normal "added" code** ([5.2](#52-keeping-in-sync-with-the-ecs), [5.8](#58-hot-reload-and-robustness)): see [Removals can be found by diffing archetype entity columns](persistent_render_data_approaches_research.md#removals-can-be-found-by-diffing-archetype-entity-columns) and [Hot reload stays safe if resync is the everyday path](persistent_render_data_approaches_research.md#hot-reload-stays-safe-if-resync-is-the-everyday-path).
- **A forward prepass that writes normals and roughness** ([5.5.6](#556-prepass-depth-and-surface-data)): Unity's HDRP always runs a depth prepass for forward materials. It writes depth and a normal buffer that holds normals and roughness together, which screen-space reflections and other effects read ([HDRP: Forward and Deferred rendering](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@14.0/manual/Forward-And-Deferred-Rendering.html), [HDRP custom pass injection points](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@10.7/manual/Custom-Pass-Injection-Points.html)). Bevy's prepass can write normals and motion vectors on request.
- **DLSS inputs** ([7.11](#711-temporal-anti-aliasing-and-upscaling)): DLSS Ray Reconstruction takes colour, depth, motion vectors, diffuse and specular albedo, normals and roughness; reflection motion vectors and hit distances are optional ([NVIDIA RTXPT sample](https://github.com/NVIDIA-RTX/RTXPT/blob/main/Docs/intro-sample.md)). Bevy integrates DLSS through [`dlss_wgpu`](https://github.com/bevyengine/dlss_wgpu), on Vulkan only ([Bevy PR #19864](https://github.com/bevyengine/bevy/pull/19864)).

---

# Appendix 2: Rendering trends

Where real-time rendering is heading, as of 2026.

1. **Neural rendering: machine learning inside the frame.**
   - **Upscaling, frame generation and denoising.** These are now standard: DLSS 4 and 4.5 (including generating several frames per rendered one), AMD's ML-based FSR 4 and FSR Next, and ML denoisers (DLSS Ray Reconstruction, AMD's "ray regeneration").
   - **Inside shaders.** Small neural networks now run within shading code. Examples are neural texture compression, neural radiance caching and neural materials.
   - **API support.** Shader Model 6.9, released by Microsoft at GDC 2026, includes Cooperative Vectors, and DX Linear Algebra (hardware matrix math from HLSL) is announced. NVIDIA expects future performance gains to come mostly from neural rendering rather than raw transistor growth.
2. **Path tracing and ray tracing as the baseline.**
   - Games now ship that require ray-tracing hardware (Indiana Jones and the Great Circle, Doom: The Dark Ages).
   - Full path-tracing modes exist (Cyberpunk 2077 Overdrive, Alan Wake 2).
   - The techniques behind this are stochastic lighting (ReSTIR, MegaLights) and radiance caches. A SIGGRAPH 2026 Advances talk presents a custom radiance cache that speeds path tracing up dramatically.
   - DXR 1.2 brings shader execution reordering (regrouping rays so similar work runs together) and opacity micromaps (alpha-tested surfaces without running a shader), and DXR 2.0 is announced for later in 2026.
3. **Virtualized, dense geometry, rasterized and ray-traced.**
   - Nanite now covers foliage and skinned meshes.
   - NVIDIA's RTX Mega Geometry adds acceleration structures per cluster and a "partitioned" top-level acceleration structure (TLAS), so only the changed parts are rebuilt. AMD has a Dense Geometry Format aimed at the same problem.
4. **GPU-driven pipelines.**
   - The GPU culls, sorts and issues its own draws: indirect draws, mesh shaders, Vulkan's device-generated commands.
   - **Work graphs.** D3D12 lets shaders launch other shaders without the CPU. The next Xbox ("Project Helix") lists GPU-directed work-graph execution as a headline feature for removing CPU bottlenecks.
5. **Temporal and stochastic everything.**
   - Engines compute fewer samples per frame and rebuild the image over time. Examples:
     - stochastic lighting,
     - stochastic texture filtering (one random texel instead of a bilinear blend),
     - stochastic transparency,
     - rendering below native resolution and upscaling.
6. **Gaussian splatting and captured content.**
   - 3D Gaussian splats render photographed real scenes in real time. They are used for capture, VR and AR, and increasingly appear as engine plugins and in web viewers.
   - Splats can also be ray-traced, animated, and mixed with meshes.
7. **Render graphs everywhere.**
   - The frame is described as a graph of passes, and each pass declares the textures and buffers it reads and writes. From that, the engine works out the pass order, the barriers between passes, which resources can share memory, and what can run on async compute.
   - Unreal (the Render Dependency Graph) and Frostbite (FrameGraph) are built this way, and Unity 6 uses the render graph by default in URP.
8. **HDR output and newer tone mappers.**
   - HDR displays are now common on PCs, consoles and phones, so engines produce an HDR signal (HDR10, or scRGB on Windows) next to the SDR one.
   - Newer tone mappers replace the older curves: ACES 2.0, AgX (Blender's default since 4.0) and Khronos PBR Neutral, which keeps material colours close to their authored values.

# Appendix 3: List of ventor-made technologies

## Upscaling and frame generation

These are the technologies most closely related to DLSS.

| NVIDIA                              | AMD                            | What it does                                                              |
| ----------------------------------- | ------------------------------ | ------------------------------------------------------------------------- |
| **DLSS Super Resolution**           | **FSR Upscaling**              | Renders at a lower resolution and reconstructs a higher-resolution image. |
| DLSS Frame Generation               | FSR Frame Generation           | Generates intermediate frames to increase FPS.                            |
| DLSS Multi Frame Generation         | -                              | Generates multiple additional frames per rendered frame.                  |
| DLSS Dynamic Multi Frame Generation | -                              | Dynamically adjusts the frame generation multiplier.                      |
| NVIDIA Smooth Motion                | AMD Fluid Motion Frames (AFMF) | Driver-level frame generation without native game integration.            |
| NVIDIA Image Scaling (NIS)          | Radeon Super Resolution (RSR)  | Driver-level spatial upscaling.                                           |
| DLAA                                | FSR Native AA                  | Improves anti-aliasing at native resolution.                              |

## Ray tracing and advanced lighting

| NVIDIA                           | AMD                  | What it does                                                    |
| -------------------------------- | -------------------- | --------------------------------------------------------------- |
| Hardware Ray Tracing             | Hardware Ray Tracing | Simulates realistic light, reflections and shadows.             |
| Path Tracing                     | Path Tracing         | Simulates more comprehensive light transport.                   |
| DLSS Ray Reconstruction          | FSR Ray Regeneration | Uses AI to reconstruct cleaner ray-traced imagery.              |
| RTX Neural Radiance Cache        | FSR Radiance Caching | Predicts indirect lighting to accelerate rendering.             |
| RTX Dynamic Illumination (RTXDI) | -                    | Enables efficient lighting from large numbers of light sources. |
| RTX Global Illumination (RTXGI)  | -                    | Simulates indirect and bounced lighting.                        |
| NVIDIA Real-Time Denoisers (NRD) | FidelityFX Denoiser  | Removes noise from ray-traced effects.                          |

## Latency and performance optimization

| NVIDIA                            | AMD                         | What it does                                              |
| --------------------------------- | --------------------------- | --------------------------------------------------------- |
| NVIDIA Reflex                     | Radeon Anti-Lag             | Reduces input latency.                                    |
| NVIDIA Reflex 2                   | Radeon Anti-Lag 2*          | More advanced latency-reduction techniques.               |
| Variable Rate Shading (VRS)       | FidelityFX Variable Shading | Reduces shading workload in less important image regions. |
| Shader Execution Reordering (SER) | -                           | Improves efficiency of ray-tracing workloads.             |
| -                                 | Radeon Boost                | Dynamically reduces rendering resolution during movement. |
| -                                 | Radeon Chill                | Dynamically regulates FPS to reduce power consumption.    |

## Neural rendering and advanced geometry

| Technology                           | Company | Purpose                                              |
| ------------------------------------ | ------- | ---------------------------------------------------- |
| DLSS 5 Neural Rendering              | NVIDIA  | AI-enhanced lighting, materials and visual realism.  |
| RTX Neural Shaders                   | NVIDIA  | Integrates neural networks into graphics shaders.    |
| RTX Neural Texture Compression (NTC) | NVIDIA  | Reduces texture VRAM consumption using AI.           |
| RTX Neural Materials                 | NVIDIA  | Accelerates rendering of complex materials.          |
| RTX Mega Geometry                    | NVIDIA  | Accelerates ray tracing of highly detailed geometry. |
| RTX Neural Faces                     | NVIDIA  | Improves the realism of rendered faces.              |
| RTX Skin                             | NVIDIA  | Improves realistic skin rendering.                   |
| RTX Texture Filtering                | NVIDIA  | Improves texture sampling and filtering.             |

## Additional image enhancement technologies

| Technology                    | Company | Purpose                                   |
| ----------------------------- | ------- | ----------------------------------------- |
| FidelityFX CAS                | AMD     | Contrast-adaptive image sharpening.       |
| Radeon Image Sharpening (RIS) | AMD     | Driver-level image sharpening.            |
| FidelityFX CACAO              | AMD     | Ambient occlusion and contact shading.    |
| FidelityFX SSSR               | AMD     | Screen-space reflections.                 |
| FidelityFX SPD                | AMD     | Efficient texture downsampling.           |
| FidelityFX LPM                | AMD     | HDR tone and gamut mapping.               |
| RTX HDR                       | NVIDIA  | Converts SDR game imagery into HDR.       |
| RTX Digital Vibrance          | NVIDIA  | Enhances color visibility and saturation. |

## DLSS vs. FSR generations

| Generation       | Main innovation                                                       |
| ---------------- | --------------------------------------------------------------------- |
| NVIDIA DLSS 1    | AI-based upscaling                                                    |
| NVIDIA DLSS 2    | Temporal AI upscaling                                                 |
| NVIDIA DLSS 3    | Frame generation                                                      |
| NVIDIA DLSS 3.5  | Ray reconstruction                                                    |
| NVIDIA DLSS 4    | Multi-frame generation and transformer models                         |
| NVIDIA DLSS 4.5  | Dynamic multi-frame generation and improved AI models                 |
| NVIDIA DLSS 5    | 3D-guided neural rendering                                            |
| AMD FSR 1        | Spatial upscaling                                                     |
| AMD FSR 2        | Temporal upscaling                                                    |
| AMD FSR 3        | Frame generation                                                      |
| AMD FSR 3.1      | Improved upscaling and independent frame generation                   |
| AMD FSR 4        | Machine-learning-based upscaling                                      |
| AMD FSR Redstone | AI upscaling, frame generation, ray regeneration and radiance caching |


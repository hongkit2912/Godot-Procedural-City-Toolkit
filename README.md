# Infinite Procedural City Simulator — Godot Migration

**Target engine:** Godot 4.8 stable, Compatibility renderer (OpenGL 3.3).  
**Target hardware:** Intel Core i5-10210U, 16 GB RAM, Intel integrated graphics.  
**Default profile:** Low at 1280 × 720; Medium and High are available in-game.

This is the first Godot migration slice built from the uploaded Ursina project. The Godot engine launch has not been verified in this build environment, so treat it as an implementation handoff until the included smoke test passes on your Windows install. The original source is preserved in `legacy_ursina/`; the Godot project is this folder's `project.godot`.

## Run

1. Install the standard (non-.NET) Godot 4.8 Windows x86_64 editor from the official Godot download page.
2. Extract this folder.
3. Open `project.godot` in Godot 4.8.
4. Press **F6/F5** (or the Run Project button).

No third-party runtime assets or Python packages are needed for the Godot slice. Procedural shaders and MultiMesh geometry provide the visuals.

## Controls

| Input | Action |
|---|---|
| Mouse | Look around while cursor is captured |
| WASD | Move horizontally |
| Q / E | Move down / up |
| Shift | Fast movement |
| Ctrl | Slow movement |
| Esc | Release the cursor |
| Left click | Capture the cursor again |
| F1 | Toggle performance overlay and controls |
| F2 | Cycle Low / Medium / High |
| F3 | Toggle adaptive quality |
| F5 | Save world/player state |
| F9 | Load save for the current seed |

## Implemented in this migration slice

- Deterministic seeded district sampling with Godot `FastNoiseLite`.
- 200 m chunk grid, bounded streaming queue, unload/reload and stable road-node identity.
- Road/sidewalk surfaces without duplicated chunk-edge strips, lane markings, streetlight proxies and non-overlapping 2×2 building-block placement.
- Three district-specific shader facade materials with per-building procedural variation, inset window frames, mullions, floor bands, night-lit interiors and shader-only rooftop panel detail.
- Building, road, sidewalk, marking, streetlight and vehicle rendering via `MultiMesh` batches.
- Road topology stored independently from rendered road meshes.
- Stable integer road-node IDs, cardinal connectivity, active chunk ownership and built-in `AStar3D` routes.
- Six-phase traffic signal cycle (10 s green, 2 s yellow, 1 s all-red for each axis).
- Lane-following vehicle state, signal stopping, basic same-lane following and bounded vehicle population.
- Free-fly exploration camera, day/night lighting, basic weather state/fog, weather-driven wet asphalt, save/load, performance overlay and hysteretic graphics presets.
- Optional C++ GDExtension source for building-footprint placement, with automatic extension loading and a deterministic GDScript fallback.

## Not yet ported / next engineering work

This is a playable foundation, not the completed simulator. The following systems from the Ursina project still need a full Godot implementation: pedestrian routing/crosswalk simulation, building interiors and elevators, detailed vehicle collision footprints, full weather particle effects, traffic turn reservations, high-detail LOD variants, and richer city assets. Current chunk data/render assembly is budgeted over frames but is **not yet generated on worker threads**. Save/load currently covers the player, seed, weather/time and graphics profile; it does not yet serialize individual traffic agents.

The first iteration deliberately uses Godot's built-in `AStar3D` and rendering APIs instead of duplicating engine functionality in C++. The C++ extension only moves a CPU-heavy procedural layout loop native; it is optional until compiled.

## Validation

- The preserved Ursina project passed **33/33** of its existing headless `unittest` tests in the development environment.
- `python tools/validate_project.py` checks the Godot project's local resource paths and structure.
- `godot --headless --path . --script res://tests/smoke_test.gd` runs the Godot logic smoke test after Godot 4.8 is installed, including a test that builds a chunk and checks per-building MultiMesh shader data.

The current build container did not have Godot installed and could not download the engine, so this Godot slice has **not** been launched, parsed by Godot, or benchmarked here. Do not treat the FPS target as measured or guaranteed.

## Native extension

See `native/README.md`. The project remains playable without it. Do not copy a library built for a different Godot API version, architecture, compiler runtime, or float-precision configuration.

### Camera movement

W moves toward the camera's view direction, S moves backward, A strafes left, and D strafes right. Horizontal movement is derived from the camera's actual orientation so it stays aligned after mouse-look turns. Q/E remain vertical movement controls.

## Graphics upgrade — per-building facade variation

Building instances now receive deterministic custom data through `MultiMesh.set_instance_custom_data()`. The shared facade shader uses that data to vary window bay count, floor count, glass tint and facade brightness for each building. It also draws inset panes, mullions, slab bands and roof panel seams in the shader. The asphalt material responds gradually to rain and thunderstorms by darkening and becoming smoother. These effects use the existing shared materials and batched geometry; no per-building nodes, meshes, materials, lights or extra building draw calls are added. The new shaders have not yet been compiled by a local Godot 4.8 executable in this development environment; the updated headless smoke test loads the resources and validates the building MultiMesh setup when run on the Windows machine.

## Revision D graphics and simulation checkpoint

The latest checkpoint is described in `DEVELOPMENT_PROGRESS.md`, `BUG_TRACKER.md`, `NEXT_STEPS.md` and `docs/DEVELOPMENT_REPORT_2026-12-15.md`.

Revision D fixes two shader-stage/control-flow defects: MultiMesh `INSTANCE_CUSTOM` is captured in `vertex()` and passed through a `flat varying`, and the fragment processor no longer contains early `return` statements. The shader adds shader-only facade styles, entrance cues, roof seams and distance-based detail reduction. Roads now include raised curb strips and zebra-crossing stripes in instanced batches. The environment has subtle distance haze. Traffic visuals now use shared MultiMesh batches for body, cabin and four low-poly wheels.

To update an existing project, follow `INSTALL_UPDATE_D.txt`. Confirm the first line of `res://shaders/building_facade.gdshader` contains `CITY_FACADE_SHADER_REVISION: 2026-12-15-D` before judging the result.

Validation after this checkpoint: static project validation passed; the preserved Ursina test suite passed 33/33. Godot 4.8 shader import, GDScript parsing, runtime visual QA and target-laptop FPS after this update have not been performed in the build environment and must be confirmed on the Windows machine.

## Advanced shader integration — Revision F (2026-12-16)

The current integrated graphics checkpoint is Revision F. It upgrades the existing six shaders in place and keeps them connected through `CityWorld._create_materials()`:

- Buildings: four procedural facade layouts and four per-instance material families (concrete, brick, metal panels and glass-heavy), fake Fresnel sky tint, deterministic night window emission, weathering, roof seams and snow response.
- Asphalt: world-aligned aggregate, sparse hairline cracks, patch variation and rain/snow response.
- Grass: low-cost ground mottling and rain/snow response (no expensive blade geometry).
- Sidewalks: world-aligned slabs, joint grime and wet/snow response.
- Curbs: cast-concrete variation, lower-edge dirt and wet/snow response.
- Road markings: lane/crosswalk paint wear and weather response.

The day/night controller now uses `ProceduralSkyMaterial` for lightweight sky-top/horizon/ground gradients, golden-hour colors, a color/energy-driven directional sun and subtle weather fog. It does not enable volumetric fog, screen-space reflections, SSAO or expensive shadow maps. Existing four quality preset slots are retained for save compatibility; each now configures shader detail, facade detail distance and glass highlight strength.

Rain and snow are smoothly propagated to all generated surface/building materials. The smoke test checks material assignment, wetness/snow propagation, night window intensity, material-family variation and sky setup. A real water shader is intentionally not present because this version of `CityWorld` does not generate water bodies or water meshes; add it together with actual river/canal/lake geometry so it is integrated and visible.

`docs/GRAPHICS_SHADER_INTEGRATION_F.md` records the feature map and limitations. `DEVELOPMENT_PROGRESS.md`, `BUG_TRACKER.md` and `NEXT_STEPS.md` are the current continuation checkpoint. Static validation and the preserved Ursina tests pass, but Godot 4.8 shader compilation and Windows Intel UHD performance must still be verified on the user's machine.

## Revision F smoke-test repair — 2026-12-16

A Windows run of the Revision F smoke test exposed three checks that were not lifecycle-safe, plus a missing explicit environment child name and an insufficiently deterministic facade custom-data source. The repair uses per-building coordinate-derived facade channels, gives the `WorldEnvironment` node a stable name, waits for node `_ready()` before checking environment/traffic batches, and reports failures with a non-zero process exit code. See `docs/SMOKE_TEST_REPAIR_2026-12-16.md` and `INSTALL_SMOKE_TEST_REPAIR.txt`.

After applying the patch, run from the project root:

```powershell
& "$env:USERPROFILE\Downloads\Godot_v4.8-stable_win64_console.exe" --headless --path (Get-Location).Path --script "res://tests/smoke_test.gd"
if ($LASTEXITCODE -ne 0) { throw "Godot smoke test failed with exit code $LASTEXITCODE" }
```


## Revision G — Facade MultiMesh buffer repair

Revision G fixes a data-path defect identified by a Godot 4.8 run: the building-position hash varied, but the values read back from `MultiMesh` were default colors. Building batches now upload the complete 3D instance buffer through `RenderingServer.multimesh_set_buffer()`. This is a single upload per batch and is suitable for the existing MultiMesh rendering design. The facade hash now uses channel-specific salts for independent style/family/tint/window values.

Run `res://tests/facade_diagnostic.gd` first, then `res://tests/smoke_test.gd`. See `docs/FACADE_BUFFER_REPAIR_G.md`.


### Revision H — headless smoke-test note

The facade smoke test reads `RenderingServer.multimesh_get_buffer()` and decodes 16 floats per 3D instance (12 transform + 4 custom RGBA). It intentionally does not use `MultiMesh.get_instance_custom_data()` or `get_instance_transform()` as the test oracle under `--headless`, because Godot documents that headless mode disables rendering and most RenderingServer functions return dummy values. Run the game normally with the Compatibility renderer to validate actual shader output. See `docs/FACADE_HEADLESS_READBACK_H.md`.


## Revision I development update
Revision I adds district-specialized office/commercial/residential/industrial building batches, procedural balcony accents, pocket-park vegetation, pedestrian simulation and animation, compact/sedan/van/bus traffic categories, size-aware collision avoidance, distance-based traffic/pedestrian LOD, and G-key intersection inspection. See `docs/REVISION_I_DEVELOPMENT_REPORT.md` for detailed changes and test limitations.

## Revision I — major city simulation update

The current Revision I update extends the Revision H project with four procedural districts, shared facade material families, procedural balcony masks, chunk-local pocket parks, compact/sedan/van/bus traffic, category-aware braking and distance LOD, and an instanced pedestrian simulation tied to the road graph and traffic signal clearance phases. Pedestrian populations follow the Low/Medium/High graphics profile and appear in the HUD. Press `G` to inspect the nearest visible intersection.

See `docs/REVISION_I_DEVELOPMENT_REPORT.md` and `INSTALL_REVISION_I.txt` for the detailed implementation scope, test status, known limitations and installation steps.

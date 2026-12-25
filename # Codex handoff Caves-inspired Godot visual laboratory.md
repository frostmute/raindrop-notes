# # Codex handoff: Caves-inspired Godot visual laboratory

## Goal

Build an original, editable Godot 4.x pixel-art roguelike visual sandbox inspired by the visual polish of *Caves (Roguelike)*by 36dev. This is NOT a request to clone or redistribute Caves artwork. Prioritize learning the rendering and asset workflow: tile construction, wall tops/faces, sprites, animations, lighting, effects, and integer scaling. The initial deliverable is a runnable Godot project with original placeholder art, not a complete game.

## Source and research status

* The user owns a local copy of `caves-roguelike-0-95-3-85.zip` (an Android APK packaged as ZIP). Do not assume it is in the local project directory until the user supplies it.
* Inspection of the uploaded archive in ChatGPT confirmed 11,262 ZIP entries, 8,571 `.png` entries, 7,381 `.png`entries under `assets/gfx/`, and 13 DEX files (`classes.dex` through `classes13.dex`).
* Prior chat analysis reported a `thirty.six.dev.underworld.cavengine` namespace and OpenGL/atlas-related classes, and claimed that image resources have transformed PNG bytes. Treat these as hypotheses to reproduce and verify locally before relying on them.
* Prior chat also reported 18x18 as a common image dimension after decoding. This does NOT prove that 18x18 is the logical world tile size. Treat 18x18 as an experimental art-grid choice.
* Do not assume the exact game engine lineage, rendering algorithms, asset encoding algorithm, or internal architecture until verified with code inspection.
* The user's actual goal is a Godot development environment that achieves similar visual quality with original assets, not reverse-engineering the entire proprietary game.
## Preferred tooling

* Godot 4.x, GDScript, Git.
* Aseprite or LibreSprite for pixel art and frame animation.
* Godot TileMapLayer and TileSet atlas resources for terrain; Sprite2D/AnimatedSprite2D for entities; CanvasItem shaders for palette/effects; Camera2D with pixel-perfect rendering.
* Optional: Tiled map editor, Python/Pillow for generating placeholder PNGs.
## MVP scope

1. Create a runnable Godot project with a 320x180 virtual viewport and nearest-neighbor pixel-art rendering. Verify current Godot 4.x setting names instead of blindly pasting older config keys.
2. Make an original 18x18 test tileset: floor variants, wall top, exposed wall face, damaged wall, ore/metal accent. Ensure tiles connect visually.
3. Build a small dungeon test room with separate Ground, Walls, WallFaces, Objects, Entities, Effects, and Lighting layers.
4. Add a controllable character with 4-direction grid movement and a short idle/walk animation.
5. Add a simple palette-switch control, optional light source, and one animated impact effect.
6. Add a destructible wall: modify the authoritative grid state, refresh the relevant tilemap cells, and update collision.
7. Add a small debug panel with toggles for layers, lighting, palette, and scale.
8. Write a concise README with exact setup/run steps and how to replace art assets.

⠀
## Architecture preferences

* Separate simulation/world data from scene rendering. A `GridWorld` data model owns tile material, collision, opacity, and damage state; render layers reflect the model.
* Keep sprite scale configurable; use integer scaling, nearest filtering, pixel snapping, and avoid camera shimmer.
* Use original assets and license-clean dependencies. Do not copy extracted Caves graphics into distributed project assets.
* Start with a visual lab, not inventory/quests/AI/procedural generation. Keep future hooks for TurnManager and procedural generation.
## Suggested project tree

```
assets/{sprites,terrain,effects,palettes}/
scenes/{main,world,player,visual_lab}.tscn
scripts/{core,entities,rendering}/
shaders/
resources/tilesets/
docs/
```

## First Codex task

Inspect the local environment for Godot, Git, Python, and optional sprite editors. Then scaffold the MVP in the current directory, create original placeholder sprites/tiles, run a headless Godot import/validation if Godot is installed, and report exactly how to launch the project. Ask for clarification only if blocked. Prefer concrete file edits and executable deliverables over further conceptual discussion.
# Riftworks

## a1.10.3

- Add an Overland starfield and moving procedural clouds to the sky shader.
- Align mob body-part geometry and atlas UVs to one pixel per sixteenth of a block at rest.
- Show the exact occupied cells of full-block removal brushes and stamp water or lava across the selected full-block shape.
- Turn flooded meadow turf into dirt after six simulation ticks and remove submerged grass while preserving its water volume.
- Reduce bit-tool movement lag by grouping occupancy checks per block, reusing brush meshes and building complex preview geometry on a worker thread.

Godot 4.8 RC1 verification passed 715 regression checks, the bit-stroke test, progression with save/reload, lighting load, and multiplayer with 16 clients including synchronized submerged grass decay. Compatibility and Forward+ renders verified the sky and pixel-aligned mobs. A Forward+ render also verified the whole-block removal overlay and a stamped water cube.

The existing flood benchmark again reached its 30-second settling limit (235 pending cells on the final candidate), conserving 1160 units and displaying the added bucket within 17 ms. The nightly workflow retains its flood check.

## a1.10.2

- Continue bit placement and removal strokes through empty space at a fixed aiming depth, extending the selected brush and displaying the exact removal preview.
- Move block, item, player and mob texture art to editable PNG sheets, including plant accents and the artwork sampled by water, glass, lava and portal effects. Terrain textures use fixed-size array pages. Mod packs can supply item sheets, model skins and a player skin.

Automated verification on Godot 4.8 RC1 passed 696 suite checks, the focused bit-stroke test, the 16-client multiplayer test, progression with save/reload, and the lighting load check. Compatibility and Forward+ renders verified the removal preview, inventory artwork and textured terrain, fluid and mob geometry. Windows client and dedicated server exports started successfully.

The separate flood benchmark hit its 30-second settling deadline on three final-candidate runs, with 68–186 pending cells. All conserved 1160 fluid units and displayed the extra bucket within 29 ms. The same timeout reproduced twice on a1.10.1 (112 and 152 pending cells), so the benchmark's intermittent completion remains open. The scheduled nightly workflow retains its flood test gate.

## a1.10.1

- Center inventory and character windows at their content size, move close actions to a top-right X, and place the guide and gear icons beside the main hotbar opposite the offhand.
- Arrange equipment around a body layout with nine icon-based slots, including two rings. Existing ring and tome equipment migrates to ring 1 and necklace.
- Generate connected village clusters, City Planners and stilt houses with rope ladders and centered timber supports in new chunks.
- Add centered half-cube bit placement, ladder climbing and single-block jumps for colonists. Opening a door or hatch works when its passage is occupied, while closing checks occupancy.
- Increase normal crop growth times and give realms separate day lengths.
- Prioritize zoomed detail chunks in the streaming queue.

Automated verification of `e5c0999` used Godot 4.8 RC1. The suite passed
673 checks, the historical progression and multiplayer checks passed, and
fluid and lighting load checks passed. Native 1152 × 648 renders verified
the inventory, gear, workbench, chest, guide and a connected stilt village.

## a1.10.0

- Add procedural villages, local portal ruins and puzzle chambers in new terrain, preserving previously explored and edited chunks and complete visited landmarks.
- Vary village layouts, resident names, jobs and chest contents. Every generated village includes a working log-to-plank workshop.
- Add data-driven three-stage villager quest chains and randomized trade ranges with saved offers and progress.
- Replace the fixed starting route with guide book tutorials and discovery.
- Separate character gear from the survival inventory, add guide book and shield icons, and show crafting result icons and quantities.
- Add `/inspect` and `/growstage` debug commands for block, bit, creature IDs and plant or goo growth.

Automated verification of `6bee274` used Godot 4.8 RC1. The suite passed
662 checks, multiplayer passed, the historical village-to-Hollow-Spire
progression route completed through save/reload, and fluid and lighting load
checks passed. Inventory layouts were rendered at 1152 × 648. Legacy coverage
used a generated pre-update save fixture. Production Web testing is pending.

## a1.9.16

- Synchronize the in-game alpha version with the release version.
- Add automated Windows client builds and nightly prereleases.
- Separate experimental work from tested development changes.
- Left-click an occupied inventory slot with an incompatible stack to swap the
  full stacks. Counts and durability follow each stack, and equipment and
  furnace slots still enforce their item rules.
- Colonists open doors and hatches along walking routes and close them after
  the passage clears. Newly generated village houses have working doors.
- Creative block breaking reveals neighboring faces immediately. Creative
  flight continues during removal-only rebuilds, and new solid blocks still
  require current collision.

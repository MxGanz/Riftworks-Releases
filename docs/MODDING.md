# Riftworks content packs

Install a pack by putting its folder under `mods/` beside the executable. The game also looks in `mods/` under its Godot user-data directory, which is normally `%APPDATA%\Godot\app_userdata\Voxel Workshop` on Windows. Restart the game or dedicated server after changing packs. Servers and clients must use the same manifests. Local saves store numeric block IDs and item keys, so keep them stable after publishing a pack.

```text
Riftworks.exe
content/
  blocks.png
  items.png
  mob_models.png
  player.png
mods/
  foundry/
    pack.json
    tiles.png
    items.png
    mob_models.png
```

The four PNG files in `content/` are editable sidecar texture sheets. Copy them from the distribution or repository and edit pixels in place. Keep the documented dimensions, tile ordering and alpha channels. The shipped game contains fallback copies, and a valid sidecar overrides its corresponding sheet at launch.

| Sheet | Size | Occupation |
| --- | --- | --- |
| `blocks.png` | 256 × 128 | 16 columns of 16 × 16 tiles. `blocks[].tile` and optional `faces` in `catalog.json` name row-major indices. Tiles 0–47 retain their historical positions, 48–115 cover previously untextured materials, 116–123 are plant stem and tip accents (`stem_tile`/`tip_tile`), and 124–127 are reserved. Oak ring layers and bark occupy tiles 24–40. |
| `items.png` | 256 × 80 | 16 columns of 16 × 16 tiles. `item_sprites` maps item keys to tile indices. Transparent pixels define the silhouette of the held item. Tiles 78 and 79 are reserved for generic item and spawn-egg fallback icons. |
| `player.png` | 96 × 112 | Seven rows of six 16 × 16 faces in this order: face, coat, sleeve, hand, leg, boot, armor plate. Faces are +X, -X, +Y, -Y, +Z, -Z. First- and third-person visuals share the sheet. |
| `mob_models.png` | 96 × 1424 | Each row contains six faces in the same order as the player sheet. `mob_skins` lists the first row and ordered mesh parts for each species. The row for a part is its species' starting row plus its index in `parts`. |

Coordinates start at the top left. The 16-pixel tiles use nearest-neighbor filtering. For terrain, the game uploads consecutive 256 × 256 pages as a texture array, with 256 tile IDs per page. The page is `floor(tile / 256)` and the tile in the page is `tile % 256`. This supports up to 32 pages, or 8192 tiles, with the same terrain material. Keep the catalog's `color` swatch consistent with the texture for distant LOD and lighting. A legacy 256 × 48 block sidecar still overrides the first 48 tiles.

Mob body-part dimensions snap to one sixteenth of a world block per pixel at rest. Each face samples the central rectangle of its 16 × 16 tile at that density. Faces longer than 16 pixels repeat the same tile in sections. Animated scaling and rotations act on the resulting model geometry.

When adding built-in art, keep existing indices and rows intact. Append rows to `items.png` and `mob_models.png` as needed and update the catalog mappings. Expanding `blocks.png` requires updating `BASE_HEIGHT` in `core/content_pack.gd` to match its new height. Mod packs have their own local sheets and their indices remain independent of the built-in sheet sizes.

The models created in code use numbered parts in `mob_skins`. These rows are ordered as follows, with left and right relative to the model's forward direction (-Z).

| Model | Rows (zero-based) | Parts in row order |
| --- | --- | --- |
| Salt golem | 39–49 | Torso, head, chest ruby, left arm, left shoulder, left leg, left eye, right arm, right shoulder, right leg, right eye |
| Meadow goo | 56–62 | Lower body, upper body, crown, left eye, left lobe, right eye, right lobe |
| Echo goo | 63–69 | Lower body, upper body, crown, left eye, left lobe, right eye, right lobe |
| Black bear | 70–81 | Body, head, muzzle, nose, left ear, left eye, left front paw, left rear paw, right ear, right eye, right front paw, right rear paw |
| Witch | 82–88 | Robe, head, hat brim, hat crown, hat tip, staff shaft, staff gem |

Water and glass use their sheet pixels for the surface color and alpha. The existing wave, splash, glass-edge, lava and portal animation shaders continue to modify the sampled artwork. The coarsest terrain and fluid LOD uses the catalog swatches for performance.

A pack has a `pack.json` manifest and an optional `tiles.png` file. Pack sheets use the same 256-pixel width and 16-pixel square cells and can have up to 32 rows. Tile indices start at 0 in each pack. A block can set a `tile` for all faces or set `faces` for `top`, `bottom`, `side`, `front` (+Z), `back` (-Z), `left` and `right`. Put a 16-slice oak-style interior immediately before its bark tile and specify `"texture":"oak_layers"` with the first slice's index. Item definitions can also reference a tile for their inventory icon. Blocks fall back to their catalog color when there is no tile. To add a wood family, register the log and its dedicated plank block with separate IDs and set the log's `planks` field to the plank block ID. The log crafts four of its matching planks. Use `planks` or `logs` as recipe ingredients to accept any registered wood family.

```json
{
  "format": 1,
  "id": "foundry",
  "blocks": [
    {
      "id": 1200,
      "name": "Foundry brick",
      "color": "aa634e",
      "hardness": 1.4,
      "tool": "pick",
      "tile": 0,
      "drops": [{"key": "foundry.clay_chip", "min": 1, "max": 2}]
    }
  ],
  "items": [
    {"key": "foundry.clay_chip", "name": "Clay chip", "color": "ad7256", "icon_tile": 0},
    {"key": "foundry.ceramic", "name": "Ceramic", "color": "c18e70", "icon_tile": 1}
  ],
  "smelting": {
    "foundry.clay_chip": {"key": "foundry.ceramic", "seconds": 3}
  },
  "recipes": [
    {"pattern": [["foundry.ceramic", "foundry.ceramic"]], "key": "block/1200", "count": 1}
  ],
  "mobs": {
    "foundry.rust_grazer": {
      "base": "grazer",
      "name": "Rust grazer",
      "skin_row": 0,
      "realm": "overland",
      "color": "bc8765",
      "health": 12,
      "speed": 0.8,
      "drops": [{"key": "foundry.clay_chip", "chance": 0.5}]
    }
  }
}
```

- Choose block IDs from 1000 through 32767. A duplicate ID is skipped. Item and mob keys start with the pack ID and a dot. Packs load in ID order and references across installed packs are supported. Use `block/<id>` to refer to a placeable block.
- Omit `drops` for a block that drops itself, or supply an empty list for no drop. Drop entries can set `count` or `min` and `max`. Probability is an optional `chance` from 0 to 1.
- Use `""` for empty cells within a rectangular crafting pattern. Use `"grid":5` to require a workbench. The optional `fuels` dictionary maps item keys to seconds of furnace heat.
- Mob variants use the built-in grazer or stalker model and behavior. Packs can change their tint, speed, health, realm and loot. Supply `mob_models.png` in the pack and set a variant's `skin_row` to its starting row. Each 96-pixel-wide row contains the six faces of one model part. Copy the ordered parts for the base species from `mob_skins` in the catalog. Variants without a skin use the base model sheet. Executable scripts, custom entity behavior and custom mesh models are outside this format.
- Packs can include an `items.png` sheet, 256 pixels wide and up to 512 pixels high, with the same 16 × 16 grid. Set an item's `icon_tile` to a local index in that sheet. Existing `tile` references to a pack's `tiles.png` continue to work.
- A pack may supply a 96 × 112 `player.png` and set `"player_skin": true` in its manifest. When multiple valid packs supply a player skin, the last pack by ID takes precedence. Restart the game after changing a sheet.

The nightly Windows client ZIP includes fallback sheets in its game data and the editable PNGs in the `content/` folder beside the executable. For a manual Godot export, copy those four PNGs into `content/` beside the executable. Pack assets and manifests can be distributed as ordinary folders or ZIP archives for players to extract.

## Guide book tutorials

Add a `tutorials` array to a content pack manifest or the base catalog. Each page needs a unique lowercase `id`, a `title`, and a plain-text `body`. The optional `icon` points to an item key. Pack IDs namespace their pages automatically.

```json
"tutorials": [
  {"id": "firing_clay", "title": "Firing clay", "body": "Use a furnace to fire clay chips into ceramic.", "icon": "foundry.ceramic"}
]
```


## Character gear

Define a new slot with a namespaced ID and a display label. Assign an item's `gear_slot` to that ID or a built-in ID such as `head`, `body`, `hands`, `feet`, `ring`, or `tome`. Optional equipment stats include `protection`, `speed_bonus` as a fraction of base speed, and `air_bonus` in seconds.

```json
{
  "format": 1,
  "id": "foundry",
  "gear_slots": { "foundry.charm": "Charm" },
  "items": [
    {
      "key": "foundry.air_bead",
      "name": "Air bead",
      "gear_slot": "foundry.charm",
      "air_bonus": 3
    }
  ]
}
```

## Sub-block shapes and multiblocks

A block can define `shape` as up to sixteen boxes within its 16-bit cell. Use `[min_x, min_y, min_z, max_x, max_y, max_z]` for each box, with exclusive maximum coordinates from 1 to 16. Set `"collision": false` for decorations the player can walk through.

Add a `structures` array to define multiblock layouts. Give each entry an `id`, a `title`, and `layers` ordered from bottom to top. A layer is an array of rows of block item keys. Use `""` for a space that must stay empty and `"*"` for a cell that can contain anything. A structure can link two existing realms with an optional `realms` pair. The Guide Book reads the same layers the world uses to recognize a portal.

## Multi-block furniture

Register the inventory item as a normal block and give any extra parts or visual states their own block IDs. Internal parts can use `"system": true` in a pack so they stay out of the Creative catalog. Add a `furniture` record to the same manifest. Its `item` is the placeable block ID and its `layout` lists the parts as `[side, up, forward]` offsets. Start the list with `[0,0,0]` for the anchor. A placement can use up to eight distinct offsets, each within four cells of the anchor. Every part needs empty space.

```json
"furniture": [
  {"item": 1200, "layout": [[0,0,0], [0,0,1]], "closed": [1200,1201]}
]
```

List one block ID per offset in every state. Optional `closed_side` and `open_side` lists cover east–west orientations. Supply `open` for a door or hatch that players can toggle. Shapes and collision come from each part’s block definition. Breaking any part removes the whole placement and yields its inventory item once. The save stores the links between parts. Already-placed single-block beds and workbenches retain their old footprint.

## Villager quests and trades

Add `quest_chains` and `villager_trades` arrays to `pack.json` or the base
`content/catalog.json`. A quest chain has a stable `id` and exactly three
ordered stages. Each stage supplies `title`, `offer`, input item counts in
`needs`, and reward item counts in `gives`. The game namespaces pack IDs and
generates each stage's ID from its chain and position. Keep IDs stable and
design later stages with more substantial requests and rewards.

```json
{
  "quest_chains": [{
    "id": "timber",
    "stages": [
      {"title": "Timber I", "offer": "Bring sticks.", "needs": {"stick": 4}, "gives": {"field_ration": 1}},
      {"title": "Timber II", "offer": "Bring boards.", "needs": {"block/18": 8}, "gives": {"block/7": 1}},
      {"title": "Timber III", "offer": "Bring logs.", "needs": {"block/10": 12}, "gives": {"block/19": 1, "block/7": 2}}
    ]
  }],
  "villager_trades": [{
    "id": "rations",
    "needs": {"stick": [4, 8]},
    "gives": {"field_ration": [1, 2]}
  }]
}
```

Use registered item keys and integer quantities from 1 to 64. Trade ranges
are inclusive minimum and maximum counts. Both sides scale together using
the same random fraction, so set corresponding ranges to fair exchange
values. Each resident retains its selected three-stage chain, two offers
and hand-in progress in the world save. Editing the content source affects
newly assigned residents.

## Procedural landmarks

Generator version 19 uses seeded region placement. A creative-captured POI
template can include a `rules` dictionary with optional `biomes` (biome ID
array), `min_height`, `max_height` and `max_relief` (maximum surface height
difference). Realm, footprint, buried state and the world's landmark rate
also constrain placement. New templates only generate in eligible unexplored
regions. Previously visited POI footprints retain their original generator.
After capturing a template in creative mode, use `/poi rules my_hut meadow 11 60 4`
to set those rules for future worlds. Use `any` for the biome to allow all
biomes in that template's realm.

Generator 20 adds connected village clusters. Villages contain a City Planner
and may combine several house prefabs on one connected footprint. A stilt house
is raised 12 to 15 blocks above a lower house, with centered timber supports
and a climbable rope ladder. Previously generated versions retain their
original footprints and residents in explored chunks.

The bit palette's Centered half cube occupies eight bits along each axis.
The tangential axes are centered within the parent block and the normal axis
selects the targeted half, so two vertical placements form a centered support.

Each realm definition can set `day_seconds` between 60 and 86400 real-time
seconds. Overland uses 1440 seconds and Hollow Reach uses 720 seconds. The day
phase and elapsed clock are retained in each realm's save data.

Equipment slots are `head`, `body`, `back`, `legs`, `feet`, `hands`,
`necklace`, `ring_1`, and `ring_2`. An item may use the generic `ring` family
to fit either ring slot. Existing saved `ring` and `tome` equipment maps to
`ring_1` and `necklace`; older mod definitions using `tome` remain compatible.

## Developer growth tools

`/inspect` reports the exact block ID, bit ID and world coordinate under the
crosshair or the mob's species key and runtime instance ID. Use
`/growstage 0` or `/growstage 1` for a looked-at crop, sapling or goo, and
stages 0 through 4 for cacti. A goo can also be addressed by its instance ID,
for example `/growstage 1 12345`. Stage 0 resets a plant's growth timer;
saplings require enough room to become trees. These mutations are saved in
local worlds.

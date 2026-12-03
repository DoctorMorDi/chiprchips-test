# Map art

Top-down art of the whole site for the walk map. It is drawn over the flat room colours in `src/map.ts`.

- **Source:** the project's own 3D plant, rendered in Blender on corvus. The plant and wing use no external assets; the yard uses owned ones (see Yard below and `documentation/assets/asset-register.csv`, CRC-670).
  - The scripts are `D:\Assets\Blender\Projects\CRC\scripts\gamemap\render_site_topdown.py` (straight-down render of the plant and of the office wing) and `compose_gamemap.py` (layers the two renders and cuts them into tiles).
  - The plant is `assets\backgrounds\crc_plant_bg.blend`: the hall plus every kit. The office wing is `assets\office\crc_admin_wing_v2.blend`.
- **Scale:** 64 art pixels per 1.5 m tile, twice the map's 32 px tiles, so zooming in stays sharp. Art pixel (0, 0) is the top-left corner of the walk grid (`plan.bounds` in `src/game/facility.ts`). Anything above head height (roofs, ceilings, lights) is left out.
- **Files:** `manifest.json` lists the WebP tiles: 2048 px, fully opaque since the yard (#580). Few large tiles load faster on a phone than many small ones, because the story warms the map art two files at a time.
- **Yard (#580):** the car park and yard round the buildings are a third render under the plant and the wing: blend
  `assets\exterior\crc_yard.blend` (built by `build_yard.py` from `yard_layout.py`), rendered by `scripts\gamemap\render_yard_topdown.py`
  and layered by `compose_gamemap_yard.py`. Owned assets only (Vehicle Variety Pack, Textures.com, Ur!CAP Streets, Tudor trees).
  `build_yard.py` also writes `tools/map/yard-blockers.json`, which `tools/map/blocks.py` reads.
- **To refresh:** re-run both scripts after the 3D plant changes, then `compose_gamemap_yard.py` and `python3 tools/map/blocks.py` so the walk grid blocks what the new art draws (machines, racks, big furniture; issue #48).

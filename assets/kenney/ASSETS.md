# Kenney assets for the crew dash

All models come from Kenney packs (kenney.nl), license CC0. Each pack's License.txt (at the top of the zip, and in the Car Kit as kenney_car-kit/License.txt, "Car Kit (3.1)") carries the line: "License: (Creative Commons Zero, CC0) http://creativecommons.org/publicdomain/zero/1.0/".

## Packs

| Pack | Version | Page (not checked online) |
|---|---|---|
| Blocky Characters | 2.0 | https://kenney.nl/assets/blocky-characters |
| Car Kit | 3.1 | https://kenney.nl/assets/car-kit |
| City Kit Roads | 2.2 | https://kenney.nl/assets/city-kit-roads |
| City Kit Commercial | 2.1 | https://kenney.nl/assets/city-kit-commercial |
| City Kit Industrial | 2.0 | https://kenney.nl/assets/city-kit-industrial |
| City Kit Suburban | 2.0 | https://kenney.nl/assets/city-kit-suburban |

## Files

Each file is the source GLB with its texture embedded (made with app/scripts/kenney-import.mjs embed). `inspect` lists no outside reference for any of them. Scale, yaw and offset are in manifest.json.

| File | Used by id | Source path inside the pack | Bytes |
|---|---|---|---|
| road-straight.glb | road.straight, bridge.deck | kenney_city-kit-roads/Models/GLB format/road-straight.glb | 16712 |
| road-bend.glb | road.corner | kenney_city-kit-roads/Models/GLB format/road-bend.glb | 31632 |
| road-tee.glb | road.tee | kenney_city-kit-roads/Models/GLB format/road-intersection.glb | 19364 |
| road-bridge.glb | bridge.fixed | kenney_city-kit-roads/Models/GLB format/road-bridge.glb | 36272 |
| traffic-light.glb | light.traffic | kenney_city-kit-roads/Models/GLB format/traffic-light.glb | 31812 |
| post.glb | prop.post | kenney_city-kit-roads/Models/GLB format/construction-light.glb | 26788 |
| prop-barrier.glb | prop.barrier | kenney_city-kit-roads/Models/GLB format/construction-barrier.glb | 18524 |
| prop-cone.glb | prop.cone | kenney_city-kit-roads/Models/GLB format/construction-cone.glb | 18528 |
| building-hub.glb | building.hub | kenney_city-kit-industrial_2.0/Models/GLB format/building-o.glb | 88584 |
| building-clinic.glb | building.clinic | kenney_city-kit-commercial_2.1/Models/GLB format/building-k.glb | 258036 |
| building-filler-1.glb | building.filler.1 | kenney_city-kit-suburban_20/Models/GLB format/building-type-i.glb | 81588 |
| building-filler-2.glb | building.filler.2 | kenney_city-kit-suburban_20/Models/GLB format/building-type-l.glb | 121068 |
| building-filler-3.glb | building.filler.3 | kenney_city-kit-industrial_2.0/Models/GLB format/building-h.glb | 75680 |
| character-p1.glb | character.p1, character.p2, character.p3, character.p4 | kenney_blocky-characters_20/Models/GLB format/character-d.glb | 124720 |
| vehicle-van.glb | vehicle.van | kenney_car-kit/Models/GLB format/delivery-flat.glb | 226744 |
| vehicle-car-1.glb | vehicle.car.1 | kenney_car-kit/Models/GLB format/sedan.glb | 184520 |
| vehicle-car-2.glb | vehicle.car.2 | kenney_car-kit/Models/GLB format/hatchback-sports.glb | 210108 |
| vehicle-car-3.glb | vehicle.car.3 | kenney_car-kit/Models/GLB format/suv.glb | 219852 |
| vehicle-ambulance.glb | vehicle.ambulance | kenney_car-kit/Models/GLB format/ambulance.glb | 245816 |
| prop-crate.glb | prop.crate | kenney_car-kit/Models/GLB format/box.glb | 26528 |
| prop-tank.glb | prop.tank | kenney_city-kit-industrial_2.0/Models/GLB format/detail-tank.glb | 43472 |
| prop-fuel-station.glb | prop.fuelStation | kenney_city-kit-industrial_2.0/Models/GLB format/detail-tank-large.glb | 59480 |
| prop-container-a.glb | prop.container.a | kenney_city-kit-industrial_2.0/Models/GLB format/shipping-container-a.glb | 48664 |
| prop-container-b.glb | prop.container.b | kenney_city-kit-industrial_2.0/Models/GLB format/shipping-container-b.glb | 49088 |
| prop-water-tower.glb | prop.waterTower | kenney_city-kit-industrial_2.0/Models/GLB format/water-tower.glb | 105864 |
| prop-tree-large.glb | prop.tree.large | kenney_city-kit-suburban_20/Models/GLB format/tree-large.glb | 17640 |
| prop-tree-small.glb | prop.tree.small | kenney_city-kit-suburban_20/Models/GLB format/tree-small.glb | 17640 |
| prop-planter.glb | prop.planter | kenney_city-kit-suburban_20/Models/GLB format/planter.glb | 32196 |
| prop-lamp.glb | prop.lamp | kenney_city-kit-roads/Models/GLB format/light-curved.glb | 20956 |
| prop-house-a.glb | prop.house.a | kenney_city-kit-suburban_20/Models/GLB format/building-type-a.glb | 110424 |
| prop-house-b.glb | prop.house.b | kenney_city-kit-suburban_20/Models/GLB format/building-type-d.glb | 159200 |
| prop-house-c.glb | prop.house.c | kenney_city-kit-suburban_20/Models/GLB format/building-type-g.glb | 105416 |
| prop-house-d.glb | prop.house.d | kenney_city-kit-suburban_20/Models/GLB format/building-type-l.glb | 121068 |

Total GLBs: 2953984 bytes in 33 files.

## Character skins

All 18 Blocky Character skins share the single rig/mesh in `character-p1.glb` and swap its base colour texture at runtime via `manifest.json` `"skins"`.

| File | Skin id | Source path inside the pack | Bytes |
|---|---|---|---|
| skins/a.png | a | kenney_blocky-characters_20/Models/GLB format/Textures/texture-a.png | 20171 |
| skins/b.png | b | kenney_blocky-characters_20/Models/GLB format/Textures/texture-b.png | 15606 |
| skins/c.png | c | kenney_blocky-characters_20/Models/GLB format/Textures/texture-c.png | 12829 |
| skins/d.png | d | kenney_blocky-characters_20/Models/GLB format/Textures/texture-d.png | 13151 |
| skins/e.png | e | kenney_blocky-characters_20/Models/GLB format/Textures/texture-e.png | 14509 |
| skins/f.png | f | kenney_blocky-characters_20/Models/GLB format/Textures/texture-f.png | 15886 |
| skins/g.png | g | kenney_blocky-characters_20/Models/GLB format/Textures/texture-g.png | 16069 |
| skins/h.png | h | kenney_blocky-characters_20/Models/GLB format/Textures/texture-h.png | 16215 |
| skins/i.png | i | kenney_blocky-characters_20/Models/GLB format/Textures/texture-i.png | 14496 |
| skins/j.png | j | kenney_blocky-characters_20/Models/GLB format/Textures/texture-j.png | 17576 |
| skins/k.png | k | kenney_blocky-characters_20/Models/GLB format/Textures/texture-k.png | 17437 |
| skins/l.png | l | kenney_blocky-characters_20/Models/GLB format/Textures/texture-l.png | 22764 |
| skins/m.png | m | kenney_blocky-characters_20/Models/GLB format/Textures/texture-m.png | 19343 |
| skins/n.png | n | kenney_blocky-characters_20/Models/GLB format/Textures/texture-n.png | 16824 |
| skins/o.png | o | kenney_blocky-characters_20/Models/GLB format/Textures/texture-o.png | 21064 |
| skins/p.png | p | kenney_blocky-characters_20/Models/GLB format/Textures/texture-p.png | 18000 |
| skins/q.png | q | kenney_blocky-characters_20/Models/GLB format/Textures/texture-q.png | 16102 |
| skins/r.png | r | kenney_blocky-characters_20/Models/GLB format/Textures/texture-r.png | 13909 |

Total skins: 301951 bytes in 18 files. Combined total: 3255935 bytes in 51 files.

## Ids left as stand-ins (no manifest entry)

- road.end: the level has no such tile.
- road.driveway: the tile is 0.1 x 0.6 block; no pack piece fits.
- prop.sign: no blank board model; the game draws its own wording face.
- prop.drone: no aircraft in these packs (the vehicles now come from the Car Kit).
- prop.lever, prop.console: nothing suitable in these packs.
- prop.box, prop.can: no stand-in replacement mapped for warehouse storage boxes or fuel cans in these packs.

## Source archives

The source zips are kept outside version control. Only the files listed above are shipped.

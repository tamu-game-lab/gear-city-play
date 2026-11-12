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
| building-hub.glb | building.hub | kenney_city-kit-industrial_2.0/Models/GLB format/building-o.glb | 88584 |
| building-clinic.glb | building.clinic | kenney_city-kit-commercial_2.1/Models/GLB format/building-k.glb | 258036 |
| building-filler-1.glb | building.filler.1 | kenney_city-kit-suburban_20/Models/GLB format/building-type-i.glb | 81588 |
| building-filler-2.glb | building.filler.2 | kenney_city-kit-suburban_20/Models/GLB format/building-type-l.glb | 121068 |
| building-filler-3.glb | building.filler.3 | kenney_city-kit-industrial_2.0/Models/GLB format/building-h.glb | 75680 |
| character-p1.glb | character.p1 | kenney_blocky-characters_20/Models/GLB format/character-d.glb | 124720 |
| character-p2.glb | character.p2 | kenney_blocky-characters_20/Models/GLB format/character-p.glb | 129552 |
| character-p3.glb | character.p3 | kenney_blocky-characters_20/Models/GLB format/character-e.glb | 126080 |
| character-p4.glb | character.p4 | kenney_blocky-characters_20/Models/GLB format/character-c.glb | 124384 |
| vehicle-van.glb | vehicle.van | kenney_car-kit/Models/GLB format/delivery.glb | 252516 |
| vehicle-car-1.glb | vehicle.car.1 | kenney_car-kit/Models/GLB format/sedan.glb | 184520 |
| vehicle-car-2.glb | vehicle.car.2 | kenney_car-kit/Models/GLB format/hatchback-sports.glb | 210108 |
| vehicle-car-3.glb | vehicle.car.3 | kenney_car-kit/Models/GLB format/suv.glb | 219852 |

Total: 2159268 bytes in 19 files.

## Ids left as stand-ins (no manifest entry)

- road.end: the level has no such tile.
- road.driveway: the tile is 0.1 x 0.6 block; no pack piece fits.
- prop.sign: no blank board model; the game draws its own wording face.
- prop.drone: no aircraft in these packs (the vehicles now come from the Car Kit).
- prop.lever, prop.console: nothing suitable in these packs.
- prop.box, prop.crate, prop.can: no cube-shaped crate, box or can in these packs.

## Source archives

The source zips are kept outside version control. Only the files listed above are shipped.

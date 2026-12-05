# Credits

- Car body: "Nissan GTR R34" by Seatla Morake, BlenderKit (Blendkit Royalty Free licence: commercial use allowed, no resale of the model as a model). Modified: real-world scale, OEM badges removed, wheels split per corner, decimated, re-materialled, 4-door sedan details added in code. Source: https://www.blenderkit.com/asset-gallery-detail/85270efc-d23c-4810-86b5-1c88c057ca43/
- HDRIs: "Parking Garage" and "Shanghai Bund" by Greg Zaal, Poly Haven, CC0. https://polyhaven.com
- Street texture: owner-supplied asphalt photograph.
- Not affiliated with or endorsed by Nissan. No Nissan badges are used.

## v1.9 street assets (all CC0)
- HDRI: "Wide Street 01" - Poly Haven (polyhaven.com), CC0.
- Models: street_lamp_01, tree_small_02, shrub_01, planter_box_01, fire_hydrant - Poly Haven, CC0 (decimated/optimised).
- Textures: Facade001/005/006/013/017/020A, Concrete031/034, PavingStones092 - ambientCG (ambientcg.com), CC0.

## v2.0 circuits: Queensland Raceway + Eastern Creek
- Track layouts (centrelines, pit lanes, building footprints): © OpenStreetMap contributors, available under the Open Database Licence (ODbL) - https://www.openstreetmap.org/copyright. OSM ways used: Queensland Raceway 26175772, 26175790 (circuit), 499418949 (pit lane); Sydney Motorsport Park Gardner GP circuit 5204646, 414186086-414186090, pit lane 5204653. Fetched via the Overpass API, projected to metres, smoothed into a spline. The derived track data in src/tracks/qr.json and src/tracks/ec.json is a Derivative Database also offered under the ODbL.
- Elevation: SRTM 30 m (NASA/USGS, public domain) via the OpenTopoData API (opentopodata.org), smoothed.
- HDRI: "Kloofendal 48d Partly Cloudy (Pure Sky)" by Greg Zaal, Poly Haven, CC0 (ground filled in, sun tamed).
- Textures: Grass004, Ground037, Gravel041 - ambientCG (ambientcg.com), CC0.
- Gum trees, scrub and tussock billboards: procedurally generated and rendered in Blender by us (tools/blender/gum_impostors.py).
- Pit garages, grandstands, barriers, kerbs, gantry and signage are generic and procedural. No venue, series or sponsor logos are used. The circuits are fan-made approximations; not affiliated with or endorsed by Queensland Raceway or Sydney Motorsport Park / Australian Racing Drivers Club.

## v2.1 cars, garage, Tokyo Night, racing
- "Subaru 2005 WRX car" by AmJViZ (Amir Jafari), BlenderKit, Royalty Free licence (free asset; BlenderKit asset base bf9b4e26-e74e-4aad-856f-a16045f963fb). In game as "WRX-style Rally Sedan".
- "Lamborghini Revuelto super car" by AmJViZ (Amir Jafari), BlenderKit, Royalty Free licence (free asset; base 4146135b-e6e7-45f5-b81b-372d4bbb74e8). In game as "Toro V12".
- "Ferrari Daytona SP3" by Seatla Morake, BlenderKit, CC0 (base 631a6f95-fb33-4102-8053-14904c8d1b83). In game as "Cavallo V12".
- All three modified by us in Blender (tools/blender/prep_car.py): every manufacturer badge, logo and script removed, real-world scale, wheels split per corner, decimated + meshopt-compressed, re-materialled for metallic/pearl paints. Not affiliated with or endorsed by Subaru, Lamborghini or Ferrari.
- Garage parts (side skirts, GT-R / GT / ducktail spoilers, bonnet scoops), underglow and all decal sets are generated in code by us. Sticker brands (Pigginit Motor Sport, Boost Lab, Sideways Tyre Co., Kangaroo Fuel, Turbo Pig, Neon Nights, ピギニット ドリフト) are made up.
- Engine, turbo spool, blow-off valve and countdown sounds are synthesised live with the Web Audio API (no samples).
- Tokyo Night: buildings, window facades, shopfronts, neon signs (made-up Japanese shop names), lanterns, vending machines, street lamps, wires and wet-road reflections are procedural. Road surface: owner-supplied asphalt photograph. Kerb/footpath textures: ambientCG Concrete031/034 (CC0). Night lighting/reflections: "Modern Buildings Night" HDRI by Poly Haven (CC0).

## v2.2 cars, mags, night tracks
All five cars below are free BlenderKit assets used under their stated licences. For each one: real-world scale, OEM badges/emblems/logos removed, wheels split per corner, decimated, re-materialled, LOD made. They appear in game under generic names.
- "Toyota supra (2021)" by Jayrenn Reeve, BlenderKit Royalty Free licence (asset base 07f8971e-c92f-417a-bcab-5685e525fe3b).
- "Toyota G86" by F.Z Studio, BlenderKit CC0 (asset base b49bbfa5-750e-4add-b8a7-c647f7406c6b).
- "BMW E30 Car" by AmJViZ (Amir Jafari), BlenderKit Royalty Free licence (asset base cd91cd75-be50-4e2a-a58f-4b497c93328a).
- "2004 Chevrolet Lumina SS PL" by Pierre-Louis Baril, BlenderKit Royalty Free licence (asset base 2dc512b1-e1f3-4e2c-8e94-bd90eecb35d9). In game as "Aussie V8 SS Sedan".
- "Nissan GT-R R35 Wide Body" by F.Z Studio, BlenderKit Royalty Free licence (asset base fd190119-4580-460b-9ea2-89766ff3d86e).
- The 10 mag designs, bumpers, skirts, decals (incl. generic NOS-style art), plate, supercharger whine and both night tracks (Midnight Touge, Harbour Docks) are procedural / made in code for this game - no third-party brands.

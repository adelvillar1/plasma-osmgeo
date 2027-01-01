# osmgeo

Use when you need pure OpenStreetMap structure geometry — Overpass QL query
builders, response parsing into neutral local-metre records, injected height
and road-width policies, ring normalisation, ear-clipped roof triangulation
with courtyard holes, wall/roof prism extrusion, road ribbons, and
deterministic hash32 palette tints — without a renderer, network call, file
effect, or three.js dependency.

Status: **v0.2.1 — `RoofShape.Spire` (`roof_shape_of("spire" | "steeple")`, 17 canonical roof forms). v0.2.0 — building tag interpretation (`src/bldgtags.blood`): unit-aware `metres` (m / ft / ft+in), `levels_of`, `roof_shape_of` (17 canonical roof forms), `roof_direction_deg` (compass + degrees), `parse_colour` (hex + named), `material_colour` table, HSL `sanitise_colour`, `wall_colour_of`/`roof_colour_of` fallbacks, aggregate `bldg_tags` (heights, roof shape/direction, colours, material, part/hide flags). v0.1.0** (Blood 0.0.19). Pure library (`namespace osmgeo`) on the
`geom` and `geodesy` packages; no `needs`, no IO, no network, no panics. Ports
the pure parts of the reference `src/osm.ts` (Overpass query shape, `parseStructures`,
`heightOf`, `hash32`/`TINTS`, `ROAD_WIDTH`, `local()` projection, prism/road
counts) and stops at neutral mesh data: a renderer adapter maps `Geometry` into
micro3d or three.js.

## Contract

Coordinates:

- **Parse level** (`Pt2`, `Building.rings`, `Road.points`): local tangent-plane
  metres around `Structures.origin`, `x` east and `y` north.
- **World geometry** (`Geometry.verts` as `geom.Vec3`, f64): `x` east, `y` up,
  `z` south (`-north`) — the orientation `buildOsmGeometry` produces around
  the observer, buildings on `y = 0`, roads at `ROAD_LIFT_M = 0.05`.
- Projection: `x = (lon - lon0) * geodesy.metres_per_deg_lon(lat0)`,
  `y = (lat - lat0) * geodesy.metres_per_deg_lat(lat0)`. Matches osm.ts
  `local()` at ordinary latitudes; geodesy floors `cos(lat)` at 0.15 near the
  poles where the reference uses raw `cos(lat)`.

### Public constants

| Constant | Type | Value |
| --- | --- | --- |
| `TINT_COUNT` | `u64` | `6` (length of the reference TINTS palette). |
| `ROAD_LIFT_M` | `f64` | `0.05` (road ribbon height above ground). |

### Public types

| Type | Shape | Notes |
| --- | --- | --- |
| `Pt2` | `x: f64`, `y: f64` | Copy; local east/north metres. `Pt2.new(x, y)`, `a.distance(b)`. |
| `Ring` | `points: Vec<Pt2>` | Closed ring, closing point not repeated. `Ring.new(points)`, `.len()`, `.area()`. |
| `Tag` | `k: str`, `v: str` | Owned tag pair, neutral of JSON. `Tag.new(k, v)`. |
| `HeightPolicy` | `floor_m=3.2`, `levels_bonus_m=1.5`, `default_height_m=9.0`, `low_type_m=3.5`, `roof_type_m=3.0`, `tall_type_m=18.0` | Copy; `HeightPolicy.default()`. |
| `RoadPolicy` | per-class widths `motorway_m=14`, `trunk_m=12`, `primary_m=11`, `secondary_m=9`, `tertiary_m=8`, `residential_m=6`, `unclassified_m=6`, `living_street_m=5`, `pedestrian_m=4`, `footway_m=2.5`, `path_m=2`, `service_m=4`, `cycleway_m=2.5`, `fallback_m=4` | `RoadPolicy.default()`, `.width_for(class)`. |
| `Building` | `id: i64`, `rings: Vec<Ring>`, `height_m: f64`, `min_height_m: f64` | `rings[0]` outer (CCW), remaining rings courtyard holes (CW). |
| `Road` | `id: i64`, `class: str`, `points: Vec<Pt2>` | `class` is the `highway` tag value. |
| `Structures` | `origin: geodesy.LatLon`, `buildings: Vec<Building>`, `roads: Vec<Road>` | Parsed local-metre payload. |
| `Error` | `BadJson`, `MissingElements`, `MissingNode { way_id, node_id }` | Copy + Eq; `Error.message(e) -> str`. |
| `Surface` | `Wall`, `Roof`, `Road` | Copy + Eq. |
| `Tri` | `a, b, c: u32`, `tint: u32`, `surface: Surface`, `building_id: i64` | Copy; `building_id` is 0 for roads and raw prisms. |
| `Tri2` | `a, b, c: u32` | Copy; canonical indices from `triangulate`. |
| `Geometry` | `verts: Vec<geom.Vec3>`, `tris: Vec<Tri>` | Neutral indexed mesh. |

### Public functions

| Signature | Behaviour |
| --- | --- |
| `query_buildings(bbox: geodesy.BBox) -> str` | `[out:json][timeout:25]; way["building"](south,west,north,east); out tags geom;` |
| `query_roads(bbox: geodesy.BBox) -> str` | Same envelope with the reference highway regex `^(motorway\|trunk\|primary\|secondary\|tertiary\|residential\|unclassified\|living_street\|pedestrian\|service)$` and bbox. |
| `parse_overpass(json_text: str, origin: geodesy.LatLon, policy: HeightPolicy) -> Structures fails { Error }` | Parses `node` and `way` elements. `way` geometry comes from `out geom` `geometry` arrays or from `nodes` refs resolved through the `node` table. Applies `policy` to heights/min-heights. |
| `height_of(tags: [Tag], policy: HeightPolicy) -> f64` | Reference `heightOf`: `height` → `building:levels * floor_m + levels_bonus_m` → garage/garages/shed/hut `low_type_m` → roof/carport `roof_type_m` → church/cathedral `tall_type_m` → `default_height_m`. |
| `min_height_of(tags: [Tag], policy: HeightPolicy) -> f64` | `min_height` → `building:min_level * floor_m` → `0`. osmgeo extension (reference ignores min height). |
| `tag_value(tags: [Tag], key: str) -> Option<str>` | First matching tag value (owned). |
| `project(origin: geodesy.LatLon, lat_deg: f64, lon_deg: f64) -> Pt2` | Local east/north metres. |
| `hash32(id: i64) -> u32` | Verbatim reference mix (low 32 bits of id, wrapping u32 multiplies). |
| `tint_index(id: i64, palette_len: u64) -> u64` | `(hash32(id) >>> 16) % palette_len`; 0 for `palette_len == 0`. |
| `ring_signed_area(ring: [Pt2]) -> f64` | Shoelace signed area (positive CCW in east/north). |
| `ring_area(ring: [Pt2]) -> f64` | Unsigned ring area. |
| `polygon_area(rings: [Ring]) -> f64` | Outer area minus hole areas, clamped at 0. |
| `normalize_ring(points: [Pt2], ccw: bool) -> Ring` | Drops consecutive duplicates and repeated closing point, orients winding, no failure. |
| `triangulate(outer: [Pt2], holes: [Ring]) -> Vec<Tri2>` | Ear clipping with hole bridging. Indices address the normalised concatenation (outer first, then holes in order). |
| `extrude_footprint(rings: [Ring], height_m: f64, min_height_m: f64, ground_y: f64) -> Geometry` | Walls (2 triangles per edge, 2 vertices per point) plus ear-clipped roof cap. |
| `extrude_prism(ring: [Pt2], height_m: f64, min_height_m: f64, ground_y: f64) -> Geometry` | `extrude_footprint` for one outer ring. |
| `road_ribbon(points: [Pt2], width_m: f64, lift_m: f64) -> Geometry` | Per segment >= 0.05 m: flat quad, 4 shared verts, 2 triangles, half-width `max(1, width_m)/2`, segment normal (no miters). |
| `build_geometry(structures: Structures, road_policy: RoadPolicy) -> Geometry` | Extrudes buildings (drops footprints with local bbox span < 1.5 m or > 250 m), stamps `tint_index(id, TINT_COUNT)` and id, then appends road ribbons at `ROAD_LIFT_M` with `road_policy.width_for(class)`. |

### Guarantees

- **Pure**: no `needs`, no Fs/Process/UI/network, no renderer imports, no
  panics. Malformed JSON, missing elements, and missing node refs return typed
  `Error` values (`parse_overpass` is the only fallible public function).
- **Height parity**: all 16 reference `heightOf` cases match the executed
  reference TypeScript (including `"12 m"`, `" 9.5 "`, `"perimeter"`-style
  trailing text, `0`/negative fallthrough, and building-type defaults).
- **Hash/tint parity**: `hash32` and `tint_index` match the executed reference
  for ids 0–10 and every fixture way id (21 rows in
  `tests/fixtures/reference_expected.json`).
- **Prism counts**: outer walls emit 2 triangles per ring edge; a convex
  rectangle of 4 edges gives 8 wall triangles + 2 roof triangles and 12
  vertices (8 wall + 4 roof). Wall triangle area sum equals
  `perimeter * (height - min_height)` and roof triangle area sum equals the
  footprint area (including concave L-shapes and courtyard holes).
- **Hole support**: `triangulate` and `extrude_footprint` bridge inner rings
  into the outer polygon; one hole (area-sum 336 m² for 20×20 minus 8×8) and
  two disjoint holes (area-sum 368 m²) are tested; hole walls wind inward.
- **Roads**: ribbon width equals `max(1, width_m)`; short segments < 0.05 m
  are skipped; no miter joins (matching the reference).
- **Determinism**: same id → same hash/tint on every call; no clock, random, or
  ambient state.

### Limits

- **No bottom cap**: reference `ExtrudeGeometry` also emits a ground-facing
  cap; `extrude_footprint` emits walls + roof only (the bottom is coplanar with
  the ground and discarded by the reference scene). Reference total triangles
  = `2*edges + 2*cap_tris`; osmgeo = `2*edges + cap_tris` for a simple outer ring.
- **Relations ignored**: the reference `parseStructures` handles only
  `type === 'way'` with `geometry`; multipolygon relations and tagged nodes are
  skipped (not failed). Courtyard holes therefore come from hand-built
  `Building.rings`, not from Overpass relations.
- **Missing node refs fail the whole document** (`.MissingNode`); the
  reference would render NaN/undefined geometry; osmgeo never does.
- **Triangulation scope**: ear clipping is `O(n²)` per pass with a linear
  rebuild per ear, intended for building footprints (not huge terrain
  polygons). Self-intersecting rings, holes outside the outer ring, and
  overlapping holes are not detected or repaired; an unbridgeable hole is left
  out (its vertices stay unused) rather than panicking.
- **No miter joins or round joins** on road bends, mirroring the reference's
  per-segment normal offsets.
- **Projection approximation**: flat-earth `111320 m/deg` with `cos(lat0)`
  longitude scale (geodesy clamps `cos` at 0.15 near poles; the reference does
  not). Not suitable for survey-grade or antimeridian-crossing work.
- **Exact `parseFloat` parity**: decimal prefixes (`12`, `12.5`, `12 m`,
  `.5`, `12.`, `1e2`, signs, surrounding spaces) are supported; JavaScript's
  `Infinity`/`NaN`/hex-literal quirks are treated as non-finite (fallback to
  the next tag/default), matching the reference's `isFinite` filter.
- **Query coordinate text**: Blood prints integral `f64` bounds with `.0`
  (`41.0`) where JS template literals print `41`; both are valid Overpass QL.
- **Tint output**: `Tri.tint` is the palette index (`u32`), not the packed RGB
  value; wall facade texture phase (the reference's `ox/oy` UV offset) is left
  to the renderer adapter.
- **Building type defaults other than the reference table** fall through to
  `default_height_m` (9 m by default), as in `heightOf`.

## Building tags (`src/bldgtags.blood`, v0.2.0 / v0.2.1)

Neutral interpretation of raw OSM building tags — unit-aware heights, roof shape/direction,
colour/material tables with an HSL sanitiser — without any renderer or policy:

- `metres(raw: str) -> Option<f64>` — `m`, `ft`, `ft'in"` (feet-and-inches) to metres.
- `levels_of(raw: str) -> Option<u32>` — `building:levels` as a level count (>= 1).
- `roof_shape_of(raw: str) -> RoofShape` — the 17 canonical forms of
  `RoofShape { Flat, Gable, Hip, HalfHip, Pyramid, Skillion, Gambrel, Mansard, Round, Dome,
  Onion, Cone, Sawtooth, Saltbox, Butterfly, Spire, Unknown }`; v0.2.1 maps `spire`/`steeple`
  to `Spire`.
- `roof_direction_deg(raw: str) -> Option<f64>` — compass names or degrees clockwise from north.
- `parse_colour(raw: str) -> Option<Rgb>` — `#rgb`/`#rrggbb` hex and named colours
  (`Rgb { r: u8, g: u8, b: u8 }`).
- `material_colour(raw: str) -> Option<Rgb>` / `material_colour_mat(mat: str) -> Option<Rgb>` —
  material-name colour table (brick, slate, copper, …).
- `sanitise_colour(c: Rgb) -> Rgb` — HSL clamp into the renderable range.
- `wall_colour_of(tags: [Tag]) -> Option<Rgb>`, `roof_colour_of(tags: [Tag]) -> Option<Rgb>` —
  tag-derived colour fallbacks (`building:colour`/`building:material` and
  `roof:colour`/`roof:material`).
- `BldgTags { height_m, levels, min_height_m, roof, roof_dir_deg, wall_colour, roof_colour,
  material, is_part, hide_3d }` + `bldg_tags(tags: [Tag]) -> BldgTags` — the aggregate record.

`tests/bldgtags_tests.blood` holds 6 unit tests for these (unit conversion, levels, roof
shapes incl. `Spire`, direction, colour parsing/material table/HSL clamp, aggregate flags).

## Non-goals

Rendering, three.js/micro3d types or shaders, facade/window canvas textures,
aerial fade, network fetching or caching, Overpass endpoint/rate-limit policy,
User-Agent handling, relation multipolygon assembly, elevation/terrain,
parking/POI/address data, or scene lighting.

## Named second consumer

A **3D city viewer / map app** consuming a `.Path ../osmgeo` dep can call
`query_buildings`/`query_roads` (with its own transport), feed the response
text to `parse_overpass`, and upload `build_geometry`'s `Geometry` into its
renderer using `Tri.tint`, `Tri.surface`, and `Tri.building_id` to pick
materials; a **walkability tool** can use only `parse_overpass`/`road_ribbon`
for street widths and footprint rings. osmgeo has no knowledge of either app,
its transport, or its renderer.

## Runnable Example

Exact body of the `readme example` test in `tests/osmgeo_tests.blood` (run from
the repo root):

```sh
blood test . -k "readme example"
```

```blood
test "readme example" {
    let origin = geodesy.LatLon.new(41.8781, -87.6298)
    let bbox = geodesy.bbox_of_radius(origin.lat_deg, origin.lon_deg, 350.0)
    assert query_buildings(bbox).contains("way[\"building\"]")
    let tags: Vec<Tag> = [Tag.new("building", "yes"), Tag.new("height", "12")]
    let policy = HeightPolicy.default()
    let ring = [Pt2.new(0.0, 0.0), Pt2.new(10.0, 0.0), Pt2.new(10.0, 20.0), Pt2.new(0.0, 20.0)]
    let building = Building {
        id: 1001,
        rings: [normalize_ring(ring, true)],
        height_m: height_of(tags, policy),
        min_height_m: 0.0
    }
    let road = Road {
        id: 2001,
        class: "residential",
        points: [Pt2.new(-10.0, 30.0), Pt2.new(40.0, 30.0)]
    }
    let structures = Structures { origin: origin, buildings: [building], roads: [road] }
    let mesh = build_geometry(structures, RoadPolicy.default())
    assert surface_count(mesh, Surface.Wall) == 8
    assert surface_count(mesh, Surface.Roof) == 2
    assert surface_count(mesh, Surface.Road) == 2
    assert tint_index(1001, TINT_COUNT) < TINT_COUNT
    assert approx(surface_area(mesh, Surface.Roof), 200.0, 1.0e-9)
    assert mesh.tris[0].building_id == 1001 || mesh.tris[0].surface == Surface.Wall
}
```

## Testing

```sh
blood check .    # ok: check
blood test .     # ok listed=0 picked=30 executed=30 passed=30 failed=0 skipped=0 refused=0
```

`tests/osmgeo_tests.blood` contains 24 tests (23 plain + 1 seeded `std.Tape`
property test) covering the v0.1.0 parse/geometry surface, and `tests/bldgtags_tests.blood`
holds 6 more for the v0.2.0/0.2.1 building tags (30 tests total):


- Overpass QL query strings (building + road regex, bbox order).
- Fixture parsing: `chicago_block.json` (6 building ways, 2 roads, ignored
  relation + node), parity against `reference_expected.json` (rings, heights,
  bboxes, `hash32`, `tint_index`), `node_refs.json` (node table resolution),
  `missing_node.json` (`.MissingNode`), malformed JSON (`.BadJson`), missing
  `elements` (`.MissingElements`), empty/relation-only documents.
- Height/min-height matrix (16 reference cases + policy injection + clamp).
- Ring normalisation (duplicates, closing point, winding, `polygon_area`).
- Triangulation: rectangle, triangle, concave L-shape, clockwise input, one
  courtyard hole (8 triangles, 336 m²), two disjoint holes (14 triangles,
  368 m²), degenerate input, index validity.
- Prism extrusion: wall/roof counts and area invariants for rectangles,
  concave L-shapes, `min_height`/`ground_y`, courtyard holes, and a seeded
  random-rectangle property test.
- Road ribbons: width/lift, bend quads, short-segment skip, width clamp,
  `RoadPolicy.width_for` table.
- `build_geometry`: tiny (< 1.5 m) and huge (> 250 m) footprints filtered,
  tints/ids stamped, road surfaces and lift, custom road widths.
- README example.

`tests/fixtures/NOTES.md` records which expected values came from an executed
reference/three.js run (`tests/fixtures/reference.mjs`) and which are
geometric derivations checked inside the Blood tests.

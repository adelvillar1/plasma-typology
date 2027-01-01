# typology

Use when a building's measured location-data fields (Overture Maps
`class`/`subtype`/`height`/`num_floors`/`roof_shape`/`has_parts`, linked OSM
tags, containing `landuse`, footprint geometry) must become a deterministic
typology decision — archetype, storeys, height, roof form, pitch, setback,
facade style, material, parts, and an honest data-vs-prior provenance — without
any geometry, renderer, I/O or model call.

Status: **v0.3.1 — metadata fix: `VERSION` was still `"0.1.0"` and `ROOF_COUNT` was still `6` after the v0.3.0 RoofForm expansion (the enum already carried all 13 variants; both now report `"0.3.1"` / `13`). v0.3.0 — `RoofForm` extended with 7 forms (Gambrel, Saltbox, Skillion, HalfHip, Pyramid, Cone, Spire) matching facade v0.12.0 ids 6..12; `roof_name`/`roof_id`/`roof_pitch_deg` (55/35/15/32/40/45/60°) and `parse_roof_shape` (gambrel, saltbox/salt_box/double_saltbox, skillion/lean_to/shed, half_hipped/half-hipped, pyramid/pyramidal, cone, spire; skillion no longer maps to Flat; pyramidal no longer maps to Hip). v0.2.0 — neighbourhood height inference (`src/heights.blood`): `median`, `HeightCell`/`HeightPrior`, `prior_from_cell` (usual = median when >11 known and >50 % known), `cell_index`, `guess_height` (usual × 0.7..1.3 clamp 4.5..30 or area+town prior, isolated sqrt(area) cap, deterministic via seed), `shed_like`, `wall_hidden` (party wall), `under_stack`, `eubucco_adjust` (0.40 coverage, ×1.2 floor-only). v0.1.0** (Blood 0.0.19, macOS arm64). Pure L1 library: no `needs`, no
filesystem/network/GPU, no RNG state. The only `fails` is `std.json.Bad` on the
optional `parse_buildings_json`. Dependencies: `geom` (`geom.Rect` for ring
bounds), `geodesy` (`metres_per_deg_lat` / `metres_per_deg_lon` for the local
frame helper). Units: metres, degrees; footprint vertices in local metres
(x east, z south — the `osmgeo` frame). Deterministic: identical input →
identical `TypologySpec` on every call and machine; variety (gable/hip 60/40,
setback bucket, porch/garage flags, regional style roll) comes from
`hash_str(inp.id)`.

Known issues and limits: [`docs/known-issues.md`](docs/known-issues.md) (KI-1+).

## Contract

Everything lives in `namespace typology` (one file, `src/typology.blood`).

### Enums and names

- `Archetype { DetachedHouse, SemiTerrace, LowRiseApartment, MidRiseOffice,
  GlassTower, WarehouseShed, Civic, OutbuildingGarage, Parking, Unknown }`
  (`ARCHETYPE_COUNT = 10`), `archetype_name(a) -> str`,
  `archetype_index(a) -> u64`.
- `RoofForm { Flat, Gable, Hip, SawTooth, Mansard, DfHip, Gambrel, Saltbox, Skillion, HalfHip, Pyramid, Cone, Spire }` (`ROOF_COUNT = 13`),
  `roof_name(r) -> str` (`"df_hip"` for `DfHip`), `roof_index(r) -> u64`.
- `Style { Brick, Render, Glass, Grid, Warehouse, Civic, Siding }`
  (`STYLE_COUNT = 7`), `style_name(s) -> str`, `style_index(s) -> u64`.
- `Material { Brick, Render, Glass, Stone, Metal, Wood, Siding }`,
  `material_name(m) -> str`.
- `VERSION = "0.3.1"`, `version() -> str`.

### Input / output

```blood
pub struct TypologyInput {
    pub id: str                       // building id; seeds every variety hash
    pub class: Option<str>            // Overture class
    pub subtype: Option<str>          // Overture subtype
    pub osm_building: Option<str>     // linked OSM building=* tag
    pub levels: Option<u32>           // OSM building:levels
    pub height_m: Option<f64>         // Overture height (or OSM height)
    pub num_floors: Option<u32>       // Overture num_floors
    pub roof_shape: Option<str>       // explicit roof:shape / roof_shape
    pub landuse: Option<str>          // containing OSM landuse tag
    pub footprint_area: f64           // m2 (ring_area)
    pub obb_fill: f64                 // ring area / OBB area, 0..1 (rect_fill)
    pub storeys_context: Option<u32>  // caller block context (fallback only)
    pub has_parts: bool               // Overture has_parts
    pub min_height_m: Option<f64>     // Overture min_height
    pub region_name: str              // "chicago" | "golden" | generic
}
pub fn TypologyInput.empty(id: str) -> TypologyInput

pub struct TypologyParts { tower, podium, garage, porch, rear_extension: bool }
pub fn TypologyParts.none() -> TypologyParts

pub struct TypologySpec {
    archetype: Archetype, storeys: u32, height_m: f64, roof_form: RoofForm,
    roof_pitch_deg: f64, setback_m: f64, style: Style, material: Material,
    parts: TypologyParts, from_data: bool, sources_mask: u32
}
pub fn resolve(inp: TypologyInput) -> TypologySpec
```

Provenance bits: `SRC_CLASS 1`, `SRC_SUBTYPE 2`, `SRC_OSM_BUILDING 4` (only a
specific tag, never `yes`), `SRC_LEVELS 8`, `SRC_HEIGHT 16`, `SRC_FLOORS 32`,
`SRC_ROOF 64`, `SRC_LANDUSE 128`, `SRC_PARTS 256`, `SRC_CONTEXT 512`;
`SRC_EXPLICIT_MASK = 255` (class, subtype, specific OSM building tag, levels,
height, num_floors, roof_shape, landuse). **`from_data` = at least one
`SRC_EXPLICIT_MASK` bit set** — the building was resolved using some explicit
location data (the plan AC definition). `has_parts` and `storeys_context` are
not "data" for that definition.

### Resolver functions

- `map_tag(tag, storeys, area_m2, height_m) -> Option<Archetype>` — one tag
  mapping table (below).
- `resolve_archetype(inp) -> Archetype`, `resolve_storeys(inp) -> u32`,
  `resolve_height(inp, archetype, storeys) -> f64`.
- `roof_form(inp, archetype, storeys) -> RoofForm`,
  `roof_prior(archetype, obb_fill, area_m2, storeys, seed) -> RoofForm`,
  `parse_roof_shape(Option<str>) -> Option<RoofForm>`,
  `roof_pitch_deg(r) -> f64`.
- `resolve_setback(archetype, seed) -> f64`,
  `resolve_style(archetype, region_name, seed) -> Style`,
  `material_of(style) -> Material`, `resolve_parts(inp, archetype, seed) -> TypologyParts`.
- `archetype_prior_storeys(a) -> u32`, `sources_mask(inp) -> u32`.
- `stores_from_height(height_m) -> u32` = `round(h / 3.1)` clamped 1..200;
  `height_from_storeys(storeys) -> f64` = `storeys * 3.1` (the resolver adds the
  archetype roof allowance on top when the height is inferred).
- `sample_bundle_summary(xs: [TypologyInput]) -> BundleSummary { n,
  from_data_count, from_data_fraction, archetype_hist: [u64; 10],
  roof_hist: [u64; 6], style_hist: [u64; 7] }` (histograms indexed by
  `archetype_index` / `roof_index` / `style_index`),
  `from_data_fraction(xs: [TypologyInput]) -> f64`.
- `parse_buildings_json(text: str, region_name: str) -> Vec<TypologyInput>
  fails { std.json.Bad }` — reads a `tools/loc_bake` `buildings.json` bundle:
  Overture `levels` → `num_floors`; `osm.levels` → `levels`; `osm.building` →
  `osm_building`; `rings[0][0]` → footprint ring → `footprint_area` /
  `obb_fill`; `osm.height` used only when top-level `height_m` is absent;
  `roof_shape` top-level or `osm.roof_shape`.

### Footprint helpers and local frame

- `FootPt { x, z }`, `FootPt.new(x, z)`; `ring_area(ring) -> f64` (abs shoelace),
  `ring_signed_area`, `ring_perimeter`, `footprint_area(ring)`.
- `ring_bounds(ring) -> geom.Rect` (axis-aligned bounds).
- `convex_hull(pts) -> Vec<FootPt>` (Andrew monotone chain),
  `obb_of(ring) -> FootObb { cx, cz, w, h, angle, area }` (minimum-area
  oriented box over hull edges; `w >= h`; `angle` = atan2(z, x) of the w axis),
  `rect_fill(ring) -> f64` = `ring_area / obb.area` clamped 0..1.
- `Frame { lat_deg, lon_deg, m_per_deg_lat, m_per_deg_lon }`,
  `frame_from_center(lat_deg, lon_deg)`, `frame_origin(f) -> geodesy.LatLon`,
  `frame_project(f, lat_deg, lon_deg) -> FootPt` (x east, z south).
- `hash_u64(a, b, c) -> u64` (SplitMix-style mixer), `hash_str(s) -> u64`
  (FNV-1a 64 + `hash_u64`), `pct(seed, salt) -> u64` (`hash % 100`).

## Rules

### Archetype (Overture `class` → `subtype` → OSM `building=*` → `landuse` + height band)

| Tag group | Archetype |
|---|---|
| `office`, `commercial`, `retail`, `hotel`, `mixed_use`, `supermarket`, `bank`, `mall`, `shop`, `brewery`, `cinema`, `theatre`, `restaurant`, `entertainment` | `MidRiseOffice` → `GlassTower` when height ≥ 45 m or storeys ≥ 13 |
| `apartments`, `dormitory`, `barracks`, `block` | `LowRiseApartment` → `GlassTower` at ≥ 45 m / ≥ 13 storeys |
| `residential`, `dwelling`, `building` | `DetachedHouse` when area ≤ 280 m² and ≤ 2 storeys, else `LowRiseApartment` (tower promotion as above) |
| `house`, `detached`, `bungalow`, `villa`, `farm`, `residential_hall` | `DetachedHouse` |
| `terrace`, `semidetached_house`, `semidetached`, `semi` | `SemiTerrace` |
| `industrial`, `warehouse`, `storage`, `factory`, `hangar`, `manufacture`, `works`, `depot` | `WarehouseShed` |
| `shed` | `OutbuildingGarage` when area < 250 m², else `WarehouseShed` |
| `service` | `OutbuildingGarage`, or `WarehouseShed` when area ≥ 500 m² / ≥ 3 storeys |
| `garage`, `garages`, `carport`, `roof`, `outbuilding`, `barn`, `cabin`, `farm_auxiliary`, `hut`, `kiosk`, `security_booth`, `elevator`, `toilets`, `storage_tank` | `OutbuildingGarage` |
| `parking`, `parking_entrance`, `garages`, `carports` | `Parking` |
| `university`, `school`, `college`, `kindergarten`, `church`, `chapel`, `civic`, `public`, `government`, `townhall`, `hospital`, `library`, `museum`, `community_centre`, `religious`, `place_of_worship`, `train_station`, `transportation`, `fire_station`, `police`, `post_office`, `sports_hall`, `stadium`, `shelter`, `courthouse`, `prison`, `military` | `Civic` |

`landuse` fallback for untyped (`yes`/blank) buildings:
`industrial`/`railway`/`port`/`construction`/`quarry`/`landfill` →
`WarehouseShed` (area ≤ 200 m² and ≤ 1 storey → `OutbuildingGarage`);
`garages` → `Parking`; `residential`/`dormitory`/`allotments` → `DetachedHouse`
when area ≤ 280 m² and ≤ 2 storeys, `LowRiseApartment` when area ≤ 420 m² and
≤ 2 storeys, `LowRiseApartment` otherwise (tower at ≥ 45 m / ≥ 13 storeys);
`commercial`/`retail`/`mixed_use`/`office`/`hotel` → `MidRiseOffice` (tower
promotion); `university`/`school`/`college`/`religious`/`cemetery`/`education`/
`institutional` → `Civic`; `parking` → `Parking`; grass/forest/meadow/farmland/
orchard/vineyard/recreation_ground/village_green/pitch/park/greenfield →
`OutbuildingGarage` (≤ 250 m²) else `Civic`.

No usable class, specific OSM tag or landuse → height / footprint band:
≥ 45 m or ≥ 13 storeys → `GlassTower`; ≥ 5 storeys or ≥ 15 m → `MidRiseOffice`;
≥ 1000 m² and ≤ 2 storeys → `WarehouseShed`; ≤ 250 m² and ≤ 2 storeys →
`DetachedHouse`; ≤ 450 m² and ≤ 3 storeys → `LowRiseApartment`; else
`MidRiseOffice`; area ≤ 1 m² with nothing else → `Unknown`.

### Storeys and height

`resolve_storeys`: `num_floors` → `levels` → `round(height_m / 3.1)` →
`storeys_context` → archetype prior (house 2, semi 2, apartment 3, midrise 4,
tower 10, warehouse 1, civic 2, outbuilding 1, parking 1, unknown 2); clamped
1..200. `resolve_height`: explicit `height_m` if > 0, else
`storeys * 3.1 + roof_allowance` (house/semi 2.5, apartment 0.8, midrise 0.6,
tower 1.2, warehouse 0.4, civic 1.2, outbuilding 0.5, parking 0.2, unknown 0.8).

### Roof form (policy from spike 0b/0b.1)

Explicit `roof_shape` (`flat`/`skillion`→Flat, `gabled`/`gable`/`gambrel`/
`saltbox`→Gable, `hipped`/`hip`/`pyramidal`/`half-hipped`→Hip, `sawtooth`/
`saw_tooth`→SawTooth, `mansard`/`side_hipped`→Mansard) wins; otherwise:

| Archetype | Prior |
|---|---|
| DetachedHouse, SemiTerrace | fill ≥ 0.90 → OBB `Gable` 60 % / `Hip` 40 % (`pct(seed, 1)`); fill < 0.90 → `DfHip` (distance-field hip) |
| OutbuildingGarage | fill ≥ 0.90 → `Gable` 55 % / `Hip` 45 %; else `Flat` |
| LowRiseApartment | `Mansard` 15 % (`pct(seed, 2)`) when fill ≥ 0.90 and ≤ 4 storeys; else `Flat` |
| WarehouseShed | `SawTooth` 25 % (`pct(seed, 3)`) when area ≥ 1500 m²; else `Flat` |
| Civic | area < 1200 m² and ≤ 3 storeys → OBB `Gable` 60 % / `Hip` 40 % (fill ≥ 0.90) or `DfHip`; else `Flat` |
| MidRiseOffice, GlassTower, Parking, Unknown | `Flat` |

Pitch: Flat 0°, Gable 35°, Hip 30°, SawTooth 20°, Mansard 65°, DfHip 30°.

### Setback, style, material, parts

Setback: house 4/5/6 m (`4 + seed % 3`), semi 3.0, apartment 2.5, midrise
0.5/1.0/1.5, tower 0.5, civic 2.0, warehouse 3.0, outbuilding 1.0, parking 0.5,
unknown 1.5.

Style (`pct(seed, 4)`): houses/outbuildings — Chicago `Brick` 75 % / `Render`
25 %, Golden `Siding` 55 % / `Render` 45 %, generic `Render` 40 / `Brick` 30 /
`Siding` 30; apartment — Chicago `Brick` 70 / `Render` 30, Golden 50/50,
generic 60/40; midrise `Grid`; tower `Glass`; warehouse `Warehouse`; civic
`Civic`; parking/unknown `Render`. Material: Brick→Brick, Render→Render,
Glass→Glass, Grid→Stone, Warehouse→Metal, Civic→Stone, Siding→Siding
(`Material.Wood` reserved, not produced).

Parts: `GlassTower` → tower + podium (podium when `has_parts`, `min_height_m`
≥ 4, or area ≥ 1400 m²); `MidRiseOffice` → podium when `has_parts` or
`min_height_m` ≥ 4; `DetachedHouse` → porch 60 % (`pct(seed, 5)`), attached
garage 25 % (`pct(seed, 6)`, area ≥ 110 m²), rear extension 20 %
(`pct(seed, 7)`); `SemiTerrace` → porch 50 %, rear extension 30 %.

## Non-goals

- **No geometry.** The library decides labels/numbers/parts flags only; facade
  and flora own meshes, roofs, UV fit, openings, LOD, materials.
- No renderer vocabulary (no colours, textures, draw calls, GPU types), no
  app/sky/place names, no file/network I/O, no LLM or decision-model call.
- No RNG state; no mutation of inputs; no caching.
- Not a data source: it never fetches Overture/OSM; the bundle comes from
  `tools/loc_bake` (app repo) and is parsed by `parse_buildings_json` or by a
  consumer's own loader.

## Named second consumer

Any OSM/Overture city renderer or test-data builder that needs building
classes: e.g. the Skies Above app's `sky.data.loc` + ground pass (Phase 5
`build_osm_ground_typed`) and a headless city-mesh test harness can call
`parse_buildings_json` + `resolve` directly. No app-specific type is required.

## Example

```blood
let text = std.sys.Fs.read_text("tests/fixtures/loc/chicago/buildings.json")?
let xs = typology.parse_buildings_json(text, "chicago".clone())?
let spec = typology.resolve(xs[0u64].clone())
// spec.archetype == MidRiseOffice, storeys 5, height 15.3, roof Flat, style Grid, material Stone,
// setback 0.5..1.5, from_data true
let s = typology.sample_bundle_summary(xs.view_of())
// s.n == 192, s.from_data_count == 189, s.from_data_fraction == 0.984375
```

## Testing

`tests/typology_tests.blood` (9 tests) + `tests/heights_tests.blood` (4) — run from the
package root because the fixture-reading tests resolve `tests/fixtures/` relative to it:
`blood check .` + `BLOOD_TEST_TIMEOUT_MS=60000 BLOOD_NO_VERDICT_CACHE=1 blood test tests
--release` → 13/13 fresh. Coverage: version/enum tables, footprint helpers,
storeys/height priority, archetype rules, roof rules, style/material/setback/
parts, provenance mask + from_data, the four real bundles, parse mapping +
determinism. Fixtures are copies of the app's Wave 11 `tests/fixtures/loc/<site>/buildings.json`
(provenance + sha256 in `tests/fixtures/loc/NOTES.md`).

### Four-site fixture summary (measured, v0.1.0)

| Site | n | from_data | building-level explicit* | house | apartment | midrise | tower | warehouse/shed | civic | outbuilding | parking | gable / hip / DF hip | top styles |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| chicago | 192 | 189 (98.4 %) | 178 (92.7 %) | 3 | 3 | 58 | 46 | 0 | 34 | 43 | 5 | 30 / 21 / 4 (flat 137) | grid 58, glass 46, brick 34, civic 34 |
| chicago_res | 493 | 491 (99.6 %) | 448 (90.9 %) | 290 | 119 | 49 | 1 | 8 | 10 | 13 | 0 | 153 / 109 / 48 (flat 176, mansard 7) | brick 311, render 114 |
| chicago_ind | 70 | 70 (100 %) | 64 (91.4 %) | 28 | 1 | 0 | 0 | 23 | 0 | 18 | 0 | 22 / 16 / 4 (flat 25, saw-tooth 3) | brick 40, warehouse 23 |
| golden | 233 | 227 (97.4 %) | 204 (87.6 %) | 95 | 16 | 93 | 0 | 1 | 11 | 13 | 3 | 55 / 37 / 25 (flat 115) | grid 93, siding 63, render 57 |

\* `building-level explicit` = `from_data` excluding the `landuse` bit. All four
sites clear the ≥ 70 % AC; the share is high because `landuse` is nearly
universal (162 / 480 / 70 / 216 buildings) and Overture `height` covers
56.8 / 88.2 / 91.4 / 63.5 %. chicago_ind warehouse+outbuilding footprint area
= 137,378 / 139,954 m² = **98.2 %** of the disc; chicago_res 469 / 493 = 95.1 %
of resolved buildings are ≤ 3 storeys (24 higher: mid-rise commercial, one
promoted tower, larger warehouses — see KI-3); golden has 47 of its 93
`MidRiseOffice` buildings under 12 m (commercial-landuse untyped low boxes, KI-2).

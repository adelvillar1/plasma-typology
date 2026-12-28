# Known issues — typology v0.1.0

## Burn-down status (2026-12-28)

7 KI rows (KI-1..KI-7) — 0 open, 7 accepted/documented.
Version v0.1.0 (Blood 0.0.19, macOS arm64); evidence: fresh workspace copy
`blood check .` ok, `BLOOD_NO_VERDICT_CACHE=1 blood test . --release`
**9/9 passed**; fixtures `tests/fixtures/loc/<site>/buildings.json` (copies of
the app Wave 11 bundles, provenance `tests/fixtures/loc/NOTES.md`).

### Open (0)

### Fixed (0)

### Verified / resolved by investigation (0)

### Accepted / documented (7)

- **KI-1 — Roof form is a prior, not data.** Overture `roof_shape` is null on
  every building at all four sites (measured, app `tests/fixtures/loc/NOTES.md`)
  and OSM `roof:shape` is present on 12 `chicago_res` buildings only, so every
  roof form in the bundles is the archetype prior (`Gable`/`Hip`/`DfHip` by
  deterministic hash, `Flat`, `SawTooth`, `Mansard`). When a consumer receives
  a real `roof_shape` (`flat`/`gabled`/`hipped`/`sawtooth`/`mansard`/…) the
  explicit value wins (`parse_roof_shape`).
- **KI-2 — Overture class gaps / `landuse` is coarse.** `chicago_res` has class
  on 20.1 % of buildings, `chicago_ind` 27.1 %, `golden` 44.2 % (Loop 81.2 %).
  Untyped (`yes`) buildings are resolved by containing `landuse` + height band,
  so `landuse=commercial` low boxes become `MidRiseOffice`: 47 of golden's 93
  mid-rise assignments are under 12 m (likely low retail/workshop boxes) and
  residential fringe houses on `landuse=residential` in `chicago_ind` (28) come
  out as `DetachedHouse`. The resolver has no "low-rise retail" archetype.
- **KI-3 — Storey inference error.** Storeys come from Overture `num_floors` →
  OSM `levels` → `round(height / 3.1)` → `storeys_context` → archetype prior.
  Height-derived storeys inherit the 3.1 m floor assumption: a 12.3 m building
  becomes 4 storeys; `chicago_res` has 24 / 493 buildings resolved above 3
  storeys (mid-rise commercial, one promoted tower, taller warehouses), 469 / 493
  (95.1 %) are ≤ 3. Golden's 29.2 % `levels` coverage means most storeys are
  height-derived there. No floor-to-floor variation, parapet or roof-height
  correction.
- **KI-4 — Setback, porch/garage/rear-extension and style variety are hash
  priors.** `resolve_setback` is a one-metre bucket per archetype (`4 + seed % 3`
  for houses, 0.5–1.5 for mid-rise), `resolve_parts` draws porch 60 % / garage
  25 % / rear extension 20 % from `hash_str(id)` salts, and the style roll is a
  regional probability table (Chicago brick, Golden siding/render). They are
  deterministic and plausible, not measured. `has_parts` / `min_height_m` are
  the only part data (Loop only: 8 buildings, 44 part rows).
- **KI-5 — `from_data` is a broad definition.** Per the plan AC, `from_data` is
  true when any explicit field (class, subtype, specific OSM `building` tag,
  levels, height, num_floors, roof_shape, `landuse`) is present. Because
  `landuse` is nearly universal (162 / 480 / 70 / 216 buildings) the measured
  shares are 98.4 / 99.6 / 100 / 97.4 %. Excluding the `landuse` bit the
  building-level shares are 92.7 / 90.9 / 91.4 / 87.6 %. Neither number claims
  the *archetype* came from a specific type tag — read `sources_mask` for which
  fields actually contributed.
- **KI-6 — Tower promotion and parts are heuristic.** `GlassTower` is promoted
  from commercial / apartment / residential groups at ≥ 45 m or ≥ 13 storeys
  (46 Loop buildings, 1 in `chicago_res`); podium = `has_parts` or
  `min_height_m` ≥ 4 m or area ≥ 1400 m² (8 Loop buildings carry real part
  rows; the rest is the base-size rule). Real podium/tower splits need the
  Overture `building_part` geometry, which is not part of `TypologyInput`.
- **KI-7 — `id` seeds variety, so identical buildings differ.** Gable/hip
  60/40, setback bucket, porch/garage flags and the style roll all hash
  `TypologyInput.id`; two identical footprints with different ids resolve to
  different roof forms. Callers that need a canonical single answer can pass a
  synthetic id (or the same id for the same building) — determinism per id is
  guaranteed (`hash_str`), cross-id equality is not intended.

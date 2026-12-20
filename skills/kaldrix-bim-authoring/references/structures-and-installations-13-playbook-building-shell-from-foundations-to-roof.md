## Playbook: Building shell from foundations to roof

Shell systems (footings, ring beams, lintels, sills, plinth, gutters, stairs, railings, chimney) are construction
systems on a floor; the backend computes parts, quantities and warnings at read time. Managed kinds are created and
removed by the backend from building technology and geometry — never create them; disable them instead.

1. `set_building_construction` — `technology` (MASONRY / TIMBER_FRAME / REINFORCED_CONCRETE), `foundation`
   (STRIP_FOOTING / RAFT / NONE; RAFT gives a managed RAFT_FOUNDATION), `groundLevel`. Once the outline exists,
   `set_ground_floor_build_up` puts the matching ground-floor build-up (on grade or on raft) on the lowest floor slabs.
   - Foundation outline: footings / raft follow the building outline by default. `set_foundation_outline` sets an own
     outline (perimeter footings along its edges, raft = outline + overhang); omit the outline argument, rather than sending null, to follow the building outline again.
   - Foundation wall: `update_construction_system` on STRIP_FOOTING with `params.footing.wallHeight` (from footing top;
     default up to level 0) and `wallMaterial` (CONCRETE_BLOCK default, EXPANDED_CLAY_BLOCK — block count in pcs plus
     mortar; MONOLITHIC_CONCRETE — concrete m³ plus two-sided formwork). Summary: `wallCourses`, `blockCount`.
2. Outline, floors and partitions per `kaldrix://projects/house-building-workflow` (`set_building_outline`,
   `create_building_floor`, openings with `add_openings_by_intent`).
3. `list_construction_systems` per floor — managed systems appear on their own; adjust with
   `update_construction_system` (`params`, per-wall `overrides`, `enabled=false`). Single lintel: `set_opening_lintel`.
4. Stairs / chimney / railings: `preview_construction_system` → `create_construction_system` (keep `createOpenings`
   true: stairwell in the ceiling and floor above, chimney openings through slabs and roof planes). Warning
   `fix = CUT_OPENINGS` = missing stairwell/chimney opening: add with `add_slab_opening` (kind STAIRWELL or CHIMNEY).
   Railing around a stairwell on the upper floor: `placement.host = STAIRWELL`.
   - Chimney `params.chimney.construction`: SYSTEM_CERAMIC (default; block + ceramic pipe + wool), MASONRY_BRICK (solid
     brick; channels `sectionWidth` × `sectionDepth` or a STAINLESS_STEEL liner with `diameter`) or STEEL_TWIN_WALL
     (insulated pipe, smoke / flue-gas flues only — VENTILATION → `CHIMNEY_FLUE_KIND_UNSUPPORTED`). `flues` in row
     order, e.g. `[{kind: SMOKE, diameter: 180}, {kind: VENTILATION}]`.
   - Leave `sizeX` / `sizeY` empty — backend sizes the shaft (system smoke + ventilation 0.50 × 0.36 m; smaller →
     `CHIMNEY_TOO_SMALL`). Leave `heightAboveRoof` empty for the required minimum (summary `aboveRoofMin`; lower →
     warning `CHIMNEY_BELOW_MINIMUM`). Options: `aboveRoofFinish` CLINKER / PLASTER / NONE, `cap`, `plasterInside`,
     `sweepAccess` (null = on for roofs steeper than 12°), `foundationPad`.
   - Chimney slab openings belong to it (`ownerSystemId`): move/resize the chimney, not the opening
     (`SLAB_OPENING_OWNED_BY_SYSTEM`; same for a stairwell cut by stairs — update/remove the stairs; renaming the
     opening is allowed). Flashing is counted once per chimney (part `CHIMNEY_FLASHING`), not per roof opening.
5. Attic: `set_floor_roof_space` (USABLE / NON_USABLE, `kneeWallHeight`) **before** `create_roof`; changing it later
   rebuilds a roof created from the outline (a hand-drawn roof → `ROOF_SPACE_ROOF_EXISTS`).
6. `create_roof` on the highest floor; a lower floor may get its own roof over the part not covered by a higher storey.
7. Roof framing (`preview_framing_system` → `create_framing_system` `ROOF_RAFTERS`). Warning
   `framing.warning.roofSupportHeights` → `fit_roof_to_wall_plates` (rebuilds the roof onto the wall crown;
   `projects.write`, `projects.delete` and user-approved `confirm=true`).
8. `validate_project_geometry` — `CONSTRUCTION_*` warnings (e.g. `CONSTRUCTION_STOREYS_WITHOUT_STAIRS`).
9. Estimate: `install_construction_starter_pack`, services with a part role (`CONSTRUCTION_*` rules), then
   `review_estimate_against_model` → `uncoveredShellSystems` = shell systems without a position.

### Estimate reinforcing steel

1. Read `get_project_reinforcement` with `projectId` (`projects.read`). The project defaults cover `EXTERNAL_WALL`,
   `LOAD_BEARING_WALL`, `PARTITION_WALL`, `BASEMENT_WALL`, `BEAM`, `POST`, `SLAB` and `RAFT`. These rates estimate
   steel quantities in kg/m³ of reinforced concrete. Bar sizes and spacing require a structural design.
2. For one reinforced concrete wall, beam or post, include `elementId` on both read and write. Use the `wallId`
   from `get_floor_detail` or `memberId` from `list_structures`. Match the returned `reinforcementRate.target`.
   Check the effective `ratio`, its `source` (`SYSTEM`, `PROJECT` or `ELEMENT`) and `inheritedRatio`, the value after
   a reset. If an element is missing or ineligible, check its ID and material. Never retry by dropping its ID.
3. Use `set_project_reinforcement` (`projects.write`) with the reviewed `modelVersion` as `expectedModelVersion`.
   Set one `target` at a time. Send either `ratio` from 0 to 300 or `reset=true`. Zero explicitly estimates no steel.
   For example, to change the project beam rate, send `target: "BEAM"` and the agreed `ratio`, omitting `elementId`.
   Check the returned rates and version. If the model changed, read and review it again before writing.
4. Project changes preserve local overrides. To restore inheritance on a building's slabs, use
   `set_building_construction` with `slabReinforcementRatioAuto=true` after user confirmation. For its raft, use
   `update_foundation` with `automatic: ["RAFT_REINFORCEMENT_RATIO"]`.

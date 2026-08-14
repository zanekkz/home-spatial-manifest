---
name: home-spatial-manifest
description: >
  Maintain the authoritative spatial source of truth for a real-home 3D
  project. Extract, validate, preserve, and update dimensions, positions,
  rotations, room relationships, and stable object IDs independently from
  stylized or optimized visual assets. Use when importing, analyzing,
  rebuilding, moving, or validating SketchUp, GLB, or GLTF home models.
---

# Home Spatial Manifest

Use this skill for the factual spatial model of the user's real home. It covers imported-model analysis, dimension extraction, architecture and furniture changes, stable IDs, storage relationships, manifest creation, conflict handling, and validation.

The manifest describes what the home actually is. Visual models may change, but verified spatial data must remain trustworthy.

## Three-layer architecture

Keep these layers separate:

1. **Spatial data** — dimensions, positions, rotations, room relationships, object identities, and architecture. Authoritative source: `/data/home-manifest.json`.
2. **Source model** — the original imported model under `/models/original/`, used as measurement evidence. Do not silently modify or overwrite it.
3. **Visual assets** — optimized or stylized render assets under `/models/stylized/`. They may be rebuilt, replaced, simplified, or assigned LODs without changing spatial truth.

## Evidence priority and uncertainty

When determining a real dimension, use this order:

1. User-provided or user-verified measurement.
2. Verified measurement from the original source model.
3. Existing verified value in `home-manifest.json`.
4. Reliable inference from original-model geometry.
5. `needs_review` when evidence is insufficient.

Never infer real dimensions from screenshots, perspective views, stylized models, visual appearance, typical product sizes, or arbitrary viewport scaling. Unknown but explicitly identified is correct; precise-looking fabricated values are not.

## Units and coordinates

Use millimeters for physical dimensions. Do not mix mm, cm, m, or inches within physical dimension records. Convert imported units explicitly and record the source unit and factor:

```json
{
  "sourceUnit": "m",
  "dimensionUnit": "mm",
  "conversionFactor": 1000
}
```

Runtime transforms may use meters if required by the renderer, but document the distinction. Use one documented world coordinate system for the entire home; do not create unrelated room coordinate systems.

```json
{
  "coordinateSystem": {
    "up": "Y",
    "unit": "m",
    "originDescription": "Home world origin"
  },
  "units": {
    "dimensions": "mm",
    "position": "m",
    "rotation": "deg"
  }
}
```

## Manifest location and structure

Use one manifest at `/data/home-manifest.json` unless there is a documented architectural reason for another one. Create it when absent; do not create competing manifests.

```json
{
  "schemaVersion": "1.0",
  "units": { "dimensions": "mm", "position": "m", "rotation": "deg" },
  "coordinateSystem": {
    "up": "Y",
    "unit": "m",
    "originDescription": "Home world origin"
  },
  "rooms": {},
  "architecture": {},
  "objects": {}
}
```

Schema changes must remain backwards traceable. Never silently discard spatial information during migration.

## Rooms and architecture

Give important rooms stable, semantic, readable IDs such as `living_room`, `kitchen`, `master_bedroom`, `master_bathroom`, `guest_bathroom`, `balcony`, and `storage`.

Record room dimensions and measurement metadata. Record relevant walls, doors, windows, floors, ceilings, columns, openings, steps, and built-ins. For doors and windows preserve both physical dimensions and their position within the wall or room.

```json
{
  "master_bathroom": {
    "name": "Master Bathroom",
    "realDimensions": { "width": 2400, "length": 3100, "height": 2400 },
    "measurement": { "source": "original_model", "confidence": "high" }
  }
}
```

## Objects and stable IDs

Give every important, interactive, or dimensionally meaningful object a stable semantic ID. Examples: `kitchen_counter_left_01`, `kitchen_sink_01`, `dining_table_01`, `living_room_sofa_01`, `master_bathroom_vanity_01`.

Do not use `Object001`, `Mesh004`, `Group23`, temporary mesh UUIDs, or generated node IDs as permanent application identifiers. Keep original mesh/node names separately under `source.node`. Once an ID is used by application data, do not rename it casually.

At minimum classify objects as:

- architecture: wall, door, window, floor, ceiling, opening
- fixed furniture: built-in cabinet, kitchen cabinet, wardrobe, vanity, countertop, shelving
- fixtures: sink, toilet, shower, faucet, bathtub
- appliances: refrigerator, washer, dryer, dishwasher, oven, cooktop, television
- movable furniture: sofa, bed, table, chair, desk, coffee table
- decoration: lamp, plant, rug, artwork, storage box, decorative object

Example object record:

```json
{
  "master_bathroom_vanity_01": {
    "name": "Master Bathroom Vanity",
    "room": "master_bathroom",
    "type": "cabinet",
    "realDimensions": { "width": 800, "depth": 650, "height": 850 },
    "transform": { "position": [1.42, 0, 2.18], "rotation": [0, 90, 0] },
    "measurement": {
      "source": "original_model",
      "method": "local_bounding_box",
      "confidence": "high"
    },
    "source": { "model": "/models/original/home.glb", "node": "Bathroom_Vanity_001" },
    "visual": { "asset": null }
  }
}
```

## Measuring imported models

Do not blindly use a world-axis-aligned bounding box. Imported SketchUp, GLB, and GLTF scenes may contain nested groups, local transforms, rotations, non-uniform or mirrored scale, parent transforms, and unexpected pivots.

Prefer the object's meaningful local-space bounding box and account for the complete transform hierarchy. Inspect local geometry, local/parent/world transforms, scale, rotation, and unit conversion before accepting dimensions. Store actual width, depth, and height, not the world AABB of a rotated object.

Supported measurement sources:

- `user_verified`
- `user_provided`
- `original_model`
- `manufacturer_spec`
- `inferred`

Supported methods:

- `explicit_measurement`
- `local_bounding_box`
- `geometry_analysis`
- `component_dimensions`
- `manual_verification`

Use confidence values `verified`, `high`, `medium`, and `needs_review`.

## Traceability and visual mapping

When possible, link every measured object to its original source geometry:

```json
{
  "source": {
    "model": "/models/original/home.glb",
    "node": "Bathroom_Vanity_001"
  },
  "visual": {
    "asset": "/models/stylized/master_bathroom_vanity_01.glb"
  }
}
```

The manifest owns `realDimensions`, `transform`, `room`, and spatial relationships. `visual.asset`, materials, LOD, stylization, and render-scale adjustments describe representation only. A stylized asset must remain spatially compatible with the real object.

## Stylization, furniture, and storage rules

Before stylization, low-poly conversion, proxy replacement, or optimization:

1. Check whether the object exists in the manifest.
2. If absent, record its original dimensions and transform first.
3. Assign and preserve a stable ID.
4. Preserve source traceability.
5. Only then modify or replace visual geometry.

For new real-world furniture, determine actual dimensions before or alongside placement; use `needs_review` when unknown. Do not treat viewport scaling as real size.

Storage-capable furniture must remain independently addressable. Application storage data should reference stable furniture and compartment IDs, not temporary mesh UUIDs:

```json
{
  "storage": {
    "enabled": true,
    "compartments": [
      { "id": "drawer_01", "name": "Top Drawer" },
      { "id": "drawer_02", "name": "Bottom Drawer" }
    ]
  }
}
```

## Conflicts and validation

Never silently choose between disagreeing sources. Report the manifest value, model value, difference, and source of each. Preserve a `user_verified` value unless the user explicitly corrects it; report discrepancies instead of overwriting it with automated measurements.

After substantial model changes, validate:

- missing or duplicate IDs
- missing or suspicious dimensions
- unit or coordinate mismatches
- transform changes
- missing source references
- broken visual asset paths
- conflicts with user-verified dimensions

Report uncertain data rather than silently repairing it.

## Initial manifest workflow

If the manifest is absent:

1. Locate the original imported model.
2. Determine its units and coordinate system.
3. Identify rooms and major architecture.
4. Identify fixed furniture, fixtures, appliances, and important movable furniture.
5. Generate stable semantic IDs.
6. Extract dimensions, transforms, and source nodes.
7. Assign confidence and mark unknowns `needs_review`.
8. Save `/data/home-manifest.json` and validate it.

Do not stylize or optimize the source model during initial creation.

Report the source model, units, coordinate system, room count, important-object count, confidence counts, and the full `needs_review` list. Sample about ten important objects with ID, name, room, dimensions, and confidence before mass stylization.

## Updates and definition of done

Update the manifest when real dimensions, construction, permanent furniture, object presence, or manual verification changes. Do not update real dimensions because a visual model was simplified, stylized, beveled, replaced, or assigned a different LOD.

Before large automated changes, preserve the previous version through version control, avoid destructive rewrites, keep stable IDs, and preserve user-verified values.

When used with `stylized-home-3d-game`, this skill controls spatial truth while the other skill controls appearance, topology, materials, and rendering. The spatial model is complete when important objects have stable identities, dimensions are queryable without opening the 3D model, sources are traceable, uncertainty is explicit, visual assets can be replaced safely, and storage can reference stable furniture IDs.

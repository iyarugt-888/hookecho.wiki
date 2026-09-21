# Suggestions and Expansion

## Radar-analysis maturity recommendations (`suggestions.md`)

The highest-value recommendation is to prioritize scientific state integrity and inspection quality over simply adding more products.

### P0 correctness

- Make frame/volume transitions atomic so timestamp, URL/share state, rendered volume, radar, and metadata cannot represent different frames simultaneously.
- Separate plan-view tilt selection from the 3D volume's tilt set.
- Preserve per-tilt acquisition time and expose temporal provenance.
- Show exact source/provenance at gate/voxel level where possible.

### Beam/radar geometry

- Show beam center/top/bottom, slant/ground range, horizontal beam width, MSL/ARL/AGL where possible.
- Add optional beam/cone/cross-section/coverage visualization.
- Use radar suitability scoring rather than treating radar selection as a purely cosmetic choice.

### Multi-radar

- Synchronized dual-radar workflows using absolute target time.
- Shared storm-relative cursor and explicit scan-time deltas.
- Smart radar recommendation/handoff without silently switching the analyst's active source.

### 3D maturity

- Distinguish native polar gates from interpolated Cartesian volumes.
- Expand cross sections, isosurfaces, clipping, slicing, lighting/depth cues, and metadata.

### Timeline/workspace

- One authoritative analysis time.
- Better archive stepping/playback controls.
- Timeline event markers for warnings, reports, algorithm detections, surveys, VCP changes, and SAILS/MESO-SAILS behavior.

### Severe-weather interrogation

- Linked multi-product panes.
- Tornado/hail/QLCS workspace presets.
- Lockable gate inspector with cross-product/tilt/time history.

### Validation

- Case-study manifests.
- Deterministic regression tests for archive selection, tilt timing, beam geometry, 3D placement, and state consistency.
- Screenshot regression as a supplement to scientific validation.

## High-value / low-effort additions (`newsuggestions.md`)

The follow-up suggestions focus on practical usability: GeoJSON export, drawing imported GIS points/lines, zoom-to-imported-shape, product next/previous keys, a direct 3D toggle, cursor sampling for any gridded layer, persistent imported GIS, imported-layer styling, absolute-difference comparison mode, and surfacing each source's latest valid time. The source document also records which of those have already been implemented.

## Native expansion (`expansion.md`)

The native expansion plan is explicitly designed so Desktop/Android growth cannot break the web build.

### Web isolation

- Keep a raw WASM budget gate in the web build.
- Add dependency-graph drift detection so accidental browser dependencies are attributable.
- Prefer a native-only module subtree for features that cannot or should not ship to WASM.

### Native-only growth areas

- Large local archive/case libraries.
- Offline chase/satellite packs.
- Process-spawned plugin and Python interoperability.
- Broadcast/output workspaces.
- Local API/MQTT/self-hosted relay integration.
- CPU-heavy model/analysis workloads.

### Android prerequisites

Before aggressively expanding Android, the source calls out:

- modern 16 KB page-alignment/toolchain expectations,
- Android 15 foreground-service timeout handling,
- memory-pressure callbacks/cache eviction,
- explicit device-class memory budgets,
- current arm64-only packaging tradeoffs.

### Distribution/product constraint

The expansion plan favors approval-free public data and direct distribution paths. Store publication is optional rather than a requirement for core functionality.

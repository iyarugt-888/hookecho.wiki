# Architecture

## Crates

| Crate | Responsibility |
|---|---|
| `crates/hookecho` | Main application: egui UI, wgpu rendering, settings, desktop binary, Android library, wasm entry, headless/server modes. |
| `crates/wxdata` | Fetch/decode/domain logic. One module per feed or analysis family; no UI state. |
| `crates/nexrad-level3` | Native NEXRAD Level III decoder. |
| `crates/hdf5lite` | Minimal read-only HDF5 support for NOAA netCDF-4 products. |
| `crates/hookecho-ffi` | C ABI over decoders for embedding. |
| `crates/hookecho-lite` | Reduced/lightweight target. |
| `crates/radar-ingest` | Self-hostable Level II ingest/relay/rechunk service. |
| `vendor/gribberish` | Vendored GRIB2 decoder with HookEcho-specific fixes. |

## Runtime model

HookEcho uses one application state model across desktop, Android, web, and headless execution. A normal frame follows three stages:

1. UI actions mutate the active pane/application state.
2. A synchronization step compares desired state with GPU/fetch state, uploads changed resources, and starts missing work.
3. Background results return over channels and trigger repaint.

Native execution uses a Tokio runtime; web work is adapted to browser constraints. Android background work is gated by platform foreground state.

## State ownership

- `view.rs` — per-pane map state, product, tilt, camera, loaded volume, recent scan cache.
- `workspace.rs` — saved multi-pane layouts.
- `settings.rs` — persistent JSON settings with backward-compatible defaults and coalesced writes.
- `paths.rs` — all platform-specific persistent paths.
- `timeline.rs` plus time-alignment helpers — time selection and archive/live coordination.
- `provider_health.rs`, `source_health.rs`, `radar_provider_manager.rs`, `failover_arbiter.rs` — source availability, provider choice, failover, and diagnostics.

## Rendering

- `render/` — egui/wgpu map and radar pipelines.
- `render/mercator.rs` — projection/camera basis.
- `render/field_ramps.rs` — canonical mapping from gridded values to colors/legends.
- `render3d.rs` + shaders — volumetric radar rendering and 3D controls.
- `colormap.rs` — color tables including GRLevelX `.pal` support.
- `tiles.rs` / `vector_tiles.rs` — basemap fetch/cache/visible-tile logic.
- `wind_gpu.rs`, overlay draw modules, and specialized renderers — additional visual layers.

## Major `crates/hookecho` subsystems

The application crate currently includes focused modules for alerts, archive/backtesting, chase/GPS, GIS import/export, field comparison, failover, headless rendering, hotkeys, MQTT, notifications/speech, plugin execution, provider/source health, server mode, settings/storage, timeline/workspaces, tiles/vector tiles, 3D, and platform integration.

`app.rs` remains very large (over 1 MB in the reviewed branch). The roadmap explicitly requires substantial new systems to live in dedicated modules rather than growing it further.

## Major `crates/wxdata` subsystems

`wxdata` contains Level II/III radar, live chunk/relay handling, MRMS, HRRR/global models, GOES ABI/GLM, sounding/RAOB, METAR/NDBC/observations, SPC/WPC/NHC/aviation products, archived warnings/reports, GIS/shapefile support, severe/rotation/TDS algorithms, cross sections, 3D volume utilities, field metadata, time alignment, verification, and many auxiliary public feeds.

## Extension hierarchy

From lowest engineering cost to highest:

1. `.pal` color table.
2. Placefile.
3. Command plugin emitting placefile-compatible output.
4. New data feed/analysis module with renderer integration and a headless verifier.

## Known sharp edges

- `app.rs` is still a god file and should be reduced over time.
- Android's Kotlin alert service manually consumes Rust-produced settings fields; tests must protect that contract.
- `cfg` fences are load-bearing because web/Android/desktop capabilities differ materially.
- `ponytail:` comments serve as a ledger of intentional technical ceilings and feed `ROADMAP.md`.
- The privacy architecture deliberately avoids mandatory hosted accounts/telemetry.

# Data and Feeds

## Radar

HookEcho supports NEXRAD Level II and Level III analysis, live progressive Level II work, archives, derived radar products, multi-tilt workflows, cross sections, CAPPI, and 3D. The current roadmap also includes a redundant provider architecture with failover, self-hosted relay support, completed-volume fallback, provider health, sequence/resume handling, and provenance.

Key radar-domain modules include `level2.rs`, `level3.rs`, `live.rs`, `live_block.rs`, `relay_wire.rs`, `continuation.rs`, `dealias.rs`, `dualpol.rs`, `kdp.rs`, `rotation.rs`, `tds.rs`, `beam_geometry.rs`, `xsection.rs`, `volume3d.rs`, and `suitability.rs`.

## MRMS

The project already has a metadata-driven MRMS catalog and generic fetch/decode path for the currently supported catalog. The roadmap extends this toward broader operational catalog coverage, better browser controls, accumulation selection, and vertical/3D products.

## Satellite

GOES support includes GLM plus ABI work. Current direction is a native ABI workstation with broader channel coverage, RGB recipes, rapid-scan handling, analysis tools, and offline satellite packs.

## Models and analyses

Existing model support includes HRRR/RAP plus global model comparison infrastructure. The analyst-grade roadmap targets a generic model engine supporting HRRR, RAP, GFS, RRFS/REFS, GEFS, NBM, RTMA/URMA, ensemble workflows, run-to-run and model-to-model comparisons, and point sounding/hodograph workflows.

## Observations and public products

The data layer includes METAR, NDBC, PWS-related paths, SPC/WPC/NHC, aviation products, AFDs, storm reports, archived warnings, ProbSevere, spotters, tropical data, river/fire/winter products, cameras, and additional NOAA/NWS/public sources.

## Universal metadata/provenance model

Every major layer is expected to expose, where available:

- source/product ID
- issue/run time
- valid time
- receive time and source latency
- observed/forecast/derived classification
- units
- native grid/resolution and display transform
- smoothing/interpolation state
- quality flags
- point sampling
- exportability

The field registry and `DataStamp`/inspector work are already core architecture rather than optional UI decoration.

## Time alignment

The shared selector supports policies equivalent to Exact, Nearest, NearestPast, HoldLast, linear interpolation where scientifically valid, and forecast-lead selection. The long-term goal is one analysis time coordinating radar, GOES, MRMS, models, observations, and linked panes while displaying each source's actual offset.

## Failure behavior

Remote feeds should provide bounded retries/backoff, stale-cache fallback where meaningful, human-readable source state, malformed-data protection, and no panics. Provider/source-health panels and diagnostics are part of the operational architecture.

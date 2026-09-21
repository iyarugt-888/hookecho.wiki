# HookEcho Wiki

This Wiki package is compiled from `feat/wsv3-redesign` without modifying any existing repository Markdown or code.

## Start here

- [[Documentation Index]] — existing product and code documentation, reorganized by subject.
- [[Architecture]] — codebase structure, frame loop, state, rendering, extension points, and major modules.
- [[Data and Feeds]] — radar, warnings, observations, models, satellite, MRMS, GIS, and provenance architecture.
- [[User Guide]] — operational workflows and platform notes.
- [[Developer Guide]] — contribution workflow, testing, headless verification, platform constraints, and code organization.
- [[Roadmap Overview]] — unified roadmap synthesized from `ROADMAP_NEW.md`, `ROADMAP.md`, `suggestions.md`, `newsuggestions.md`, and `expansion.md`.
- [[Roadmap Completed]] — major roadmap areas already complete or effectively complete.
- [[Roadmap Partial]] — areas with implemented foundations but remaining work.
- [[Roadmap Planned]] — planned / not-yet-implemented areas.
- [[Suggestions and Expansion]] — analyst-maturity recommendations plus native/Desktop/Android expansion guidance.
- [[Source References]] — canonical source documents on `feat/wsv3-redesign`.

## Product direction

HookEcho is being developed as a U.S.-focused professional severe-weather and mesoscale analysis workstation rather than only a radar viewer. The roadmap emphasizes low-latency Level II radar, full provenance, multi-source time alignment, advanced 3D analysis, MRMS/GOES/model breadth, GIS, verification, chase tooling, broadcast/export workflows, and strong source-health/failure behavior.

## Roadmap snapshot

`ROADMAP_NEW.md` currently contains **460 checkbox-tracked items**: **305 complete** and **155 open**. This Wiki groups those items by status and subsystem instead of preserving the source document's single long implementation sequence.

## Core architectural rules

- Keep acquisition/decoding/domain logic in `crates/wxdata`.
- Keep renderer logic in focused render modules/shaders rather than growing `app.rs`.
- Use registries/metadata instead of source-specific UI branching.
- Preserve universal source/provenance metadata across radar, satellite, MRMS, models, and observations.
- Heavy work must be cancellable and off the UI thread where the platform permits.
- Remote-source failure should degrade cleanly rather than crash.
- Tests are part of feature completion.
- Preserve the project's privacy model: no mandatory accounts, telemetry, or hosted HookEcho backend for core weather data.

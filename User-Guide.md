# User Guide

## Primary workflows

### Live storm analysis

Use the active radar pane for the current Level II/III product, change tilts/products with keyboard or UI controls, and inspect exact source/valid-time metadata when analyst mode is enabled. Progressive live radar is designed to update during an in-progress scan rather than only after full-volume completion.

### Multi-pane analysis

HookEcho supports split/four-pane workspaces. Linked panes can share analysis time and are intended to support synchronized cursor/probe behavior across radar, satellite, MRMS, and model products.

### Archive replay

Historical radar, warning, and report data can be replayed from the timeline. The roadmap is consolidating all data families around one authoritative analysis-time abstraction with explicit per-source offsets.

### Severe-weather interrogation

Existing and planned analyst presets combine velocity/SRV, reflectivity, CC, Spectrum Width, MRMS/severe diagnostics, warnings, tracks, and environmental data without turning the preset itself into an automatic meteorological claim.

### 3D and cross sections

HookEcho includes 3D volume workflows, cross sections, CAPPI, and clipping/slicing foundations. The roadmap distinguishes native-gate representations from interpolated Cartesian volumes and calls for explicit metadata explaining which mode is shown.

### Field/chase use

The project contains GPS/chase tooling, offline-cache concepts, position sharing, deep links, and alerting. Route/chase analysis is planned to integrate radar, warnings, storm motion, routing, and offline data without claiming any route is "safe."

## Platforms

- Desktop: full native feature surface.
- Android: same application core, with platform-specific integration and background-service constraints.
- Web: same app core where browser capabilities permit; filesystem/process/socket limitations matter.
- Headless/server: deterministic rendering, status endpoints, snapshots/loops, Home Assistant, and automation-oriented outputs.

## Keyboard-first operation

Important defaults documented in the technical reference include frame stepping, replay, tilt stepping, direct product keys, command palette, layer/alert panels, basemap cycling, mute, radar-site change, and help/cheat sheet.

## Interpretation discipline

Analyst UI is intended to expose beam height, source timing, native/interpolated state, and provenance. Products such as Spectrum Width should not be labeled as a tornado detector by themselves; derived detection layers should remain distinct from native measurements.

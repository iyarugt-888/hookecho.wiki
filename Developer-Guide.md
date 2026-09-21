# Developer Guide

## Workspace rules

- Add fetch/decode/domain logic to `crates/wxdata`.
- Add rendering to focused renderer/shader modules.
- Put persistent app state in dedicated structs/modules.
- Put substantial UI panels under `ui/` or focused `app/` modules.
- Keep `app.rs` orchestration-focused and avoid adding new monolithic systems to it.

## Registry-first development

Do not add large families of hard-coded booleans/menu branches when a descriptor registry can express source, family, units, value kind, palette, resolution, accumulation/level, sampling, contours/vectors, and comparison capability.

## Concurrency and cancellation

Heavy fetch/decode/regrid/derived work should run away from the UI thread, support cancellation/stale-generation guards, expose loading/error/stale state, and deduplicate identical work. Web worker/browser constraints must be respected explicitly.

## Tests and verification

The repository uses unit tests, feed/provider contract tests, golden data where appropriate, screenshot regression, performance regression, and headless CLI verifiers. A feature is not considered complete merely because it can be displayed.

## Platform boundaries

Web has no normal filesystem/process spawning and stricter memory/bundle constraints. Android has lifecycle, foreground-service, ABI, memory-pressure, and app-private storage considerations. Desktop is the natural home for process-spawning plugins, large local case libraries, and heavier analyst tooling.

## Source health and correctness

Data-source failures should degrade gracefully. Source freshness, provider choice, failover state, provenance, and stale data must be visible. Remote malformed data must not crash healthy streams.

## Privacy/product constraint

Core weather analysis must not require HookEcho-hosted accounts, telemetry, or a proprietary backend. Optional user-operated relays/providers are allowed when operationally justified.

# Roadmap Partial

These areas have substantial implementation but still contain tracked gaps.

| Area | Done | Open | Notes |
|---|---:|---:|---|
| A3 Data cache abstraction | 4 | 5 | Native cache foundations exist; unified cache namespaces/quotas and broader browser parity remain. |
| B2 Progressive radial rendering | 8 | 2 | Incremental/live sweep foundations work; performance/smoothness cleanup remains. |
| B5 VCP / SAILS / MESO-SAILS awareness | 4 | 1 | Most scan-strategy visibility exists; chronology work remains. |
| B6 Redundant Level II ingest/failover | 64 | 28 | Large provider/relay/failover implementation exists; canonical normalization, latency accounting, conflict/sequence polish, and full end-to-end parity remain. |
| C1 User-defined radar products | 27 | 6 | Expression engine is broad; normal-pane rendering/export/sync/GPU parity and metadata gaps remain. |
| C2 Temporal extrema/trails | 3 | 3 | Core extrema exists; decay/reset/export remain. |
| D3 MRMS browser UI | 8 | 2 | Metadata-driven UI works; accumulation and remaining browser controls need completion. |
| D4 MRMS vertical/3D | 3 | 1 | Foundation exists with remaining vertical-product work. |
| E2 ABI channel support | 7 | 3 | Multiple channels work; full analyst breadth remains. |
| E6 Satellite analysis tools | 5 | 1 | Most tracked tooling exists; one tracked gap remains. |
| E7 Offline satellite packs | 1 | 3 | Early foundation only. |
| F5 Run-to-run comparison | 4 | 2 | Core exact-valid-time/run handling exists; more workflow breadth remains. |
| F6 Model-to-model comparison | 5 | 0 | Tracked scope complete, broader roadmap still treats the workstation as evolving. |
| I6 GIS export | 4 | 2 | Mostly done; remaining export formats/details open. |
| J2 Link groups | 5 | 1 | Mostly implemented. |
| J5 Analyst presets | 9 | 5 | Tornado/mesoscale foundations strong; hail/forecast-comparison gaps remain. |
| J6 Keyboard-first workflows | 10 | 1 | Near complete for tracked scope. |
| N1 Data Source Health | 15 | 1 | Nearly complete. |
| N3 Provider contract tests | 4 | 2 | Most provider contract coverage exists. |
| Q3 Accessibility | 3 | 1 | Ongoing. |

## Areas titled "partly" or "mostly" complete without clean checkbox accounting

- B1 provider abstraction is marked mostly done.
- D1 MRMS catalog is marked partly done / already found substantially built.
- E1 native satellite ingest is partly done.
- F1 model abstraction is done for already-wired models but not the entire target model family.
- Q1 Android tablet layout currently resolves to the desktop layout rather than a separate tablet-specific design.

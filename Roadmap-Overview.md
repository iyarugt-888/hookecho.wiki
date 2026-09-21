# Roadmap Overview

This page unifies the five planning sources on `feat/wsv3-redesign`.

## Status model

- **Completed** — source explicitly marks the subsystem done or all tracked checkboxes in that subsection are complete.
- **Partial** — foundations are implemented but tracked items remain.
- **Planned** — no meaningful implementation is recorded yet, or the source treats the area as future work.
- **Deferred / not planned** — consciously excluded or blocked by platform/product constraints.

## Quantitative snapshot

Primary analyst roadmap: **460 tracked tasks**, **305 complete**, **155 open**.

## Main workstreams

A. Core product/data architecture  
B. Low-latency NEXRAD and feed failover  
C. Advanced radar analysis  
D. MRMS catalog/workstation  
E. GOES ABI workstation  
F. U.S. models and ensembles  
G. RTMA/URMA/objective analysis  
H. Advanced 3D/cross-section workstation  
I. GIS engine  
J. AWIPS-style analyst workspace  
K. Verification/research/backtesting  
L. Route/chase analysis  
M. Broadcast/headless/interoperability  
N. Data reliability/source observability  
O. Performance/memory engineering  
P. Plugin/extension architecture  
Q. Platform/UI polish  
R. Research-grade analyst extras

## Compact roadmap (`ROADMAP.md`)

### Now

- macOS is experimental: CI builds/smoke-tests an app bundle, but real-hardware validation/signing remains incomplete.
- Store submissions/manifests exist but publication depends on external store/account review steps.

### Next

- Continue native GOES/ABI depth beyond the already-shipped imagery/timeline foundations.
- Continue work surfaced by the primary analyst roadmap rather than duplicating features already present.

### Later

A large `ponytail:` ledger records deliberate simplifications and upgrade paths. Examples include browser persistence, tablet-specific Android UX, more exact background-alert geometry, and other non-blocking ceilings.

### Not planned / intentionally excluded

Examples documented in the compact roadmap include iOS under the present hardware/signing constraints, near-term ML nowcasting research, Blitzortung application use due to terms, a physically misleading velocity mosaic, and mandatory hosted HookEcho accounts/telemetry.

## Recommended sequence

1. Foundation/metadata/time/cache architecture.
2. Operational low-latency radar and resilient providers.
3. Satellite + MRMS breadth.
4. Model workstation.
5. Deeper radar analysis.
6. 3D + GIS + linked workspace.
7. Verification/chase/broadcast.
8. Research differentiators.

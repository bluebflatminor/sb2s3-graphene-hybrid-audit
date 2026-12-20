## Segmented Hybrid Sb₂S₃–Graphene Photonic Link: Physics & Verification Audit

An open-domain technical brief and interactive reference dashboard evaluating a **longitudinally segmented hybrid $\text{Sb}_2\text{S}_3$ + graphene photonic link**—pairing non-volatile phase-change trimming/routing with dynamic 2D carrier modulation—while separating verified physical mechanisms from unverified integration claims.

License: **CC0 1.0 Universal** (public-domain dedication for the notes, dashboard, and verification ledger; underlying literature retains its respective publisher/author terms).

## Scope & Core Premise

- **$\text{Sb}_2\text{S}_3$ role:** Quasi-static / non-volatile phase trimming, resonance alignment, and path selection (zero static hold power, subject to thermo-kinetic switching limits and cycling drift).
- **Graphene role:** High-speed dynamic modulation or detection (broadband/fast carrier response, subject to bias overhead, contact resistance, trap hysteresis, and insertion loss).
- **Architectural stance:** **Longitudinally segmented zones** along the waveguide are treated as the baseline hypothesis over vertical co-stacking to reduce optical-mode overlap conflicts, thermal-pulse doping shifts, and encapsulation-order collisions.

## Epistemic Status & Citation Hygiene

This repository enforces a strict split between **verified foundations** and **quarantined gaps**:

- **Verified / Established:** Foundational physics of chalcogenide phase-change index shifts, graphene Pauli blocking/conductivity, and qualitative trade-offs between non-volatile trimming and volatile modulation.
- **Unverified / Runs Short (Quarantined):** Exact end-to-end link energy-per-bit numbers, coupled thermal-crosstalk radii under repeated melt-quench cycling, wafer-scale KGD/test-escape rates, and any claimed system-level advantage over Manhattan/rectangular baselines without equalized routing and packaging overhead.
- **Citation Rule:** Do not attach DOIs, page numbers, or measured benchmark claims to entries in this repo unless directly verified from primary sources. Any unverified claim stays tagged as `UNVERIFIED` or `PLACEHOLDER`.

## Repository Layout

```text
.
├── README.md
└── index.html          # Standalone interactive technical brief & verification ledger sb2s3-graphene-hybrid-audit

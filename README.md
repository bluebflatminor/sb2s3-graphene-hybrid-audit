# Segmented Hybrid Sb₂S₃ + Graphene Photonic Link: Defensible Audit

**Status: work in progress. Conceptual / pre-tapeout. Nothing here is measured data.**
This is a ledger of what is and is not supported, not a result. Rev. 2, 2026-12-20.

## What this is

A source-checked audit of one design idea: put **Sb₂S₃** (non-volatile phase-change index trimming) and **graphene** (fast electro-absorption modulation/detection) in separate, longitudinally segmented zones of a photonic link, instead of stacking them in one cross-section.

The page (`index.html`) contains:

1. **Physics and scope boundaries** for each material.
2. **Epistemic ledger**: every claim marked `VERIFIED`, `RUNS-SHORT` or `QUARANTINED`, with a *read depth* stating how much of each source was actually opened. Filterable, exportable as JSON.
3. **Falsifiable kill gates (G1–G6)**, each labelled *sourced target*, *proposed* or *formula*.
4. **Relationship to the seven-die hexagonal "flower" concept**: the link is separable and does not rescue that architecture.
5. **Revision notes**: what changed from Rev. 1 and what was not done.

## How to read the statuses

| Status | Meaning |
|---|---|
| VERIFIED | The specific claim, as scoped, was located in the cited source. |
| RUNS-SHORT | Partly supported, scope-limited, or generalizes beyond the source. |
| QUARANTINED | No supporting source found. Do not rely on it. |

A status never means more than its read depth supports. Several sources are single-group preprints; the ledger says so.

## Known limits (read before citing)

- The Optical Materials Express 2024 full text was **not opened** (abstract, introduction and an editor's summary were).
- Standards other than IEC TS 62607-6-2 were read at **catalog-snippet level only**.
- **No Sb₂S₃ crystallization or melt-quench temperatures are sourced.** Gate G3 is a proposed threshold, not a derived one.
- Gate thresholds marked *proposed* are placeholders, not evidence.
- The 74–90% tile-yield, 96-link and 1.5× ADC-saving figures are inherited from the author's flower analysis and have **no external support**.
- IEC TS 62607-6-37 and any telecom optical-absorption standard for graphene were **not found**. Absence from one search is not proof they do not exist.

## Load-bearing claim (proposed wording, for the author to confirm or replace)

> Longitudinal segmentation keeps Sb₂S₃ programming heat and process steps from degrading adjacent graphene, at an acceptable boundary-loss cost.

If false, the hybrid link has no advantage over using one material. It can be checked only empirically (Raman and electro-optic measurements before and after programming), not from the literature. See gates G3 and G4.

## References (DOI gate status)

Titles and authors below were resolved against the fetched page or search-indexed record listed. Items marked † were resolved from a search snippet, not an opened full page.

| Ref | Resolved as | Used for |
|---|---|---|
| Biegański et al., *Sb₂S₃ as a low-loss phase-change material for mid-IR photonics*, Opt. Mater. Express 14(4), 862 (2024), doi:10.1364/OME.511923 | HAL record (title, authors, DOI) | PCM-01 |
| Fang et al., *Non-volatile reconfigurable integrated photonics enabled by broadband low-loss phase change material*, arXiv:2101.04316 † | arXiv record | PCM-02 |
| Miyatake et al., *Low-loss Sb₂S₃ Optical Phase Shifter Enabled by Optimizing Sputtering Conditions*, arXiv:2505.10752 † | arXiv record | PCM-03 |
| Tiberi et al., *Graphene Electro-Absorption Modulators for Energy-Efficient and High-Speed Optical Transceivers*, arXiv:2506.03281v1 | Full text opened | GRP-01, GRP-02, G2 |
| Dutta et al., *Increased endurance of nonvolatile photonics enabled by nanostructured phase-change materials*, arXiv:2604.08637 † | arXiv record (Sb₂Se₃, abstract only) | SEG-01 |
| IEC TS 62607-6-2:2023 | IEC webstore page opened | STD-01 |
| IEC TS 62607-6-12:2024, 62607-6-24:2026, 62607-6-28:2025 † | Catalog snippets | STD-02 |
| ISO/TS 21356-2 † | ISO status page: "under publication"; publication not confirmed | STD-02 |

Arxiv items are preprints; check for a published version before relying on exact figures.

## Revision history

- **Rev. 2 (2026-12-20):** corrected the ISO/TS 21356-2 scope (structural, not optical absorption); scoped IEC TS 62607-6-2 to flakes; split the Sb₂S₃ evidence by wavelength; added read depth, GRP-02, SEG-01, STD-02, STD-03, gate thresholds with stated basis, and the flower-relationship section.
- **Rev. 1 (2026-12-20):** initial ledger and gates.

## Files

- `index.html`: the audit page (self-contained, no external requests)
- `README.md`: this file

## License

Notes and ledger: **CC0 1.0**. Cited papers and standards remain under their own terms; this repo reproduces none of their text.

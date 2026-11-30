# Notes on `Metrics_3D.py`

Companion explanation file for the 3D porous-media metrics implemented in the `logic/` package.

This module gathers the quantitative analysis functions used by the GUI. It includes descriptors for
pore geometry, chord distributions, connectivity, lineal paths, and transport-style metrics.

## Important functions

- `BOND_NUMBER`: computes a bond-number-like size metric from the image.
- `CHORD_COUNTS` and `CHORD_COUNTS_SOLID_PHASE`: count chord lengths for the pore and solid phases.
- `CHORD_LENGTH_DISTRIBUTION` and `CHORD_LENGTH_DISTRIBUTION_SOLID_PHASE`: summarize chord-length
  distributions with plots and optional Excel export.
- `POROSITY_PROFILE`: areal porosity of every slice along each of the three axes, plotted both in
  physical units and against fractional distance, with the mean porosity drawn as a dashed
  reference line.
- `COORDINATION_NUMBER`: builds an OpenPNM network from a PoreSpy SNOW2 extraction and reports the
  per-pore coordination number frequency together with the mean coordination number. The result is
  displayed as a histogram and can be exported to Excel.
- `FIND_H`: estimates the intrusion height or saturation-related characteristic length.
- `NETWORK_PORE_SIZE_DISTRIBUTION` and `NETWORK_THROAT_SIZE_DISTRIBUTION`: radius distributions of
  the pores and throats of the SNOW2-extracted network, with a `diameter` parameter selecting which
  of SNOW2's stored sizes is used (see below).
- `TWO_POINT_CORRELATION`: evaluates the two-point correlation of the binary image.

## Notes

- The metric functions are designed to be called from the GUI, but they can also be used in scripts.
- Several functions support `save_excel=True` to write tabular results to `.xlsx` files.
- The coordination-number metric uses OpenPNM and PoreSpy together so it works from the same image
  representation as the rest of the network-based analysis workflow.

## Solid-phase variants: separate outputs

The solid-phase chord metrics write their own files and label their own windows, so that running a
pore-phase and a solid-phase metric in the same session no longer overwrite one another:

| Function | Window title | Excel file |
| --- | --- | --- |
| `CHORD_COUNTS` | CHORD COUNTS | `chord_counts.xlsx` |
| `CHORD_COUNTS_SOLID_PHASE` | CHORD COUNTS - SOLID PHASE | `chord_counts_solid_phase.xlsx` |
| `CHORD_LENGTH_DISTRIBUTION` | CHORD LENGTH DISTRIBUTION | `chord_length_distribution.xlsx` |
| `CHORD_LENGTH_DISTRIBUTION_SOLID_PHASE` | CHORD LENGTH DISTRIBUTION - SOLID PHASE | `chord_length_distribution_solid_phase.xlsx` |

These names are the ones the GUI expects: `PorousMediaAnalysis_UI.py` maps each metric function to
its output filename (in the `ALWAYS_SAVES` / filename table) so the file can be moved to the folder
the user chose. Renaming an output in this module therefore requires updating that table too, or
the save step will not find the file.

## Network-based pore and throat size distributions

`NETWORK_PORE_SIZE_DISTRIBUTION` and `NETWORK_THROAT_SIZE_DISTRIBUTION` (added November 2026) run
`ps.networks.snow2` — the same extraction as `COORDINATION_NUMBER` and the OpenPNM simulations —
and histogram the per-element sizes it stores. Parameters: `diameter`, `bins` (25), `voxel_size`
(1, passed to snow2), `log`, `save_excel`. Results are radii (half the chosen diameter), so they
are directly comparable with `PORE_SIZE_DISTRIBUTION`; with `voxel_size=1` they are in voxels.

| `diameter` | Pore (`pore.*_diameter`) | Throat (`throat.*_diameter`) |
| --- | --- | --- |
| `inscribed` (default) | largest sphere inside the pore's own watershed region — bounded by the solid *and* by the walls shared with neighbouring pores | largest sphere passing through the interface between two pores |
| `extended` | largest sphere centred in the pore that touches the solid; may cross into neighbouring regions (pores only) | — |
| `equivalent` | sphere of equal volume to the pore region | circle of equal area to the throat cross-section |

| Function | Window title | Excel file (sheets) |
| --- | --- | --- |
| `NETWORK_PORE_SIZE_DISTRIBUTION` | NETWORK PORE SIZE DISTRIBUTION | `network_pore_size_distribution.xlsx` (`distribution`, `pore_radii`) |
| `NETWORK_THROAT_SIZE_DISTRIBUTION` | NETWORK THROAT SIZE DISTRIBUTION | `network_throat_size_distribution.xlsx` (`distribution`, `throat_radii`) |

- Binning follows porespy's own size distributions (`_network_size_histogram`): `pdf` is a
  probability density, `cdf` the fraction of elements at or above each bin. The plots are the
  same three panels (PDF, CDF, bar plot) as `PORE_SIZE_DISTRIBUTION`.
- These are **count-weighted** (every pore or throat counts once), whereas `PORE_SIZE_DISTRIBUTION`
  is **volume-weighted**. Expect the network pore curve to sit lower and to show a spike at about
  two voxels: those are mostly the boundary-truncated, low-coordination (Z ≤ 1) fragments.
- The inscribed pore radius is capped by the watershed walls, so it comes out barely larger than
  the throat radius; use `extended` when the question is the largest sphere touching the solid.
- The OpenPNM simulations do not use the inscribed pore size: `build_network` sets
  `pore.diameter = pore.equivalent_diameter` and `throat.diameter = throat.inscribed_diameter`.

## Porosity profile: extent of the mean line

`POROSITY_PROFILE` draws all three axial profiles on one set of axes, so the horizontal dashed line
marking the overall porosity must span the **longest** axis of the image (`max(im.shape)`), not
axis 0. On a non-cubic volume — e.g. 40x90x60 — anchoring it to `im.shape[0]` left the line
covering less than half of the plotted range. The second, normalised plot is unaffected because it
spans `[0, 1]` in fractional distance by construction.

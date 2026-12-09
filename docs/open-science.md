# Open science and reproducibility

**Could someone else rerun what you did this afternoon?** ("Someone else" includes you in six months, and an LLM agent that has never seen your project.)

## Four things to pin

- **The environment**: a frozen image, `pangeo-fish-notebook:2026.11.2`, not `latest`.
- **The code**: a commit hash, not "the main branch".
- **The data**: an open Zarr store with an address.
- **The grid**: one that everybody shares.

Reproducible means all four are pinned. You used all four today.

## Data that can be shared

- **Zarr** = ARCO (analysis-ready, cloud-optimised).
- **Icechunk**: transactions and versions for Zarr. A write succeeds completely or not at all. When 100 jobs write to one store, who checks that the pieces fit? A commit does. This matters when the jobs are launched by an agent.
- **VirtualiZarr**: present existing netCDF files as one Zarr store without copying them.

A dataset with a version is a dataset you can cite. See {doc}`pangeo`.

## FAIR

Findable, Accessible, Interoperable, Reusable. Sharing is passing data across a cut, between people: a standard format and a shared grid do for teams what the halo does for nodes.

**FAIR2Adapt**: FAIR data for climate adaptation (Horizon Europe, 2025 to 2027, coordinated by Simula).

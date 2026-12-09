# How do we cut the Earth?

**Calcul intensif : distribution des données et des calculs**
IMT Atlantique, 9 December 2026 · Tina Odaka, LOPS, Ifremer (Brest)

All day we cut things into pieces: an ocean model into subdomains, a dataset into chunks, the Earth into cells, a project into tasks. Each time, the hard part is not the cutting, it is what happens at the cut. Three questions come back in every session:

1. **Where do I cut?** (decomposition)
2. **What crosses the cut?** (communication)
3. **Who checks that the pieces fit back together?** (synchronisation, verification)

The hands-on part of the course lives in this book. The slides only point to it. The notebooks run in the cloud on [Pangeo@EOSC](pangeo-eosc.md): you only need a laptop with a web browser.

## Timetable (9 December 2026)

Lecture and hands-on alternate in every session.

| Time | Session | Content |
|---|---|---|
| 9:30–10:45 | **S1 Cut the ocean** | Domain decomposition, MPI, halo exchange |
| 10:45–11:00 | break | |
| 11:00–12:15 | **S2 Cut the data** | Xarray, chunks, Dask and its dashboard, Zarr, Pangeo |
| 12:15–13:30 | lunch | |
| 13:30–14:45 | **S3 Cut the Earth** | HEALPix, GRID4EARTH, pangeo-fish demo |
| 14:45–15:00 | break | |
| 15:00–16:15 | **S4 Cut the work** | Open science, parallel computing with LLM agents, then **Cubes and Clouds** (45 min, certificate) |

## What to bring

- A laptop with a web browser. Nothing to install.
- Your accounts, created **before** the course: see {doc}`users-getting-started` (EGI Check-in, `vo.pangeo.eu`, Copernicus Marine, EO College, Copernicus Data Space Ecosystem).

## Materials

- [Slides (PDF)](slides/2026-IMT-tinaodaka.pdf) (placeholder path: the PDF will be added to the repository after the course)
- Source of this book: [github.com/tinaok/IMT-2026](https://github.com/tinaok/IMT-2026)

## Licence

Unless stated otherwise, the content of this book is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The GLORYS notebook is adapted from the Pangeo BiDS 2025 tutorial and the pangeo-fish workshop material.

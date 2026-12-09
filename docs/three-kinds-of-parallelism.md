# Three kinds of parallel work

Before choosing a tool, ask: **which kind of problem is mine?**

| Kind | Example | Communication | Tool |
|---|---|---|---|
| **Embarrassingly parallel** | one job per file, or per fish tag | none | Slurm job array |
| **Tightly coupled** | MARS: halo exchange at every time step | neighbour to neighbour, every step | MPI |
| **All-to-all** | rechunking or transposing a dataset: every piece talks to every piece | everyone with everyone | Dask shuffle |

Speed-up is **easy** for the first kind, **earned** for the second, and **expensive** for the third.

## In today's fish use case

- **Across fish**: 1700 tags = 1700 independent jobs (first kind, a job array). See {doc}`pangeo-fish`.
- **Inside one fish**: rechunking between time and space (third kind).
- **MARS** is the second kind.

You will see the third kind in the Dask dashboard (red bars = data moving between workers) in the part "Communication you can see" of {doc}`02-why-is-this-llm-code-slow`.

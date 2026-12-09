# Three kinds of parallel work

Before choosing a tool, ask: **which kind of problem is mine?**

| Kind | Example | Communication | Tool |
|---|---|---|---|
| **Embarrassingly parallel** | one job per file, or per fish tag | none | many independent jobs (a job array) |
| **Tightly coupled** | MARS: halo exchange at every time step | neighbour to neighbour, every step | MPI |
| **All-to-all** | rechunking or transposing a dataset: every piece talks to every piece | everyone with everyone | Dask shuffle |

Speed-up is **easy** for the first kind, **earned** for the second, and **expensive** for the third.

## Examples

- **First kind**: the same analysis on many independent files, or on many fish tags.
- **Second kind**: MARS, the ocean model of this morning.
- **Third kind**: rechunking a dataset between time and space.

You will learn to read the Dask dashboard in {doc}`dask_introduction`, and you will see the third kind there (red bars = data moving between workers) in the part "Communication you can see" of {doc}`02-why-is-this-llm-code-slow`.

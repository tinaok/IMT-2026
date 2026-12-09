# Demo: pangeo-fish, one fish then 1700

*Live demo by the lecturer, about 10 minutes. Optional: run the base demo yourself later, with the same image and hub.*

## The question

A tag records temperature and pressure. It does **not** record position. **pangeo-fish** compares the tag record with an ocean model (GLORYS temperature, via the grid and data tools of this course) to produce a probability map of where the fish was, for every time step. We follow tag **A19124**, from tag loading to the trajectory map.

There are about 1700 tagged sea bass (campaigns 2010 to 2022).

## One fish

Inside one fish, the work is the kind from {doc}`three-kinds-of-parallelism` that needs data exchange: chunks, and a rechunk between time and space (all-to-all). It takes a few minutes on one node. For one fish, parallelism helps a little.

## Across 1700 fish

The real speed-up is across fish: **one Slurm job-array task per tag**, no communication, no MPI. See the job array in {doc}`datarmor-slurm`. This also prepares the "agents launching sweeps" story of {doc}`llm-parallel-computing`.

## Links

- Base demo notebook (English): [pangeo-fish-base-demo.ipynb](https://github.com/pangeo-fish/pangeo-fish/blob/main/notebooks/pangeo-fish-base-demo.ipynb)
- Documentation: [pangeo-fish.readthedocs.io](https://pangeo-fish.readthedocs.io)
- Code: [github.com/pangeo-fish/pangeo-fish](https://github.com/pangeo-fish/pangeo-fish)
- **GFTS**, the Global Fish Tracking Service: [destination-earth.github.io/DestinE_ESA_GFTS](https://destination-earth.github.io/DestinE_ESA_GFTS/)

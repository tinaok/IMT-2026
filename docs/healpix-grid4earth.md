# HEALPix, DGGS and GRID4EARTH

*One grid for the one and only Earth.*

## Why another grid?

A latitude-longitude grid is easy to index but its cells shrink towards the poles, and every model, satellite and observation network has its own. Comparing them means regridding, again and again.

A **Discrete Global Grid System (DGGS)** divides the whole sphere into cells identified by a single integer (a cell id), with a hierarchy of resolutions.

## HEALPix

**HEALPix** is a DGGS whose cells all have the **same area**. The sphere is first cut into 12 base diamonds, which are then recursively subdivided. Cell ids are integers, so a dataset on HEALPix has one spatial dimension, `cell_ids`, instead of `latitude` and `longitude`. Neighbouring cells have nearby ids, which is also convenient for chunking (the same "where do I cut?" question as before).

## Tools

- [xdggs](https://xdggs.readthedocs.io): Xarray extension for DGGS (`xdggs.decode()`, the `.dggs` accessor).
- [healpix-geo](https://healpix-geo.readthedocs.io): HEALPix functions for geospatial use.

## GRID4EARTH

[GRID4EARTH](https://grid4earth.eu) ("One grid for the one and only Earth") is an ESA project, April 2025 to October 2026. Partners: Ifremer, CNRS, University of Tartu, GEORODE and LifeWatch ERIC.

## Hands-on

The HEALPix section (section 5) of {doc}`01-glorys-xarray-dask-zarr-healpix` is the hands-on: regrid GLORYS to HEALPix, plot with xdggs, and save as Zarr. This is the same kind of file that pangeo-fish produces. See also {doc}`pangeo-fish`.

## The three questions, on the Earth

- Where do I cut? In cells of equal area.
- What crosses the cut? Neighbours and shared cell ids.
- Who checks that the pieces fit? One grid shared by everybody.

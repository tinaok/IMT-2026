# Pangeo, Zarr and friends

[Pangeo](https://pangeo.io/) is a worldwide community for open, reproducible and scalable big-data geoscience. It is built on Xarray, Dask and Zarr, and runs on laptops, HPC machines and the cloud.

![Pangeo logo](images/pangeo_name_logo.png)

## Pangeo@EOSC

[Pangeo Europe](https://pangeo.io/meeting-notes.html) provides a reference Pangeo deployment on the [European Open Science Cloud (EOSC)](https://open-science-cloud.ec.europa.eu/), which is what you use in this course. See {doc}`pangeo-eosc`.

![EOSC logo](images/EOSC_logo-small.png)

## Zarr as ARCO

Zarr is a chunked, compressed array format. A Zarr store is a directory (or a bucket prefix) of chunk files plus metadata, so many workers can read and write different chunks at the same time, locally or in the cloud. This is what **ARCO** means: *Analysis-Ready, Cloud-Optimised*. You create one in the Zarr section of {doc}`01-glorys-xarray-dask-zarr-healpix`.

## Icechunk

[Icechunk](https://icechunk.io/) adds transactions and versions on top of Zarr: a write succeeds completely or not at all, and a dataset has a version you can cite. See {doc}`open-science`.

## VirtualiZarr

[VirtualiZarr](https://virtualizarr.readthedocs.io/) presents existing files (for example netCDF) as one Zarr store without copying the data.

## GeoZarr

Zarr stores arrays, but it does not say where they are on Earth. [GeoZarr](https://github.com/zarr-developers/geozarr-spec) is a set of conventions, developed with the Open Geospatial Consortium (OGC), for writing this in a common way: the coordinate reference system, the georeferencing, and multiscale pyramids (overviews for fast display). The Sentinel products that ESA now publishes as Zarr are one of its main use cases. For data on a DGGS such as HEALPix, the grid is described in the Zarr metadata as well: see {doc}`healpix-grid4earth`.

## Not only arrays: Parquet and GeoParquet

[Apache Parquet](https://parquet.apache.org/) is to tables what Zarr is to arrays. It is a columnar, compressed format, cut into *row groups* (its chunks), with statistics in the metadata, so a reader fetches only the columns and the row groups it needs. Dask DataFrame reads a Parquet dataset in parallel, one partition per file or per row group.

[GeoParquet](https://geoparquet.org/) adds geometries (points, lines, polygons) and their coordinate reference system. It is the cloud-optimised format for vector data, for example tracks, stations or coastlines.

| Data | Cut into | Cloud-optimised format |
|---|---|---|
| Arrays (model output, satellite images) | chunks | Zarr, GeoZarr |
| Tables and vectors (observations, tracks, polygons) | row groups, columns | Parquet, GeoParquet |

## Join the community

Website: [pangeo.io](https://pangeo.io/) · GitHub: [pangeo-data](https://github.com/pangeo-data) · Forum: [discourse.pangeo.io](https://discourse.pangeo.io) · Gallery: [Pythia Cookbooks](https://cookbooks.projectpythia.org/)

## Acknowledging Pangeo@EOSC

> Pangeo@EOSC has benefited from services and resources provided by the EGI-ACE project (funded by the European Union's Horizon 2020 research and innovation programme under Grant Agreement no. 101017567), and the C-SCALE project (funded by the European Union's Horizon 2020 research and innovation programme under grant agreement no. 101017529), with the dedicated support of CESNET.

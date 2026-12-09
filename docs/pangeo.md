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

## Join the community

Website: [pangeo.io](https://pangeo.io/) · GitHub: [pangeo-data](https://github.com/pangeo-data) · Forum: [discourse.pangeo.io](https://discourse.pangeo.io) · Gallery: [Pythia Cookbooks](https://cookbooks.projectpythia.org/)

## Acknowledging Pangeo@EOSC

> Pangeo@EOSC has benefited from services and resources provided by the EGI-ACE project (funded by the European Union's Horizon 2020 research and innovation programme under Grant Agreement no. 101017567), and the C-SCALE project (funded by the European Union's Horizon 2020 research and innovation programme under grant agreement no. 101017529), with the dedicated support of CESNET.

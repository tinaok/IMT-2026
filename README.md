# How do we cut the Earth? Distributing data and computations

*Hands-on material for the course "Calcul intensif : distribution des données et des calculs", IMT Atlantique, 9 December 2026. Lecturer: Tina Odaka (LOPS, Ifremer).*

The content of the `docs` folder is published as a [Jupyter Book](https://jupyterbook.org/en/stable/intro.html). **Read it here: https://tinaok.github.io/IMT-2026**

The slides only point to the book: the hands-on parts live here. Notebooks run on [Pangeo@EOSC](https://pangeo-data.github.io/pangeo-eosc/) with a pinned Docker image.

## Registration (the evening before)

See the [registration page](https://tinaok.github.io/IMT-2026/users-getting-started.html):

1. Create an EGI Check-in account (sign in with ORCID).
2. Request membership of `vo.pangeo.eu` (reason: "Attend the IMT Atlantique course on distributed computing, December 2026").
3. Create a free Copernicus Marine account.

## Launch the environment (one click)

Log in to [Pangeo@EOSC](https://pangeo-eosc.vm.fedcloud.eu/hub/login) first, then:

[Launch the IMT 2026 environment](https://pangeo-eosc.vm.fedcloud.eu/hub/spawn?profile=only-choice&profile-option-only-choice--image--unlisted-choice=ghcr.io%2Fpangeo-fish%2Fpangeo-fish-notebook%3A2026.11.2&next=%2Fhub%2Fuser-redirect%2Fgit-pull%3Frepo%3Dhttps%253A%252F%252Fgithub.com%252Ftinaok%252FIMT-2026%26urlpath%3Dlab%252Ftree%252FIMT-2026%252Fdocs%252F01-glorys-xarray-dask-zarr-healpix.ipynb%26branch%3Dmain)

(image `ghcr.io/pangeo-fish/pangeo-fish-notebook:2026.11.2`; clones this repository and opens the first notebook).

## Build the book locally

```bash
micromamba create -n imt2026 -f .binder/environment.yml
micromamba activate imt2026
jupyter-book build docs
```

HTML is written to `docs/_build/html`. Pushing to `main` triggers [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which publishes to GitHub Pages.

## Licence

Content: [CC BY 4.0](LICENSE). The GLORYS notebook is adapted from the Pangeo BiDS 2025 tutorial and the pangeo-fish workshop material.

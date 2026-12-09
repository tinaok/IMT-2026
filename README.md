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

[Launch the IMT 2026 environment]()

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

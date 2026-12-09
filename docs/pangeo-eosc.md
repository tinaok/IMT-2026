# On the day: using Pangeo@EOSC

Pangeo@EOSC is the main public deployment of the Pangeo ecosystem for European researchers and their collaborators. See {doc}`pangeo` for background.

## Software used in this course

| Item | What we use |
| --- | --- |
| Docker image | `ghcr.io/pangeo-fish/pangeo-fish-notebook:2026.11.2` (built from [pangeo-fish/pangeo-fish-docker](https://github.com/pangeo-fish/pangeo-fish-docker)) |
| Notebooks | This repository, cloned into your home directory with nbgitpuller |
| Compute | [Pangeo@EOSC](https://pangeo-eosc.vm.fedcloud.eu/) |

We use the pinned tag `2026.11.2`, not `latest`, so that everybody has the same environment.

## Launch the course environment (one click)

Once your membership is approved, first [log in to Pangeo@EOSC](https://pangeo-eosc.vm.fedcloud.eu/hub/login): click **Sign in with EGI Check-in** and use the same ORCID / EGI account as at registration. Then come back to this page and use the launch link. Without a prior login the link may not work.

The link:

1. starts a JupyterLab server with the pangeo-fish Docker image (`ghcr.io/pangeo-fish/pangeo-fish-notebook:2026.11.2`);
2. **clones** this repository into your home directory (or updates it if it is already there) and opens the first notebook.

👉 **<a href="https://pangeo-eosc.vm.fedcloud.eu/hub/spawn?profile=only-choice&amp;profile-option-only-choice--image--unlisted-choice=ghcr.io%2Fpangeo-fish%2Fpangeo-fish-notebook%3A2026.11.2&amp;next=%2Fhub%2Fuser-redirect%2Fgit-pull%3Frepo%3Dhttps%253A%252F%252Fgithub.com%252Ftinaok%252FIMT-2026%26urlpath%3Dlab%252Ftree%252FIMT-2026%252Fdocs%252F01-glorys-xarray-dask-zarr-healpix.ipynb%26branch%3Dmain">Launch the IMT 2026 environment</a>** 👈

Or paste this URL into your browser's address bar after logging in:

```
https://pangeo-eosc.vm.fedcloud.eu/hub/spawn?profile=only-choice&profile-option-only-choice--image--unlisted-choice=ghcr.io%2Fpangeo-fish%2Fpangeo-fish-notebook%3A2026.11.2&next=%2Fhub%2Fuser-redirect%2Fgit-pull%3Frepo%3Dhttps%253A%252F%252Fgithub.com%252Ftinaok%252FIMT-2026%26urlpath%3Dlab%252Ftree%252FIMT-2026%252Fdocs%252F01-glorys-xarray-dask-zarr-healpix.ipynb%26branch%3Dmain
```

:::{note}
If a server is **already running** (for example with another image), the link opens it instead of starting a new one. Stop it first: in JupyterLab, `File > Hub Control Panel`, then `Stop My Server`, then click the link again.
:::

The 🚀 button at the top of each notebook page (`JupyterHub`) also clones/updates the repository and opens the notebook, but it does **not** select the Docker image.

## Manual access

Go to [https://pangeo-eosc.vm.fedcloud.eu/](https://pangeo-eosc.vm.fedcloud.eu/), click `Sign in with EGI Check-in` and use ORCID. In the server options, choose **Image: "Specify an existing docker image"** and enter:

```
ghcr.io/pangeo-fish/pangeo-fish-notebook:2026.11.2
```

Then open a terminal and clone the repository:

```
git clone https://github.com/tinaok/IMT-2026.git
```

## Which kernel?

The image has two Python kernels. Use **"Python (pangeo-fish)"** for all notebooks (it is selected automatically when you open them from this repository). In a terminal, `conda activate pangeo-fish` gives the same environment.

## Starting a Dask cluster

The notebooks start a *local* Dask cluster that uses the CPUs of your server:

```python
from dask.distributed import Client

client = Client()  # local cluster using the CPUs of this machine
client
```

## The Dask dashboard

Run the cell above, then either click the **Dashboard** link in the cluster display, or open the Dask tab in the JupyterLab left sidebar and click `Task Stream` and `Progress`. Keep them visible while computing: each rectangle is a task running on a worker, and the dashboard is how you check that your code is *really* parallel. You will need it again in Session 4.

## Support

Open an [issue](https://github.com/tinaok/IMT-2026/issues) or ask the lecturer. See {doc}`jupyterlab-basics` for practical tips (running cells, shutting down kernels, stopping your server at the end).

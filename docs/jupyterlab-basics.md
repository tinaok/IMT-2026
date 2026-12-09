# JupyterLab tips

Practical tips if you are new to JupyterHub, JupyterLab and Python environments. Keyboard shortcuts are for macOS (on Windows, read `Cmd` as `Ctrl`). Menus may look slightly different on your server.

## Running cells

- **One cell**: click it and press `Shift + Enter` (or the ▶ button).
- **All cells**: `Run > Run All Cells`.
- Clean restart: `Kernel > Restart Kernel and Run All Cells…`.
- Everything above the current cell: `Run > Run All Above Selected Cell`.

:::{figure} images/jupyterlab-run-menu.png
:alt: JupyterLab Run menu with Run All Above Selected Cell and Run All Cells.
:width: 800px

The **Run** menu.
:::

While a cell runs, `[*]` appears on its left. When done it becomes a number such as `[12]`. To stop a cell that takes too long, press ■ or use `Kernel > Interrupt Kernel`.

:::{figure} images/jupyterlab-kernel-menu.png
:alt: JupyterLab Kernel menu with Interrupt Kernel, Restart Kernel and Run All Cells, Shut Down All Kernels.
:width: 800px

The **Kernel** menu: interrupt, restart, shut down.
:::

## Saving

`File > Save Notebook` (`Cmd + S`). Your home directory on Pangeo@EOSC is persistent: saved files are still there next time.

## Shut down kernels

Closing a notebook tab does **not** stop its kernel, which keeps using memory. Use `Kernel > Shut Down Kernel`, `Kernel > Shut Down All Kernels…`, or the **Running Terminals and Kernels** panel in the left sidebar (`Shut Down All` for Kernels and for Terminals). Then `File > Close All Tabs`.

:::{figure} images/jupyterlab-running-panel.png
:alt: Running Terminals and Kernels sidebar with a Shut Down All button for Kernels and for Terminals.
:width: 440px

The running sessions panel.
:::

:::{figure} images/jupyterlab-close-all-tabs.png
:alt: JupyterLab File menu with Close All Tabs highlighted.
:width: 600px

**File > Close All Tabs**.
:::

## Stop your server when you are done

A running server keeps using CPU, memory and electricity on shared infrastructure, even if you close the browser. At the end of the day:

1. `File > Hub Control Panel`
2. **Stop My Server**
3. (optional) `File > Log Out`

:::{figure} images/jupyterlab-hub-control-panel.png
:alt: JupyterLab File menu with Hub Control Panel near the bottom.
:width: 600px

**File > Hub Control Panel**.
:::

:::{figure} images/jupyterhub-stop-server.png
:alt: JupyterHub home page with a red Stop My Server button next to My Server.
:width: 800px

Click **Stop My Server**.
:::

Your files are kept. Next time, use **Start My Server** or the launch link.

## Delete a folder

Right-click a file or folder in the file browser and choose `Delete`. If JupyterLab refuses with *Directory ... not empty* (nested folders such as Zarr stores, hidden files), use a terminal (`File > New > Terminal`):

```bash
cd ~
ls                      # check the exact name
rm -rf name-of-the-folder
```

:::{warning}
`rm -rf` deletes the folder and its content immediately. There is no trash. Check the name twice.
:::

To remove the whole course environment, delete the `IMT-2026` folder in your home directory. The launch link will clone it again when needed.

## Upload and download

- **Upload**: drag and drop files into the file browser, or use the ⬆ button.
- **Download**: right-click a file, then `Download`. For a folder, zip it first in a terminal: `zip -r results.zip my-folder`.

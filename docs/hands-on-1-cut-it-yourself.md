# Hands-on 1: Cut it yourself

*In class: a two-minute question, no computing.* You have already written MPI in this module, so we do not redo it here. We only ask: why does *how* you cut decide *how much you talk*? The exercise below is optional, for after the course.

## The idea

Each rank (process) owns a piece of the domain:

- **work** per rank is proportional to the number of cells **inside** its piece (area in 2-D, volume in 3-D);
- **communication** per rank is proportional to the number of cells on its **border**, the halo (perimeter in 2-D, surface in 3-D).

For an $N \times N$ grid on $P$ ranks:

| Decomposition | Work per rank | Halo per rank |
|---|---|---|
| 1-D strips | $N^2/P$ | $2N$ (does not shrink with $P$) |
| 2-D blocks | $N^2/P$ | $4N/\sqrt{P}$ |

For $N = 1000$, $P = 100$: strips spend 20 % of their cells on halo, blocks 4 %. Same work, five times less talking. Only the cut changed. This is the surface-to-volume ratio. The same reasoning picks Dask chunk shapes and Zarr chunk shapes.

```{exercise}
:label: ex-cut-it

A MARS-like grid has $1000 \times 800$ cells (i $\times$ j) and 40 vertical levels. The halo is 1 cell wide. Work per level; ignore the corners.

1. For $P = 4, 16, 64, 256$ ranks, compute the halo/work ratio for **strips** (cut in j only) and for **blocks** (cut in i and j, $P_i = P_j = \sqrt{P}$).
2. From which $P$ does the strip decomposition spend more than 10 % of its cells on halo?
3. Why not cut along the vertical, even though there are 40 levels?
4. *Bonus*: the halo is 2 cells wide (higher-order scheme). What changes?
```

```{solution} ex-cut-it
:class: dropdown

**1. Ratios.**

Strips (cut in j): each rank has a halo of $2 \times 1000$ cells and a work of $800\,000/P$ cells, so the ratio is $2000P/800\,000 = P/400$.

Blocks: halo $2(1000/P_i + 800/P_j) = 3600/\sqrt{P}$, so the ratio is $3600/\sqrt{P} \,/\, (800\,000/P) = 0.0045\sqrt{P}$.

| $P$ | strips | blocks |
|---|---|---|
| 4 | 1 % | 0.9 % |
| 16 | 4 % | 1.8 % |
| 64 | 16 % | 3.6 % |
| 256 | 64 % | 7.2 % |

**2.** $P/400 > 0.10$ for $P > 40$.

**3.** Implicit vertical mixing and the column physics need the whole water column on one rank. Physics constrains the cut, which is why ocean models usually cut only horizontally.

**4. Bonus.** The halo is twice as wide, so every ratio doubles (strips exceed 10 % from $P > 20$; blocks at $P = 256$ reach 14.4 %). A wider stencil means more communication per rank.
```

## Discussion

- Why do the MARS slides cut only along j?
- Which cut would you choose for a Dask array, and why? (See {doc}`01-glorys-xarray-dask-zarr-healpix`.)

Optional unplugged follow-up: {doc}`mpi-humain`.

> Optional unplugged activity; the default Hands-on 1 is the pen-and-paper surface-to-volume exercise in the slides.

# Human MPI: 1-D heat diffusion without a computer

**Session 1 (IMT Atlantique) — unplugged activity, 15 min** · groups of 4 (3 student ranks + 1 "rank 0", or 4 students and the teacher plays rank 0 for everyone)

**Goal:** experience a *domain decomposition* with *halo exchange* (send/recv), a synchronisation *barrier* and a *gather* first-hand, exactly as in MARS (`ljmin`/`ljmax`), before meeting them again in Dask (`map_overlap`).

## Materials
- 1 A3 sheet per group with a bar of **12 cells** numbered 0 to 11 (one big cell = 5 cm).
- Sticky notes (at least 8 per group) and one pen per student. No calculator needed: we only divide by 4.

## The problem
A bar of 12 cells, **both ends are cold walls** (value 0 outside). At t = 0 there is one hot spot: **256 in cell 5**, 0 everywhere else.
At each time step, every cell is replaced by the weighted average of itself and its neighbours:

> **u_new[i] = ( u[i-1] + 2·u[i] + u[i+1] ) / 4**
> (this is `u[i] + 0.25·(u[i-1] − 2·u[i] + u[i+1])`, explicit 1-D diffusion)

The values were chosen so that **the first 4 steps stay integers**. A possible check: **the sum of all cells stays equal to 256** as long as the heat has not reached the walls.

## Decomposition (domain decomposition)
| Rank | Cells owned (`ljmin` → `ljmax`) |
|---|---|
| 0 | 0, 1, 2 |
| 1 | 3, 4, 5 |
| 2 | 6, 7, 8 |
| 3 | 9, 10, 11 |

Each student (= one rank) **copies only their 3 cells** onto their paper strip, plus **one ghost cell (halo) on each side**, which is initially empty. The walls are halos that always equal 0.

## One time step (repeat 4 times)
1. **Send**: I write the value of my edge cell on a sticky note and hand it to my neighbour (left cell → left neighbour, right cell → right neighbour). One sticky note = one message.
2. **Recv**: I stick the notes I received into my ghost cells.
3. **Barrier**: *nobody computes until all ranks have received their notes.* Everyone raises a hand, the teacher says "go".
4. **Compute**: I apply the rule to my 3 cells, using my halos. I write down the new time step.
5. **Gather** (after the 4 steps, or at a chosen step): rank 0 (the teacher or a student) collects the 3 cells of each rank and rebuilds the full bar on the board.

## Table to print (answer key, do not hand out as is)
| t | c0 | c1 | c2 | c3 | c4 | c5 | c6 | c7 | c8 | c9 | c10 | c11 | sum |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | **256** | 0 | 0 | 0 | 0 | 0 | 0 | 256 |
| 1 | 0 | 0 | 0 | 0 | 64 | 128 | 64 | 0 | 0 | 0 | 0 | 0 | 256 |
| 2 | 0 | 0 | 0 | 16 | 64 | 96 | 64 | 16 | 0 | 0 | 0 | 0 | 256 |
| 3 | 0 | 0 | 4 | 24 | 60 | 80 | 60 | 24 | 4 | 0 | 0 | 0 | 256 |
| 4 | 0 | 1 | 8 | 28 | 56 | 70 | 56 | 28 | 8 | 1 | 0 | 0 | 256 |

**Sticky notes exchanged (edge value sent to the neighbour):**

| Step (state used) | Rank 1 → rank 2 (cell 5) | Rank 2 → rank 1 (cell 6) | Rank 0 → rank 1 (cell 2) | Rank 1 → rank 0 (cell 3) | Rank 2 → rank 3 (cell 8) | Rank 3 → rank 2 (cell 9) |
|---|---|---|---|---|---|---|
| 1 (t = 0) | 256 | 0 | 0 | 0 | 0 | 0 |
| 2 (t = 1) | 128 | 64 | 0 | 0 | 0 | 0 |
| 3 (t = 2) | 96 | 64 | 0 | 16 | 0 | 0 |
| 4 (t = 3) | 80 | 60 | 4 | 24 | 4 | 0 |

*(Notes to and from ranks 0 and 3 are 0 at the beginning: the heat only arrives there late. These ranks have almost nothing to compute at first but must still take part in the barrier, see variant B.)*

**To hand out:** the same table, with empty cells except the t = 0 row, and a "sum" column.

## Variants (to run during or after the 4 steps)
- **A. Forget the halo.** One rank computes without waiting for the notes (it assumes 0 at the neighbour). Expected result at step 1: 64 and 128 in cells 4 and 5, but **cell 6 stays at 0 instead of 64**; the sum drops to **192** instead of 256 (then 160, 136...). The conserved sum is a regression test: *it detects the bug*.
- **B. A slow rank (load imbalance).** One student computes "while speaking slowly" (or closes their eyes for 10 s). Everyone else waits at the barrier. Measure: how long do 4 steps take? Who is really working? Note: ranks 0 and 3 only have zeros to compute at steps 1 and 2, but they still have to exchange their notes: *why are they synchronised anyway?*
- **C. Overlapping ownership (the `ljmin = 60` vs `61` bug).** Rank 1 owns cells 3 to 5 and rank 2 owns cells **5** to 8 (cell 5 is owned twice, instead of 6 to 8). Both ranks update cell 5. At the gather, rank 0 stacks the segments: at step 1, cell 5 appears twice (128 + 128), the sum is **384 instead of 256**, and the bar has 13 cells instead of 12. If one of them forgets a note, the two copies of cell 5 diverge, with no runtime error.

## Debriefing (5 min, whole group)
1. How many messages per time step and per rank? And if the bar had 1,000,000 cells with 4 ranks? And with 1,000 ranks? (In 1-D, a rank always exchanges 2 values whatever its size. In 2-D/3-D, the computation grows like the area/volume of the subdomain and the exchanges like its perimeter/surface: the computation-to-communication ratio matters.)
2. What happens if one rank is slower? Which part of the barrier costs the most (waiting, not communication)? How do we balance the load in a coastal model with land points (MARS: ranks with a lot of land compute less)?
3. In MARS (Fortran + MPI): find in the code the equivalents of `ljmin`/`ljmax`, of the halo exchange (`MPI_Sendrecv`/`MPI_Isend`+`MPI_Irecv`), of the barrier (`MPI_Barrier` or the implicit wait), of the gather (`MPI_Gather`, `MPI_Reduce`) when writing the outputs.
4. Why is the `ljmin = 60` bug (slide 16 of 2025) versus `61` (slide 15) dangerous? Which property (sum, number of cells) would detect it without reading the code?
5. **Link with Dask** (session 2, GLORYS notebook, bonus section): a *chunk* is a subdomain; `dask.array.map_overlap(depth=1)` is the halo exchange; `map_blocks` without overlap is variant A (we forget the halo). Who plays the role of the scheduler and of the barrier?
6. If we replace the rule with a 5-point rule (neighbours at distance 2), how large must the halo be? (`depth=2`)

## For the teacher
- Check: the whole table was recomputed with a Python script (rule `(u[i-1]+2u[i]+u[i+1])/4`, walls at 0, hot spot 256 in cell 5): all divisions are exact for 4 steps, and the sum stays equal to 256.
- Suggested timing: 2 min explanation, 6 min for the 4 steps, 3 min for one variant (A recommended, then C for the MARS bug), 4 min debriefing.
- If time is short: do only 2 time steps (t = 1 and 2); the halo is already essential at step 1.

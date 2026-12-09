# Delegating to LLM agents is parallel computing

Many of us now let an LLM write code, and let agents launch jobs, several at once. It feels new. It is not: **delegating to agents is parallel computing with distributed memory**. So everything from this morning applies, including the bugs.

## You are the scheduler

| Parallel computing | LLM agents |
|---|---|
| Decomposition | split the job into tasks that do not touch the same files |
| Private memory per rank | one git worktree per agent |
| Message passing | the prompt and the handover note |
| Barrier / gather | review and merge |
| Load imbalance, deadlock, node failure | one agent stuck, two agents waiting for each other, one agent lost |
| Rank 0 | you |

Agents share no memory: this is MPI, not OpenMP. Whatever the agent must know has to be sent as a message.

## Three insights

**1. The handover note is the halo.** An agent knows only what crosses the cut: its context. Too thin a halo: the work is correct inside and wrong at the edges. Too thick: you pay to pass everything, every time. Two agents owning the same file is the `ljmin=60` bug. Write the cut down: who owns what, what was checked, what is not done.

**2. Amdahl's law has moved onto you.** Ten agents write ten times faster, but you still read at the speed of one. The serial fraction is now your verification. Skipping the check is not a speed-up, it is a wrong answer delivered sooner. Make the check cheap: a small case, a serial reference, an assert.

**3. "It runs" is not "it is parallel" is not "it is right".** An LLM checks what it can see: the exit code and the traceback. It does not see the wall clock, the dashboard or the queue. Three separate checks: runs? parallel (dashboard)? right (equal to the serial result)? At scale an error is multiplied: one job first, then ten, then all.

## Checklist before trusting LLM-written parallel code

- How big is the data? How big is one chunk?
- Which pattern is it: independent, halo, or shuffle? (see {doc}`three-kinds-of-parallelism`)
- Where does it run: how many workers, how much memory each?
- What must come back: timing, number of tasks, the comparison with the serial result?
- Did you run a **canary** (one job, compared by you) before launching a sweep?

A prompt is a job script: resources, inputs, outputs, and what to report.

## Hands-on

Open {doc}`02-why-is-this-llm-code-slow`: three snippets written by an LLM, all of which run and give the right numbers. For each one, open the dashboard, name the pattern, fix it, and check that the fast version gives the same result as the slow one.

## Whatever you cut, ask the same three questions

| | Ocean (MPI) | Data (Dask, Zarr) | Earth (HEALPix) | Work (agents) |
|---|---|---|---|---|
| Where do I cut? | `ljmin`/`ljmax` | chunks | cells | tasks and worktrees |
| What crosses the cut? | halo rows | the task graph | neighbours, shared ids | context, handover notes |
| Who checks the pieces fit? | serial run | dashboard, serial result | one grid for all | **you** |

The machine got faster every year. The last row never changed.

# Datarmor 2026 and Slurm

Datarmor is the HPC centre of Ifremer. Source: [doc.hpc.ifremer.fr](https://doc.hpc.ifremer.fr) (pages updated 22 September 2026).

## Datarmor, 2017 versus 2026

| | 2017–2025 (Datarmor v1) | 2026 (new Centre Datarmor) |
|---|---|---|
| Scheduler | PBS Pro | **Slurm** (partitions `cpu`, `gpu`, `ops`; max walltime 7 days, `ops` 1 day) |
| CPU | 11 088 cores, 426 TFLOPS | 120 compute nodes, 2 × AMD EPYC 9655 = 192 cores and 768 GiB per node. "Soon": 20 000 cores on 160 nodes, 2 PFLOPS FP64 |
| GPU | 4 GPUs (visualisation) | 4 × NVIDIA DGX A100 (8 × A100 80 GB each); Slurm features `a100`, `h200` (`--constraint h200`) |
| Network | InfiniBand FDR 56 Gb/s (IB0 for MPI, IB1 for disks) | **InfiniBand 400 Gb/s** + Ethernet 25 Gb/s |
| Storage | Lustre + GPFS + NFS | **IBM Storage Scale**, 3 tiers: flash 395 TiB, hybrid disk 10.8 PiB, tape 59.2 PiB. Home on NetApp Ontap |
| Paths | `$DATAWORK`, `$SCRATCH` … | `$HOME` (50 GB), `$SCRATCH` (5 TB), `$WORK` (1 TB), `/scale/project` |

From 2017 to 2026: about 2× the cores, about 5× the FLOPS, but **7× the network bandwidth**. The machine is built around communication. Fugaku (Japan), with about 160 000 ARM nodes on its own Tofu network, teaches the same lesson.

## Slurm basics

```bash
sbatch job.sh          # submit a job script
squeue -u $USER        # list your jobs
scancel <jobid>        # cancel a job
```

Slurm also has a REST API (see the Datarmor documentation).

## Job array: embarrassingly parallel

One task per line of `file_list.txt`, no communication between tasks. This is the pattern for "one job per fish tag". Script from the Datarmor documentation:

```bash
#!/bin/bash
#SBATCH --job-name=process_filelist
#SBATCH --partition=cpu
#SBATCH --array=0-99
#SBATCH --time=02:00:00
#SBATCH --cpus-per-task=1
#SBATCH --mem=1G
FILE=$(sed -n "$((SLURM_ARRAY_TASK_ID+1))p" file_list.txt)
python process_file.py "$FILE"
```

## MPI with `srun`: tightly coupled

:::{note}
Illustrative, not run on Datarmor in this course.
:::

A minimal MPI job on the `cpu` partition (the program name is a placeholder):

```bash
#!/bin/bash
#SBATCH --job-name=mpi_example
#SBATCH --partition=cpu
#SBATCH --ntasks=64
#SBATCH --time=01:00:00
srun ./my_mpi_program
```

## Dask on Slurm with dask-jobqueue

:::{note}
Illustrative, not run on Datarmor in this course. Dask is not mentioned in the Datarmor documentation.
:::

```python
from dask_jobqueue import SLURMCluster
from dask.distributed import Client

cluster = SLURMCluster(
    queue="cpu",           # partition
    cores=8,
    memory="32GB",
    walltime="01:00:00",
)
cluster.scale(jobs=4)      # submit 4 Slurm jobs, each a Dask worker
client = Client(cluster)
```

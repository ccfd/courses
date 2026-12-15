---
number: 8
course: HPC
material: Labs
author: J. Gałecki
title: Lab 8
---

# Lab VIII


## Overview

In this lab you will run a structural finite element simulation with ANSYS Mechanical APDL (MAPDL) on the cluster, **without using the ANSYS GUI**. The physics is deliberately simple (a 2D cantilever beam) so that we can focus on the technical workflow:

1. Preparing an APDL input file
2. Writing and submitting a SLURM batch job
3. Monitoring the job
4. Checking the results and downloading images

Note that you can also use ANSYS Mechanical using the PyMAPDL Python interface. This is outside the scope of this lab, but feel free to use it in your assignments.

### Files

| File | Description |
|---|---|
| `beam2d.dat` | Part 1: APDL input file for the 2D beam |
| `run_beam2d.sh` | Part 1: SLURM job script |
| `beam3d.dat` | Part 2: APDL input file for a larger 3D beam |
| `run_beam3d_smp.sh` | Part 2: job script, SMP (threads) on one node |
| `run_beam3d_dmp.sh` | Part 2: job script, DMP (MPI) on one node |
| `run_beam3d_multinode.sh` | Part 2: job script, DMP (MPI) on two nodes |

You can download the files [here](http://ccfd.github.io/courses/code/hpc/lab-mapdl.zip)

**Remember to replace XXX with your actual grant number in the slurm scripts**

The lab has two parts:

- **Part 1 (sections 1–8):** run a single small job from start to finish.
- **Part 2 (section 9):** run a larger model on several cores with SMP and MPI.

## 1. The model

A steel beam, 1 m long and 0.1 m high, is fixed on the left edge. A total downward load of 1000 N is spread over the right edge.

```
   ||
   ||==================================|
   ||                                  |  ↓ ↓ ↓  P = 1000 N
   ||==================================|
   ||
  fixed            L = 1.0 m
```

- Element type: PLANE183 (8-node quadrilateral, plane stress, unit thickness)
- Material: E = 200 GPa, ν = 0.3
- Expected tip deflection from beam theory: about **2.0 × 10⁻⁵ m**

The input file solves the model and then writes:

- `tip_deflection.txt`: the computed tip deflection
- five PNG images: mesh, deformed shape, vertical displacement, von Mises stress and bending stress

## 2. Log in and set up a working directory

Log in to the cluster and create a folder for the lab:

```bash
mkdir -p ~/ansys_lab
cd ~/ansys_lab
```

Copy `beam2d.dat` and `run_beam2d.sh` into this folder.

> **Important:** Never run ANSYS directly on the login node. All simulations must go through the job scheduler.

## 3. Look at the input file

Open `beam2d.dat` in a text editor (`nano`, `vim` or similar) and find the following sections:

| Section | What it does |
|---|---|
| Parameters | Geometry, load, material and element size |
| `/PREP7` | Builds the geometry, mesh, supports and load |
| `/SOLU` | Solves the static analysis |
| `/POST1` | Reads the results and writes the tip deflection to a text file |
| `/SHOW,PNG` | Sends every plot to a PNG file instead of the screen |

The key lines for producing images without a GUI are:

```apdl
/SHOW,PNG          ! send all plots to PNG files
/GFILE,1200        ! image resolution in pixels
PLNSOL,S,EQV       ! each plot command writes one image
/SHOW,CLOSE        ! close the image output
```

## 4. Look at the job script

Open `run_beam2d.sh`. The lines starting with `#SBATCH` tell SLURM what resources the job needs:

| Line | Meaning |
|---|---|
| `--job-name beam2d` | Name shown in the queue |
| `--account XXX` | Computing grant the job is charged to |
| `--partition topola` | Partition (group of nodes) the job runs on |
| `--nodes 1` | One compute node |
| `--ntasks 1` | One core |
| `--time=00:10:00` | Maximum run time (10 minutes) |
| `--output=%x_%j.log` | Log file, named after the job name and job ID |

The rest of the script:

1. loads ANSYS with `module load apps/ansys/24.2`
2. sets `KMP_AFFINITY=disabled` (see [Troubleshooting](#7-troubleshooting))
3. creates a separate folder `run_<jobid>` for this job and copies the input there
4. runs MAPDL in batch mode:
   ```bash
   mapdl -b nolist -np $SLURM_NTASKS -j beam2d -i beam2d.dat -o beam2d.out
   ```
5. checks the error file and prints a short summary

MAPDL command-line options used:

| Option | Meaning |
|---|---|
| `-b nolist` | Batch mode; do not echo the input file into the output |
| `-np N` | Number of cores |
| `-j beam2d` | Job name; all output files start with this name |
| `-i` / `-o` | Input file / output file |

## 5. Submit and monitor the job

Submit the job:

```bash
sbatch run_beam2d.sh
```

SLURM replies with a job ID, for example `Submitted batch job 123456`.

Check the queue:

```bash
squeue -u $USER
```

The `ST` column shows the job state: `PD` = pending, `R` = running. When the job disappears from the list, it has finished.

## 6. Check the results

Read the job log:

```bash
cat beam2d_<jobid>.log
```

Then look in the run folder:

```bash
cd run_<jobid>
ls -lh
```

You should see these files:

| File | Contents |
|---|---|
| `beam2d.out` | Full MAPDL output |
| `beam2d.err` | Warnings and errors only. **Always check this file.** |
| `beam2d.log` | The commands that were actually executed |
| `beam2d.rst` | Results file (can be opened later in the GUI or with Python) |
| `tip_deflection.txt` | The computed tip deflection |
| `beam2d000.png` – `beam2d004.png` | Result images |

Check for errors:

```bash
grep "ERROR" beam2d.err
```

No output means no errors. Then compare the tip deflection with the expected value of about 2.0 × 10⁻⁵ m:

```bash
cat tip_deflection.txt
```

### Download the images

From a terminal **on your own computer** (not on the cluster), run:

```bash
scp <username>@<cluster-address>:~/ansys_lab/run_<jobid>/*.png .
```

| Image | Shows |
|---|---|
| `beam2d000.png` | Mesh |
| `beam2d001.png` | Deformed shape |
| `beam2d002.png` | Vertical displacement UY |
| `beam2d003.png` | Von Mises stress |
| `beam2d004.png` | Bending stress SX |

---

## 7. Troubleshooting

**MAPDL crashes immediately with an OpenMP error**

```
OMP: Error #100: Fatal system error detected.
OMP: System error #22: Invalid argument
```

The Intel OpenMP library bundled with ANSYS cannot query the CPUs assigned to the job. Fix it by disabling its CPU affinity handling before starting MAPDL:

```bash
export KMP_AFFINITY=disabled
```

This line is already in `run_beam2d.sh`.

**The job finished, but there are no images or results**

Look in `beam2d.err` and near the end of `beam2d.out`. A job can finish "successfully" in SLURM even if MAPDL stopped with an error.

**Single-core jobs work, but jobs with several cores hang or fail**

With more than one core, MAPDL starts several processes using MPI. If this fails, check the end of the job log and the `.out` files for MPI error messages. To find out whether MPI is the problem, add `-smp` to the `mapdl` line: this runs with threads instead of MPI processes, on one node only. Report the problem to your instructor.

**The job stays pending (`PD`) for a long time**

The cluster may be busy, or all ANSYS licenses may be in use. Check the reason:

```bash
squeue -u $USER -o "%.10i %.10T %.30R"
```

---

## 8. Tasks

Complete the following tasks and answer the questions.

### Task 1: Run the base case
Submit the job as provided. Record the job ID, the run time (`sacct`) and the tip deflection. Download the five images.

*Question:* How close is the computed tip deflection to the value from beam theory?

### Task 2: Change the model
Edit `beam2d.dat`: double the load `P`, and halve the element size `ESZ`. Resubmit.

*Questions:* How did the tip deflection change? How did the number of nodes and elements change? (Search for "nodes" in `beam2d.out`.)

### Task 3: More cores
Change `--ntasks 1` to `--ntasks 4` in the job script and resubmit. Compare the elapsed time with Task 2:

```bash
grep -i "elapsed" run_<jobid>/beam2d.out
```

*Question:* Did the job run faster? Why might a small model not benefit from more cores?

### Task 4: Several jobs at once
Make three copies of the input file with three different element sizes, and submit all three jobs. Use `squeue` to watch them.

*Question:* Why is it important that every job runs in its own folder?

---

## 9. Part 2: Using more cores (SMP and MPI)

The 2D beam in Part 1 is so small that one core is enough. Real models are often much larger, and MAPDL can then use several cores to solve them faster. In this part you run a larger 3D model in three ways: on one core, with SMP and with MPI.

### 9.1 SMP and DMP

MAPDL has two ways of using several cores:

| | **SMP** (shared-memory parallel) | **DMP** (distributed-memory parallel) |
|---|---|---|
| How it works | **One** MAPDL process with several **threads** | **Several** MAPDL processes that communicate through **MPI** |
| Where it can run | One node only | One node or several nodes |
| MAPDL option | `-smp -np N` | `-dis -np N` (on one node) or `-dis -machines ...` (several nodes) |
| SLURM request | `--ntasks 1 --cpus-per-task N` | `--ntasks N --cpus-per-task 1` |
| Memory use | Lower | Higher (each process holds part of the model) |
| Typical speedup | Good up to about 4–8 cores | Usually better, and can go beyond one node |

DMP is the default in ANSYS 2024 R2: the earlier runs in Part 1 already started in DMP mode, with one process.

**Matching SLURM and MAPDL matters.** SLURM reserves the cores, and MAPDL has to be told to use the same number:

- For **SMP**, ask for one task with several CPUs, and pass `-np $SLURM_CPUS_PER_TASK`.
- For **DMP**, ask for several tasks, and pass `-np $SLURM_NTASKS`.

If the numbers do not match, MAPDL either leaves reserved cores idle or runs more processes than there are cores, which makes it slower.

### 9.2 The model

The model is the cantilever beam from Part 1 in 3D: 1 m long with a 0.1 × 0.1 m cross-section, meshed with 20-node hexahedral elements (SOLID186). The mesh density is set by `NDIV`, the number of elements through the height, which is passed on the command line:

```bash
mapdl ... -i beam3d.dat -o beam3d.out -ndiv 20
```

Any option MAPDL does not recognize becomes an APDL parameter, so `-ndiv 20` sets `NDIV = 20` inside the input file. With `NDIV = 20` the model has 80,000 elements and about one million degrees of freedom. That is large enough to benefit from several cores, and it still solves in a few minutes on one core.

The job writes `tip_deflection.txt` with the number of nodes and the tip deflection. All runs should give the same deflection, whichever way they run in parallel.

### 9.3 The job scripts

There are three scripts. They are the same apart from the `#SBATCH` lines and the `mapdl` command line.

**SMP on one node:** `run_beam3d_smp.sh`

```bash
#SBATCH --nodes 1
#SBATCH --ntasks 1              # ONE process ...
#SBATCH --cpus-per-task 8       # ... with 8 threads

mapdl -b nolist -smp -np $SLURM_CPUS_PER_TASK -j beam3d -i beam3d.dat -o beam3d.out -ndiv 20
```

**DMP (MPI) on one node:** `run_beam3d_dmp.sh`

```bash
#SBATCH --nodes 1
#SBATCH --ntasks 8              # 8 MPI processes ...
#SBATCH --cpus-per-task 1       # ... with 1 core each

mapdl -b nolist -dis -np $SLURM_NTASKS -j beam3d -i beam3d.dat -o beam3d.out -ndiv 20
```

**DMP (MPI) on several nodes:** `run_beam3d_multinode.sh`

```bash
#SBATCH --nodes 2               # 2 nodes ...
#SBATCH --ntasks-per-node 8     # ... with 8 MPI processes each = 16 in total

MACHINES=$(scontrol show hostnames $SLURM_JOB_NODELIST | \
           awk -v n=$SLURM_NTASKS_PER_NODE '{printf "%s%s:%d", (NR>1?":":""), $1, n}')

mapdl -b nolist -dis -machines $MACHINES -j beam3d -i beam3d.dat -o beam3d.out -ndiv 20
```

Across several nodes, MAPDL needs to know which nodes to use and how many processes to start on each. The `MACHINES` line builds this list from the nodes SLURM assigned, in the form `node1:8:node2:8`. The `-machines` option replaces `-np`.

> With DMP, every process writes its own files: `beam3d0.out`, `beam3d1.out` and so on. `beam3d.out` (the file given with `-o`) is the main output. The results from all processes are merged into one `beam3d.rst` at the end.

### 9.4 Tasks

#### Task 5: Run the 3D model on one core
Make a copy of `run_beam3d_dmp.sh` called `run_beam3d_serial.sh` and change it to `--ntasks 1`. Submit it. When it has finished, note the run time:

```bash
sacct -j <jobid> --format=JobID,JobName,NCPUS,Elapsed,MaxRSS,State
```

#### Task 6: SMP and DMP on one node
Submit `run_beam3d_smp.sh` and `run_beam3d_dmp.sh`. Both use 8 cores. Fill in the table:

| Run | Cores | Elapsed time | Speedup = T(1 core) / T |
|---|---|---|---|
| 1 core | 1 | | 1.0 |
| SMP | 8 | | |
| DMP | 8 | | |

*Questions:*
1. Which was faster, SMP or DMP?
2. Was the speedup with 8 cores close to 8? Why not?
3. Do all runs give the same tip deflection?

#### Task 7: Several nodes
Submit `run_beam3d_multinode.sh` (2 nodes, 16 processes). Look at the beginning of the job log to see which nodes were used, and list the `beam3d*.out` files in the run folder.

*Questions:*
1. How many `.out` files were written, and why?
2. Was the run faster than DMP on one node with 8 cores?

#### Task 8: A smaller model
Change `-ndiv 20` to `-ndiv 5` in the SMP and DMP scripts and run them again, with 1 and 8 cores.

*Question:* Does the small model run faster with 8 cores? What does this tell you about choosing the number of cores for a job?

> **Rule of thumb:** More cores help only if the model is large enough. Start a new type of job with a few cores, check the run time, and add more only if they clearly help. Reserved cores that do no useful work are still charged to the grant and are not available to other users.

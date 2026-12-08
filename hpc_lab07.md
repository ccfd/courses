---
number: 7
course: HPC
material: Labs
author: J. Gałecki
title: Lab 7
---

# Lab VII

This lab assumes that you have an active account on the ICM UW HPC infrastructure. If you need help with your account, contact your lab instructor.

Extensive documentation and tutorials for this machine are available at [kdm.icm.edu.pl](https://kdm.icm.edu.pl/).

## 1. Key Ideas Before We Start

An HPC cluster is many computers (called **nodes**) connected together and shared by many people.

| Term | What it means |
|---|---|
| **Login node** | The computer you land on when you log in. Use it for editing files, small tests and submitting jobs. **Do not run heavy work here**: everyone shares it. |
| **Compute node** | The computers that do the real work. You don't log in to them directly; Slurm gives them to you. |
| **Slurm** | The *scheduler*. It keeps a queue of everyone's work and decides when and where each job runs. |
| **Job** | A piece of work you ask Slurm to run, along with the resources it needs. |
| **Partition** | A group of nodes with its own rules (for example, a short-time `debug` partition and a longer `general` one). Sometimes called a "queue". |
| **Resources** | What your job needs: number of CPUs, amount of memory, run time, maybe GPUs. |

**An analogy:** the cluster is a restaurant. The login node is the waiting area, the compute nodes are the tables, and Slurm is the host who seats people. You tell the host how many people are in your party (CPUs), how long you'll stay (time), and you wait to be seated.

The basic workflow is always:

```
write a script  →  submit it with sbatch  →  wait in the queue  →  job runs  →  read the output file
```

## 2. Logging In and Moving Files

### 2.1 Log in with SSH

From a terminal on your own computer:

```bash
$ ssh your_user_name@hpc.icm.edu.pl
```

Provide your password and OTP (2FA code).
When you're in, a welcome message should be displayed.
You can also explicitly check where you are:

```bash
$ hostname
login2

$ pwd
/lu/topola/home/student
```

The hostname tells you you're on a **login node**.

### 2.2 Make a working directory for this lab

```bash
$ mkdir -p ~/slurm-lab
$ cd ~/slurm-lab
```

### 2.3 Copying files (run these on *your own computer*, not the cluster)
In order to copy files from/onto the cluster, you can use the `scp` command.
It works very similarly to `cp`.

Copy a file **to** the cluster:

```bash
$ scp mydata.csv your_user_name@hpc.icm.edu.pl:~/slurm-lab/
```

Copy a file **from** the cluster:

```bash
$ scp your_user_name@hpc.icm.edu.pl:~/slurm-lab/results.txt .
```

Copy a whole folder (note the `-r`):

```bash
$ scp -r myproject/ your_user_name@hpc.icm.edu.pl:~/slurm-lab/
```

> **Tip:** Open two terminal windows: one logged in to the cluster and one on your own computer for `scp`.

## 3. Looking Around the Cluster

### 3.1 What resources exist? — `sinfo`

```bash
$ sinfo
```

Example output:

```
PARTITION AVAIL  TIMELIMIT  NODES  STATE NODELIST
topola*      up 7-00:00:00     64 drain* t6-[1-16],t7-[1-16],t8-[1-16],t9-[1-16]
topola*      up 7-00:00:00     62    mix t1-[1-2,4,6,9-15],t5-[2,5-6,9,11,13],t10-[2,4-7,10-16],t11-[1-4,7,9-10],t12-[1-3,5,12,14-16],t13-[13,15-16],t14-[4,6-16],t15-[2,7,13]
topola*      up 7-00:00:00     57  alloc t1-[3,5,7-8,16],t5-[1,3-4,7-8,10,12,14-16],t10-[1,3,8-9],t11-[5-6,8,11-15],t12-[4,6-11,13],t13-[1-12,14],t14-[1-3,5],t15-[3,6,9-10,15]
topola*      up 7-00:00:00      9   idle t11-16,t15-[1,4-5,8,11-12,14,16]

```

How to read it:

- **PARTITION**: the partition name. The `*` marks the **default** partition (used if you don't pick one).
- **TIMELIMIT**: the longest a job can run there (`7-00:00:00` = 7 days).
- **STATE**: `idle` = free, `mix` = partly used, `alloc` = fully used, `down`/`drain` = unavailable.

Note that `topola` is simply the name of the cluster you have logged onto.

A more detailed, node-by-node view:

```bash
$ sinfo -N -l
```

### 3.2 What's running? — `squeue`

See every job on the cluster:

```bash
$ squeue
```

See only **your** jobs (you'll use this constantly):

```bash
$ squeue --me
```

Example output:

```
  JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
 123456   general   my_job  yourusr  R       5:12      1 node007
 123457   general   my_job  yourusr PD       0:00      1 (Resources)
```

The **ST** (state) column:

| Code | Meaning |
|---|---|
| `PD` | Pending: waiting in the queue |
| `R`  | Running |
| `CG` | Completing: finishing up |
| `CD` | Completed (usually only shown briefly) |
| `F`  | Failed |

For pending jobs, the last column shows **why** they're waiting, e.g. `(Resources)` (waiting for free nodes) or `(Priority)` (others are ahead of you).

---

## 4. Your First Job with `srun`

### 4.1 `srun`

`srun` runs a single command on a compute node and shows you the output right away. It's great for quick tests.

First, run `hostname` on the login node:

```bash
$ hostname
login2
```

Now ask Slurm to run it on a compute node:

```bash
$ srun --partition topola --account XXX hostname
t5-13.hpc.icm.edu.pl
```

Substitute `XXX` for your allocation ID (displayed in the login message, also available through the [`granty.icm.edu.pl`](http://granty.icm.edu.pl) website).
This represents the pool of CPU hours granted by the system administrator, which you can draw upon for your computational jobs. 

The name has changed. Your command ran on a different computer. That's Slurm at work!

Try running it on 4 tasks at once:

```bash
$ srun --partition topola --account XXX --ntasks=4 hostname
t5-13.hpc.icm.edu.pl
t5-14.hpc.icm.edu.pl
t5-13.hpc.icm.edu.pl
t5-13.hpc.icm.edu.pl
```

The command ran 4 times, once per task.

> **Limitation:** `srun` keeps your terminal busy until the job finishes. If you log out or lose your connection, the job dies. For real work, use batch jobs (see below).

### 4.2 Interactive session

Directly submitting a job using `srun` can be useful, but it's more useful to be able to get a terminal on a compute node and interactively run some commands.
Essentially, we'd like to `ssh` from the login node onto a compute node (within the constraints of the slurm queue).

To get an interactive session, launch `bash` via `srun`, additionally passing the `--pty` option:

```bash
$ srun --partition topola --account XXX --pty bash -l
==========================================
SLURM_JOB_ID = 123456
SLURM_JOB_NODELIST = t5-11
==========================================
```

Notice that the prompt has changed.
You're now running on the compute node.
You can confirm this by executing `hostname` once again.

Press `ctrl + D` to log out (back to the login node).

## 5. Modules

Now that we are on the compute node, we can do some useful work.
Usually, we need to use some software installed on the cluster.
HPC clusters usually have loads of different tools and codes available, often with conflicting versions or dependencies.
To help manage this zoo, software is made available through **modules**, which must be explicitly loaded for the software to become available (opt-in model).

### 5.1 Viewing available modules

Start a new interactive session.
To view the list of available modules, call:

```bash
$ module av
------------------------------------------------------------------------------------------------------------ /apps/modulefiles -------------------------------------------------------------------------------------------------------------
apps/abinit/10.0.9            apps/fluent/23.1       apps/lammps/20230802.3        apps/osu-micro-benchmarks/7.4/intel-oneapi-mpi  apps/vasp/5.4.4                                   common/mpi/mpich/4.2.3         
apps/amber/24                 apps/fluent/24.2       apps/libnsl/2.0.1             apps/osu-micro-benchmarks/7.4/mpich             apps/vasp/6.5.0                                   common/mpi/openmpi/5.0.3       
apps/anaconda/2024-10         apps/fluent/25.2       apps/lumerical/252            apps/osu-micro-benchmarks/7.4/openmpi           apps/vasp/6.6.0                                   common/netcdf-c/4.9.2          
apps/ansys/23.1               apps/gaussian/09/E.01  apps/mathematica/14.1         apps/qgis/3.34.0                                apps/vasp/6.6.1                                   common/netcdf-fortran/4.6.1    
apps/ansys/24.2               apps/gaussian/16/C.02  apps/mathematica/15.0         apps/quantum-espresso/7.2                       apps/wannier90/3.1.0                              common/netlib-scalapack/2.2.0  
apps/bagel/1.2.2              apps/gnuplot/6.0.0     apps/matlab/R2022a            apps/quantum-espresso/7.3.1                     common/bedtools2/2.31.1                           common/openblas/0.3.26         
apps/cp2k/2024.1              apps/grads/2.2.3       apps/module_permission_check  apps/quantum-espresso/7.4.1                     common/compilers/gcc/8.5.0                        common/parmetis/4.0.3          
apps/dalton/2020.0            apps/gromacs/2023      apps/ninja/1.11.1             apps/quantum-espresso/7.5                       common/compilers/gcc/13.2.0                       common/samtools/1.19.2         
apps/dalton/master            apps/gromacs/2024.1    apps/nwchem/7.2.3             apps/quantumatk/2025.06                         common/compilers/intel-oneapi-compilers/2024.1.0  common/trilinos/15.1.1         
apps/dftbplus/23.1            apps/gromacs/2026.4    apps/openfoam/2106_220610     apps/r/4.4.0                                    common/fftw/3.3.10                                qgis-environment               
apps/dftd4/3.5.0              apps/jdftx/1.7.0       apps/openmx/3.9               apps/runner2/2.0                                common/hdf5/1.14.3                                
apps/dl-poly/5.1.0            apps/julia/1.10.2      apps/orca/avx2-6.0.1          apps/siesta/5.2.1                               common/intel-oneapi-mkl/2024.0.0                  
apps/elk/8.3.22               apps/kim-api/2.4.1     apps/orca/avx2-6.1.0          apps/siesta/5.4.1                               common/libxc/6.2.2                                
apps/fhi-aims/fhi-aims240507  apps/kokkos/4.2.01     apps/osmesa/11.2.0            apps/subread/2.0.6                              common/mpi/intel-oneapi-mpi/2021.14.0 
```

### 5.2 Loading modules

To load a module, use `module load`.
We'll use a compiler as an example.
To print the version of `g++` (C++ compiler) call:

```bash
g++ --version
```

Now load the following module:

```bash
module load common/compilers/gcc/13.2.0
```

Check the version of `g++` once again - is it the same?

You can also explicitly print the loaded modules by calling `module list`.

## 6. Batch jobs

A **batch job** is a bash script with some special comment lines at the top that tell Slurm what you need. You submit it, and Slurm runs it when resources are free, even if you've logged off.

### 6.1 Write your first batch script

Create a file called `hello.sh`:

```bash
$ nano hello.sh
```

Paste in:

```bash
#!/bin/bash -l
#SBATCH --job-name hello         # A name for your job
#SBATCH --partition topola       # Which partition to use
#SBATCH --account XXX            # Which account to take the CPUh budget from
#SBATCH --time=00:05:00          # Max run time (HH:MM:SS)
#SBATCH --ntasks=1               # Number of tasks (processes)
#SBATCH --mem=1G                 # Memory for the job
#SBATCH --output=hello_%j.out    # Output file (%j = job ID)

echo "Hello from Slurm!"
echo "Job ID:       $SLURM_JOB_ID"
echo "Running on:   $(hostname)"
echo "Started at:   $(date)"

sleep 30    # Pretend to do some work for 30 seconds

echo "Finished at:  $(date)"
```

Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X` in nano).

**What's going on here?**

- `#!/bin/bash -l` — this is a bash script.
- Lines starting with `#SBATCH` are **instructions to Slurm**. To bash they're just comments, but `sbatch` reads them.
- **All `#SBATCH` lines must come before the first real command.** Slurm stops reading them once it hits a normal line.
- Everything after that is a normal bash script.

Notice that the provided options correspond to the once we gave earlier to `srun` directly in the command line.
You can see a full list of the options in the [documentation]](https://slurm.schedmd.com/sbatch.html).

### 6.2 Submit it

```bash
$ sbatch hello.sh
Submitted batch job 123460
```

Note the job ID.

### 4.3 Watch it

```bash
$ squeue -u $USER
  JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
 123460     debug    hello  yourusr  R       0:08      1 node002
```

Run it again every few seconds. Once the job disappears from the list, it's finished.

> **Tip:** `watch -n 5 squeue -u $USER` refreshes the view every 5 seconds. Press `Ctrl+C` to stop watching.

### 4.4 Read the output

Anything your script prints goes into the output file, not your screen:

```bash
$ ls
hello.sh  hello_123460.out

$ cat hello_123460.out
Hello from Slurm!
Job ID:       123460
Running on:   node002.example-host.com
Started at:   Mon Dec  7 10:15:02 UTC 2026
Finished at:  Mon Dec  7 10:15:32 UTC 2026
```

### 4.5 Separating errors from normal output

By default, error messages go into the same file. To split them, add:

```bash
#SBATCH --output=hello_%j.out
#SBATCH --error=hello_%j.err
```

Useful filename patterns:

| Pattern | Replaced with |
|---|---|
| `%j` | Job ID |
| `%x` | Job name |
| `%A` | Job array's main ID (see Part 8) |
| `%a` | Job array task number (see Part 8) |

Example: `--output=%x_%j.out` produces `hello_123460.out`.

---

## Part 5: Asking for the Right Resources

Slurm only gives your job what you ask for. Ask for too little and your job is killed; ask for far too much and you wait longer in the queue (and block others).

### 5.1 The most common options

| Option | Example | Meaning |
|---|---|---|
| `--time` | `--time=01:30:00` | Max run time. Formats: `MM:SS`, `HH:MM:SS`, `D-HH:MM:SS`. The job is **killed** when this runs out. |
| `--ntasks` | `--ntasks=1` | Number of separate processes (tasks). Most beginner jobs use 1. |
| `--cpus-per-task` | `--cpus-per-task=4` | CPU cores for each task. Use this for programs that use multiple threads. |
| `--mem` | `--mem=8G` | Total memory per node. Units: `M`, `G`. |
| `--nodes` | `--nodes=1` | Number of computers (nodes). Keep this at 1 unless your program is built to span nodes (e.g. MPI). |
| `--partition` | `--partition=general` | Which partition to use. |
| `--gres` | `--gres=gpu:1` | Generic resources, usually GPUs. |
| `--mail-type` | `--mail-type=END,FAIL` | When to email you. |
| `--mail-user` | `--mail-user=you@example-host.com` | Where to send email. |

> **ntasks vs. cpus-per-task:** Think of a **task** as one running program and **cpus-per-task** as how many cores that one program gets. A normal Python script that uses 4 threads is `--ntasks=1 --cpus-per-task=4`, *not* `--ntasks=4` (which would run 4 copies).

### 5.2 Example: a multi-core Python job

Create a Python script called `count_primes.py`:

```python
import os
import sys
from multiprocessing import Pool

def is_prime(n):
    if n < 2:
        return False
    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            return False
    return True

if __name__ == "__main__":
    limit = int(sys.argv[1]) if len(sys.argv) > 1 else 2_000_000
    # Use the number of CPUs Slurm gave us (default to 1 if not set)
    workers = int(os.environ.get("SLURM_CPUS_PER_TASK", 1))
    print(f"Counting primes below {limit} using {workers} workers")
    with Pool(workers) as pool:
        results = pool.map(is_prime, range(limit), chunksize=10_000)
    print(f"Found {sum(results)} primes")
```

Create the batch script `primes.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=primes
#SBATCH --partition=general
#SBATCH --time=00:15:00
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=4G
#SBATCH --output=%x_%j.out

echo "Job $SLURM_JOB_ID on $(hostname) with $SLURM_CPUS_PER_TASK CPUs"

# Load Python (see Part 7 for modules; your cluster's module name may differ)
module load python

time python3 count_primes.py 2000000
```

Submit it:

```bash
$ sbatch primes.sh
Submitted batch job 123470
```

When it finishes, look at the output, including the time it took:

```bash
$ cat primes_123470.out
```

**Try it:** change `--cpus-per-task` to `1`, resubmit, and compare the `real` time. Then try `8`.

### 5.3 Handy Slurm environment variables

Inside a running job, Slurm sets variables you can use in your script:

| Variable | Contains |
|---|---|
| `$SLURM_JOB_ID` | The job ID |
| `$SLURM_JOB_NAME` | The job name |
| `$SLURM_CPUS_PER_TASK` | CPUs per task you asked for |
| `$SLURM_NTASKS` | Number of tasks |
| `$SLURM_JOB_NODELIST` | Nodes your job is on |
| `$SLURM_SUBMIT_DIR` | Directory you ran `sbatch` from |
| `$SLURM_ARRAY_TASK_ID` | Task number in a job array |

### 5.4 Command-line options override the script

You can override any `#SBATCH` line when submitting, without editing the file:

```bash
$ sbatch --time=00:30:00 --cpus-per-task=8 primes.sh
```

---

## Part 6: Monitoring, Inspecting and Cancelling Jobs

### 6.1 Cancel a job — `scancel`

Submit a job that runs for a long time. Create `long.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=long
#SBATCH --partition=debug
#SBATCH --time=00:10:00
#SBATCH --output=%x_%j.out

echo "Starting a long job..."
sleep 600
echo "Done"
```

```bash
$ sbatch long.sh
Submitted batch job 123480

$ scancel 123480

$ squeue -u $USER
```

The job is gone.

More ways to cancel:

```bash
$ scancel -u $USER              # Cancel ALL your jobs (careful!)
$ scancel --name=long           # Cancel jobs with a given name
$ scancel -u $USER -t PENDING   # Cancel only your pending jobs
```

### 6.2 Details of a running or pending job — `scontrol`

```bash
$ scontrol show job 123480
```

This prints everything Slurm knows about the job: resources, time limit, working directory, output file, and the **Reason** it's pending.

### 6.3 History of finished jobs — `sacct`

`squeue` only shows jobs that are pending or running. For jobs that have finished, use `sacct`:

```bash
$ sacct -u $USER --starttime=today
```

A more useful layout:

```bash
$ sacct -j 123470 --format=JobID,JobName,State,Elapsed,TotalCPU,MaxRSS,ReqMem,ExitCode
```

```
JobID           JobName      State    Elapsed   TotalCPU     MaxRSS     ReqMem ExitCode
------------ ---------- ---------- ---------- ---------- ---------- ---------- --------
123470           primes  COMPLETED   00:00:41  02:31.552                    4G      0:0
123470.batch      batch  COMPLETED   00:00:41  02:31.552    310512K                 0:0
```

- **State**: `COMPLETED`, `FAILED`, `TIMEOUT`, `OUT_OF_MEMORY`, `CANCELLED`…
- **Elapsed**: how long it actually ran. Use this to set a sensible `--time` next time.
- **MaxRSS**: the most memory it actually used. Use this to set `--mem` next time.
- **ExitCode**: `0:0` means success.

> **Tip:** Some clusters also have `seff`, which prints a friendly efficiency summary: `seff 123470`. If it says "command not found", stick with `sacct`.


## Part 10: Exercises

Try these yourself before looking at the solutions.

**Exercise 1.** Use `sinfo` to find out: what is the default partition, and what is its time limit?

**Exercise 2.** Write a batch script `whoami.sh` that:

- sets the job name to `myinfo`
- runs for at most 2 minutes on the `topola` partition
- prints your username, the node name, the current date, and the number of CPUs it was given
- writes output to a file named `myinfo_<jobid>.out`

**Exercise 3.** Submit this script and look at what happens. Why does it fail?

```bash
#!/bin/bash
#SBATCH --job-name=too_slow
#SBATCH --partition=debug
#SBATCH --time=00:00:20
#SBATCH --output=%x_%j.out

echo "Starting"
sleep 60
echo "Finished"
```

**Exercise 4.** What is wrong with this script? Will the job get 4 CPUs?

```bash
#!/bin/bash
#SBATCH --job-name=oops
echo "Setting things up"
#SBATCH --cpus-per-task=4
#SBATCH --time=00:05:00

python3 my_program.py
```

**Exercise 5.** Write a job array script that runs 5 tasks. Each task should print `"Hello from task N"`, where N is the task number, and save output to `logs/hello_<arrayjobid>_<taskid>.out`.

**Exercise 6.** After running the `primes.sh` job from Part 5, use `sacct` to find how much memory it actually used. Was the 4G request reasonable?

---

### Solutions

<details>
<summary>Exercise 1</summary>

```bash
$ sinfo
```

The partition with `*` after its name is the default. Its time limit is in the `TIMELIMIT` column. In our example output, it's `general`, with a limit of 2 days (`2-00:00:00`).
</details>

<details>
<summary>Exercise 2</summary>

```bash
#!/bin/bash
#SBATCH --job-name=myinfo
#SBATCH --partition=debug
#SBATCH --time=00:02:00
#SBATCH --output=myinfo_%j.out

echo "User:  $USER"
echo "Node:  $(hostname)"
echo "Date:  $(date)"
echo "CPUs:  ${SLURM_CPUS_PER_TASK:-1}"
```

`${SLURM_CPUS_PER_TASK:-1}` prints `1` if the variable isn't set (it's only set when you use `--cpus-per-task`).

```bash
$ sbatch whoami.sh
```
</details>

<details>
<summary>Exercise 3</summary>

The job asks for 20 seconds (`--time=00:00:20`) but sleeps for 60. Slurm kills it when the time runs out. The output file will contain `Starting` but not `Finished`, and probably a message like `CANCELLED ... DUE TO TIME LIMIT`. Check with:

```bash
$ sacct -j <jobid> --format=JobID,State,Elapsed
```

The state will be `TIMEOUT`. Fix: ask for more time than the job needs, e.g. `--time=00:02:00`.
</details>

<details>
<summary>Exercise 4</summary>

No. The `echo` line is the first real command, and Slurm **stops reading `#SBATCH` lines** once it sees one. So `--cpus-per-task=4` and `--time=00:05:00` are ignored, and the job gets the defaults. Fix: move all `#SBATCH` lines directly under `#!/bin/bash`, before any commands.
</details>

<details>
<summary>Exercise 5</summary>

```bash
#!/bin/bash
#SBATCH --job-name=hello_array
#SBATCH --partition=debug
#SBATCH --time=00:02:00
#SBATCH --array=1-5
#SBATCH --output=logs/hello_%A_%a.out

echo "Hello from task $SLURM_ARRAY_TASK_ID"
```

```bash
$ mkdir -p logs
$ sbatch hello_array.sh
```
</details>

<details>
<summary>Exercise 6</summary>

```bash
$ sacct -j <jobid> --format=JobID,State,Elapsed,MaxRSS,ReqMem
```

Look at `MaxRSS` on the `.batch` line. If it shows around 300 MB while you requested 4 GB, you asked for much more than you needed. A request around 1G would be safer and fairer to others, while still leaving headroom.
</details>

## 10 Good Citizenship on a Shared Cluster

- **Don't run heavy work on the login node.** Use `sbatch` or an interactive job.
- **Ask for what you need, plus a little headroom.** Use `sacct` to check what past jobs actually used.
- **Test small first.** Run a short version before submitting a big run.
- **Close interactive sessions** with `exit` (`ctrl + D`) when you're done.
- **Clean up** old output files you no longer need.

---

## Cheat Sheet

```bash
# Connect and copy
ssh your_user_name@hpc.icm.edu.pl
scp file.txt your_user_name@hpc.icm.edu.pl:~/dir/      # to cluster
scp your_user_name@hpc.icm.edu.pl:~/dir/file.txt .     # from cluster

# Cluster info
sinfo                     # partitions and node states
squeue --me               # your jobs
scontrol show job JOBID   # full details of one job

# Running jobs
srun --pty bash           # interactive shell on a compute node
srun hostname             # run one command on a compute node
sbatch script.sh          # submit a batch script

# Managing jobs
scancel JOBID             # cancel a job
scancel -u $USER          # cancel all your jobs
sacct -j JOBID --format=JobID,State,Elapsed,MaxRSS,ExitCode

# Software
module avail / load / list / purge
```

**Batch script template:**

```bash
#!/bin/bash -l
#SBATCH --job-name myjob
#SBATCH --partition topola
#SBATCH --account XXX
#SBATCH --time 01:00:00
#SBATCH --ntasks 1
#SBATCH --cpus-per-task 1
#SBATCH --mem 2G
#SBATCH --output %x_%j.out
#SBATCH --error %x_%j.err

module load common/mpi/openmpi
mpic++ -O3 -o program.x my_source.cpp
srun ./program.x
```

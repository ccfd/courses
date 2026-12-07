# Lab: Getting Started with Slurm on an HPC Cluster

**Level:** Beginner
**Time:** About 90–120 minutes
**Prerequisites:** Basic bash: `cd`, `ls`, `pwd`, `mkdir`, `cat`, `nano` (or another text editor), and running a script.
**Cluster used in this lab:** `example-host.com`

---

## Learning Objectives

By the end of this lab you will be able to:

1. Log in to an HPC cluster and move files to and from it.
2. Explain the difference between a **login node** and a **compute node**.
3. Look at the cluster's resources with `sinfo` and `squeue`.
4. Run a quick command on a compute node with `srun`.
5. Write a **batch script** and submit it with `sbatch`.
6. Ask for CPUs, memory and time for your job.
7. Monitor, inspect and cancel jobs.
8. Start an interactive session on a compute node.
9. Run many similar tasks with a **job array**.

> **Note on conventions**
> - Lines starting with `$` are commands you type. Don't type the `$` itself.
> - Replace `yourusername` with your real cluster username.
> - Job IDs (like `123456`) will be different for you.
> - Partition names (`debug`, `general`) are examples. Part 2 shows how to find the real names on your cluster.

---

## Part 0: Key Ideas Before We Start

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

---

## Part 1: Logging In and Moving Files

### 1.1 Log in with SSH

From a terminal on your own computer:

```bash
$ ssh yourusername@example-host.com
```

The first time, you'll be asked to confirm the server's fingerprint. Type `yes`, then enter your password.

When you're in, check where you are:

```bash
$ hostname
login01.example-host.com

$ pwd
/home/yourusername
```

The hostname tells you you're on a **login node**.

### 1.2 Make a working directory for this lab

```bash
$ mkdir -p ~/slurm-lab
$ cd ~/slurm-lab
```

### 1.3 Copying files (run these on *your own computer*, not the cluster)

Copy a file **to** the cluster:

```bash
$ scp mydata.csv yourusername@example-host.com:~/slurm-lab/
```

Copy a file **from** the cluster:

```bash
$ scp yourusername@example-host.com:~/slurm-lab/results.txt .
```

Copy a whole folder (note the `-r`):

```bash
$ scp -r myproject/ yourusername@example-host.com:~/slurm-lab/
```

> **Tip:** Open two terminal windows: one logged in to the cluster and one on your own computer for `scp`.

---

## Part 2: Looking Around the Cluster

### 2.1 What resources exist? — `sinfo`

```bash
$ sinfo
```

Example output:

```
PARTITION AVAIL  TIMELIMIT  NODES  STATE NODELIST
debug        up      30:00      2   idle node[001-002]
general*     up 2-00:00:00     20    mix node[003-022]
general*     up 2-00:00:00      8  alloc node[023-030]
gpu          up 1-00:00:00      4   idle gpu[01-04]
```

How to read it:

- **PARTITION**: the partition name. The `*` marks the **default** partition (used if you don't pick one).
- **TIMELIMIT**: the longest a job can run there (`2-00:00:00` = 2 days).
- **STATE**: `idle` = free, `mix` = partly used, `alloc` = fully used, `down`/`drain` = unavailable.

A more detailed, node-by-node view:

```bash
$ sinfo -N -l
```

> **Write down** the partition names on your cluster. We'll use `debug` for short tests and `general` for normal jobs. Swap in your own names if they differ.

### 2.2 What's running? — `squeue`

See every job on the cluster:

```bash
$ squeue
```

See only **your** jobs (you'll use this constantly):

```bash
$ squeue -u $USER
```

`$USER` is a bash variable that holds your username, so you don't have to type it.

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

## Part 3: Your First Job with `srun`

`srun` runs a single command on a compute node and shows you the output right away. It's great for quick tests.

First, run `hostname` on the login node:

```bash
$ hostname
login01.example-host.com
```

Now ask Slurm to run it on a compute node:

```bash
$ srun --partition=debug --time=00:01:00 hostname
node001.example-host.com
```

The name changed. Your command ran on a different computer. That's Slurm at work.

Try running it on 4 tasks at once:

```bash
$ srun --partition=debug --time=00:01:00 --ntasks=4 hostname
node001.example-host.com
node001.example-host.com
node001.example-host.com
node001.example-host.com
```

The command ran 4 times, once per task.

> **Limitation:** `srun` keeps your terminal busy until the job finishes. If you log out or lose your connection, the job dies. For real work, use batch jobs (next part).

---

## Part 4: Batch Jobs with `sbatch`

A **batch job** is a bash script with some special comment lines at the top that tell Slurm what you need. You submit it, and Slurm runs it when resources are free, even if you've logged off.

### 4.1 Write your first batch script

Create a file called `hello.sh`:

```bash
$ nano hello.sh
```

Paste in:

```bash
#!/bin/bash
#SBATCH --job-name=hello          # A name for your job
#SBATCH --partition=debug         # Which partition to use
#SBATCH --time=00:05:00           # Max run time (HH:MM:SS)
#SBATCH --ntasks=1                # Number of tasks (processes)
#SBATCH --mem=1G                  # Memory for the job
#SBATCH --output=hello_%j.out     # Output file (%j = job ID)

echo "Hello from Slurm!"
echo "Job ID:       $SLURM_JOB_ID"
echo "Running on:   $(hostname)"
echo "Started at:   $(date)"

sleep 30    # Pretend to do some work for 30 seconds

echo "Finished at:  $(date)"
```

Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X` in nano).

**What's going on here?**

- `#!/bin/bash` — this is a bash script.
- Lines starting with `#SBATCH` are **instructions to Slurm**. To bash they're just comments, but `sbatch` reads them.
- **All `#SBATCH` lines must come before the first real command.** Slurm stops reading them once it hits a normal line.
- Everything after that is a normal bash script.

### 4.2 Submit it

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

---

## Part 7: Software Modules

Clusters usually provide software through **environment modules**, so many versions can coexist.

```bash
$ module avail                  # List all available software
$ module avail python           # Search for something specific
$ module load python/3.11       # Load a specific version
$ module list                   # Show what's loaded
$ module unload python/3.11     # Unload one module
$ module purge                  # Unload everything
```

**Best practice:** put `module load` lines **inside your batch script**, after the `#SBATCH` lines. That way the job always gets the same software, no matter what you had loaded when you submitted it:

```bash
#!/bin/bash
#SBATCH --job-name=analysis
#SBATCH --time=00:10:00

module purge
module load python/3.11

python3 my_analysis.py
```

> Module names vary between clusters. Run `module avail` to find the right ones on `example-host.com`.

---

## Part 8: Interactive Jobs

Sometimes you want a shell **on a compute node** to test things, debug or explore, without loading the shared login node.

### 8.1 Interactive shell with `srun --pty`

```bash
$ srun --partition=debug --time=00:30:00 --cpus-per-task=2 --mem=2G --pty bash
```

Your prompt will change to show a compute node:

```bash
[yourusername@node001 ~]$ hostname
node001.example-host.com

[yourusername@node001 ~]$ echo $SLURM_CPUS_PER_TASK
2
```

Do your testing, then **leave when finished** so the resources are released:

```bash
[yourusername@node001 ~]$ exit
```

### 8.2 `salloc`

`salloc` reserves resources and gives you a shell that can launch work on them with `srun`:

```bash
$ salloc --partition=debug --time=00:20:00 --ntasks=2
salloc: Granted job allocation 123490

$ srun hostname
node002.example-host.com
node002.example-host.com

$ exit
salloc: Relinquishing job allocation 123490
```

> **Remember:** interactive jobs use resources the whole time they're open, even if you're not typing. Always `exit` when done.

---

## Part 9: Job Arrays — Running Many Similar Jobs

Say you have 10 input files to process the same way. Instead of writing 10 scripts, use **one** script with a **job array**.

### 9.1 Create some input files

```bash
$ mkdir -p inputs
$ for i in $(seq 1 10); do echo "This is input number $i" > inputs/input_$i.txt; done
$ ls inputs
input_1.txt  input_10.txt  input_2.txt  ...
```

### 9.2 Write the array script — `array.sh`

```bash
#!/bin/bash
#SBATCH --job-name=array_demo
#SBATCH --partition=debug
#SBATCH --time=00:05:00
#SBATCH --mem=500M
#SBATCH --array=1-10
#SBATCH --output=logs/%x_%A_%a.out

# Each copy of this script gets a different SLURM_ARRAY_TASK_ID (1, 2, ... 10)
INPUT=inputs/input_${SLURM_ARRAY_TASK_ID}.txt

echo "Array task $SLURM_ARRAY_TASK_ID running on $(hostname)"
echo "Processing $INPUT"

# "Process" the file: count its words and save the result
wc -w "$INPUT" > results_${SLURM_ARRAY_TASK_ID}.txt
```

Create the logs folder first. **Slurm will not create it for you**, and the job will fail silently without it:

```bash
$ mkdir -p logs
$ sbatch array.sh
Submitted batch job 123500
```

### 9.3 Watch and check

```bash
$ squeue -u $USER
  JOBID PARTITION       NAME     USER ST  TIME NODES NODELIST(REASON)
123500_1    debug array_de  yourusr  R  0:02     1 node001
123500_2    debug array_de  yourusr  R  0:02     1 node001
...
```

When they're done:

```bash
$ ls logs/
array_demo_123500_1.out  array_demo_123500_2.out  ...

$ cat results_*.txt
```

### 9.4 Array variations

```bash
#SBATCH --array=1-100        # Tasks 1 to 100
#SBATCH --array=0-9          # Tasks 0 to 9
#SBATCH --array=1,4,7        # Only tasks 1, 4 and 7
#SBATCH --array=1-100%10     # 1 to 100, but at most 10 running at once
```

Cancel one task or the whole array:

```bash
$ scancel 123500_7           # Just task 7
$ scancel 123500             # The whole array
```

---

## Part 10: Exercises

Try these yourself before looking at the solutions.

**Exercise 1.** Use `sinfo` to find out: what is the default partition, and what is its time limit?

**Exercise 2.** Write a batch script `whoami.sh` that:
- is named `myinfo`,
- runs for at most 2 minutes on the `debug` partition,
- prints your username, the node name, the current date and the number of CPUs it was given,
- writes output to a file named `myinfo_<jobid>.out`.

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

---

## Part 11: Troubleshooting Common Problems

| Symptom | Likely cause | Fix |
|---|---|---|
| Job stuck in `PD` with reason `(Resources)` | Not enough free nodes right now | Wait, or ask for less (fewer CPUs, less memory, shorter time). |
| Job stuck in `PD` with reason `(Priority)` | Other jobs are ahead of you | Wait. Shorter jobs often start sooner. |
| `PD` with `(PartitionTimeLimit)` | Your `--time` is longer than the partition allows | Lower `--time` or use a different partition (check `sinfo`). |
| State `TIMEOUT` | Job ran longer than `--time` | Ask for more time. |
| State `OUT_OF_MEMORY` or "oom-kill" in output | Job used more memory than `--mem` | Ask for more memory; check `MaxRSS` in `sacct`. |
| No output file appears | Output directory doesn't exist | `mkdir -p` the directory before submitting. |
| `sbatch: error: invalid partition specified` | Typo or wrong partition name | Check names with `sinfo`. |
| `command not found` inside the job | Software not loaded | Add `module load ...` to the script. |
| `#SBATCH` options seem ignored | A command appears before them | Put all `#SBATCH` lines right after `#!/bin/bash`. |
| Job fails instantly with "file not found" | Wrong path | Jobs start in the directory you ran `sbatch` from. Use full paths or `cd $SLURM_SUBMIT_DIR`. |

---

## Part 12: Good Citizenship on a Shared Cluster

- **Don't run heavy work on the login node.** Use `sbatch` or an interactive job.
- **Ask for what you need, plus a little headroom.** Use `sacct` to check what past jobs actually used.
- **Test small first.** Run a short version on the `debug` partition before submitting a big run.
- **Close interactive sessions** with `exit` when you're done.
- **Limit huge arrays** with `%`, e.g. `--array=1-1000%50`.
- **Clean up** old output files you no longer need.

---

## Cheat Sheet

```bash
# Connect and copy
ssh yourusername@example-host.com
scp file.txt yourusername@example-host.com:~/dir/      # to cluster
scp yourusername@example-host.com:~/dir/file.txt .     # from cluster

# Cluster info
sinfo                         # partitions and node states
squeue -u $USER               # your jobs
scontrol show job JOBID       # full details of one job

# Running jobs
srun --pty bash               # interactive shell on a compute node
srun hostname                 # run one command on a compute node
sbatch script.sh              # submit a batch script
salloc --time=00:30:00        # reserve resources interactively

# Managing jobs
scancel JOBID                 # cancel a job
scancel -u $USER              # cancel all your jobs
sacct -j JOBID --format=JobID,State,Elapsed,MaxRSS,ExitCode

# Software
module avail / load / list / purge
```

**Batch script template:**

```bash
#!/bin/bash
#SBATCH --job-name=myjob
#SBATCH --partition=general
#SBATCH --time=01:00:00
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=1
#SBATCH --mem=2G
#SBATCH --output=%x_%j.out
#SBATCH --error=%x_%j.err

module purge
module load python

cd $SLURM_SUBMIT_DIR
python3 my_script.py
```

---

**Congratulations!** You've logged in to a cluster, explored it, run interactive and batch jobs, sized your resource requests, and used a job array. Next steps: learn about GPU jobs (`--gres=gpu:1`), job dependencies (`sbatch --dependency=afterok:JOBID`), and multi-node MPI jobs.

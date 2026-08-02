# SLURM on Phoenix — reference sheet

UCSC · Sanford/Miga Lab · login node `mustard` · compute nodes `phoenix-06`…`phoenix-24`

Every number and node name below was read off this cluster, not from documentation.

---

## 1. The one idea everything rests on

**The login node is the front desk. The compute nodes are the workshop out back.**

When you SSH in you land on `mustard` — the front desk. It's shared by everyone and has almost no
muscle. Use it to look at files, edit scripts, and hand in work orders.

The actual machines are `phoenix-06` through `phoenix-24` — hundreds of CPUs and about 2 TB of RAM
each. You never log into them. You describe the job you want, hand that description to SLURM, and
SLURM runs it on a free machine when one comes available.

> **Rule:** anything that takes more than a few seconds, or reads a big file more than once, belongs
> on a compute node. Heavy work on `mustard` slows the login node for the whole lab and can get your
> process killed.

---

## 2. The four commands

| Command | Plain English |
|---|---|
| `sbatch` | Hand in a work order. Returns a job ID and exits immediately — your job runs later, without you. |
| `squeue` | Look at the board. Jobs waiting or running *right now*. Finished jobs vanish from it. |
| `sacct` | Look up the receipt. Jobs that already finished — how long, how much memory, did it fail. |
| `sinfo` | Look at the shop floor. Which machines exist, how big, and are they busy. |

> **The distinction that trips everyone up:** `squeue` is the present, `sacct` is the past. A job
> that finished 30 seconds ago is invisible to `squeue` and fully visible to `sacct`. If your job
> "disappeared," it didn't — you're asking the wrong command.

---

## 3. `squeue` — what's running now

```
squeue --me
```

That alone is enough most of the time. `--me` filters to your jobs; without it you see the whole
cluster.

### Custom columns with `-o`

`-o` lets you choose the columns instead of taking the defaults. Each `%` is one field, the number
is how many characters wide, and a **dot** before the number means right-align.

```
squeue --me -o "%.14i %.10j %.2t %.10M %.6C %R"
```

Read that as: job id 14 wide, name 10 wide, state 2 wide, time used 10 wide, CPUs 6 wide, then
reason with no width limit.

| Code | Shows | Example |
|---|---|---|
| `%i` | Job **i**D | `36030215_3` |
| `%j` | **J**ob name (from `--job-name`) | `jk14` |
| `%t` | S**t**ate, 2-letter | `PD`, `R` |
| `%T` | State, full word | `PENDING` |
| `%M` | Ti**m**e used so far | `4:22` |
| `%L` | Time **l**eft before the wall-clock kill | `1:55:38` |
| `%C` | **C**PUs requested | `16` |
| `%m` | **M**emory requested | `24G` |
| `%P` | **P**artition | `medium` |
| `%R` | **R**eason if waiting, node name if running | `(Priority)` / `phoenix-07` |
| `%u` | **U**ser | `cfortiz` |
| `%V` | Submit time | `2026-08-01T23:49` |

### A real line, decoded

```
         JOBID       NAME ST       TIME   CPUS NODELIST(REASON)
36030215_[1-14       jk14 PD       0:00     16 (None)
```

Job `36030215`, array tasks 1–14 still bundled into one row because none have started. Name `jk14`.
State `PD` = pending. `0:00` elapsed. 16 CPUs per task. Reason `(None)` — nothing is blocking it,
it's just waiting its turn. Once tasks start they split into `36030215_1`, `_2`, and so on.

### Job states

| Code | Meaning |
|---|---|
| `PD` | **Pending.** Waiting. Check the reason column for why. |
| `R` | **Running.** On a compute node right now. |
| `CG` | **Completing.** Finished, SLURM is cleaning up. Usually seconds. |
| `CD` | **Completed.** Exited 0. Success. |
| `F` | **Failed.** Exited non-zero. Read the `.err` file. |
| `TO` | **Timeout.** Hit the `--time` wall and was killed. Ask for more and resubmit. |
| `OOM` | **Out of memory.** Exceeded `--mem`. Ask for more and resubmit. |
| `CA` | **Cancelled** — by you via `scancel`, or by an admin. |
| `NF` | **Node fail.** The machine died. Not your fault. `--requeue` makes SLURM retry automatically. |

### Why is it pending? — reason codes

| Reason | Meaning |
|---|---|
| `(None)` | Just submitted, scheduler hasn't looked yet. Normal. |
| `(Priority)` | Other jobs are ahead of you. Wait. |
| `(Resources)` | Your job fits, but no machine is free right now. Wait. |
| `(QOSMaxJobsPerUserLimit)` | You already have the max jobs running. The rest queue behind. |
| `(Dependency)` | Waiting on another job you told it to wait for. |
| `(PartitionTimeLimit)` | You asked for more time than the partition allows. It will **never** run. |
| `(ReqNodeNotAvail)` | The node you asked for is down or reserved. |

> `(Priority)` and `(Resources)` resolve on their own. **`(PartitionTimeLimit)` never does** — that
> job is stuck forever until you cancel and resubmit with a smaller `--time`.

---

## 4. `sacct` — what happened after it finished

This is where you learn how big your next job should be. `squeue` cannot tell you; the job is gone
from it.

```
sacct -j 36030215 --format=JobID%16,State,Elapsed,MaxRSS,ReqMem,ExitCode
```

| Field | What it tells you |
|---|---|
| `JobID` | The job. `%16` widens the column so long array IDs aren't cut off. |
| `State` | COMPLETED / FAILED / TIMEOUT / OUT_OF_MEMORY. |
| `Elapsed` | Wall-clock time it actually took. **Use this to set `--time` next run.** |
| `MaxRSS` | Peak memory actually used, in KB. **Use this to set `--mem`.** |
| `ReqMem` | Memory you asked for. Compare to MaxRSS to see how far off you were. |
| `ExitCode` | `0:0` is clean. Anything else is a failure. |
| `TotalCPU` | CPU-seconds summed over all cores. Much larger than Elapsed if parallelism worked. |
| `NodeList` | Which machine it landed on. |

### Reading a real one

```
       JobID      JobName    Elapsed     MaxRSS     ReqMem      State ExitCode
    35933016  deseq2_full   00:00:45                   32G  COMPLETED      0:0
35933016.batch      batch   00:00:45   2256336K             COMPLETED      0:0
```

Two rows per job is normal. The first is the job as a whole; the `.batch` row is the step that did
the work, and **that's where MaxRSS lives** — the parent row leaves it blank.

Here: 45 seconds, peak memory 2,256,336 KB ≈ 2.15 GB, against 32 G requested. Under 7% of what it
reserved.

> **MaxRSS lies on very short jobs.** SLURM samples memory every ~30 seconds. A job running 20
> seconds may be sampled once, or never, and report far below the true peak. Trust MaxRSS on jobs of
> a minute or more.

### Useful variations

```
# everything you ran today
sacct --starttime today --format=JobID%16,JobName%16,State,Elapsed,MaxRSS

# only the failures, last week
sacct --starttime now-7days --state=FAILED,TIMEOUT,OUT_OF_MEMORY \
      --format=JobID%16,JobName%16,State,Elapsed,ExitCode

# one job, everything SLURM knows
sacct -j 36030215 --long | less -S
```

---

## 5. `sinfo` — what machines exist

```
sinfo -p medium -o "%n %c %m %t"
```

| Code | Shows |
|---|---|
| `%n` | Node **n**ame — `phoenix-12` |
| `%c` | **C**ores on that node — `256` |
| `%m` | **M**emory in MB — `1996800` ≈ 1.95 TB |
| `%t` | S**t**ate — see below |
| `%P` | **P**artition name |
| `%l` | Time **l**imit of that partition |

| Node state | Meaning |
|---|---|
| `idle` | Completely free. Your job can start immediately. |
| `mix` | Partly busy. Free cores remain — you can often still get in. |
| `alloc` | Fully booked. Nothing free. |
| `down` / `drain` | Offline or being emptied for maintenance. Unusable. |

```
# which partitions exist at all, and their time limits
sinfo -o "%.12P %.10l %.6D %.6t"
```

---

## 6. `#SBATCH` directives — the work order

These live at the top of your script as comments. Bash ignores them; SLURM reads them.

| Directive | Meaning |
|---|---|
| `--job-name=jk14` | Name shown in squeue. Keep it short and recognisable. |
| `--partition=medium` | Which queue. Partitions differ in max runtime. |
| `--cpus-per-task=16` | Cores for one task. Only helps if your code is actually parallel. |
| `--mem=24G` | Memory per task. Exceed it and the job is killed with OUT_OF_MEMORY. |
| `--time=02:00:00` | Wall-clock limit. Exceed it and the job is killed with TIMEOUT. |
| `--array=1-14` | Run the same script 14 times in parallel. See §7. |
| `--requeue` | If the machine dies, SLURM retries automatically instead of failing. |
| `--output=path/x_%A_%a.out` | Where normal printed output goes. |
| `--error=path/x_%A_%a.err` | Where errors and warnings go. |
| `--export=ALL,VAR=1` | Pass your environment through, plus extra variables. |
| `--dependency=afterok:123` | Don't start until job 123 finishes successfully. |

> **Relative vs absolute output paths.** If `--output` has no leading `/`, SLURM writes it into
> whatever directory you were standing in when you typed `sbatch`. Stand somewhere else, your logs
> land somewhere else. Writing the full path starting with `/` removes the problem entirely.

---

## 7. Array jobs

**One script, many runs, each told which run it is.**

`--array=1-14` submits the same script 14 times. Every copy is identical except for one environment
variable, `SLURM_ARRAY_TASK_ID`, which is 1 in the first copy, 2 in the second, and so on. Your
script reads that number and decides what to work on.

```bash
TID=$(( SLURM_ARRAY_TASK_ID ))                  # bash
```
```python
TID = int(os.environ["SLURM_ARRAY_TASK_ID"])    # python
```

| Form | Meaning |
|---|---|
| `--array=1-14` | Tasks 1 through 14, all at once. |
| `--array=1-14%4` | Same 14 tasks, at most 4 running simultaneously. |
| `--array=1,5,9` | Only those three. Useful for re-running specific failures. |
| `%A` | In filenames: the parent job ID, e.g. `36030215`. |
| `%a` | In filenames: the task number, e.g. `7`. |

So `jk14_%A_%a.out` becomes `jk14_36030215_7.out` — one log per task, which is what lets you tell
which run produced which warning.

> **Why arrays beat a loop:** 14 tasks in an array finish in the time of the slowest single task.
> The same 14 in a `for` loop take the sum of all fourteen. Any set of independent per-sample jobs
> should be an array.

---

## 8. Sizing a job without guessing

The asymmetry is the whole point. Asking for too much costs slightly worse scheduling priority.
Asking for too little costs the entire run plus your time re-doing it. **Over-request.**

1. Find a similar job you already ran:
   `sacct --starttime now-30days --format=JobID%16,JobName%16,Elapsed,MaxRSS,State`
2. Take its `Elapsed`, multiply by 4 or more → your `--time`.
3. Take its `MaxRSS` (KB ÷ 1,048,576 = GB), multiply by 3 or more → your `--mem`.
4. If nothing comparable exists, run one small test task first and measure it.

**Worked example.** Precedent: 45 s, MaxRSS 2,256,336 K = 2.15 GB. The new job does more per task
and writes more files. Chose `--time=02:00:00` and `--mem=24G` — enormous headroom on both, and the
nodes were idle, so the over-request cost nothing.

---

## 9. Cancelling and fixing

```
scancel 36030215                      # kill the whole job or whole array
scancel 36030215_7                    # kill one array task
scancel -u cfortiz                    # kill everything of yours  (careful)
scancel --state=PENDING -u cfortiz    # kill only what hasn't started
```

You cannot edit a running job's resources. Cancel, fix the script, resubmit. `scontrol update
job=ID` can change some settings while *pending*, but for a typo it's faster and safer to cancel and
resubmit.

---

## 10. Where the output goes

| Stream | Contains |
|---|---|
| `.out` | Everything printed normally — your `print()` and `echo` lines. |
| `.err` | Errors **and warnings**. A job can exit 0 with a full `.err`. **Always read it.** |

> **Exit code 0 does not mean the job was correct.** It means nothing crashed. Convergence failures,
> dispersion fallbacks, and overflow warnings all land in `.err` and exit cleanly. A job you never
> inspect is a job you never verified.

---

## 11. Everyday recipes

```
# am I running anything?
squeue --me

# watch it live, refreshing every 10 seconds  (Ctrl-C to stop)
watch -n 10 'squeue --me'

# how did last night's job go?
sacct -j 36030215 --format=JobID%16,State,Elapsed,MaxRSS,ExitCode

# did every array task succeed?
sacct -j 36030215 --format=JobID%16,State | grep -c COMPLETED

# which tasks failed?
sacct -j 36030215 --format=JobID%16,State | grep -v COMPLETED

# any free machines right now?
sinfo -p medium -o "%n %c %m %t" | grep idle

# how long until my running job is killed?
squeue --me -o "%.14i %.10j %.10M %.10L"
```

---

## 12. Traps worth memorising

| Trap | What happens |
|---|---|
| MaxRSS blank on the parent row | Look at the `.batch` row instead. The parent never reports it. |
| MaxRSS on a <30 s job | Sampled once or not at all. Meaningless. Don't size from it. |
| Relative `--output` | Logs land wherever you happened to be standing. Use absolute paths. |
| Job vanished from `squeue` | It finished. Use `sacct`. |
| Exit 0 with a fat `.err` | Warnings, not errors. Read them anyway. |
| Log directory doesn't exist | The job fails before running a single line. `mkdir -p` first. |
| `--cpus-per-task` with serial code | Reserves cores that sit idle. Doesn't speed anything up. |
| Heavy work on `mustard` | Slows the login node for everyone. Move it to a compute node. |

---

## 13. This cluster, specifically

| | |
|---|---|
| Login node | `mustard` · `ssh cfortiz@mustard.prism` |
| Compute nodes | `phoenix-06` … `phoenix-24` |
| Scheduler | SLURM |
| Node size | 256–384 cores, ~1,996,800–2,200,000 MB RAM |
| Partition used | `medium` (verified). `long` also referenced in the lab notebook. |

---
title: "Understanding resource usage"
license: by-sa
license-note: "All materials (c) 2020-2026 by CSC – IT Center for Science Ltd. This work is licensed under a Creative Commons Attribution-ShareAlike 4.0 Unported License."
lang: en
---

# Optimal usage on multi-user computing platforms

- The computing resources are shared among hundreds of your colleagues, who all have different resource needs
- Resources allocated to your job are not available for others to use
   - Important to request only the resources you need and ensure that the resources are used efficiently
- Even if you _can_ use more resources, should you?

# One resource type will be a bottleneck

<div class="column">
- A single node can host many jobs from different users
- Different jobs need different resources
- Typically, the cores run out before the memory does
- Sometimes a job uses only one core, but will consume all memory
   - No further jobs will fit in the node
   - If the job is _not_ using the reserved memory, resources are wasted
</div>
<div class="column">
![](img/node-cpu-full.svg "Node cpu full"){width=45%}
![](img/node-mem-full.svg "Node memory full from one job"){width=45%}
</div>

# Three ways to check job efficiency on Roihu

- **`seff <slurm jobid>`**: summary of a single job on the command line
   - CPU, memory and GPU efficiency, and the Billing Units consumed
- **[Job monitoring app](https://docs.csc.fi/supercomputing/performance/#job-monitoring-app)**: your finished jobs in the [Roihu web interface](https://www.roihu.csc.fi)
   - Shows how the resource usage changed _during_ the job
- **[Efficiency banner](https://docs.csc.fi/supercomputing/performance/#efficiency-banner-at-login)**: summary of all your recent jobs, shown when you log in with SSH
- In addition, `sacct` can be used for tailored queries to the Slurm accounting database

# `seff`: efficiency of a single job

<div class="column">
- Low CPU efficiency:
   - Too many cores requested?
   - Cores waiting for other processes?
   - Cores waiting for data from disk?
   - Cores spread over too many nodes?
- Low memory efficiency:
   - Too much memory requested?
   - OK if the job uses all cores of a full node, as in this example
- Low GPU efficiency:
   - Better to use CPUs? Disk I/O?
</div>
<div class="column">
![](img/seff-output-new.png "Seff output of a full-node CPU job"){width=90%}

- For running jobs, only finished job steps launched with `srun` are included
</div>

# `seff`: GPU jobs

<div class="column">
- `seff` also reports the load and memory usage of each GPU
   - On Roihu also energy usage
   - Not available for very short jobs
- GPU load is the share of time the GPU was busy
   - _Not_ how much of its computing capacity was used
- GPU usage OK in this example
   - Low CPU and memory efficiency are fine here
</div>
<div class="column">
![](img/gpu-seff.png "seff output of a GPU job on Puhti"){width=90%}
</div>

# `seff`: failed job

<div class="column">
- Check the job state first
   - This job ran out of memory and was killed
   - Memory efficiency is over 100%: request more memory
- CPU efficiency is very low, but the job was killed before doing much work
   - Fix the memory request and rerun before judging CPU usage
</div>
<div class="column">
![](img/seff-oom.png "seff output on Puhti when memory runs out"){width=90%}
</div>

# Job monitoring app: overview of your jobs

- Open [www.roihu.csc.fi](https://www.roihu.csc.fi) and select _Jobs_ > _Job monitoring_
- Lists your completed jobs from the last 60 days with their efficiency:
   - **CPU %**: average share of time the reserved cores were busy
   - **Mem %**: peak memory usage as a share of the reserved memory
   - **GPU %**: average load of the reserved GPUs
- Color coding: red is below 50%, yellow 50–75%, green at least 75%
- Reports appear a few minutes after a job has finished
   - Jobs shorter than one minute are not recorded
- Values may differ slightly from `seff`, since usage is measured differently

# Job monitoring app: report of a single job

<div class="column">
- Select a job ID to open its report
   - Flags poor resource requests
   - Charts of CPU, memory and GPU usage, and I/O wait
- Reveals problems that a single number hides:
   - Only some of the GPUs are used
   - Job waits for the file system
- Here, GPU #1 is only half as busy as the other three
</div>
<div class="column">
![](img/job-monitoring-gpu-load.png "Load of four GPUs during a job in the Job monitoring app"){width=95%}
</div>

# Efficiency banner at login

```text
 Your job efficiency: ● good

     All time:   412 jobs,   301 efficient jobs,  71.3% average efficiency
   Last month:    58 jobs,    47 efficient jobs,  76.8% average efficiency
    Last week:    12 jobs,    10 efficient jobs,  81.2% average efficiency
```

- Job efficiency is the _highest_ of its CPU, memory and GPU efficiency
   - A job counts as efficient if this is at least 50%
   - Even a "good" rating can hide wasted cores or memory: check also individual jobs
- Rating is based on the last month: good (at least 75%), average (50–75%) or poor (below 50%)
- Interactive partitions are not counted, and the data is updated at most once an hour

# My job efficiency is poor, what should I do?

- Find the inefficient jobs with the Job monitoring app, then check for common causes:
   - Program uses fewer cores than reserved: is it parallel? Does it know how many cores to use?
   - Program does not scale: run a [scaling test](https://docs.csc.fi/supercomputing/running/performance-checklist/#perform-a-scaling-test)
   - Too much memory reserved: request what is needed plus a small margin
   - Full node reserved but only partly used: use the `small` partition instead
   - GPUs are idle: is data loading too slow? Can the program use (all) the GPUs?
   - High I/O wait: use [fast local storage](https://docs.csc.fi/supercomputing/disk/#temporary-local-disk-areas)
   - Many very short jobs: run several tasks within one job
- [Docs CSC: What to do if job efficiency is poor](https://docs.csc.fi/support/faq/poor-job-efficiency/)

# `sacct`: tailored queries to Slurm accounting

- `sacct` lists several jobs at once, including failed ones
   - `sacct -j <slurm jobid> -o jobid,partition,state,elapsed,start,end`
   - `sacct -S YYYY-MM-DD` will show your jobs from that date onwards
- Note! Querying the Slurm accounting database can be a very heavy operation
   - **Don't** query long time intervals or run `sacct` in a loop/using `watch` as this will degrade the performance of the system for all users
   - For an overview of your past jobs, use the Job monitoring app instead

# Wasted resources cost Billing Units

- Jobs are billed for the resources you **reserve**, even if not used
   - But only for the time the job actually runs, not the reserved maximum time
- CPU jobs are billed by cores **or** memory, whichever costs more
   - Reserving too much memory can make your job more expensive
- GPU jobs are billed by the number of GPUs
- `seff` shows the BUs a job consumed: use it to compare different setups
   - For example CPUs vs. GPUs: 1 GPU hour costs as much as about 267 core hours
- Check the BU balance of your projects with `csc-projects`
- [Docs CSC: Billing rates on Roihu](https://docs.csc.fi/supercomputing/hpc-billing/)

# Before starting large-scale calculations

- Test your actual input with short runs in the `test` or `gputest` partition
- Check the efficiency with `seff` or the Job monitoring app, and adjust your requests
   - It's OK if a job is (occasionally) killed due to insufficient [memory](https://docs.csc.fi/support/faq/how-much-memory-my-job-needs/) or time: just adjust and rerun
   - It's _much worse_ to always run with excessively large requests "just in case"
- Scale up only if the job benefits from all requested resources
   - When you double the number of cores, the job should run _at least_ 1.5x faster
- To find bottlenecks in your own code, use [profiling tools](https://docs.csc.fi/supercomputing/performance/#profiling-tools)

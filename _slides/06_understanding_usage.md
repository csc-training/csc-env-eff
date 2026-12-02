---
theme: csc-eurocc-2019
lang: en
---

# Understanding resource usage {.title}

This lecture helps you to optimize your resource usage in CSC's HPC environment.

<div class="column">
![](https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-sa.png)
</div>
<div class="column">
<small>
All materials (c) 2020-2026 by CSC – IT Center for Science Ltd.
This work is licensed under a **Creative Commons Attribution-ShareAlike** 4.0
Unported License, [http://creativecommons.org/licenses/by-sa/4.0/](http://creativecommons.org/licenses/by-sa/4.0/)
</small>
</div>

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
   - If the job is _not_ using the memory (just reserving it), resources are wasted
</div>
<div class="column">
![](img/node-cpu-full.svg "Node cpu full"){width=45%}
![](img/node-mem-full.svg "Node memory full from one job"){width=45%}
</div>

# Slurm accounting: batch job resource usage 1/2

<div class="column">
- Resource usage can be queried with `seff <slurm jobid>`
- Points to pay attention to:
   - Low CPU Efficiency:
      - Too many cores requested?
      - Cores waiting for other processes?
      - Cores waiting for data from disk?
      - Cores spread over too many nodes?
   - Low Memory Efficiency:
      - Too much memory requested?
      - Lots of caveats here
   - Low GPU efficiency:
      - Better to use CPUs? Disk I/O?
</div>
<div class="column">
![](img/seff-output-new.png "Seff output"){width=90%}
</div>

# Slurm accounting: batch job resource usage 2/2

- Not all usage is captured by Slurm accounting
   - If CPU efficiency seems too low, look at the completion time
   - Some applications also print timing data in log files
   - Jobs launched without `srun` don't record properly (e.g. `orterun`)
- More detailed queries can be tailored with `sacct`
   - `sacct -j <slurm jobid> -o jobid,partition,state,elapsed,start,end`
   - `sacct -S 2025-01-01` will show all jobs started after that date
   - Note! Querying data from the Slurm accounting database with `sacct` can be a very heavy operation
      - **Don't** query long time intervals or run `sacct` in a loop/using `watch` as this will degrade the performance of the system for all users

# Billing Units

- CPU time and storage space consume CPU and Storage [Billing Units](https://docs.csc.fi/accounts/billing/), respectively
- BUs are a property of computing projects, not users
- Monitor the BU usage of your project(s) from the command-line with `csc-projects`
   - For help/options, try `csc-projects -h`
- Batch job billing scheme:
   - Amount of resources allocated: All requested resources are billed, i.e. number of cores, amount of memory, NVMe, ...
   - Time allocated: Resources are billed based on the actual (wall) _time_ a job has **used**, not the reserved maximum time

# Applying for Billing Units

- Billing Units can be applied via the [Projects page in MyCSC](https://my.csc.fi/welcome)
   - Please acknowledge using CSC resources in your publications
   - Please also inform us about your work by adding your publications to the resource application!
- Academic usage is one of the [free-of-charge use cases](https://research.csc.fi/free-of-charge-use)
- You can estimate [usage with the online billing calculator](https://research.csc.fi/resources/#buc)
   - The calculator can also be used to estimate the value of the resources
- For companies interested in using CSC's HPC services, please see our [services for commercial use](https://research.csc.fi/commercial-use/)
   - [LUMI](https://www.lumi-supercomputer.eu/) has a substantial amount of [affordable](https://csc.fi/en/about-us/customers/high-performance-computing-for-companies/#service-price-list) computing resources (especially GPUs) available for industrial use!

# BUs are also a metric for comparing usage efficiency

- Each resource type has its own BU type and rate
   - CPU jobs: billed by cores **or** memory, whichever costs more
      - 1 core hour = 0.75 CPU BU, 1 GiB hour of memory = 0.375 CPU BU, 1 full M node hour = 288 CPU BU
   - 1 GPU hour = 200 GPU BU (cores and memory included)
   - Reserved fast local storage costs 0.02 BU/GiB-h. `$TMPDIR` is free.
      - Applies to both [node-local NVMe](https://docs.csc.fi/supercomputing/disk/#reserved-local-scratch-storage) and [disaggregated storage](https://docs.csc.fi/supercomputing/disk/#disaggregated-storage)
   - Storage is billed per TiB of stored data (not quota)
      - `/scratch` 6 BU/TiB-h, `/projappl` and home 10 BU/TiB-h
      - Allas 1.05 BU/TiB-h (≈ 9200 BU per TiB per year)
   - More billing info in Docs CSC: [Roihu](https://docs.csc.fi/supercomputing/hpc-billing/), [other services](https://docs.csc.fi/accounts/billing/), [LUMI](https://docs.lumi-supercomputer.eu/runjobs/lumi_env/billing/)

# Before starting large-scale calculations

- Check how the software and your actual input performs
    - Common job errors are caused by typos in batch/input scripts
- Use short runs in the queue `--partition=test` to check that the input works and that the resource requests are interpreted correctly
- Check the output of the `seff` command to ensure that CPU and memory efficiencies are as high as possible
    - It's OK if a job is (occasionally) killed due to insufficient resource requests: just adjust and rerun/restart
    - It's _much worse_ to always run with excessively large requests "just in case"

# Parallelizing your workflow

- There are multiple ways to parallelize your workflow
   - Maybe several smaller jobs are better than one large (task farming)?
   - Is there a more efficient code or algorithm?
   - Is the file I/O slowing you down (lots of read/write operations)?
- Optimize usage considering single job wall-time, overall used CPU time, I/O
- [Docs CSC: Guidelines for high-throughput computing](https://docs.csc.fi/computing/running/throughput/)

# Reserving and optimizing batch job resources

- **Important resource requests that should be monitored with `seff` are:**
   - [Memory requirements](https://docs.csc.fi/support/faq/how-much-memory-my-job-needs/)  
   - [Disk workload](https://docs.csc.fi/computing/disk/#temporary-local-disk-areas)
   - [GPU efficiency](https://docs.csc.fi/computing/usage-policy/#gpu-nodes)
   - [Scaling of a job over several cores and nodes](https://docs.csc.fi/computing/running/performance-checklist/#perform-a-scaling-test)
      - Parallel jobs must always benefit from all requested resources
      - When you double the number of cores, the job should run _at least_ 1.5x faster
- Check [Job monitoring app](https://docs.csc.fi/supercomputing/performance/#job-monitoring-app) and pay attention to the efficiency banner displayed after login

# `seff` examples

<div class="column">
![](img/gpu-seff.png "seff output of a GPU job"){width=90%}
</div>
<div class="column">

- Left: GPU usage ok! (for _this_ example other metrics also ok)
- Bottom: CPU usage way too low, memory usage too high, job killed

![](img/seff-oom.png "seff output when memory runs out"){width=90%}
</div>

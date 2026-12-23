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
</div>

# `seff`: things to note

- Check the job state first: a failed job may show misleading efficiencies
- `seff` works also for running jobs, but only includes finished job steps launched with `srun`
   - Rerun `seff` after the job has ended to get the complete figures
- If a job has several tasks, memory usage is an _estimated maximum_
   - Peak of the largest task multiplied by the number of tasks
- If CPU efficiency seems too low, look at the completion time
   - Some applications also print timing data in log files

# `seff`: GPU jobs

```text
GPU load
      Hostname        GPU Id      Mean (%)    stdDev (%)       Max (%)
        rg1101             0         81.34          8.65         85.00
------------------------------------------------------------------------
GPU memory
      Hostname        GPU Id    Mean (GiB)  stdDev (GiB)     Max (GiB)
        rg1101             0          5.39          0.36          5.42
```

- For GPU jobs, `seff` also reports the load, memory and energy usage of each GPU
   - Not available for very short jobs
- GPU load is the share of time the GPU was busy
   - _Not_ how much of its computing capacity was used
- Here, the mean load of 81% is OK, but not ideal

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
   - Are your requests reasonable?
   - Charts of CPU, memory and GPU usage, and I/O wait
- Reveals problems that a single number hides:
   - Only some of the GPUs are used
   - Job waits for the file system
- Here, GPU #1 is only half as busy as the other three
</div>
<div class="column">
![](img/job-monitoring-gpu-load.png "Load of four GPUs during a job in the Job monitoring app"){width=95%}

<small>Image: [Docs CSC](https://docs.csc.fi/support/tutorials/ml-guide/gpu/), CC BY 4.0</small>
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

# Billing Units

- CPU jobs, GPU jobs and storage each consume their own type of [Billing Units](https://docs.csc.fi/accounts/billing/)
- BUs are a property of computing projects, not users
- Monitor the BU usage of your project(s) from the command-line with `csc-projects`
   - For help/options, try `csc-projects -h`
- Batch job billing scheme:
   - Resources: billed based on what you **reserve**, even if not used
   - Time allocated: Resources are billed based on the actual (wall) _time_ a job has **used**, not the reserved maximum time

# Applying for Billing Units

- Billing Units can be applied via the [Projects page in MyCSC](https://my.csc.fi/welcome)
   - Please acknowledge using CSC resources in your publications
   - Please also inform us about your work by adding your publications to the resource application!
- Academic usage is one of the [free-of-charge use cases](https://research.csc.fi/free-of-charge-use)
- You can estimate [usage with the online billing calculator](https://research.csc.fi/resources/billing-unit-applications/#buc)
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
- Check the output of the `seff` command or the Job monitoring app to ensure that CPU and memory efficiencies are as high as possible
    - It's OK if a job is (occasionally) killed due to insufficient resource requests: just adjust and rerun/restart
    - It's _much worse_ to always run with excessively large requests "just in case"

# Parallelizing your workflow

- There are multiple ways to parallelize your workflow
   - Maybe several smaller jobs are better than one large (task farming)?
   - Is there a more efficient code or algorithm?
   - Is the file I/O slowing you down (lots of read/write operations)?
- Optimize usage considering single job wall-time, overall used CPU time, I/O
- [Docs CSC: Guidelines for high-throughput computing](https://docs.csc.fi/supercomputing/running/throughput/)

# Reserving and optimizing batch job resources

- **Important resource requests that should be monitored are:**
   - [Memory requirements](https://docs.csc.fi/support/faq/how-much-memory-my-job-needs/)
   - [Disk workload](https://docs.csc.fi/supercomputing/disk/#temporary-local-disk-areas)
   - [GPU efficiency](https://docs.csc.fi/supercomputing/usage-policy/#gpu-nodes)
   - [Scaling of a job over several cores and nodes](https://docs.csc.fi/supercomputing/running/performance-checklist/#perform-a-scaling-test)
      - Parallel jobs must always benefit from all requested resources
      - When you double the number of cores, the job should run _at least_ 1.5x faster
- Use `seff` and the Job monitoring app, and pay attention to the efficiency banner
- To find bottlenecks in your own code, use [profiling tools](https://docs.csc.fi/supercomputing/performance/#profiling-tools)

---
layout: default
title: Understanding resource usage of finished jobs
parent: 6. Batch job resource usage
grand_parent: Part 1
nav_order: 1
has_children: false
has_toc: false
permalink: /hands-on/batch_resources/tutorial_sacct_and_seff.html
---

# Understanding resource usage of finished jobs

💬 In this tutorial we look at the `seff` and `sacct` commands, and the Job monitoring app in the Roihu web interface. The tutorial should be done on Roihu.

💭 `seff` shows detailed data on used resources in an easy-to-read format, but can only show one job at a time.

💭 `sacct` is useful when you want to look at a listing of jobs, but by default it only shows minimal data.

💭 The [Job monitoring app](https://docs.csc.fi/supercomputing/performance/#job-monitoring-app) shows the efficiency of your recent jobs, and how their resource usage changed over time.

## Get details about batch jobs

1. Try `sacct` which by default shows the jobs you have run on the current date (_i.e._ since last midnight):

   ```bash
   sacct
   ```

2. Try specifying the start time of the listing using the `-S` option. Don't query too long time intervals, since this causes significant load on the system (max. queryable interval is three months).

   ```bash
   sacct -S YYYY-MM-DD    # replace YYYY-MM-DD
   ```

3. Look for a specific job – _i.e._ specify the job ID using the `-j` option (if you can't think of one, you can use `879004`):

   ```bash
   sacct -j <slurmjobid>    # replace <slurmjobid> with a valid job ID 
   ```

4. To print out all the available data for a job, try:

   ```bash
   sacct -l -j <slurmjobid>    # replace <slurmjobid> with a valid job ID
   ```

5. Select only the interesting data using the `-o` option. For example, to see job name, job ID, used memory, job state and elapsed wall-clock time, try:

   ```bash
   sacct -o jobname,jobid,maxrss,state,elapsed -j <slurmjobid>   # replace <slurmjobid> with a valid job ID
   ```

6. Check out the list of all available data fields with:

   ```bash
   sacct -e
   ```

‼️ Note, running `sacct` is heavy on the batch queue system.

- You should not, for example, write scripts that run it repeatedly.

## Running a test job

💬 Run a simple array job to practice using `seff` and `sacct`.

☝🏻 If you have limited time, you can skip to [Examining the finished job](#examining-the-finished-job) and use the job ID `1225662` (it is the same job).

1. Create a file named `array.sh` and paste the following contents in it.

   ```bash
   #!/bin/bash
   #SBATCH --account=<project>      # Choose the billing project. Has to be defined!
   #SBATCH --time=00:01:30          # Maximum duration of the job. Max: depends on the partition.
   #SBATCH --partition=small        # Job queues: test, interactive, small, medium, large, longrun, hugemem, hugemem_longrun
   #SBATCH --job-name=array_job     # Name of the job visible in the queue.
   #SBATCH --output=out_%A_%a.txt   # Name of the output-file.
   #SBATCH --error=err_%A_%a.txt    # Name of the error-file.
   #SBATCH --ntasks=1               # Number of tasks. Max: depends on partition.
   #SBATCH --cpus-per-task=1        # How many processors work on one task. Max: Number of CPUs per node.
   #SBATCH --mem=1000               # How much RAM is reserved for job per node. Unit: MiB
   #SBATCH --array=1-6              # The indices of the array jobs.

   /appl/soft/manual/chem/x86_64/course/sacct_exercise/test-a ${SLURM_ARRAY_TASK_ID}
   ```

2. Replace `<project>` with your actual project name, e.g. `project_2001234`
3. Submit the job with the command:

   ```bash
   sbatch array.sh
   ```

4. You will see a message like:

   ```bash
   Submitted batch job 123456
   ```

5. Make note of the Slurm job ID.
6. Follow the progress of the job with the command:

   ```bash
   squeue -u $USER
   ```

💭 How is an array job listed in the queue?

## Examining the finished job

1. When the job has finished (you can no longer see any of the sub jobs with `squeue`), you can use `sacct` to study it:

   ```bash
   sacct -j <slurmjobid>    # replace <slurmjobid> with the actual job ID
   ```

2. Get a cleaner view by omitting the job steps:

   ```bash
   sacct -X -j <slurmjobid>    # replace <slurmjobid> with the actual job ID
   ```

   💬 `sacct` is especially handy here, because it is easy to spot the failed sub jobs.

   - Which sub jobs failed?
     - Can you figure out why they failed?
     - How do they compare to jobs that finished?

3. Use `seff` to look at individual sub jobs, e.g.:

   ```bash
   seff <slurmjobid>_5    # replace <slurmjobid> with the actual job ID
   ```

   - What is the state of the job? Check this first, as the efficiency values of a failed job can be misleading.
   - How much of the requested memory did the job use?
   - How does the wall-clock time compare to the requested time?

4. Try `sacct` with the `-o` option (discussed above). This time add the fields `reqmem` (requested memory) and `timelimit` (requested time):

   ```bash
   sacct -o jobname,jobid,reqmem,maxrss,timelimit,elapsed,state -j <slurmjobid>    # replace <slurmjobid> with the actual job ID
   ```

   💭 Note that in this case we cannot use the `-X` option as we want to see the memory usage for each step.

## Adjusting the job-file

1. Look at the error messages produced by the failed jobs.
2. When you know which sub jobs failed and why, adjust the resource requests in `array.sh` as necessary.

   ☝🏻 If you have limited time, you can skip to step 5 and use the job ID `1225699` (it is the same job with adjusted resource requests).

   - Change time and memory reservations:

   ```bash
   #SBATCH --time=00:06:00
   #SBATCH --mem=2000
   ```

   💡 All sub jobs of an array job get the same resources, so here we increase both time and memory for simplicity. In your own work, increase only the resource that ran out. If the sub jobs have very different needs, submit them as separate jobs.

3. Select only the failed sub jobs to be rerun:

   ```bash
   #SBATCH --array=3,5    # Specify which ones to run
   ```

4. Submit the modified script, and make note of the new job ID:

   ```bash
   sbatch array.sh
   ```

5. When the jobs have finished, use `seff` and `sacct` to look at them.

   - Did the jobs finish successfully this time?
   - How much memory and time did they use? Are the new requests reasonable?

## Examining the jobs in the Job monitoring app

☝🏻 The app shows only your own jobs. If you skipped running the test jobs, look at some other job you have run recently.

1. Log in to the [Roihu web interface](https://www.roihu.csc.fi).
2. Select *Jobs* > *Job monitoring* in the top navigation bar. The app lists your completed jobs from the last 60 days.
3. Find the sub jobs of your array jobs and check their CPU and memory efficiency (columns *CPU %* and *Mem %*). Values below 50% are red, values from 50% to below 75% are yellow, and values of 75% or more are green.

   ☝🏻 Reports become available a few minutes after a job has finished. Jobs that ran for less than a minute are not recorded, so some sub jobs may be missing.

4. Select a job ID to open the report of that job.

   - Does the report say that your resource requests need attention?
   - How did the memory usage change during the job?
   - Are the efficiency values close to those given by `seff`? Small differences are normal, because the two tools measure the usage in different ways.

## Checking your overall efficiency

1. Log in to Roihu with SSH and find the [efficiency banner](https://docs.csc.fi/supercomputing/performance/#efficiency-banner-at-login). It is not shown at your first login, and your latest jobs may not be included yet.
2. What is your rating? How many of your jobs from the last month were efficient?
3. Use the Job monitoring app to find your least efficient jobs.

   ☝🏻 Do this even if your rating is good. The banner uses the highest of the CPU, memory and GPU efficiency of each job, so a good rating can hide wasted cores or memory.

💡 If your efficiency is poor, see [common causes of poor job efficiency and how to fix them](https://docs.csc.fi/support/faq/poor-job-efficiency/).

## More information

💡 Read more in Docs CSC:

- [Performance analysis with `seff`, the Job monitoring app and the efficiency banner](https://docs.csc.fi/supercomputing/performance/)
- [How to estimate the memory needs of a job](https://docs.csc.fi/support/faq/how-much-memory-my-job-needs/)
- [Array jobs](https://docs.csc.fi/supercomputing/running/array-jobs/)

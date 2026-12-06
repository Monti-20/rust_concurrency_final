# CSCI-3334 Final: Cycles - Marcos Ontiveros

## Step 0: Perplexity


## Step 1: Comprehension
In order to figure out what is happening in this repository, I'll begin by examining the different directories and connect the information to the assignment instructions.
I will examine README.MD, CLIENT.MD, /runs, /scripts, and /src.

* README.MD:
This file describes the situation from a subpar junior developer. 
We are focusing on a job manager for 8 workers that will need to handle 1000 jobs with 100 points of budget. The current manager is a FIFO queue.
The next sections includes some issues that need to be checked and the last part provides info about the tasks/jobs.

* CLIENT.MD:
This file describes the scenario better.
The clients sends the tasks, our code provides the dispatch policy, which determines which job runs next.
While jobs arrive at random times, the policy will dispatch a job to a worker based on our criteria. We will have 1000 jobs each run, 8 workers, and 100 budget. The jobs come at random, can be IO or CPU class, and last random durations.
The next sections describes some guarantees, Followed by a diagram of the workflow. The producer pushes a job to the dispatch policy data structure, then the policy pops the job to the manager when requested, who sends it to the worker. The monitor will record samples of all counters every 100 ms. Next the md file describes the dispatch policy structure and its methods.

* runs:
The directory is full of CSV files that contain different task and timings and values. I presume this is where all the jobs are grabbed from.


* scripts:
The README.md files describes this directory contains python code to be used as an analysis tool to read the CSVs after the program runs to make plots and graphs.
It also explains the nature of the tasks. There are 1,000 tasks, each can be a IO-class (70% probability and 10 cost) or CPU-class (30% possibility and 35 cost). The durations are random.

* src:

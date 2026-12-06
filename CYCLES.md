# CSCI-3334 Final: Cycles - Marcos Ontiveros

## Step 0: Perplexity
The first challenge in this assignment is the relearn how to utilize GitHub and Codespaces. Forking and creating the CYCLES.MD file is straightforward, meanwhile, setting up the Codespace to run Rust.  
Next, in order to figure out what is happening in this repository, I'll begin by examining the different directories and connect the information to the assignment instructions.
I will examine README.MD, CLIENT.MD, /runs, /scripts, and /src.

* README.MD:
This file describes the situation from a subpar junior developer. 
We are focusing on a job manager for 8 workers that will need to handle 1000 jobs with 100 points of budget. The current manager is a FIFO queue.
The next sections includes some issues that need to be checked and the last part provides info about the tasks/jobs.

* CLIENT.MD:
This file describes the scenario better. A clear description of the purpose and limits.  
The next sections describes some guarantees, Followed by a diagram of the workflow. Next the md file describes the dispatch policy structure and its methods. Finally, it details the different outputs, code layout, and tests.

* runs:
The directory is full of CSV files that contain different task and timings and values.

* scripts:
The README.md files describes this directory contains python code to be used as an analysis tool to read the CSVs after the program runs to make plots and graphs.
It also explains the nature of the tasks.

* src:
This directory contains client-made code and our solution.rs file.

## Step 1: Comprehension

The producer pushes a job to the dispatch policy data structure, then the policy pops the job to the manager when requested, who sends it to the worker. The monitor will record samples of all counters every 100 ms.



## Step 2: Engagement

## Step 3: Discourse

## Step 4: Reflections

# Load the appropriate module
The Hopper team has created a module with all the library dependencies needed to run R and disperseR. Any time you run disperseR, you will need to run the following command:

`module load r-disperseR/0.1.0`

If you have issues installing or loading an R package, the issue may be with library dependencies in this module. Contact ORC support.

# Start an interactive job for troubleshooting
Running on an interactive job insures you do not take up resources on the head node, which is shared among Hopper users. Enter the following, which starts an interactive job with 15GB of memory, a wall clock time of 4 hrs, and 2 cores on 1 node:

`srun -p test --mem 15g -t 0-04:00 -c 2 -N 1 --pty /bin/bash`

Once the interactive job starts, you will need to load the `r-disperseR/0.1.0` module again (in future login sessions, there is no need to load the disperseR module on the head node when you login---you only need it on the compute node).

To start R, simply type `R`.

# Troubleshooting workflow
Many potential workflows are possible. I typically have two tabs open. On one, I display the interactive job we started above. On the other, I open the R script I'm currently working on and copy code from the script into the command line.






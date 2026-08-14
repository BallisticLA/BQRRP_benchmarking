# BQRRP_benchmarking

This repo contains a supplementary project for benchmarking [RandLAPACK](https://github.com/BallisticLA/RandLAPACK)'s driver-level "Block QR with Randomization and Pivoting" (BQRRP) algorithm.
The intent of this repo is to help users reproduce the results that were acquired as part of writing the BQRRP manuscript ([arXiv:2507.00976](https://arxiv.org/abs/2507.00976)).
The intended user interaction with the files in this repo is to consist of the following steps:

1. Executing the [`bench/run_benchmarks.sh`](bench/run_benchmarks.sh) shell script - this script is responsible for conducting all BQRRP benchmarks and placing the results in appropriate folders.
This script relies on the environment variables that are set upon the execution of RandLAPACK's [`install.sh`](https://github.com/BallisticLA/RandLAPACK/blob/main/install.sh) script and WILL NOT WORK PROPERLY WITHOUT THOSE VARIABLES BEING SET APPROPRIATELY.
The script will create the new folder structure for the results (if such structure is not present) in `RandNLA-project/build/benchmark-build/benchmark-output/` (the `RandNLA-project` directory will be defined after running `install.sh`).
The shell script will, upon the user's permission, attempt to first conduct the GPU benchmarking procedure (if RandLAPACK was installed with GPU configuration) and then do the same for CPU.
Note that all the parameters passed into the benchmarking routines are hardcoded to the values used when conducting experiments for the BQRRP manuscript.
The total time for the execution of all CPU benchmarks as part of this script is expected to take several hundreds of hours (at least on Intel Sapphire Rapids and AMD Zen4c platforms), please be mindful of that when launching the CPU benchmarks.
Note that we did not actually use `bench/run_benchmarks.sh` when gathering the results for the BQRRP paper, as that procedure required lots of trial-and-error.

2. After `bench/run_benchmarks.sh` execution is complete, the user may utilize the [`run_all.m`](run_all.m) MATLAB program in order to plot the obtained results.
The default configuration of `run_all.m` will plot the results that are contained in this repo (gathered in the process of writing the BQRRP manuscript).
In order for the newly-acquired results to be used by this program, the user must update the file path variables, as well as the benchmarking date variable at the top of the file, to the appropriate parameters.
Note that the parameters specific for each plotting function are hardcoded such that they match those used in the benchmark runs that were conducted as part of writing the BQRRP manuscript.

## Repository layout

All BallisticLA benchmark repos share one layout convention (folder roles are fixed; file
names within folders may vary):

| Folder | Role |
|---|---|
| `bench/` | Benchmark-driving code (`run_benchmarks.sh`) |
| `plotting/` | All plotting functions and helpers |
| `results/` | Benchmark outputs: `bqrrp-paper/` (per-hardware paper record: A100, H100, SapphireRapids, Zen4c) and `dissertation/` |
| `figures/` | Exported figures, named by their position in the manuscript |
| `utils/` | Auxiliary investigation scripts |
| `run_all.m` | Plotting entry point |

**Data policy**: this repo is a frozen paper record — the `results/` data and `figures/`
PDFs backing the BQRRP manuscript are tracked in git deliberately, so the published plots
can be reproduced exactly from the checked-in data.

If you have any questions, comments, or concerns, feel free to contact me via mmelnic1@vols.utk.edu.

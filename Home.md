# Running SBN code on Polaris with `parsl`

This wiki documents the steps required to run code for the Short Baseline Neutrino (SBN) program on the Polaris supercomputer at Argonne National Laboratory.

## Overview

SBN-related code is built on the [LArSoft](https://github.com/larsoft) framework. The libraries required to build and run LArSoft are copied from manifests available at [[https://scisoft.fnal.gov/]] and installed in a Scientific Linux 7 container.

Disk resources required to run the code are divided into two filesystems available on Polaris: `eagle` and `grand`. The `grand` filesystem contains compiled code and input files, while `eagle` is used for outputs and transfers.

## Getting Started



## Further Reading

[[https://docs.alcf.anl.gov/polaris/getting-started/]]
![Casper-Logo](https://casper.berkeley.edu/wiki/images/thumb/4/4e/SAlbcgt9_casper_logo-1.png/120px-SAlbcgt9_casper_logo-1.png)

# Table of Contents
1. [Introduction](#h1-0)
2. [Set up Guide and Help Page](#h1-1)
    1. [Introduction to Simulink (ROACH)](#h2-0)
    2. [10GbE Interface](#h2-1)
    3. [Casper Caltech Workshop 2017 Tutorials Help Page](#h2-2)
    4. [Wideband Pocket Correlator](#h2-3)
    5. [Heterogeneous Instrumentation](#h2-4)
    6. [Introduction to embedding Verilog within a Simulink design](#h2-5)
    7. [Creating a Yellow Block](#h2-6)
    8. [Using PlanAhead to close timing (easy introduction)](#h2-7)
3. [SKARAB](#h1-2)
4. [Simulink](#h1-3)
5. [Other Resources](#h1-4)
6. [Deprecated Tutorials](#h1-5)

## Introduction<a name="h1-0"></a>

Welcome to the CASPER tutorials wiki page. Here you will find all the tutorials for the four hardware platforms supported through the CASPER Community:

1. ROACH
2. ROACH2
3. SNAP
4. SKARAB

It is worth noting that even though SNAP (and SKARAB) require their firmwares to be developed using Xilinx's Vivado (as opposed to ISE), the **SNAP** tutorials are very similar to the ROACH/2 tutorials. In fact, the only real difference is the **choice of hardware platform** that is made in Simulink. This is done by selecting the **SNAP** Yellow Block in the Simulink library under _CASPER XPS Blockset -> Hardware Platforms_.

It is recommended to start with the introduction tutorial for the platform of your liking, then do that platform's GbE tutorial and finally move onto the spectrometer or correlator tutorial.

## Set up Guide and Help Page<a name="h1-1"></a>

[Casper Caltech Workshop 2017 Tutorials Help Page](https://casper.berkeley.edu/wiki/Casper_Caltech_Workshop_2017_Tutorials_Help_Page)

We try to maintain working versions of the following tutorials:

### Introduction to Simulink (ROACH)<a name="h2-0"></a>

Introduction to Simulink, communication with FPGAs. Build a simple program that flashes LEDs, counts and adds numbers on demand.

- Communicate with an FPGA board using the CasperFpga python library
- Includes step-by-step walkthrough for building your design, compiling it, loading onto ROACH and communicating with it.

Prerequisites:

- Your enthusiastic self
- A machine configured with MATLAB/ISE (for ROACH1/ROACH2) or MATLAB/Vivado (for SNAP/SKARAB)

[Tutorial 1 Instructions (ROACH2 & SNAP)](https://casper.berkeley.edu/wiki/Introduction_to_Simulink_ROACH2)

### 10GbE Interface<a name="h2-1"></a>

Construct a design that transmits a counter over 10GbE to another ROACH port. During this tutorial, you will learn more about the CASPER hardware interfaces, communicating with ROACH remotely using KATCP and the supplied Python libraries.
Prerequisites: Introduction tutorial (we expect conceptual understanding of software registers and PPC/FPGA mapped memory regions along with some basic Simulink experience). Also useful, but not required, is some experience in programming in Python, since the sample script for configuring and controlling the system is provided in Python. You will need a ROACH board and a 10GbE cable.

[Tutorial 2 Instructions (ROACH1)](https://casper.berkeley.edu/wiki/Tutorial_10GbE)

[Tutorial 2 Instructions (ROACH2)](https://casper.berkeley.edu/wiki/Tutorial_10GbE_ROACH2)

[Tutorial 2 on GIT](https://github.com/casper-astro/tutorials_devel/tree/master/tut2)

[Tutorial 2 Model File](https://raw.github.com/casper-astro/tutorials_devel/master/tut2/tut2.mdl.gz)

[Tutorial 2 Python control script](https://raw.github.com/casper-astro/tutorials_devel/master/tut2/tut2.py)


### Wideband Spectrometer<a name="h2-2"></a>

### Wideband Pocket Correlator<a name="h2-3"></a>

### Heterogeneous Instrumentation<a name="h2-4"></a>

### Introduction to embedding Verilog within a Simulink design<a name="h2-5"></a>

### Creating a Yellow Block<a name="h2-6"></a>

### Using PlanAhead to close timing (easy introduction)<a name="h2-7"></a>

## SKARAB<a name="h1-2"></a>

### Introduction to Simulink (SKARAB)

### 40GbE Interface

### HMC Interface

### Clocking Options

## Simulink<a name="h1-3"></a>

## Other Resources<a name="h1-4"></a>

## Deprecated Tutorials<a name="h1-5"></a>
**NOTE: SCHEDULE AND TOPICS SUBJECT TO CHANGE**

## Tuesday 14 May
*Day's goal:* Understand how to do a parameter estimation analysis and how to interpret results.

**Morning:** *Foundational concepts of gravitational-wave parameter estimation*
 * Intro to parameter estimation in gravitational wave astronomy (~40 min) [TBA]
   * Basics of Bayesian Inference
   * Application to gravitational-wave astronomy
 * Gravitational waves from compact binary coalescence (~30min) [TBA]
   * Physics, parameters, and degeneracies
 * Markov-chain Monte Carlo (MCMC) (~40min) [Vivien Raymond]
   * Basic theory
   * Ensemble sampling
   * Parallel tempering
   * Thermodynamic integration
   * Implementations
   * Practical considerations: convergence tests, thinning
 * Nested sampling (~40min) [John Veitch]
   * Basic theory
   * Implementations
   * Practical considerations: choosing number of live points, tolerance; ...

**Afternoon:** *How to use PyCBC Inference 1*
 * *Tutorial* Introduction to PyCBC (~1h) [Alex Nitz]
   * Tutorial covering basics of waveform generation, matched filtering
   * Data conditioning
   * PSD estimation
   * Practical considerations: wrap around, inverse spectrum truncation, etc.
 * *Tutorial* Introduction to PyCBC Inference (~1h) [Collin Capano]
   * Code overview
   * How to set up a simple test run
   * How to set up a CBC analysis
   * Output file format
   * Plotting results
 * *Tutorial* Defining priors and parameters (~30m) [Collin Capano]
   * Variable vs sampling vs waveform parameters
   * The distributions module
   * Using transforms
 * Using the workflows (~30m) [Chris Biwer]
   * Standard workflow
   * Injection (percentile-percentile test) workflow

## Wednesday 15 May
*Day's goal:* Understand how the code works and how to modify it for new projects.

**Morning:** *How to use PyCBC Inference 2*

 * MCMC implementations and settings (~1h) [Collin Capano]
   * Emcee/EmceePT
   * Epsie
 * Nested sampling implementations and settings (~1h)
   * CPNest [TBA]
   * PyMultiNest [TBA]
 * Available models and their use (~1h) [TBA]
   * Test models
   * Gaussian noise
   * Marginalized phase
   * Single template
   * Relative binning (?)
   * ROQ (?)

**Afternoon:** *How the code works*

 * Code road map (~30m) [Collin Capano]
   * What's called where
   * Module structure
 * *Tutorial* A primer on python classes (~30m) [Collin Capano]
   * What is a class
   * Class inheritance
   * Abstract base classes
   * How this is used in the inference module
   * The sampler and IO classes
 * *Tutorial* The models module (~30m) [Alex Nitz]
   * Basic API
   * How to add a new model
 * Parallelization (~30m) [Alex Nitz]
   * Multiprocessing
   * MPI
 * *Tutorial* How to contribute using github (~30m) [TBA]
 * Open project time

## Thursday 16 May
*Day's goal:* Establish improvements to work on for future.


**Morning:**
 * Web-based tools for workflow visualization [Chris Biwer]
 * Bilby [TBA]

**Afternoon:**
The afternoon will mostly be unstructured project and discussion time, giving people a chance to ask questions about anything they found unclear from the first two days. Multiple parallel discussions may occur. Possible discusions points:
 * What can be improved?
 * How to implement on a cluster? Continue to use Condor? Slurm? Other options?
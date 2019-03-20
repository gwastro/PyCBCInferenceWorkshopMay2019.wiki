## Tuesday 14 May
*Day's goal:* Understand how to do a parameter estimation analysis and how to interpret results.

**Morning:** *Foundational concepts of gravitational-wave parameter estimation*
 * Intro to parameter estimation in gravitational wave astronomy [Collin]
   * Basics of Bayesian Inference
   * Application to gravitational-wave astronomy
 * Markov-chain Monte Carlo (MCMC) [Collin? Vivien Raymond?]
   * Basic theory
   * Ensemble sampling
   * Parallel tempering
   * Implementations
   * Practical considerations: convergence tests, thinning
 * Thermodynamic integration [Vivien? Duncan Brown?]
   * Theory
   * Practical considerations
 * Nested sampling [Ian? John Veitch? Sumit Kumar?]
   * Basic theory
   * Implementations
   * Practical considerations: choosing number of live points, tolerance; ...

**Afternoon:** *How to use PyCBC Inference*
 * Introduction [Collin]
   * Code overview
   * How to set up a simple test run
   * How to set up a CBC analysis
   * Output file format
   * Plotting results
  * Defining priors and parameters
   * Distributions module
   * Variable vs sampling vs waveform parameters
   * Using transforms
 * Available samplers and settings
   * Emcee/EmceePT [Collin; Soumi De?]
   * Epsie [Collin]
   * CPNest [Sumit?]
   * Multinest [Daniel Finstad?]
 * Available models and their use [Alex Nitz]
   * Test models
   * Gaussian noise
   * Marginalized phase
   * Single template
   * Relative binning (?)
   * ROQ (?) [Seb?]
 * Loading data with the strain module [Ian]
   * Data conditioning
   * PSD estimation
   * Practical considerations: wrap around, inverse spectrum truncation, etc.
 * Using the workflows [Chris Biwer? Collin?]
   * Standard workflow
   * Injection (percentile-percentile test) workflow

## Wednesday 15 May
*Day's goal:* Understand how the code works and how to modify it for new projects.

**Morning:**
 * Code road map [Collin]
   * What's called where
   * Module structure
 * An introduction to python classes [Collin? Alex Nitz?]
   * What is a class
   * Class inheritance
   * Abstract base classes
   * How this is used in the inference module
 * The models module [Alex Nitz?]
   * Basic API
   * How to add a new model
 * The sampler and I/O module [Collin]
   * Broad overview

**Afternoon:**
 * The waveforms module [Ian? Alex? Collin?]
   * LALSuite wrapping
   * Adding new waveforms
 * Parallelization [Alex Nitz]
   * Multiprocessing
   * MPI
 * How to contribute using github [?]
 * Open project time

## Thursday 16 May
*Day's goal:* Work on projects, establish improvements to work on for future.

This day will mostly be unstructured parallel time, giving people a chance to use PyCBC Inference for their own projects, and to ask questions about anything they found unclear from the first two days.

**Morning:**
 * Discussion: what can be improved?
 * Discussion: how to implement on a cluster? Continue to use Condor? Slurm? Other options?

**Afternoon:**
 * Open project time
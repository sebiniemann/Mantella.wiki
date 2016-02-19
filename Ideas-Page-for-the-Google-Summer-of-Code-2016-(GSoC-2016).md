![Mantella](https://github.com/SebastianNiemann/Mantella/wiki/images/logo.png)

# Project ideas

Below you will find a list of projects important to us - which are not ordered by priority. In addition, we will also accept custom project proposals, given a clear description and discussion it with us beforehand via [Gitter](gitter.im/SebastianNiemann/Mantella).

## Persistence
### Redis
- Coupling Mantella with a Redis database using [hiredis](https://github.com/redis/hiredis), supporting cluster-based installations
- Building a knowledge database over previously solved optimisation problems, from simple solution caching, to cluster pre-calculated problem properties based on the two threshold sequential algorithmic scheme (TTSAS)

## Optimisation algorithms
### Nelder–Mead optimisation algorithm
- Adding the Nelder-Mead method, developed by John Nelder & Roger Mead (see https://en.wikipedia.org/wiki/Nelder%E2%80%93Mead_method)

### BOBYQA 
- Adding the BOBYQA optimisation algorithm, devoleped by  Michael J. D. Powell (and sadly passed away last year :cry:) (see https://en.wikipedia.org/wiki/BOBYQA)

## Problem analysis
### Proportionality analysis
- We already observed problems in the field of kinematically redundant robots (simple: robot arms with many joints) where the solution in one or more dimensions can be fully expressed by solutions in other dimensions, i.e. are proportionally towards each other.
- Adding a general proportionality analysis algorithm based on measuring it directly for 1 to n dimensions (n <= number of problem dimensions) and deducting all other dimensionally reductions. 
- Proving mathematically correctness of the approach can be relayed to Sebastian, he usually does all of this if you ask him friendly.

### Periodicity analysis
![Periodic shapes in the GTOC1 (Earth to Venus to Earth)](https://github.com/SebastianNiemann/Mantella/wiki/images/periodicity .png)
- We already observed periodic problem shapes in the field of interplanetary trajectory design, rendering it very easy to find new promising solutions, if the periodicity is known
- Adding a linear/polynomial periodicity analysis

## Statistical analysis
### Matlab/Octave wrapper
- Simplifying the statistical analysis over Mantella's problem analysis with Matlab
- Adding `*.mex` wrapper to directly access (parts) of Mantella's from Matlab

### R wrapper
- Simplifying the statistical analysis over Mantella's problem analysis with R
- Adding `*.cpp` wrapper to R using [Rcpp](http://www.rcpp.org/) to directly access (parts) of Mantella's from Matlab

# Potential mentors
- Sebastian Niemann <niemann@sra.uni-hannover.de>
- Romeo Shuka <shuka@sra.uni-hannover.de>
- Oskas Pusz <pusz@sra.uni-hannover.de>
- Daniel Kiechle <kiechle@sra.uni-hannover.de>
- (Backup mentors not mentioned)
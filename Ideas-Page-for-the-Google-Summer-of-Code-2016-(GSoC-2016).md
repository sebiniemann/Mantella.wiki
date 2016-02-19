# 2016 Project ideas
## Visualisation
* Optimisation algorithms and objective functions could have complex properties
* To support the unterstanding of optimisation algorithms and/or objective functions visualisations will be helpful
* A module should be developed via behaviour-driven development to visualise such properties

## Parallelisation with OpenMP / MPI
* Optimisation algorithms and objective functions computing time should be improved by parallelisation
* It should be implemented a general approach to parallelise all of this algorithm instead of creating an individual concept for each algorithm
* The parallelisation should be realised via OpenMP and/or Message-Passing-Interface (MPI) in a behaviour-driven development process

## Optimisation algorithms
* There're encouraging (also state-of-the-arts) optimisation algorithms which should be used in Mantella
* The algorithms should be developed via a behaviour-driven process
* Possible algorithms are CMA-ES, s∗aACM-ES-k, HCAM, BOBYQA and STEP

## Analysis methods
* Finding the right algorithm and its parameters to optimise a objective function is an optimisation problem itself
* To improve this process we use methods to analyse the objective function before selecting an algorithm
* Target is to get knowledge about properties of an objective function automatically like slopes, symmetries, bands or similar
* The methods should be developed via a behaviour-driven process

## Matlab/Octave bonding
* At the moment, Mantella is C++ library only 
* It should be possible to use our library in Matlab or Octave, too
* A bonding module between Mantella and Matlab/Octave should be developed via a behaviour-driven process 

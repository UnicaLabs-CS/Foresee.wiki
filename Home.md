##Introduction
This project is a modular machine learning framework, developed
by the department of Computer Science of the University of Cagliari.

The project aims at reusability and extensibility of the code,
allowing third parties to add new functionalities, yet offering
a selected set of built-in functionalities of wide use.

## What works and what does not

### Simulation
Currently it's possible to run a complete simulation by running the [PredictionsSimulation](http://unicalabs-cs.github.io/Foresee/it/unica/foresee/tests/PredictionsSimulation.html). This is not intended as a production ready solution but still it allows to have a good estimate of what's working, what's not and what's the current level of accuracy of the predictions.

The simulation includes the following:

 - loading of the [MovieLens 1M Dataset](http://grouplens.org/datasets/movielens/)
 - partitioning of the users for a K-fold cross-validation
 - making predictions of the missing rates with the nearest neighbours algorithm
 - clustering of the users with the k-means algorithm
 - group modelling of the users with the Additive Utilitarian (Average Strategy) model
 - error measure between the predicted rates vs the actual rate with RMSE

You can run it by typing the following command in the root directory:

```./test.sh sim Predictions```

You can understand more about tests and simulations in the [Tests](Tests) page.

#### Known issues
The resulting error of the simulation is too high. An investigation is required to understand if that's caused by bugs in the code or if better approaches are required.

The simulation with the 1M dataset requires a very high amount of memory to be run and lots of time to be completed. Multithreading, a better memory management and optimization are required to make everything run smooth.

### Command line interface
The command line does actually work, but most of the commands are still missing or present just as placeholders. That's because the development focused more on having a working simulation before completing the other components of the framework. A small amount of work is required to connect the commands with the already implemented functions and to add the required objects to the environment.

### Other issues
For a complete list of the known issues visit the [issues](https://github.com/UnicaLabs-CS/Foresee/issues) page of the project.

## Composition
The main components of the framework are the following:

   - [Main](Main)
   - [Core](Core)
   - [CommandList](CommandList)
   - [Dataset](Dataset)
   - [Environment](Environment)
   - [Libraries](Libraries)
   - [Tests](Tests)
   - [Utilities](Utilities)


![Collaboration Diagram](wiki/Composition.png "Collaboration Diagram")

The Core is responsible for managing the communications between
the other components. Each of the other components can be extended or
replaced with a different module.

The modules development has been postponed because other features had an higher priority. To understand the design of the modules visit the [Modules](Modules) page.

## Where to go from there
If you are new to the framework visit the [getting started](Getting-started)
page to understand the basics and try to use the framework.

If you want to extend the framework adding your own modules, have a look at the 
[modularization](Modules) page to have a brief introduction to
the topic.

If you want to contribute to the project, read the 
[how to contribute](How-to-contribute) page.

## Documentation
You can find the full documentation at the following address: [http://unicalabs-cs.github.io/Foresee/](http://unicalabs-cs.github.io/Foresee/)
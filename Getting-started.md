## Required knowledge
The following topics are assumed familiar to the developer willing to contribute:
 - Java and Object Oriented Programming
 - Basic bash programming on *nix systems
 - Basic make and build systems knowledge
 - Statistical validation, RMSE and cross-validation
 - How machine learning and clustering work, and the K-means algorithm in particular

In addition to the previous, the knowledge of the following papers is required as the framework is based on the contained research work:
 - [Groups Identification and Individual Recommendations in
Group Recommendation Algorithms](http://ceur-ws.org/Vol-676/paper4.pdf)
 - [The Rating Prediction Task in a Group
Recommender System that Automatically Detects
Groups: Architectures, Algorithms, and Performance
Evaluation](http://people.unica.it/ludovicoboratto/files/2014/12/jiis_1.3.pdf)
 - [Using Collaborative Filtering to Overcome the Curse of Dimensionality
when Clustering Users in a Group Recommender System](http://people.unica.it/ludovicoboratto/files/2014/12/iceis2014_camera_ready.pdf)

## Building
The project can be built with ease on any POSIX compliant *nix system (like Linux and MacOSX) and on the [Windows Subsystem for Linux](https://blogs.msdn.microsoft.com/wsl/2016/04/22/windows-subsystem-for-linux-overview/).

*Please, before building have a look at the requirements in the [Readme file](https://github.com/UnicaLabs-CS/Foresee)*

To build the project run the following commands:

```./configure.sh # pre-build phase```

and

```make all # build phase```

The pre-build phase runs a script that generates the makefiles for the actual build. This needs to be run each time a class (or interface) is created, moved or renamed, but it is **not** required when a class (or interface) is updated.

## Running

To run the framework you can just type:

```./foresee ```

You can have an overview of the allowed arguments by typing:

```./foresee -h```

You can also run the framework from the jar bundles.

On *nix:

```./foresee.sh ```

On Windows:

```foresee.bat ```


## Tests

You can run tests and simulations from the test.sh script on *nix systems. Refer to the [Tests](Tests) documentation for more information.

## Next steps
 - [Build system](Build-system)
 - [How does the framework work](Framework-overview)
 - [FAQ](FAQ)
 

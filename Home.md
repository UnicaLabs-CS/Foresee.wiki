#Foresee

##Introduction
This project is a modular machine learning framework, developed
by the University of Cagliari.

The project aims at reusability and extensibility of the code,
allowing third parties to add new functionalities, yet offering
a selected set of builting functionalities of wide use.

##Composition
The main components of the framework are the following:

   - [Core](Core)
   - [CommandList](CommandList)
   - [DatasetLoader](DatasetLoader)
   - [Environment](Environment)


![Collaboration Diagram](wiki/Composition.png "Collaboration Diagram")

The Core is responsible for managing the communications between
the other components. Each of the other components can be extended or
replaced with a different module.

##Where to go from there
If you are new to the framework visit the [getting started](Getting_started)
page to understand the basics and try to use the framework.

If you want to extend the framework, have a look at the 
[modularization](Build_modules) page to have a brief introduction to
the topic.

If you want to contribute to the project, read the 
[how to contribute](How_to_contribute) page.

## Documentation
You can find the documentation at the following address: [http://unicalabs-cs.github.io/Foresee/](http://unicalabs-cs.github.io/Foresee/)
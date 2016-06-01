The framework is composed by multiple parts that interact together.

![Collaboration Diagram](Composition.png "Collaboration Diagram")

## Overview
The core is the main part of the framework, which handles the interaction with the other components. Typically an user will interact with the framework using its command line interface. The commands are received by the core, which in turn calls the appropriate libraries to be used to execute the specific command.

## A bottom up of the code flow
The application is started with the ``` foresee.sh ``` or ``` foresee.bat ``` script, which invokes the JVM with the appropriate parameters.
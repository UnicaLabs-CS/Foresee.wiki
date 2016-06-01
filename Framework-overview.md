The framework is composed by multiple parts that interact together.

![Collaboration Diagram](Composition.png "Collaboration Diagram")

## Overview
The core is the main part of the framework, which handles the interaction with the other components. Typically an user will interact with the framework using its command line interface. The commands are received by the core, which in turn calls the appropriate libraries to be used to execute the specific command.

## A bottom up of the code flow
The application gets started with any of the ``` foresee.sh ``` or ``` foresee.bat ``` script, which invokes the JVM with the appropriate parameters. Then the main function of the framework is called, which handles the command line arguments. A list of commands is chosen, and (if no file has been specified) an interactive shell is displayed. The commands inserted in the shell are parsed by the core and given to the command list. The command list reads the command and calls the appropriate functions to update the environment accordingly.
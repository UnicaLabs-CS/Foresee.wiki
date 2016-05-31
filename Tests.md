There are two kinds of test currently available: unit tests and simulations. Both of them are run with the script *test.sh* which uses jUnit4 under the hood.

## Unit tests
Unit tests focus on validating individual functions. You can find them in the following **tests path**:  ``` it/unica/foresee/tests ```.

To see all the available tests run

``` ./test.sh -l ```

To run a unit test run

``` ./test.sh ClassName ```


To add a new unit test, add a new class under the test path following the convention name *ClassName*Test, where *ClassName* is the name of the class you want to test. This naming convention is mandatory. Then compile your code with

``` make classClassNameTest ``` 

and then run your test with 

``` ./test.sh ClassName ``` .

**Note:** mind that when running the test the *Test* part of the name is truncated. While this may seem confusing in the beginning, it will become clear when using and updating the framework, as you will just update *ClassName* and then test *ClassName*.


## Simulations

Simulations are tests that try to run a full experiment of the framework. This kind of tests should be run only after every unit tests succeeded. Failing one or more unit tests will cause the simulation to fail most of the times or to give incorrect results, causing a huge loss of time.


To see all the available simulations run

``` ./test.sh sim -l ```

To run a simulation run

``` ./test.sh sim SimulationName ```

To create your simulation add a new class under the tests path called *SimulationName*Simulation. This naming convention is mandatory. Then compile your code with

``` make classSimulationNameSimulation ``` 

and then run your test with 

``` ./test.sh sim SimulationName ``` .

**Note:** mind that when running the test the *Simulation* part of the name is truncated as it happens in the unit tests.
There are two kinds of test currently available: unit tests and simulations. Both of them are run with the script *test.sh* which uses jUnit4 under the hood.

## Unit tests
Unit tests focus on validating individual functions. You can find them in the following **tests path**

 ``` it/unica/foresee/tests ```

To run a unit test run

``` ./test.sh NameOfTheTest ```

To see all the available tests run

``` ./test.sh -l ```

To add a new unit test, add a new class under the test path following the convention name *ClassNameTest*, where *ClassName* is the name of the class you want to test. This naming convention is mandatory. Then compile your code with

``` make classClassNameTest ``` and then run your test with 
``` ./test.sh ClassName ``` .

Note: mind that when running the test the *Test* part of the name is truncated. While this may seem confusing in the beginning, it will become clear when using and updating the framework, as you will just update *ClassName* and then test *ClassName*.


## 
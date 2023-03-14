# Testing

The mCRL2 toolset code base is tested using several different testing strategies. To run the tests we require `Python` version 3.6.0 to be installed. Furthermore, the python packages yaml and psutil need to be installed. These can be acquired using the Python package manager `pip` using the following commands. Furthermore, the variable `MCRL2_ENABLE_TESTS` must be enabled in the `CMake` configuration.

```
pip install pyyaml psutil
```

Before running the tests we need to first make sure that all the tools are built correctly, since the random and tool tests also executed the tools directly. The tests can then be ran with the `ctest` command, which is part of `CMake`, in the build directory as follows. Note that this does not work for projects created for Visual Studio.

```
ctest .
```

Furthermore, we can use `-j<number_of_threads>` to enable concurrency and pass `-R<name>` to only run tests matching the given name, for additional help see `ctest --help`. The tests are separated into several categories that can also be used as labels for `ctest` and have the labels as prefix to their name:

 * librarytest | Unit and integration tests for libraries
 * libraryexample | Examples in the libraries
 * tooltest | Executing tools with all flags
 * randomtest |  Executing the tools with random inputs
 * regressiontest | Specific integration tests for resolved issues

## Unit and Integration Tests

For writing the unit and integration tests of the code base we utilize the `Boost.Test` framework. The library tests are added in the `test` directory of each library. The library example tests are added in the `example` directory of each library. Each test is a single .cpp source file that contains the contains one or more functions that execute some behavior and check the results. The structure of the source file should be as follows:

```
#define BOOST_TEST_MODULE
#include <boost/test/included/unit_test.hpp>

BOOST_AUTO_TEST_CASE(<test_name>)
{
  ... the actual test code ...
}
```

In the testing code we can use the macro `BOOST_TEST(<predicate>, [modifiers])` to assert the fact that the given predicate holds. It can be helpful to include a message for example `BOOST_TEST(valid, "All indices that are not unprotected should occur in the protection set")` or even print more complicated expressions `BOOST_TEST(test, "x = " << x.value())`. This macro will always print the predicate with values filled in when the test fails. We can use `BOOST_TEST_REQUIRE` to stop the test immediately when the predicate fails instead of continuing the rest of the test. There are also other macros to require exceptions to be thrown and enable timeouts, see the documentation of Boost.Test for the possibilities.

Note. In older tests we find macros such as `BOOST_CHECK_<type>` which are deprecated in favor of `BOOST_TEST` and should be replaced.

For the library tests and examples we also have code coverage that is generated using `lcov` and can be found [here](https://mcrl2.org/web/coverage/).

## Random and Regression Tests

The random and regression tests are specified in our own python testing framework that executes tools with the specified commands and checks the results of their outputs. These are declared in the `tests/random` and `tests/regression` directories respectively.

TODO

# Tool Tests

TODO


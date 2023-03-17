# Testing

The mCRL2 toolset code base is tested using several different testing strategies. To run the tests we require `Python` version 3.6.0 to be installed. Furthermore, the python packages yaml and psutil need to be installed. These can be acquired using the Python package manager `pip` using the following commands. Furthermore, the variable `MCRL2_ENABLE_TESTS` and `MCRL2_ENABLE_EXPERIMENTAL` must be enabled in the `CMake` configuration.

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

For the library tests and examples we also have code coverage that is generated using `lcov` whose results are hosted online [here](https://mcrl2.org/web/coverage/).

## Random and Regression Tests

The random and regression tests are specified in our own python testing framework that executes tools with the specified commands and checks the results of their outputs. These are declared in the `tests/random` and `tests/regression` directories respectively. These tests are available in ctest under the `randomtest` and `regressiontest` labels, but can also be executed from the Python scripts directly.

These tests consist of two parts. First of all, a YAML specification defines in what order the tools are executed with their arguments and what the result should be. Second, the `tests/random/random_testing.py` or `tests/regression/regression_testing.py` contains setup code to declare the test itself. Let's consider a typical YAML specification that declares that we want to execute the tools `lps2lts` with and without threads and checks whether the resulting LTSs are indeed strongly bisimilar.

```
nodes:
  l1:
    type: mcrl2
  l2:
    type: lps
  l3:
    type: lts
  l4:
    type: lts

tools:
  t1:
    input: [l1]
    output: [l2]
    args: [-n]
    name: mcrl22lps
  t2:
    input: [l2]
    output: [l3]
    args: []
    name: lps2lts
  t3:
    input: [l2]
    output: [l4]
    args: ['--threads=8']
    name: lps2lts
  t4:
    input: [l3, l4]
    output: []
    args: ['-ebisim']
    name: ltscompare 

result: |
  result = t4.value['result']
```

The YAML specification contains nodes and (hyper)-edges (called tools) between nodes, where a node has an identifier such as `l1` and the type of file that is produced or read; in this case mcrl2. This type can be one of `mcrl2`, `lps`, `lts`, `pbes` or `bes`. The tools then define transformation steps from one (or multiple) inputs to the resulting output. For example tool `t1` transforms an `mcrl2` type node `l1` into a an `lps` on node `l2` with the no clustering argument (`-n`). Finally we declare that the result (the standard output) of tool `t4` is the result of the test, so if it's `true` the test succeeds.

Next, we have to add the test to the `available_tests` list in the `random_testing.py` file as follows.
```
available_tests = [
<snip>
    'lps2lts-parallel' : lambda name, settings: Lps2ltsParallelTest(name, settings),
<snip>
]
```

The Python class `Lps2ltsParallelTest` defines a test where the above specification is used as input for the tool setup, but we also have to generate a random mCRL2 specification as input for node `l1`. This is taken care of in the Python script, which generates the specification and writes it to `l1.mcrl2`.

## Tool Tests

The tool tests are defined in a CMake build script called `build/cmake/GenerateToolTests.cmake`, which essentially creates build targets that call the tools with various possible input arguments on fixed inputs. They can be executed with ctest using the `tooltest` label.

# 1. Introduction
The project includes over 30 examples. Most of the features of `fiber` are demonstrated, some with various versions showing the different nuances that
are possible.

The following table summarises the examples.

# 2. Summary of examples
| **#**|**Name** | **Description** |
--|--|--
|1.||[`fibertest.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest.cpp) | Creates various fibers using different types of callable objects with custom stacks and parameters. Prints the fibers and prints the sizes of all the fiber objects.|
|1.||[`fibertest0.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest0.cpp) | Creates a single fiber, runs it and prints the yield/resume points; also demonstrates passing an object by reference to be modified by a fiber.|
|1.||[`fibertest1.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest1.cpp) | Similar to fibertest0 except fiber is a base class to a user object. |
|1.||[`fibertest2.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest2.cpp) | Demonstrates using a `std::promise` with a `std::future` to obtain a return value from a fiber; also demonstrates catching an exception when trying to obtain the value twice.|
|1.||[`fibertest3.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest3.cpp) | Uses a `std::packaged_task` to create a task returning a value. The task is passed to a fiber, run and the value is obtained from the task's `std::future`.|
|1.||[`fibertest4.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest4.cpp) | Uses `async` to create and run a fiber. A `std::future` is used to obtain the return value.|
|1.||[`fibertest5.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest5.cpp) | Passes a `std::promise` to a callable object. Throws and handles a test exception, passed back to the caller.|
|1.||[`fibertest6.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest6.cpp) | Presents one of the examples based on [Dilawar's Blog](https://dilawar.github.io/posts/2021/2021-11-14-example-boost-fiber/).|
|1.||[`fibertest7.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest7.cpp) | Presents another example based on one from Dilawar's Blog. |
|1.||[`fibertest8.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest8.cpp) | Demonstrates the use of `resume_with` where a fiber's stack is completely overwritten with a new fiber.|
|1.||[`fibertest9.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest9.cpp) | Creates fibers using a class derived from fiber, passing `fiber_params` to a constexpr ctor.|
|1.||[`fibertest10.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest10.cpp) | Uses four detached fibers to construct a sentence from arrays of words.|
|1.||[`fibertest11.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest11.cpp) | Uses four fibers to construct a sentence from arrays of words with enforced ordering, showing the use of `skipmain`.|
|1.||[`fibertest12.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest12.cpp) | Demonstrates the difference between `launch_all` and `launch_all_with_params` using fibers to construct two sentences from arrays of words without and with enforced ordering.|
|1.||[`fibertest13.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest13.cpp) | Demonstrates suspending and unsuspending a fiber.|
|1.||[`fibertest14.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest14.cpp) | Shows the use of an arbitrary request token to signal a fiber to quit; uses verbose dtor.|
|1.||[`fibertest15.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest15.cpp) | Another example of an arbitrary request token to signal a fiber to quit; uses verbose dtor.|
|1.||[`fibertest16.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest16.cpp) | Creates 1000 fibers that generate 1-1000 random numbers and print the results.|
|1.||[`fibertest17.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest17.cpp) | Creates 10 fibers that generate a random amount of random numbers and print the results.|
|1.||[`fibertest18.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest18.cpp) | Creates 5 `std::packaged_tasks` of detached fibers calculating random numbers returned in a `std::future`; these numbers are added together and printed.|
|1.||[`fibertest19.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest19.cpp) | Creates 12 fibers with varying stack types.|
|1.||[`fibertest20.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest20.cpp) | Demonstrates moving a fiber between threads.|
|1.||[`fibertest21.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest21.cpp) | A more complex example showing moving fibers between threads.|
|1.||[`fibertest22.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest22.cpp) | A class based generator using fibers with class members. |
|1.||[`fibertest23.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest23.cpp) | A class based generator using fibers with lambdas. |
|1.||[`fibertest24.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest24.cpp) | Another example showing moving fibers between threads.|
|1.||[`fibertest25.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest25.cpp) | Example showing the difference between using fiber and jfiber (CLI option selected). |
|1.||[`fibertest26.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest26.cpp) | A message reader that will suspend reading if insufficient data is available; shows a method to recover reader exceptions. |
|1.||[`fibertest27.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest27.cpp) | Demonstrates the difference between `launch_all_n` and `launch_all_with_params_n` using fibers to construct two sentences from arrays of words without and with enforced ordering.|
|1.||[`fibertest28.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest28.cpp) | A different approach to `fibertest0.cpp` |
|1.||[`fibertest29.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest29.cpp) | Demonstrates using `wait_all`, `wait_any` and `kill_all`. |
|1.||[`fibertest30.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest30.cpp) | Generate a fibonacci series of any length and type using a detached fiber. |
|1.||[`fibertest31.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest31.cpp) | Another example creating fibers using a class derived from fiber, passing `fiber_params` to a constexpr ctor.|
|1.||[`fibertest32.cpp`](https://github.com/fix8mt/fiber/tree/main/examples/fibertest32.cpp) | Example demonstrating various scenarios using different fiber types, exception handling and so forth. Designed for experimentation. |
|1.||[`utest01.cpp`](https://github.com/fix8mt/fiber/tree/main/test/utest01.cpp) | Main set of unit tests using Catch2 test framework.|
|1.||[`utest02.cpp`](https://github.com/fix8mt/fiber/tree/main/test/utest02.cpp) | Additional set of unit tests using Catch2 test framework.|
|1.||[`runall`](https://github.com/fix8mt/fiber/tree/main/examples/runall) | A script that runs all the above examples and unit tests.|


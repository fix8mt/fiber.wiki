# Introduction
This section describes the 20 or so examples provided here that demonstrate most of the functionality of the `FIX8` fibers. As well as the examples here
there are a few additional examples showcasing the `fiber_monitor` desribed on the monitor page.

# 1. Creating fibers using functions, class members, lambdas using argument forwarding and std::bind
## `f8fibertest.cpp`
This program creates 6 fibers:
| **Var** | **Type** | **Description** | **Parameters** |
--|--|--|--
| sub_co | function | Creates fiber with stacksz=2048 calling function `void doit(int arg)` | 3 |
| sub_co1 | member function | Creates fiber with stacksz=16384 calling `void foo::sub2()` | sub2 calls `doit(4)` |
| sub_co2 | member function | Creates fiber with stacksz=32768 calling `void foo::sub(int arg)` | 5 |
| sub_co3 | member function | Creates fiber with stacksz=8192 calling `void foo::sub1(int arg, const char *str)` | 8.0, "hello"|
| sub_co4 | member function | Creates fiber calling `void foo::sub3(int arg, const char *str)` | 12, "there"|
| sub_lam | lambda | Creates fiber named "sub lambda" with mapped stack with default stacksz calling supplied lambda | 15 |

Once the fibers have been created, the main loop begins. Each iteration simply yields, allowing one of the fibers to execute. The `has_fibers` function
returns true if any runnable fibers are available. Note that the first iteration performs some specific action - calling print then switching to `sub_co3`. When control
finally returns to main another print is performed. Examining the two print outputs reveals the changes taht have occured in the fiber manager. Also
note that since `sub_co3` is the first fiber to actually execute, you can see the string `hello` printed followed by `sub8` (which is the number of
iterations that `sub_co3` will perform).

Notice each fiber uses `this_fiber::name` to name itself with exception of `sub_lam` which uses `fiber_params` name itself.

Each of the fibers prints a start message and loops for a different number of times, printing each iteration each time and
finally printing a leaving message before finishing. Main similarly prints each iteration.

In fiber `sub_co4`, the fiber is suspended for 100ms each loop. This means that other fibers will get a larger share of the available cpu.
Eventually only this fiber is left running as can be seen by the sub12 messages.

The sizes of various objects are printed at the end.

## `f8fibertest1.cpp`
In this simplifed version of f8fibertest.cpp the class `foo` inherits from `fiber`. Each iteration simply yields. The `has_fibers` function
returns true if any runnable fibers are available.

# 2. Using `std::future`, `std::promise`, `std::packaged_task` and `async`

## `f8fibertest2.cpp`
Creates a `fiber` from a lambda, passing an `int` and a `std::promise<int>` reference as arguments. Each iteration simply yields, main loops then waits till
the fiber has completed. The fiber sets the promise value to 100 and main displays the `future` result. The main thread then attempts `get` the future
result again which causes a `std::future_error` to be thrown and caught.

## `f8fibertest3.cpp`
Creates a `std::packaged_task<int(int)>` and used `std::bind` to bind an instance of `foo` and a class member function. Since a `packaged_task`
is a callable object, a `fiber` can use it directly as a runnbable parameter. A `std::future<int>` is obtained from the task.
Each iteration simply yields, main loops then waits till the fiber has completed. The fiber returns its argument * 100, which is displayed by the `future<int>::get()`.
```c++
#include <iostream>
#include <functional>
#include <deque>
#include <set>
#include <future>
#define FIBER_NO_INSTRUMENTATION
#include <fix8/f8fiber.hpp>

using namespace FIX8;

struct foo
{
   int sub(int arg)
   {
      std::cout << "\tstarting " << arg << '\n';
      for (int ii{}; ii < arg; )
      {
         std::cout << '\t' << arg << ": " << ++ii << '\n';
         this_fiber::yield();
      }
      std::cout << "\tleaving " << arg << '\n';
      return arg * 100;
   }
};

int main(void)
{
   try
   {
      foo bar;
      std::packaged_task<int(int)> task(std::bind(&foo::sub, &bar, std::placeholders::_1));
      std::future<int> myfuture { task.get_future() };
      fiber sub_co(std::move(task), 10);
      for (int ii{}; sub_co; this_fiber::yield())
         std::cout << "main: " << ++ii << '\n';
      std::cout << "Exiting from main\n";
      std::cout << "Future result = " << myfuture.get() << '\n';
   }
   catch (const std::future_error& e)
   {
      std::cerr << "Exception: " << e.what() << '(' << e.code() << ")\n";
   }
   return 0;
}
```

Note the declaration of `FIBER_NO_INSTRUMENTATION` which removes a lot of instrumented code, producing a leaner result.

```bash
% ./f8fibertest3
main: 1
        starting 10
        10: 1
main: 2
        10: 2
main: 3
        10: 3
main: 4
        10: 4
main: 5
        10: 5
main: 6
        10: 6
main: 7
        10: 7
main: 8
        10: 8
main: 9
        10: 9
main: 10
        10: 10
main: 11
        leaving 10
Exiting from main
Future result = 1000
%
```

## `f8fibertest4.cpp`
Creates a `std::packaged_task<int(int)>` and used `std::bind` to bind an instance of `foo` and a class member function. Since a `packaged_task`
is a callable object, a `fiber` can use it directly as a runnbable parameter. A `std::future<int>` is obtained from the task.
Each iteration simply yields, main loops then waits till the fiber has completed. The fiber returns its argument * 100, which is displayed by the `future<int>::get()`.

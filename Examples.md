# Introduction
This section describes the 20 or so examples provided here that demonstrate most of the functionality of the `FIX8` fibers. As well as the examples here
there are a few additional examples showcasing the `fiber_monitor` desribed on the monitor page.

# 1. Creating fibers using functions, class members, lambdas using argument forwarding and std::bind
## f8fibertest.cpp
This program creates 6 fibers:
| **Var** | **Type** | **Description** | **Parameters** |
--|--|--|--
| sub_co | function | Creates fiber with stacksz=2048 calling function `void doit(int arg)` | 3 |
| sub_co1 | member function | Creates fiber with stacksz=16384 calling `void foo::sub2()` | sub2 calls `doit(4)` |
| sub_co2 | member function | Creates fiber with stacksz=32768 calling `void foo::sub(int arg)` | 5 |
| sub_co3 | member function | Creates fiber with stacksz=8192 calling `void foo::sub1(int arg, const char *str)` | 8.0, "hello"|
| sub_co4 | member function | Creates fiber calling `void foo::sub3(int arg, const char *str)` | 12, "there"|
| sub_lam | lambda | Creates fiber named "sub lambda" with mapped stack with default stacksz calling supplied lambda | 15 |

### Description
Once the fibers have been created, the main loop begins. Each iteration simply yields, allowing one of the fibers to execute. The `has_fibers` function
returns true if any runnable fibers are available. Note that the first iteration performs some specific action - calling print then switching to `sub_co3`. When control
finally returns to main another print is performed. Examining the two print outputs reveals the changes taht have occured in the fiber manager. Also
note that since `sub_co3` is the first fiber to actually execute, you can see the string `hello` printed followed by `sub8` (which is the number of
iterations that `sub_co3` will perform).

In fiber `sub_co4`, the fiber is suspended for 100ms each loop. This means that other fibers will get a larger share of the available cpu

Each of the fibers prints a start message and loops for a different number of times, printing each iteration each time and
finally printing a leaving message before finishing. Main similarly prints each iteration.
```c++
```

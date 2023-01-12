# 1. Introduction
The `fiber_monitor` class encapsulates a configurable monitor window displayed in the current terminal. By default, the window is the entire screen. The data displayed reflects
the current state of various aspects of all running fibers in the current thread. Each thread has its own unique fiber manager.

Your applications can simply create a `fiber_monitor` object, and call it periodically to display the updated monitor in real-time.

Note that the data exposed through `fibers::const_get_vars()` is _not_ threadsafe. If you wish to concurrently monitor fibers from multiple threads you will need to implement your own
concurrency management for these objects.

| ![montest2 - example monitor application](https://github.com/fix8mt/fiber/blob/main/assets/fibermonitor1.png) |
|:--:|
| Screenshot from *`montest2`* with 20 fibers working in one thread and using `fiber_monitor`|

## 1.1 Columns
The fiber monitor displays the following columns:
| **Name** | **Description** |
--|--
|`#` | The position of the fiber in the scheduler queue. `0` is the current (active) fiber, also marked with an `*`|
|`fid` | The unique `fiber_id` of the fiber. `NaF` for `main` (Not a Fiber)|
|`pfid` | The unique parent `fiber_id` of the fiber. `NaF` for `main`|
|`prev` | The previous running `fiber_id`|
|`ctxsw` | The number of context switches this fiber has been scheduled to execute|
|`t(ms)` | Total time in ms this fiber has been active (switched to)|
|`^t` | Time in ms this fiber has been active since it was last active (switched to)|
|`stack ptr` | The address of the current stack pointer (`esp`)|
|`stack alloc` | The address of the allocated stack (`0` for `main`)|
|`depth` | The depth in bytes of this fiber's stack (stack used)|
|`stacksz` | The total size in bytes of the initial available stack|
|`flags` | A representation of the internal fiber flags (see below)|
|`ord` | The `launch_order` of this fiber; defaults to `99`|
|`name` | The optional name of the fiber|

# 2. API
## ctor
```c++
fiber_monitor(std::chrono::milliseconds timeout=std::chrono::milliseconds(1), sort_mode mode=sort_mode::by_id);
```
Create a `fiber_monitor` that will display in the current terminal. Parameters:
| **Parameter** | **Type** | **Description** |
--|--|--
|`timeout` | `std::chrono::milliseconds` | timeout (update interval) value in milliseconds|
|`mode` | `sort_mode` | default sort on specifed column (`by_sched`, `by_id`, `by_ms`, `by_tms`, `by_name`, `by_flag`, `by_ctxsw`) |

Nothing else will happen after construction. You must call `update` for anything to be actually drawn to the screen.

## update_row
```c++
void update_row(int row, int pos, bool iscurrent, const fiber_base& what) const;
```
Update the terminal monitor screen with the latest fiber info for a single fiber record. Parameters:
| **Parameter** | **Type** | **Description** |
--|--|--
|`row` | `int` | y position (screen co-ordinate) |
|`pos` | `int` | record number (0 based) |
|`iscurrent` | `bool` | if `true` this is the current fiber |
|`what` | `const fiber_base&` | `fiber_base` record to use for update |

## update
```c++
void update(window_frame winpos=window_frame(), const fiber::cvars *vs=nullptr);
```
Update the terminal monitor screen with the latest fiber info for all fibers. Parameters:
| **Parameter** | **Type** | **Description** |
--|--|--
|`winpos` | `window_frame` | top left xy, lower right xy window position (screen co-ordinates), default is the entire screen |
|`vs` | `const fiber::cvars *` | pointer to cvars record to use; if `nullptr` use default |

## is_quit
```c++
bool is_quit();
```
Return true if the user has pressed `q` to quit the monitor.

## operator!
```c++
bool operator!();
```
Return false if the user has pressed `q` to quit the monitor.

## get_dimensions
```c++
std::pair<int, int> get_dimensions();
```
Return a xy conordinates of the current screen.

# 3. Usage
## Setting up your monitor
To use the monitor, instantiate a `fiber_monitor` object (see parameters above). The default arguments are usually sufficient
for most use cases. After construction, nothing is displayed yet. You can call `get_dimensions()` to obtain the xy dimensions
of the default display window.
When you wish to update the screen, call `update()`. With no arguments, update will display using the entire screen. If you wish to
update only part of the screen, you can specify the upper left xy and lower right xy by passing a `window_frame` object. The reason this
is made available is if you have multiple threads updating the monitor, you can partition the physical update to the window given.
Note that the monitor is not thread safe. You will need to manage any potential data race by either using some form of concurrency
primitive or copy the `fiber::cvars` object within the thread, and pass the copy to the update.

## User input
Within the call to `update()`, the user can enter a few keyboard commands.

# 4. Examples
## 1. Simple monitor of multiple fibers
This example demonstrates the following:
1. Integrating `fiber_monitor` into an application
1. Passing `fiber_monitor` options, configuring the monitor
1. Constructing fibers using `make_fiber` and `fiber_ptr`
1. Observing stack usage
1. Using keyboard commands, exiting the monitor, detecting an exit
1. Using `global_fiber_flags::skipmain`
1. Using `fibers::kill_all()` and `fibers::resume_main()`

Using the static method `fiber::monitor::get_terminal_dimensions()`, the dimensions of the current terminal are obtained and the number of fibers to create is determined.
The fibers are created with  a varibale stack size and additional parameter which controls the number of iterations to be performed. The fiber is also named using `set_params`.

By default, the application sets `global_fiber_flags::skipmain` which prevents control returing to main while other fibers are active. The effect of this can be viewed
in the monitor by observing that the number of context switches for main stays constant at 1.

If the retain switch is passed, the application sets `global_fiber_flags::retain` which prevents the fiber manager from removing fibers when they have finished. The effect of this can be viewed
in the monitor by observing that the number of fibers with the 'f' flag growing.

The `main` function then goes into a loop while `has_fibers()` is true. If the `fiber_montor` object fails a boolean test, this indicates the user has pressed exit. In this
case `fibers::kill_all()` is called to remove all active fibers before exiting the loop.

In the function `foo::func` the fiber loops and yields. Each loop, the fiber consumes a variable amount of stack. This usage is visible under the depth column on the
monitor. If the user presses exit, the `fiber_montor` object fails a boolean test, and the function jumps straight to main (via `fibers::resume_main()`).

```
./montest1 --mode 8 --retain --interval 0 --sleep 25
```

| ![montest1 - example monitor application](https://github.com/fix8mt/fiber/blob/main/assets/fibermonitor2.png) |
|:--:|
| Screenshot from *`montest1`* showing fibers working in one thread and using `fiber_monitor`|

## 2. Example doing some real work
This example creates 20 fibers by default. Each fiber is given the task of generating the power of 2 from 1 to 4999999999 or (`maxexp`) exponent, randomnly chosen, between 10 and 30 times,
using GNU [gmp](https://github.com/alisw/GMP.git). Each calculation can take from 1 to 1000ms to complete. After the value has been calculated, the fiber yields.
Each fiber continues to calculate the values until it has completed the number it was given to do. The fiber does not perform any sleeps.

Before it begins each calculation, the fiber changes its name to a string showing the value it is going to calculate, for example `2^54723438`. When the task is completed,
the fiber changes its name to `finished`.

The calculated values are not displayed, however they can be saved to disk by passing the `--write` flag to the program. It will be seen that a lot of work has been
performed by each fiber.

You can adjust the value of `maxexp` to set an upper limit on the size of the exponent to suit the capabilities of your environment.

If the user presses `q`, `fiber_monitor` will set the quit flag to `true`. The fiber will immediately switch back to `main`. Main detects the quit flag
and stops any further processing by killing all the remaining fibers, then exits.

| ![montest2 - example monitor application](https://github.com/fix8mt/fiber/blob/main/assets/fibermonitor3.png) |
|:--:|
| Screenshot from *`montest2`* showing fibers working in one thread and using `fiber_monitor`|


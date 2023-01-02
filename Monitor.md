# 1. Introduction
The `fiber_monitor` class encapsulates a configurable monitor window displayed in the current terminal. By default, the window is the entire screen. The data displayed reflects
the current state of various aspects of all running fibers in the current thread. Each thread has its own unique fiber manager.

Your applications can simply create a `fiber_monitor` object, and call it periodically to display the updated monitor in real-time.

Note that the data exposed through `fibers::const_get_vars()` is _not_ threadsafe. If you wish to concurrently monitor fibers from multiple threads you will need to implement your own
concurrency management for these objects.

| ![montest2 - example monitor application](https://github.com/fix8mt/f8fiber/blob/main/assets/fibermonitor1.png) |
|:--:|
| *Screenshot from `montest2`* |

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
## 1. Simple monitor of Multiple fibers
In the following example each iteration of `main` and `func` simply yields, printing the iteration count.
Note to pass a reference to the fiber we need to use the `std::ref` wrapper. Before exiting `func` calls the built-in printer.
When `func` exits, control returns to `main` where testing `f0` for non-zero returns false indicating the fiber has finished.

Note that you can name a fiber using `fiber_params`, and using named aggregate initialisation (here we use `.name`).

<details><summary><i>source</i></summary>
<p>

```c++
#include <fix8/f8fiber.hpp>
using namespace FIX8;

void func (bool& flags, int cnt)
{
   std::cout << "\tfunc:entry (id:" << this_fiber::get_id() << ")\n";
   for (int kk{}; kk < cnt; ++kk)
   {
      std::cout << "\tfunc:" << kk << '\n';
      this_fiber::yield();
      std::cout << "\tfunc:" << kk << " (resumed)\n";
   }
   flags = true;
   fibers::print();
   std::cout << "\tfunc:exit\n";
}

int main(int argc, char *argv[])
{
   std::cout << "main:entry\n";
   bool flags{false};
   fiber f0({.name="func"}, &func, std::ref(flags), 5);
   std::cout << "flags=" << std::boolalpha << flags << '\n';

   for (int ii{}; f0; ++ii)
   {
      std::cout << "main:" << ii << '\n';
      this_fiber::yield();
      std::cout << "main:" << ii << " (resumed)\n";
   }
   std::cout << "flags=" << std::boolalpha << flags << '\n';
   std::cout << "main:exit\n";
   return 0;
}
```

</p>
</details>


<details><summary><i>output</i></summary>
<p>

```bash
$ ./f8fibertest0
main:entry
flags=false
main:0
        func:entry (id:2896)
        func:0
main:0 (resumed)
main:1
        func:0 (resumed)
        func:1
main:1 (resumed)
main:2
        func:1 (resumed)
        func:2
main:2 (resumed)
main:3
        func:2 (resumed)
        func:3
main:3 (resumed)
main:4
        func:3 (resumed)
        func:4
main:4 (resumed)
main:5
        func:4 (resumed)
#      fid  pfid prev   ctxs      stack ptr    stack alloc   depth  stacksz     flags ord name
0    * 8576 NaF  NaF       6 0x7f9fb3632ea8 0x7f9fb3613010     352   131072 _________  99 func
1      NaF  NaF  8576      6 0x7fff7628f8a8              0       0  8388608 m________  99 main
        func:exit
main:5 (resumed)
flags=true
main:exit
$
```

</p>
</details>


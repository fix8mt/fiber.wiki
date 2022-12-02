# 1. Introduction
The `fiber_monitor` class encapsulates a configurable monitor window displayed in the current terminal. By default, the window is the entire screen. The data displayed reflects
the current state of various aspects of all running fibers in the current thread. Each thread has its own unique fiber manager.

Your applications can simply create a `fiber_monitor` object, and call it periodically to display the updated monitor in real-time.

Note that the data exposed through `fibers::const_get_vars()` is _not_ threadsafe. If you wish to concurrently monitor fibers from multiple threads you will need to implement your own
concurrency management for these objects.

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
|`winpos` | `window_frame` | top left xy, lower right xy window position (screen co-ordinates) |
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
### `join`
```c++
void fiber::join();
```
Suspend the current fiber and wait until the specified fiber has completed. If the specified fiber is not `joinable()` or the current fiber is the same fiber as the joining fiber
then an exception is thrown. Unlike a thread, the current fiber is not actually suspended, but rather yields to any other fibers.
When the current fiber is re-scheduled, it will recheck the specified fiber to join.


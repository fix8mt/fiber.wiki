
## A. Fiber construction, destruction
### 1. ctor
```c++
template<typename Fn, typename... Args, std::enable_if_t<!std::is_bind_expression_v<Fn>,int> = 0>
fiber(Fn&& func, Args&&... args);                                    (1)

template<typename Fn, typename... Args, std::enable_if_t<!std::is_bind_expression_v<Fn>,int> = 0>
fiber(fiber_params&& params, Fn&& func, Args&&... args);             (2)

template<typename Fn>
fiber(Fn&& func);                                                    (3)

template<typename Fn>
fiber(fiber_params&& params, Fn&& func);                             (4)

fiber(fiber&& other);                                                (5)

fiber(fiber_base_ptr from);                                          (6)
```

Create a `fiber` from a callable object with optional `fiber_params`. Note that by default the fiber does not execute immediately unless the launch policy is specified in the `fiber_params` object as `launch::dispatch`.

1. Construct fiber a with given callable object that is not a `std::bind` expression. This allows you to pass the callable object and any arguments directly. Arguments will be perfectly forwarded to the fiber.
1. Construct fiber a with a `fiber_params` object and a given callable object that is not a `std::bind` expression. This allows you to pass the callable object and any arguments directly. Arguments will be perfectly forwarded to the fiber.
1. Construct fiber a with a callable object that takes no parameters or is a `std::bind` expression.
1. Construct fiber a with a `fiber_params` object and a given callable object that takes no parameters or is a `std::bind` expression.
1. Construct fiber from another fiber with an rvalue reference (move). The other fiber is no longer valid after the move.
1. Construct fiber from a `fiber_base (std::shared_ptr<fiber_base>)`.

#### 1.1 Using `fiber_params`
This simple object is used to pass parameters to the `fiber` constructor. You can use aggregate member initialisation to selectively set the values (as long as they are in the order given below).
```c++
struct fiber_params
{
   int launch_order{99};
   const char name[FIBERNAMELEN]{};
   bool join{};
   // these next values can't be modified once the fiber has been created
   const size_t stacksz{SIGSTKSZ};
   const launch policy{launch::post};
   f8_stack_ptr stack{make_stack<stack_type::heap>()};
};
```
| **Member** | **Type** | **Description** | **Default** | **Example** |
--|--|--|--|--
|`launch_order` | `int` | where there is more than one active fiber, the launch order (0=first) | `99` | `{.launch_order=1[,...]}`|
|`name` | `char[]` | the name for this fiber; must be a constexpr; max length is FIBERNAMELEN | (empty) | `{.name="first"[,...]}`|
|`join` | `bool` | when true, the fiber will join if joinable on destruction | `false` | `{.join=true[,...]}`|
|`stacksz` | `size_t` | size in bytes of the stack to allocate; depending on type should be a 16 byte or page aligned value| `SIGSTKSZ` | `{.stacksz=65535[,...]}`|
|`policy` | `launch::policy` | if `launch::dispatch` fiber will launch on construction; default launches after first `yield` depending on order| `launch::post` | `{.policy=launch::dispatch[,...]}`|
|`stack` | `f8_stack_ptr` | An `f8_stack` object (`std::unique_ptr<f8_stack>`); see `f8_stack` below| `stack_type::heap` | `{..stack=make_stack<stack_type::mapped>()[,...]}`|

#### 1.2 Using `f8_stack`
By default, `fiber` will use a heap based stack (`stack_type::heap`) of the default `stacksz`. You can specify alternative stack types (currently heap, mapped or placement).
```c++
enum class stack_type { heap, mapped, placement };
```

##### 1.2.1 `stack_type::heap`
This is the default. The stack is allocated on the heap, aligned on a 256 (0xff) boundary.

##### 1.2.2 `stack_type::mapped`
The stack is allocated from an anonymous private memory mapped region. The memory is default page aligned.

##### 1.2.3 `stack_type::placement`
The stack is allocated from a user supplied pointer to memory. The user is responsible for allocating and/or destroying this memory. This stack class takes a pointer to your memory
as a parameter.

You can use the supplied `fiber::make_stack` to create your stack pointer:
```c++
template<stack_type type, typename... Args>
constexpr f8_stack_ptr make_stack(Args&&... args);
```

See `f8fibertest19.cpp` for an example using different stack types.

### 2. dtor
```c++
fiber::~fiber();
```

Destroy the fiber, releasing any resources (including the stack if allocated). Note that if the fiber is joinable and is not in a detached state, `std::terminate` will be called. However if the fiber flag `joinonexit` has been
set (see `fiber::set_joinonexit()`), `fiber::join()` will be called before destruction.

## B. Fiber operations
### 1. `join`
```c++
void fiber::join();
```
Suspend the current fiber and wait until the specified fiber has completed. If the specified fiber is not `joinable()` or the current fiber is the same fiber as the joining fiber
then an exception is thrown. Unlike a thread, the current fiber is not actually suspended, but rather yields to any other fibers.
When the current fiber is re-scheduled, it will recheck the specified fiber to join.

### 2. `join_if`
```c++
void fiber::join_if();
```
Same as `join()` but will check if the specified fiber is `joinable()`. If not, will just return rather than throw an exception.

### 3. `detach`
```c++
void fiber::detach();
```
Detach the specified fiber. The fiber will no longer be accessible or identifiable from its `fiber_id`. Detached fibers will not be scheduled until the current thread terminates.
At this point, the fiber is undetached and runs until completion. Detached fibers are not destroyed until thread termination.
If the specified fiber is not `joinable()` or the fiber is already `is_detached()` or `is_dispatched()` an exception is thrown.

### 4. `suspend`
```c++
void fiber::suspend();
```
Suspend the current fiber. The current fiber is not actually suspended, but rather yields to any other fibers.
If the specified fiber is not `joinable()` or the fiber is already `is_detached()` or `is_suspended()` an exception is thrown.

### 5. `unsuspend`
```c++
void fiber::unsuspend();
```
Unsuspend the current fiber.  If the specified fiber is not `joinable()` or the fiber is already `is_detached()` or isn't suspended an exception is thrown.

### 6. `kill`
```c++
void fiber::kill();
```
Marks the specified fiber as finished. The fiber will no longer be scheduled and will be removed shortly. If you want the fiber to be retained
you can set the global fiber flag `global_fiber_flags::retain` with `fibers::set_flag(global_fiber_flags::retain)`. The fiber will be removed when the thread terminates.
If the specified fiber is not `joinable()` or the fiber is `is_detached()` an exception is thrown.

### 7. `resume`
```c++
void fiber::resume();
```
Resume the specified fiber. This has the same effect as if the specified fiber was promoted in the round-robin queue to be the next scheduled fiber to run.
If the specified fiber is not `joinable()` or the current fiber is the same fiber as the resuming fiber or the fiber is `is_detached()` an exception is thrown.

### 8. `resume_if`
```c++
void fiber::resume_if();
```
Same as `resume()` but will check if the specified fiber is `joinable()`. If not, will just return rather than throw an exception.

### 9. `resume_with`
```c++
template<typename Fn, typename... Args, std::enable_if_t<!std::is_bind_expression_v<Fn>,int> = 0>
void resume_with(Fn&& func, Args&&... args);

template<typename Fn, typename... Args, std::enable_if_t<!std::is_bind_expression_v<Fn>,int> = 0>
void resume_with(Fn&& func, Args&&... args);
```
Resume the specified fiber but replace the callable object with the object provided. The new callable object has the same signature as the ctor (1) and (3) above.
Any parameters that were given to the original fiber remain. This method provides a compatible `continuation` method.

## C. Fiber accessors
### 1. `joinable`
```c++
bool fiber::joinable();
```
Returns `true` if the specified fiber is joinable. In this context, joinable means not finished.

### 2. `operator bool`
```c++
operator bool();
```
Returns `true` if the specified fiber is joinable. In this context, joinable means not finished.

### 3. `operator!`
```c++
operator! ();
```
Returns `false` if the specified fiber is joinable. In this context, joinable means not finished.

### 4. `is_main`
```c++
bool fiber::is_main();
```
Returns `true` if the specified fiber is the main fiber. The main fiber is the parent thread that created the first fiber in the current thread. It is immutable, cannot be killed or suspended.

### 5. `is_detached`
```c++
bool fiber::is_detached();
```
Returns `true` if the specified fiber is detached.

### 6. `is_suspended`
```c++
bool fiber::is_suspended();
```
Returns `true` if the specified fiber is suspended.

### 7. `is_joinonexit`
```c++
bool fiber::is_joinonexit();
```
Returns `true` if the specified fiber has the `joinonexit` flag set.

### 8. `is_dispatched`
```c++
bool fiber::is_dispatched();
```
Returns `true` if the specified fiber is the `dispatched` flag set. The dispatched flag mean the fiber will execute as soon as it is constructed.

### 9. `get_id`
```c++
fiber_id fiber::get_id();
```
Returns a unique id representing this fiber. The fiber id is a 64 bit value.

### 10. `get_pid`
```c++
fiber_id fiber::get_pid();
```
Returns a unique id representing the parent fiber. The fiber id is a 64 bit value. If the parent fiber is `main`, the fiber id returned is the equivalent of a `nullptr`.

## D. Fiber mutators
### 1. `set_params`
```c++
fiber& fiber::set_params(const char *nm, int lo=99, bool jn=false);
fiber& fiber::set_params(const std::string& nm, int lo=99, bool jn=false);
```
Optionally set the fiber name, launch order and joinonexit flag. These parameters can be set anytime during the life of a fiber.
Returns a reference to the current object.

### 2. `name`
```c++
const char *fiber::name(const char *what=nullptr);
```
Get and/or optionally set the fiber name. The `const char *` string will be truncated if it is longer than FIBERNAMELEN.

### 3. `set_joinonexit`
```c++
fiber& fiber::set_joinonexit(bool set=false);
```
Set the joinonexit flag on or off. Returns a reference to the current object.

### 4. `order`
```c++
int fiber::order(int ord=99);
```
Get/set the launch order. Return the current or new launch order.

## E. Static Fiber methods
### 1. `sort`
```c++
void fiber::sort();
```
Performs a sort on the scheduler queue. Fibers are sorted by `launch_order`. Normally not required as this queue is sorted whenever a fiber is added.

### 2. `const_get_vars`
```c++
struct cvars
{
   std::set<fiber_base_ptr> _uniq, _det;
   std::deque<fiber_base_ptr> _sched;
   fiber_base_ptr _curr;
   const fiber_base_ptr _main;
   bool _term;
   std::chrono::time_point<std::chrono::system_clock> _now;
   std::bitset<static_cast<int>(global_fiber_flags::count)> _gflags;
};

const cvars& fiber::const_get_vars();
```
Obtain a `const&` to the internal context variable structure. This structure is a per-thread singleton and contains containers and flags used to manage all fibers within a thread. The members are as follows:
| **Member** | **Type** | **Description** |
--|--|--
|`_uniq` | `std::set<fiber_base_ptr>` | is a unique set of all fibers in this thread; sorted by fiber_id |
|`_det` | `std::set<fiber_base_ptr>` | is a unique set of all detached fibers in this thread; sorted by fiber_id |
|`_sched` | `std::dequeue<fiber_base_ptr>` | is a queue all runnable fibers in this thread; the next scheduled fiber is at the top position|
|`_curr` | `fiber_base_ptr` | is a pointer to the currently running fiber|
|`_main` | `const fiber_base_ptr` | is a pointer to the main fiber|
|`_term` | `bool` | when true, the fiber manager is terminating|
|`_now` | `std::chrono::time_point` | the current time (used by `wait_until` and `wait_for`)|
|`_glags` | `std::bitset<global_fiber_flags::count>` | a set of system-wide flags |

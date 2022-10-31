
## Fiber construction, destruction
### ctor
```c++
template<typename Fn, typename... Args, std::enable_if_t<!std::is_bind_expression_v<Fn>,int> = 0>
fiber(Fn&& func, Args&&... args);                                    (1)

template<typename Fn, typename... Args, std::enable_if_t<!std::is_bind_expression_v<Fn>,int> = 0>
fiber(fiber_params&& params, Fn&& func, Args&&... args);             (2)

template<typename Fn>
fiber(Fn&& func);                                                    (3)

template<typename Fn>
fiber(fiber_params&& params, Fn&& func);                             (4)
```

Create a `fiber` from a callable object with optional `fiber_params`. Note that by default the fiber does not execute immediately unless the launch policy is specified in the `fiber_params` object as `launch::dispatch`.

1. Construct fiber a with given callable object that is not a `std::bind` expression. This allows you to pass the callable object and any arguments directly. Arguments will be perfectly forwarded to the fiber.
1. Construct fiber a with a `fiber_params` object and a given callable object that is not a `std::bind` expression. This allows you to pass the callable object and any arguments directly. Arguments will be perfectly forwarded to the fiber.
1. Construct fiber a with a callable object that takes no parameters or is a `std::bind` expression.
1. Construct fiber a with a `fiber_params` object and a given callable object that takes no parameters or is a `std::bind` expression.

#### Using `fiber_params`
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
| Member | Type | Description | Default | Example |
--|--|--|--|--
`launch_order` | `int` | where there is more than one active fiber, the launch order (0=first) | `99` | `{.launch_order=1[,...]}`
`name` | `char[]` | the name for this fiber; must be a constexpr; max length is FIBERNAMELEN | (empty) | `{.name="first"[,...]}`
`join` | `bool` | when true, the fiber will join if joinable on destruction | `false` | `{.join=true[,...]}`
`stacksz` | `size_t` | size in bytes of the stack to allocate; depending on type should be a 16 byte or page aligned value| `SIGSTKSZ` | `{.stacksz=65535[,...]}`
`policy` | `launch::policy` | if `launch::dispatch` fiber will launch on construction; default launches after first `yield` depending on order| `launch::post` | `{.policy=launch::dispatch[,...]}`
`stack` | `f8_stack_ptr` | An `f8_stack` object (`std::unique_ptr<f8_stack>`); see `f8_stack` below| `stack_type::heap` | `{..stack=make_stack<stack_type::mapped>()[,...]}`

#### Using `f8_stack`
By default, `fiber` will use a heap based stack (`stack_type::heap`) of the default `stacksz`. You can specify alternative stack types (currently heap, mapped or placement).
```c++
enum class stack_type { heap, mapped, placement };
```

##### `stack_type::heap`
This is the default. The stack is allocated on the heap, aligned on a 256 (0xff) boundary.

##### `stack_type::mapped`
The stack is allocated from an anonymous private memory mapped region. The memory is default page aligned.

##### `stack_type::placement`
The stack is allocated from a user supplied pointer to memory. The user is responsible for allocating and/or destroying this memory. This stack class takes a pointer to your memory
as a parameter.

You can use the supplied `fiber::make_stack` to create your stack pointer:
```c++
template<stack_type type, typename... Args>
constexpr f8_stack_ptr make_stack(Args&&... args);
```

See `f8fibertest19.cpp` for an example using different stack types.

### dtor
```c++
fiber::~fiber();
```

Destroy the fiber, releasing any resources (including the stack if allocated). Note that if the fiber is joinable and is not in a detached state, `std::terminate` will be called. However if the fiber flag `joinonexit` has been
set (see `fiber::set_joinonexit()`), `fiber::join()` will be called before destruction.

## Fiber operations
### join
```c++
void fiber::join();
```
Suspend the current fiber and wait until the specified fiber has completed. If the specified fiber is not `joinable()` or the current fiber is the same fiber as the joining fiber
then an exception is thrown. Unlike a thread, the current fiber is not actually suspended, but rather yields to any other fibers.
When the current fiber is re-scheduled, it will recheck the specified fiber to join.

### join_if
```c++
void fiber::join_if();
```
Same as `join()` but will check if the specified fiber is `joinable()`. If not, will just return rather than throw an exception.

### detach
```c++
void fiber::detach();
```
Detach the specified fiber. The fiber will no longer be accessible or identifiable from its `fiber_id`. Detached fibers will not be scheduled until the current thread terminates.
At this point, the fiber is undetached and runs until completion. Detached fibers are not destroyed until thread termination.
If the specified fiber is not `joinable()` or the fiber is already `is_detached()` or `is_dispatched()` an exception is thrown.

### suspend
```c++
void fiber::suspend();
```
Suspend the current fiber. The current fiber is not actually suspended, but rather yields to any other fibers.
If the specified fiber is not `joinable()` or the fiber is already `is_detached()` or `is_suspended()` an exception is thrown.

### unsuspend
```c++
void fiber::unsuspend();
```
Unsuspend the current fiber.  If the specified fiber is not `joinable()` or the fiber is already `is_detached()` or isn't suspended an exception is thrown.

### kill
```c++
void fiber::kill();
```
Marks the specified fiber as finished. The fiber will no longer be scheduled and will be removed shortly. If you want the fiber to be retained
you can set the global fiber flag `global_fiber_flags::retain` with `fibers::set_flag(global_fiber_flags::retain)`. The fiber will be removed when the thread terminates.
If the specified fiber is not `joinable()` or the fiber is `is_detached()` an exception is thrown.

### resume
```c++
void fiber::resume();
```
Resume the specified fiber. This has the same effect as if the specified fiber was promoted in the round-robin queue to be the next scheduled fiber to run.
If the specified fiber is not `joinable()` or the current fiber is the same fiber as the resuming fiber or the fiber is `is_detached()` an exception is thrown.

### resume_if
```c++
void fiber::resume_if();
```
Same as `resume()` but will check if the specified fiber is `joinable()`. If not, will just return rather than throw an exception.

### resume_with
```c++
template<typename Fn, typename... Args, std::enable_if_t<!std::is_bind_expression_v<Fn>,int> = 0>
void resume_with(Fn&& func, Args&&... args);

template<typename Fn, typename... Args, std::enable_if_t<!std::is_bind_expression_v<Fn>,int> = 0>
void resume_with(Fn&& func, Args&&... args);
```
Resume the specified fiber but replace the callable object with the object provided. The new callable object has the same signature as the ctor (1) and (3) above.
Any parameters that were given to the original fiber remain. This method provides a compatible `continuation` method.

## Fiber accessors
### joinable
```c++
bool fiber::joinable();
```
Returns `true` if the specified fiber is joinable. In this context, joinable means not finished.

### operator bool
```c++
operator bool();
```
Returns `true` if the specified fiber is joinable. In this context, joinable means not finished.

### operator!
```c++
operator! ();
```
Returns `false` if the specified fiber is joinable. In this context, joinable means not finished.

### is main
```c++
bool fiber::is_main();
```
Returns `true` if the specified fiber is the main fiber. The main fiber is the parent thread that created the first fiber in the current thread. It is immutable, cannot be killed or suspended.

### is detached
```c++
bool fiber::is_detached();
```
Returns `true` if the specified fiber is detached.

### is suspended
```c++
bool fiber::is_suspended();
```
Returns `true` if the specified fiber is suspended.

### is joinonexit
```c++
bool fiber::is_joinonexit();
```
Returns `true` if the specified fiber has the `joinonexit` flag set.

### is dispatched
```c++
bool fiber::is_dispatched();
```
Returns `true` if the specified fiber is the `dispatched` flag set. The dispatched flag mean the fiber will execute as soon as it is constructed.

### is main
```c++
bool fiber::is_main();
```
Returns `true` if the specified fiber is the main fiber. The main fiber is the parent thread that created the first fiber in the current thread. It is immutable, cannot be killed or suspended.


## Fiber mutators
### set params
```c++
fiber& fiber::set_params(const char *nm, int lo=99, bool jn=false);
fiber& fiber::set_params(const std::string& nm, int lo=99, bool jn=false);
```
Optionally set the fiber name, launch order and joinonexit flag. These parameters can be set anytime during the life of a fiber.
Returns a reference to the current object.

### name
```c++
const char *fiber::name(const char *what=nullptr);
```
Get and/or optionally set the fiber name. The `const char *` string will be truncated if it is longer than FIBERNAMELEN.

### set params
```c++
fiber& fiber::set_joinonexit(bool set=false);
```
Set the joinonexit flag on or off. Returns a reference to the current object.


```c++
## Fiber settings and info
### ctor
```c++
   fiber(fiber_base_ptr from) noexcept
   fiber(fiber&& other) noexcept;
   fiber& operator=(fiber&& other) noexcept;
    fiber& set_joinonexit(bool set=true) noexcept;
    fiber& set_params(const char *nm, int lo=99, bool jn=false) noexcept;
   fiber& set_params(const std::string& nm, int lo=99, bool jn=false) noexcept;
    void kill();
  void resume();
    void resume_if();

   template<typename Fn, typename... Args, std::enable_if_t<!std::is_bind_expression_v<Fn>,int> = 0>
   void resume_with(Fn&& func, Args&&... args);

   template<typename Fn>
   void resume_with(Fn&& func);
      void swap(fiber& other) noexcept;

   static void sort() noexcept;
   static const cvars& const_get_vars() noexcept;

   bool joinable() const noexcept;
   bool is_main() const noexcept;
   bool is_detached() const noexcept;
   bool is_suspended() const noexcept;
   bool is_joinonexit() const noexcept;
   bool is_dispatched() const noexcept;
   explicit operator bool() const noexcept;
   bool operator! () const noexcept;
   const char *name(const char *what=nullptr) noexcept ;
   int order(int ord=99) noexcept;
   fiber_id get_id() const noexcept;
   fiber_id get_pid() const noexcept;
```

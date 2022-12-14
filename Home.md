<p align="center">
  <a href="https://www.fix8mt.com"><img src="https://github.com/fix8mt/f8fiber/blob/main/assets/fix8mt_Master_Logo_Green_Trans.png" width="200"></a>
</p>

# f8fiber
### A novel C++17 fiber implementation with some ideas from `boost::fiber`, header-only / x86_64 / Linux only / stackful / built-in scheduler / thread shareable

------------------------------------------------------------------------
## Introduction
This is a novel fiber implementation. It has a similar interface to `std::thread`. Taking any callable object, fibers cooperatively yield amongst
themselves within a single thread. Using fibers, single threaded applications can be written as though they were multi-threaded, with the advantge that no
concurrency management is required.
For multi-threaded applications, each thread maintains its own list of running fibers, leaving the user to implement their own concurrency controls. This
implementation allows you to move fibers between threads. This can be used to share work or scale an application by adding more fibers to other or new threads.

- See [wiki]( https://github.com/fix8mt/f8fiber/wiki) for complete documentation.
- [API](https://github.com/fix8mt/f8fiber/wiki/API) for API documentation.
- [Examples](https://github.com/fix8mt/f8fiber/wiki/Examples) for examples documentation.
- [Monitor](https://github.com/fix8mt/f8fiber/wiki/Monitor) for built-in monitor documentation.

## Features

- **x86_64 Linux only**
- single _header-only_
- supports any callable object (eg. function, class member, lambda) with optional arguments
- auto cleanup - fibers will be removed when it goes out of scope without needing it to 'return'
- context switch implemented with inline assembly
- fibers can be moved to other threads
- `std::bind` can be omitted with args forwarded by ctor
- exception handling
- extended API, supporting `resume`, `resume_if`, `resume_with`, `kill`, `kill_all`, `suspend`, `schedule`, `join`, `join_if`, `detach`, `resume_main`, `schedule_if`, `move`, `suspend_if` and more
- fiber printer
- optional built-in terminal based monitor
- helper templates including `async`, `launch_all` and `launch_all_with_params`
- supports `fibers` and `this_fiber` namespaces
- ctor based fiber parameters (POD)
- built-in round-robin scheduler
- can be used with `std::packaged_task`, `std::future`, `std::promise` and so forth
- fast, very lightweight

## Examples
### 1. A simple resumable function
In the following example each iteration of `main` and `func` simply yields, printing the iteration count. Before exiting `func` calls the built-in printer.
When `func` exits, the `has_fibers` function returns false indicating there are no runnable fibers.

Note that you can name a fiber using `fiber_params`, and using named aggregate initialsation (here we use `.name`).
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
   bool flags{false};
   fiber f0({.name="func"}, &func, std::ref(flags), 5);
   std::cout << "flags=" << std::boolalpha << flags << '\n';

   for (int ii{}; fibers::has_fibers(); ++ii)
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
#### Output
```bash
% ./f8fibertest0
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
main:6
main:6 (resumed)
flags=true
main:exit
%
```
### 2. A generator class
The following example implements a simple generator pattern.

Both the `producer()` and `consumer()` methods of `foo` are passed as callable objects to the `fiber` members `_produce` and `_consume`.

Note that the fiber ctor requires `this` for pointer to member functions. Also note the additonal parameter `num` passed to `_produce`. Your callable object definition
must match the parameters passed to fiber.

After construction of the fibers, the `foo` ctor calls `_produce.resume()` which immediately switches to `producer()`.
Each iteration of the for loop generates 5 random numbers that are pushed to a queue after which `producer()` switches to `consumer()`.

Note that `consumer()` will only continue to run while the `_produce` fiber is still running, consuming all numbers pushed to the queue and when empty
switching back to `producer()`.

When `producer()` has looped `numtogen` times, it calls `_consume.schedule()` which instructs the fiber scheduler to schedule `consumer()` as the next fiber to run;
`producer()` then exits and `consumer()` is resumed (exiting a fiber causes the scheduler to switch to the next scheduled fiber) -
but since the `_produce` fiber has exited, `while (_produce)` will return `false` causing `consumer()` to also exit.
```c++
#include <queue>
#include <random>
#include <fix8/f8fiber.hpp>
using namespace FIX8;

class foo
{
   std::queue<long> _queue;
   fiber _produce, _consume;

   void producer(int numtogen)
   {
      std::cout << "\tproducer:fiber entry (id:" << this_fiber::get_id() << ")\n";
      std::mt19937_64 rnde {std::random_device{}()};
      auto dist{std::uniform_int_distribution<long>(1, std::numeric_limits<long>().max())};
      for (; numtogen; --numtogen)
      {
         while(_queue.size() < 5)
            _queue.push(dist(rnde));
         std::cout << "\tproduced: " << _queue.size() << '\n';
         _consume.resume(); // switch to consumer
      }
      _consume.schedule(); // consumer is next fiber to run
      std::cout << "\tproducer:fiber exit\n";
   }
   void consumer()
   {
      std::cout << "\tconsumer:fiber entry (id:" << this_fiber::get_id() << ")\n";
      while (_produce)
      {
         std::cout << "\tconsuming: " << _queue.size() << '\n';
         while(!_queue.empty())
         {
            std::cout << "\t\t" << _queue.front() << '\n';
            _queue.pop();
         }
         _produce.resume(); // switch to producer
      }
      std::cout << "\tconsumer:fiber exit\n";
   }

public:
   foo(int num) : _produce(&foo::producer, this, num), _consume(&foo::consumer, this)
   {
      _produce.resume(); // switch to producer
   }
};

int main(int argc, char *argv[])
{
   std::cout << "main:entry\n";
   foo bar(argc > 1 ? std::stoi(argv[1]) : 10);
   std::cout << "main:exit\n";
   return 0;
}
```
#### Output
```bash
% ./f8fibertest22 5
main:entry
    producer:fiber entry (id:1264)
    produced: 5
    consumer:fiber entry (id:7680)
    consuming: 5
        9006504732960815355
        1781103120749064705
        6966354033646592350
        4358010012647317115
        603768905407925817
    produced: 5
    consuming: 5
        8734939180434996784
        1676384271993826509
        869932529665057971
        4816699585965817430
        5637662178269693061
    produced: 5
    consuming: 5
        4135914334369669228
        1903312331837899726
        8829513953489580190
        2292755538778589903
        6104959425910156539
    produced: 5
    consuming: 5
        1024622781262238278
        3563469294337977128
        5927565148155393990
        8084244269773541229
        3096242194760390707
    produced: 5
    consuming: 5
        486757676517117182
        7100513006800877057
        8974964789426151320
        2186761309412901617
        5280778837716280722
    producer:fiber exit
    consumer:fiber exit
main:exit
%
```

### 3. Detached fiber workpiece
In this example, four detached fibers are created in a new thread.

When the thread ends, the detached fibers are run (at `join()`) in creation order.
Each fiber takes a lambda function as its callable object, which prints from an array constructed with every fourth word until the array is exhausted.

Note the ctor for each fiber takes a reference to one of the `string_view` arrays, passed as an argument.
```c++
#include <string_view>
#include <thread>
#include <array>
#include <fix8/f8fiber.hpp>
using namespace FIX8;

int main()
{
   std::thread([]()
   {
      static constexpr const std::array<std::array<std::string_view, 6>, 4> wordset
      {{
         {  R"("I)",    "all",   "said",  "It’s",     "I’m",      "\n –",    },
         {  "am",       "of",    "no",    "because",  "doing",    "Albert",   },
         {  "thankful", "those", "to",    "of",       "it",       "Einstein"  },
         {  "for",      "who",   "me.",   "them",     R"(myself.")",          },
      }};
      for (const auto& pp : wordset)
      {
         fiber ([](const auto& words)
         {
            for (const auto& qq : words)
            {
               std::cout << qq << ' ';
               this_fiber::yield();
            }
         }, pp).detach();
      }
   }).join();

   std::cout << std::endl;
   return 0;
}
```
#### Output
```bash
% ./f8fibertest10
"I am thankful for all of those who said no to me. It’s because of them I’m doing it myself."
 – Albert Einstein
%
```
### 4. Example with `std::packaged_task` and `std::future`
Using `std::packaged_task` we create a task, binding a lambda function taking an int and returning an int. We then obtain a `std::future` from the task, and `std::move`
the task to a fiber. The fiber will call the task execute operator.

The fiber and main switch control between each other until the fiber has completed. When it completes, it returns a value which the task makes available to the future.
This value is then obtained by the call to `myfuture.get()`.
```c++
#include <functional>
#include <future>
#include <fix8/f8fiber.hpp>
using namespace FIX8;

int main(void)
{
   std::packaged_task<int(int)> task(std::bind([](int arg)
   {
      std::cout << "\tstarting sub\n";
      for (int ii{}; ii < arg; this_fiber::yield())
         std::cout << "\tsub: " << ++ii << '\n';
      std::cout << "\tleaving sub\n";
      return arg * 100;
   }, std::placeholders::_1));
   auto myfuture { task.get_future() };
   fiber myfiber(std::move(task), 10);
   for (int ii{}; myfiber; this_fiber::yield())
      std::cout << "main: " << ++ii << '\n';
   std::cout << "Future result = " << myfuture.get() << "\nExiting from main\n";
   return 0;
}
```
#### Output
```bash
% ./f8fibertest3
main: 1
        starting sub
        sub: 1
main: 2
        sub: 2
main: 3
        sub: 3
main: 4
        sub: 4
main: 5
        sub: 5
main: 6
        sub: 6
main: 7
        sub: 7
main: 8
        sub: 8
main: 9
        sub: 9
main: 10
        sub: 10
main: 11
        leaving sub
Future result = 1000
Exiting from main
%
```
### 5. Resuming with a different function
This example is similar to example #1. However, after a few iterations, the main function resumes the fiber with a new function (in fact it is the
same function with different arguments). The original function stack is completely overwritten by the new resumed function. To demonstrate the impact of this on
the stack, a simple object is created that takes a single integer parameter. The ctor shows the paramter value and its address. Note that when the
new resumed function is called, the value is different but the address is the same. Note the dtor for `foo(10)` is never called. It is important
to keep this in mind when using `resume_with`.

Also note that in order to rename the fiber, we must use `set_params()`. This can be conveniently bundled with the `resume_with()` call since it returns a `fiber&`.
The usual test for a running fiber is used to signal the exiting the application.
```c++
#include <iostream>
#include <string>
#include <fix8/f8fiber.hpp>
using namespace FIX8;

struct foo
{
   int _a;
   foo(int a) : _a(a) { std::cout << "foo(" << _a << ",&_a=" << &_a << ")\n"; }
   ~foo() { std::cout << "~foo(" << _a << ")\n"; }
};

void sub(int arg, int spacer)
{
   foo a(arg);
   const auto tabs { std::string(spacer, '\t') };
   std::cout << tabs << "starting " << this_fiber::name() << '\n';
   for (int ii{}; ii < arg; )
   {
      std::cout << tabs << this_fiber::name() << ": " << ++ii << '\n';
      this_fiber::yield();
   }
   std::cout << tabs << "leaving " << this_fiber::name() << '\n';
}

int main()
{
   int ii{};
   for (fiber myfiber({.name="sub"}, &sub, 10, 1); myfiber; this_fiber::yield())
   {
      std::cout << "main: " << ++ii << '\n';
      if (ii == 9)
      {
         myfiber.set_params("sub1").resume_with(&sub, 5, 2);
         for (int jj{}; myfiber; this_fiber::yield())
            std::cout << "main1: " << ++jj << '\n';
      }
   }
   std::cout << "Exiting from main\n";
   return 0;
}
```
#### Output
```bash
% ./f8fibertest8
main: 1
foo(10,&_a=0x7f91323b9f8c)
        starting sub
        sub: 1
main: 2
        sub: 2
main: 3
        sub: 3
main: 4
        sub: 4
main: 5
        sub: 5
main: 6
        sub: 6
main: 7
        sub: 7
main: 8
        sub: 8
main: 9
foo(5,&_a=0x7f91323b9f8c)
                starting sub1
                sub1: 1
main1: 1
                sub1: 2
main1: 2
                sub1: 3
main1: 3
                sub1: 4
main1: 4
                sub1: 5
main1: 5
                leaving sub1
~foo(5)
Exiting from main
%
```
### 6. Example from Dilwar's blog "An Example of Boost Fiber"
The following example is based on [Dilawar's Blog](https://dilawar.github.io/posts/2021/2021-11-14-example-boost-fiber/). The following description is also based on the text in the blog.

>The program has two lambdas: print_a prints a and print_b prints b and then launches a thread that prints B (in detached mode).
We created a shared variable ii initialized to 0. We use this a global state. We create two detached fibers.
First one keeps calling print_a till `ii < 20`. Similarly, the second one loops on print_b till `ii < 20`. Both increment ii by 1. When `ii = 20`, both fibers should be able to join.
Let’s guess the output of this program. It is most likely to be the same as if std::threads were used instead of fiber.
X is printed first? Yes. Note that `detach()` is called on each fibers so neither of their functions are called. They are put in the background.

>Control passes to the fiber manager at return 0; when it asks the fibers to join.
In fact, you can put more computations after the `std::cout << 'X';` statement and it would be computed before any fiber is called.
As soon as we try to return from the main, fiber manager is asked to join the fibers. The first fiber awakes, a is printed and the fiber yields the control to the manager.
Fiber manager then wakes up the second fiber (who was waiting in the queue) that prints b and also launched a thread in the background that prints B.
We can not be sure if B will be printed immediately after the b (it is a std::thread). print_b yields the control and goes to sleep.
The fiber manager wakes up first fiber again that calls print_a again and a is printed and so on. Note that ii is also incremented every time either of the fibers are called.
When ii hits 20, both fibers terminates and joined and the main function return 0;.

>So we have print_a called 10 times and print_b is also called 10 times. In the output, we should have 10 as, 10 bs and 10 Bs. B may not strictly follow b but b must come after the a.
Note that the location of B is not deterministic.
```c++
#include <iostream>
#include <thread>
#include <fix8/f8fiber.hpp>
using namespace FIX8;

int main()
{
   static int ii{};

   fiber([]() // print_a
   {
      do
      {
         std::cout << 'a';
         this_fiber::yield();
      }
      while (++ii < 20);
   }).detach();

   fiber([]() // print_b
   {
      do
      {
         std::cout << 'b';
         std::thread([]() { std::cout << 'B'; }).detach();
         this_fiber::yield();
      }
      while (++ii < 20);
   }).detach();

   std::cout << 'X';
   return 0;
}
```
#### Output
```bash
% ./f8fibertest7
XabababBabBabBBabababBBababBBaBB
%
% ./f8fibertest7
XababBababBabBababBabBBabBBabBa
%
% ./f8fibertest7
XabababBabBBababBabBabBBabBabaBB
%
```

<p align="center">
  <a href="https://www.fix8mt.com"><img src="https://github.com/fix8mt/f8fiber/blob/main/assets/fix8mt_Master_Logo_Green_Trans.png" width="200"></a>
</p>

# f8fiber
### A novel C++17 fiber implementation with some ideas from `boost::fiber`, header-only / x86_64 / Linux only / stackful / built-in scheduler / thread shareable

------------------------------------------------------------------------
## Introduction
This is a novel fiber implementation, with some ideas from boost::fiber.

See [wiki](https://github.com/fix8mt/f8fiber/wiki) for complete documentation.

- **x86_64 Linux only**
- single _header-only_
- auto cleanup - fiber will be removed when it goes out of scope without needing it to 'return'
- context switch implemented with inline assembly
- ctor based fiber parameters (POD)
- fibers can be moved to other threads
- `std::bind` can be omitted with args forwarded by ctor
- exception handling
- extended API, supporting resume, resume_if, resume_with, kill, kill_all, suspend, join, join_if, detach and more
- fiber printer
- helper functions including `async`, `launch_all` and `launch_all_with_params`
- supports any callable object (eg. function, class member, lambda) with optional arguments
- supports `fibers` and `this_fiber` namespaces
- built-in round-robin scheduler
- optional built-in terminal based monitor
- fast, very lightweight

## To build
```bash
git clone git@github.com:fix8mt/f8fiber.git
cd f8fiber
mkdir build
cd build
cmake ..
make -j4
```
See build options page for more details.

## Runtime Options

### Exceptions
Any exceptions caught within a fiber should be assigned to a `std::exception_ptr` using `std::current_exception`. The calling function should then rethrow using
`std::rethrow_exception`, as in the following example:

```c++
std::exception_ptr _eptr;

// in my_fiber
try
{
   .
   .
   .
}
catch (...)
{
   _eptr = std::current_exception();
}
.
.
.
// in caller
try
{
   this_fiber::yield();
   if (_eptr)
      std::rethrow_exception(std::exchange(_eptr, nullptr));
}
catch (const std::exception& e)
{
   std::cout << e.what() << '\n';
}
```
### Printer
You can print a `fiber` or print all fibers.
```c++
.
.
.
fibers::print();
.
.
.
```
Will print something like the following:
```
Thread id 0x7fb5e65ff6c0
#      fid  pfid prev  ctxsw      stack ptr    stack alloc   depth  stacksz     flags ord name
0    * 5696 NaF  9856     13 0x556bab3d9cd8 0x556bab3d7eb0     464     8192 _________  99 myfiber0
1      5392 NaF  5696     12 0x7f4d0134be28 0x7f4d0134a000     464     8192 _________  99 myfiber1
2      NaF  NaF  5392     13 0x7ffd3c31b538              0       0  8388608 m________  99 main
3      9856 NaF  NaF      13 0x556bab3e2338 0x556bab3e0420     224     8192 _f_______  99 myfiber2
```

## Example
```c++
#include <iostream>
#include <iomanip>
#include <thread>
#include <string>
#include <fix8/f8fiber.hpp>

using namespace FIX8;

class foo
{
   int _cnt{};

public:
   foo(int cnt) : _cnt(cnt) {}

   void func (bool& flags)
   {
		std::cout << "\tfunc:entry (fiber id:" << this_fiber::get_id() << ")\n";
      for (int kk{}; kk < _cnt; ++kk)
      {
         std::cout << "\tfunc:" << kk << '\n';
         this_fiber::yield();
         std::cout << "\tfunc:" << kk << " (resumed)\n";
      }
      flags = true;
		fibers::print();
      std::cout << "\tfunc:exit\n";
   }
};

int main(int argc, char *argv[])
{
   bool flags{};
   foo bar(5);
   fiber f0({.name="foo::func"}, &foo::func, &bar, std::ref(flags));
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
### Output
```bash
% ./f8fibertest0
flags=false
main:0
        func:entry (fiber id:2896)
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
0    * 8576 NaF  NaF       6 0x7f9fb3632ea8 0x7f9fb3613010     352   131072 _________  99 foo::func
1      NaF  NaF  8576      6 0x7fff7628f8a8              0       0  8388608 m________  99 main
        func:exit
main:5 (resumed)
main:6
main:6 (resumed)
flags=true
main:exit
%
```

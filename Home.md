<p align="center">
  <a href="https://www.fix8mt.com"><img src="https://github.com/fix8mt/f8fiber/blob/main/assets/fix8mt_Master_Logo_Green_Trans.png" width="200"></a>
</p>

A novel C++17 fiber implementation with some ideas from boost::fiber, header-only / x86_64 / Linux only / stackful / built-in scheduler
Introduction
This is a novel fiber implementation, with some ideas from boost::fiber.

x86_64 Linux only
single header-only
auto cleanup - fiber will be removed when it goes out of scope without needing it to 'return'
context switch implemented with inline assembly
std::bind can be omitted with args forwarded by ctor
exception safe - all exceptions can be captured by a std::exception_ptr within the fiber, and can be rethrown by the caller
fiber printer
supports any callable object
built-in scheduler
fast, very lightweight
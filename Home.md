<p align="center">
  <a href="https://www.fix8mt.com"><img src="https://github.com/fix8mt/f8fiber/blob/main/assets/fix8mt_Master_Logo_Green_Trans.png" width="200"></a>
</p>

# f8fiber
### C++17 fiber based on modified `boost::fiber`, header-only / fcontext / x86_64 / Linux only / de-boosted / stackful

------------------------------------------------------------------------
## Introduction
This is a modified and stripped down version of [boost::fiber](https://www.boost.org/doc/libs/release/libs/fiber/), with the main differences as follows:
- **x86_64 Linux only**
- single _header-only_
- auto cleanup - fiber will be removed when it goes out of scope without needing it to 'return'
- fcontext implemented with inline assembly as static methods
- `std::bind` can be omitted with args forwarded by ctor
- default stack uses `mmap`, control structure allocated on stack; heap stack available
- custom allocator support, default protected stack
- exception safe - all exceptions can be captured by a `std::exception_ptr` within the fiber, and can be rethrown by the caller
- simplified API, rvalue and lvalue `resume`
- `f8_fiber` printer
- supports any callable object with first parameter `f8_fiber&&` and returning `f8_fiber`
- no scheduler, no `boost::context`
- _de-boosted_, no boost dependencies
- fast, very lightweight

## To build

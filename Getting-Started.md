## Before you begin

Make sure to follow the instructions in the [README file](https://github.com/StrikerX3/virt86/blob/master/README.md) to build and link against the library. Once you have your project set up, follow these instructions to start using virt86.

## Concepts

virt86 exposes three major components:
- **Platform**: the entry point of a virtualization platform's functionality. You can check if the platform was initialized successfully or not, query the platform's capabilities and manage virtual machines.
- **Virtual Machine**: the top-level entity of a virtualization platform. Contains one or more virtual processor, zero or more host memory areas mapped to guest physical addresses and I/O handlers.
- **Virtual Processor**: the main component of a virtual machine that does the actual work. Virtual processors expose their state to the user, including almost all virtual registers.

Each of these components is modeled as a class: `Platform`, `VirtualMachine` and `VirtualProcessor`, respectively. The sections below describe how to use them.

## Using the library

The `virt86/virt86.hpp` header is the entry point of the library. TODO

## Getting a Platform

TODO

The `virt86/virt86.hpp` header includes all platforms available on your system, which can be accessed through their singleton instance methods:

```cpp
auto& haxmPlatform = virt86::haxm::HaxmPlatform::Instance();
auto& hvfPlatform = virt86::hvf::HvFPlatform::Instance();
auto& kvmPlatform = virt86::kvm::KvmPlatform::Instance();
auto& whpxPlatform = virt86::whpx::WhpxPlatform::Instance();
```

`Platform`s cannot be assigned to variables -- their copy and move constructors are deleted. You may, however, use a reference such as `virt86::Platform&` or `auto&`.

Additionally, the header defines a global array of functions named `virt86::PlatformFactories` which contains every platform available on your system. Invoke the factories without arguments to produce an instance of `virt86::Platform` to use in your application.

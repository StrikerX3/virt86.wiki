## Before you begin

Make sure to follow the instructions in the [README file](https://github.com/StrikerX3/virt86/blob/master/README.md) to build and link against the library. Once you have your project set up, follow these instructions to start using virt86.

## Concepts

virt86 exposes three major components:
- **Platform**: the entry point of a virtualization platform's functionality. You can check if the platform was initialized successfully or not, query the platform's capabilities and manage virtual machines.
- **Virtual Machine**: the top-level entity of a virtualization platform. Contains one or more virtual processors, zero or more host memory areas mapped to guest physical addresses and I/O handlers.
- **Virtual Processor**: the main component of a virtual machine that does the actual work. Virtual processors expose their state to the user, including almost all virtual registers.

Each of these components is modeled as a class: `Platform`, `VirtualMachine` and `VirtualProcessor`, respectively. The sections below describe how to use them.

## Using the library

The `virt86/virt86.hpp` header is the entry point of the library. Include it in your application to gain access to all of virt86's features.

All virt86 library code resides in the `virt86` namespace. Platform-specific code resides in their own namespaces under `virt86`, such as `virt86::haxm` for HAXM or `virt86::kvm` for KVM. From now on, this guide will omit the namespace when referring to types defined in it for brevity and clarity.

## Getting a `Platform`

virt86 supports four major hypervisor platforms, but not all of them are available on your system. To help with that, the `virt86/virt86.hpp` header selectively includes the available platforms and exposes a fixed-size array of factory functions named `virt86::PlatformFactories` that can be used to retrieve their instances. Alternatively, you can check for the presence of preprocessor macros `VIRT86_HAXM_AVAILABLE`, `VIRT86_HVF_AVAILABLE`, `VIRT86_KVM_AVAILABLE` or  `VIRT86_WHPX_AVAILABLE`, which are defined and set to 1 if the respective platform is present, and undefined if not.

Once you know which platform to use, you'll want to get their singleton instance. All platforms expose their instances through the static method `Instance()`:

```cpp
auto& haxmPlatform = virt86::haxm::HaxmPlatform::Instance();
auto& hvfPlatform = virt86::hvf::HvFPlatform::Instance();
auto& kvmPlatform = virt86::kvm::KvmPlatform::Instance();
auto& whpxPlatform = virt86::whpx::WhpxPlatform::Instance();
```

or you can use one of the factories:
```cpp
// Use the first available platform
// (not guaranteed to be successfully initialized!)
auto& platform = virt86::PlatformFactories[0]();
```

`Platform`s cannot be assigned to variables -- their copy and move constructors are deleted. You may, however, use a reference such as `virt86::Platform&` or `auto&`.

This is the only place you will need to know about the underlying hypervisor platform. All other usages are abstract (to the extent allowed by leaky abstractions) and will never refer to specific features of individual platforms.

Before you can use a platform, you'll need to check if it was properly initialized by checking the result of `Platform::GetInitStatus()`. It can be one of the following outcomes:
- `PlatformInitStatus::OK`: The platform was initialized successfully and is ready to be used.
- `PlatformInitStatus::Unavailable`: The platform is unavailable, possibly because the driver is not installed or stopped.
- `PlatformInitStatus::Unsupported`: The platform is unsupported on the host machine likely because the host CPU lacks certain features required by the hypervisor.
- `PlatformInitStatus::Failed`: Initialization failed for another reason, which may include issues with the driver.

For example, HAXM may be available on all platforms, but it requires [the driver](https://github.com/intel/haxm/releases) to be installed and running on the system. If virt86 cannot find the driver, `GetInitStatus()` will return `PlatformInitStatus::Unavailable`.

You might be interested in checking the platform's [feature set](https://github.com/StrikerX3/virt86/wiki/Supported-Platforms-and-Features#feature-matrix) before moving on. You can do so with the `Platform::GetFeatures()` method, which returns a struct indicating the features supported by the platform and the host's CPU.

For more information on platforms, feel free to read the `virt86/platform/platform.hpp` header file.

A `Platform` by itself is not very useful. In order to get any virtualization work done, you'll need to create virtual machines, and `Platform`s provide the method for doing that.

## Creating and using `VirtualMachine`s

Having a `Platform` in hand, it's easy to create a virtual machine. The method `Platform::CreateVM()` does just that. It takes a `VMSpecifications` which describes the specifications of the virtual machine.

Within that struct (defined in `virt86/vm/specs.hpp`) you'll find various parameters such as the set of extended VM exits to enable or a list of custom CPUID responses. Most of them depend on being supported by the platform, and may be ignored if the platform doesn't support them.

The most important parameter is the number of processors. A virtual machine cannot be created with zero processors.

The `CreateVM` method returns a populated `std::optional` if the virtual machine was succesfully created. A typical pattern for creating a virtual machine looks like this:
```cpp
VMSpecifications specs = { 0 };
specs.numProcessors = 1;
// Set other specifications here as desired
auto opt_vm = platform.CreateVM(specs);
if (!opt_vm) {
    // Virtual machine creation failed
    return;
}
auto& vm = opt_vm->get();
// vm is ready for use
```

The virtual processors will be automatically created and initialized as part of the virtual machine's initialization process. They can be retrieved with `VirtualMachine::GetVirtualProcessor(index)`, where `index` is 0-based. You'll learn more about virtual processors later in this guide. For now, lets focus on other major features provided by `VirtualMachine`s. You can read the declaration of the `VirtualMachine` in `virt86/vm/vm.hpp`.

## Managing guest physical memory

Most guests require physical memory to work with. In order to provide the virtual machine with physical memory, you'll first need to allocate a page-aligned block of memory on the host (using functions like `VirtualAlloc` or `aligned_alloc`) and then map it to an arbitrary portion of the guest's physical address area using the `VirtualMachine::MapGuestMemory` method. You'll need to specify the base physical address and the size of the guest memory area to be mapped, as well as a pointer to the page-aligned host memory block, and a set of flags for the memory range. These flags include the typical read/write/execute permissions and a special flag to enable dirty page tracking on platforms that support it. You'll learn more about this feature later in the guide.

Use `VirtualMachine::UnmapGuestMemory` to remove a portion of physical memory from the guest. Some platforms may allow you to partially unmap existing ranges, while others will only let you unmap entire regions, and there are yet other platforms that don't support unmapping at all.

You can also modify the memory protection flags of a given range. Again, this is an optional operation and for platforms that do support it, they may only allow you to modify entire ranges.

Guest physical memory can be managed at any time as long as no virtual processors are running. Attempting to manipulate physical memory while a virtual processor is running results in undefined behavior, which typically means a Blue Screen of Death or a kernel panic at best.

Always check the `Platform`'s features and the return code of these methods to be sure the operation worked.

You now have enough tools under your belt to move on and begin the real work: running virtual processors.

## Managing `VirtualProcessor`s

TODO: Write this section

- Run the CPU
- Parse result
- Read/write registers, physical and linear memory
- Define I/O callbacks (and note that they can be changed at any time)
- Query dirty pages
- Play around with hardware and software breakpoints and single stepping

## Checking the dirty page bitmap

One optional feature that can provide a boost to performance for certain applications is the ability to retrieve the dirty page bitmap of a portion of physical memory. The dirty page bitmap consists of a bitfield where each bit represents a single 4 KiB page and, when set, indicates that data in that particular page has been modified. This aids applications in locating changes in memory very quickly when they need to synchronize memory areas from system memory to devices, particularly when dealing with systems that have an Unified Memory Architecture (UMA), where the guest's physical memory is shared with devices (a common feature of modern video game consoles).

The `VirtualMachine` class contains two methods for managing the dirty page bitmap: `QueryDirtyPages` and `ClearDirtyPages`. The first is used to retrieve and clear the dirty bitmap of a given region of memory. The second clears the region without retrieving the bitmap. The bitmap array must be large enough to contain all the bits of the specified physica memory range. The `bitmapSize` parameter is given in `uint64_t` units, that is, the size of the `uint64_t` array that will contain the bitmap.

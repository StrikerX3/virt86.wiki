## Platforms supported by virt86

virt86 supports the following hypervisors and operating systems:

| | Windows | Linux | Mac OS X |
| :--- | :---: | :---: | :---: |
| Intel HAXM | ✔ | ✔ | ✔ |
| Windows Hypervisor Platform | ✔<sup>1</sup> | - | - |
| KVM | - | ✔ | - |
| Hypervisor.Framework | - | - | ✔<sup>2</sup> |

<sup>1</sup> *Windows Hypervisor Platform requires Windows 10 SDK 10.0.17134.0 or later.*  
<sup>2</sup> *Hypervisor.Framework support is under development. See issue [#1](https://github.com/StrikerX3/virt86/issues/1) and the [`hvf`](https://github.com/StrikerX3/virt86/tree/hvf) branch.*

## Virtualization platform technologies

The hypervisor platforms themselves support the following hardware-assisted virtualization technologies:

| | Intel VT-x | AMD-V |
| :--- | :---: | :---: |
| Intel HAXM | ✔ | - |
| Windows Hypervisor Platform | ✔ | ✔ |
| KVM | ✔ | ✔ |
| Hypervisor.Framework | ✔ | N/A |

## Feature matrix

These are the features exposed by each hypervisor platform:

| Feature<br>`PlatformFeatures` field | HAXM | WHPX | KVM | HvF<sup>1</sup> |
| :--- | :---: | :---: | :---: | :---: |
| Unrestricted Guest<sup>2</sup><br>`unrestrictedGuest` | ✔ | ✔ | ✔ | ? |
| Extended Page Tables (EPT)<sup>2</sup><br>`extendedPageTables` | ✔ | ✔ | ✔ | ? |
| Guest debugging<sup>a</sup><br>`guestDebugging` | ✔<br>(7.3.0) | - | ✔ | ? |
| Guest memory protection<br>`guestMemoryProtection` | ✔<br>(7.2.0) | - | ✔ | ? |
| Dirty page tracking<br>`dirtyPageTracking` | - | ✔<br>(10.0.17763.0) | ✔ | ? |
| Partial dirty bitmap querying<sup>b</sup><br>`partialDirtyBitmap` | - | ✔<br>(10.0.17763.0) | - | ? |
| Large memory allocation (> 4 GiB)<br>`largeMemoryAllocation` | ✔<br>(7.1.0) | ✔ | ✔ | ? |
| GPA range aliasing<br>`memoryAliasing` | ✔ | ✔ | ✔ | ? |
| Partial GPA range unmapping<br>`partialUnmapping` | ✔ | ✔<br>(10.0.17763.0) | - | ? |
| Extended VM exits<br>`extendedVMExits` | - | ✔<sup>3</sup><br>(10.0.17763.0) | ✔<sup>4</sup> | ? |
| Custom CPUID responses<br>`customCPUIDs` | - | ✔<br>(10.0.17134.0) | ✔<sup>5</sup> | ? |

<sup>1</sup> *virt86 does not implement an adapter for the Hypervisor.Framework yet. See issue [#1](https://github.com/StrikerX3/virt86/issues/1).*  
<sup>2</sup> *Depends on the capabilities of the host's CPU.*  
<sup>3</sup> *VM exit on CPUID instruction, MSR access and CPU exception.*  
<sup>4</sup> *VM exit on CPU exception only.*  
<sup>5</sup> *Also provides a list of supported CPUID responses and default values in `supportedCustomCPUIDs`.*

<sup>a</sup> *Single stepping, software and hardware breakpoints.*  
<sup>b</sup> *Allows querying subsets of mapped GPA ranges. If dirty page tracking is supported but partial dirty bitmap querying is not, the hypervisor will only allow querying entire mapped GPA ranges.*
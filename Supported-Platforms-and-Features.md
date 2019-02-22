## Platforms supported by virt86

virt86 supports the following hypervisors and operating systems:

| | Windows | Linux | Mac OS X |
| :--- | :---: | :---: | :---: |
| Intel HAXM | ✔ | ✔ | ✔<sup>2</sup> |
| Windows Hypervisor Platform | ✔<sup>1</sup> | - | - |
| KVM | - | ✔ | - |
| Hypervisor.Framework | - | - | ✔<sup>2</sup> |

<sup>1</sup> *Windows Hypervisor Platform requires Windows 10 SDK 10.0.17134.0 or later.*  
<sup>2</sup> *Mac OS X is currently unsupported. See issues [#1](https://github.com/StrikerX3/virt86/issues/1) and [#4](https://github.com/StrikerX3/virt86/issues/4).*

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
| Guest debugging<br>`guestDebugging` | ✔<br>(7.3.0) | - | ✔ | ? |
| Guest memory protection<br>`guestMemoryProtection` | ✔<br>(7.2.0) | ✔ | ✔ | ? |
| Dirty page tracking<br>`dirtyPageTracking` | - | ✔<br>(10.0.17763.0) | ✔ | ? |
| Partial dirty bitmap querying<br>`partialDirtyBitmap` | - | ✔<br>(10.0.17763.0) | - | ? |
| Large memory allocation (> 4 GiB)<br>`largeMemoryAllocation` | ✔<br>(7.1.0) | ✔ | ✔ | ? |
| Partial GPA range unmapping<br>`partialUnmapping` | ✔ | ✔<br>(10.0.17763.0) | - | ? |
| Extended VM exits<br>`extendedVMExits` | - | ✔<sup>3</sup><br>(10.0.17763.0) | ✔<sup>4</sup> | ? |

<sup>1</sup> *virt86 does not implement an adapter for the Hypervisor.Framework yet. See issues [#1](https://github.com/StrikerX3/virt86/issues/1) and [#4](https://github.com/StrikerX3/virt86/issues/4).*  
<sup>2</sup> *Depends on the capabilities of the host's CPU.*  
<sup>3</sup> *VM exit on CPUID instruction, MSR access and CPU exception.*  
<sup>4</sup> *VM exit on CPU exception only.*
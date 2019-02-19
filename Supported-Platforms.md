virt86 supports the following hypervisors and operating systems:

| | Windows | Linux | Mac OS X |
| :--- | :---: | :---: | :---: |
| Intel HAXM | ✔ | ✔ | ✔<sup>2</sup> |
| Windows Hypervisor Platform | ✔<sup>1</sup> | - | - |
| KVM | - | ✔ | - |
| Hypervisor.Framework | - | - | ✔<sup>2</sup> |

<sup>1</sup> *Windows Hypervisor Platform requires Windows 10 SDK 10.0.17134.0 or later.*  
<sup>2</sup> *Mac OS X is currently unsupported. See issues [#1](https://github.com/StrikerX3/virt86/issues/1) and [#4](https://github.com/StrikerX3/virt86/issues/4).*

The hypervisor platforms themselves support the following hardware-assisted virtualization technologies:

| | Intel VT-x | AMD-V |
| :--- | :---: | :---: |
| Intel HAXM | ✔ | - |
| Windows Hypervisor Platform | ✔ | ✔ |
| KVM | ✔ | ✔ |
| Hypervisor.Framework | ✔ | N/A |
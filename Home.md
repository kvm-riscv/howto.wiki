The Kernel Based Virtual Machive (KVM) is an open-source Type2 hypervisor which converts Linux kernel into a hypervisor. We typically have two main parts in the KVM hypervisor: **KVM kernel module** and **KVM user-space tool**. The **KVM kernel module** is a loadable Linux kernel module which provides CPU, memory and interrupt virtualization whereas the **KVM user-space too**l is an application which helps users create and manage Guest instances (or Virtual Machines)

Some useful links regarding the KVM hypervisor are as follows:
* [Official Website](https://www.linux-kvm.org/page/Main_Page)
* [Wikipedia](https://en.wikipedia.org/wiki/Kernel-based_Virtual_Machine)

The RISC-V port the KVM hypervisor is now available. This wiki is all about the KVM RISC-V hypervisor. Following is the list of useful KVM RISC-V tutorials:
* [KVM RISC-V 64bit on QEMU](https://github.com/kvm-riscv/howto/wiki/KVM-RISCV64-on-QEMU)


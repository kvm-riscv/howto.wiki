The Kernel Based Virtual Machive (KVM) is an open-source Type2 hypervisor which converts Linux kernel into a hypervisor. We typically have two main parts in the KVM hypervisor: **KVM kernel module** and **KVM user-space tool**. The **KVM kernel module** is a loadable Linux kernel module which provides CPU, memory and interrupt virtualization whereas the **KVM user-space too**l is an application which helps users create and manage Guest instances (or Virtual Machines)

Some useful links regarding the KVM hypervisor are as follows:
* [Official Website](https://www.linux-kvm.org/page/Main_Page)
* [Wikipedia](https://en.wikipedia.org/wiki/Kernel-based_Virtual_Machine)

This wiki is focused on the **KVM RISC-V** hypervisor (The RISC-V port the KVM hypervisor).

Important KVM RISC-V related GIT repos are:
* **KVM RISC-V:** [https://github.com/kvm-riscv/linux.git](https://github.com/kvm-riscv/linux.git)
* **KVMTOOL RISC-V:** [https://github.com/kvm-riscv/kvmtool.git](https://github.com/kvm-riscv/kvmtool.git)
* **QEMU-KVM RISC-V:** [https://github.com/kvm-riscv/qemu.git](https://github.com/kvm-riscv/qemu.git)

The **common mailing list for KVM RISC-V related projects** is kvm-riscv@lists.infradead.org. To join this mailing list, visit [http://lists.infradead.org/mailman/listinfo/kvm-riscv](http://lists.infradead.org/mailman/listinfo/kvm-riscv)

Following is the list of useful KVM RISC-V tutorials:
* [KVM RISC-V 64bit on QEMU](https://github.com/kvm-riscv/howto/wiki/KVM-RISCV64-on-QEMU)
* [KVM RISC-V 64bit on Spike](https://github.com/kvm-riscv/howto/wiki/KVM-RISCV64-on-Spike)
* [KVM RISC-V 64bit on Firesim] (https://github.com/kvm-riscv/howto/wiki/KVM-RISC-V-64bit-on-FireSim)


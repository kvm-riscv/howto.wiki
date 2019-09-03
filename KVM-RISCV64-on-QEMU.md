Currently, we can boot RISC-V 64bit SMP Guest using KVM RISC-V on QEMU. We use QEMU as our development vehicle for RISC-V hypervisor development. 

To achieve this we need following images:
1. QEMU with RISC-V Hypervisor Extension Emulation
2. OpenSBI Firmware with Hypervisor Extension Support
3. Common Host & Guest Kernel
4. KVMTOOL
5. Host RootFS with KVMTOOL and Guest Kernel

The following sub-sections provide detailed steps to build and run RISC-V KVM on QEMU.

## 1. Build QEMU with RISC-V Hypervisor Extension Emulation

```
git clone https://github.com/kvm-riscv/qemu.git
cd qemu
./configure --target-list="riscv32-softmmu riscv64-softmmu"
make
cd ..
```

## 2. Build OpenSBI Firmware with Hypervisor Extension Support

```
git clone https://github.com/riscv/opensbi.git
cd opensbi
git checkout hyp_ext_changes_v1
CROSS_COMPILE=riscv64-linux-
make PLATFORM=qemu/virt
cd ..
```

## 3. Build Common Host & Guest Linux Kernel Image

```
git clone https://github.com/kvm-riscv/linux.git
ARCH=riscv
CROSS_COMPILE=riscv64-linux-
mkdir build-riscv64
make -C linux O=`pwd`/build-riscv64 ARCH=riscv defconfig
make -C linux O=`pwd`/build-riscv64 ARCH=riscv
```

## 4. Build KVMTOOL

```
git clone https://github.com/kvm-riscv/kvmtool.git
ARCH=riscv
CROSS_COMPILE=riscv64-linux-
cd kvmtool
make lkvm-static
${CROSS_COMPILE}strip lkvm-static
cd ..
```

## 5. Build Host RootFS with KVMTOOL and Guest Linux

```
ARCH=riscv
CROSS_COMPILE=riscv64-linux-
git clone https://github.com/kvm-riscv/howto.git
wget https://busybox.net/downloads/busybox-1.27.2.tar.bz2
tar -C . -xvf ./busybox-1.27.2.tar.bz2
mv ./busybox-1.27.2 ./busybox-1.27.2-kvm-riscv64
cp -f ./howto/configs/busybox-1.27.2_defconfig busybox-1.27.2-kvm-riscv64/.config
make -C busybox-1.27.2-kvm-riscv64 oldconfig
make -C busybox-1.27.2-kvm-riscv64 install
mkdir -p busybox-1.27.2-kvm-riscv64/_install/etc/init.d
mkdir -p busybox-1.27.2-kvm-riscv64/_install/dev
mkdir -p busybox-1.27.2-kvm-riscv64/_install/proc
mkdir -p busybox-1.27.2-kvm-riscv64/_install/sys
mkdir -p busybox-1.27.2-kvm-riscv64/_install/apps
ln -sf /sbin/init busybox-1.27.2-kvm-riscv64/_install/init
cp -f ./howto/configs/busybox/fstab busybox-1.27.2-kvm-riscv64/_install/etc/fstab
cp -f ./howto/configs/busybox/rcS busybox-1.27.2-kvm-riscv64/_install/etc/init.d/rcS
cp -f ./howto/configs/busybox/motd busybox-1.27.2-kvm-riscv64/_install/etc/motd
cp -f ./kvmtool/lkvm-static busybox-1.27.2-kvm-riscv64/_install/apps
cp -f ./build-riscv64/arch/riscv/boot/Image busybox-1.27.2-kvm-riscv64/_install/apps
cd busybox-1.27.2-kvm-riscv64/_install; find ./ | cpio -o -H newc > ../../rootfs_kvm_riscv64.img; cd -
```

## 6. Run RISC-V KVM on QEMU

```
./qemu/riscv64-softmmu/qemu-system-riscv64 -monitor null -cpu rv64,x-h=true -M virt -m 512M -display none -serial mon:stdio -bios opensbi/build/platform/qemu/virt/firmware/fw_jump.bin -kernel ./build-riscv64/arch/riscv/boot/Image -initrd ./rootfs_kvm_riscv64.img -append "root=/dev/ram rw console=ttyS0 earlycon=sbi"
```



# Homework-03 : The Linux Kernel

## Build Environment & Hardware
- **Hardware:** No physical Raspberry Pi 4 on hand; built the Pi 4 kernel (`bcm2711_defconfig`) and booted it on `qemu-system-aarch64 -M virt` per the assignment's QEMU instructions.
- **Kernel Tree:** Raspberry Pi downstream/vendor Linux tree (`raspberrypi/linux`) — chosen over mainline because Pi 4 support (VideoCore GPU firmware interfaces, BCM2711 peripherals, DTBs/overlays) lives in the downstream tree.
- **Branch & Commit:** `rpi-6.18.y` -- `0ee8ea687` (`configs: Enable the OSA Electronics DACBerry ONE driver`)
- **Config:** `bcm2711_defconfig` with `CONFIG_LOCALVERSION` set to preserve `-v8` and append `-samiul` (`uname -a`: `6.18.70-v8-samiul+`).
- **Cross-compile:** `ARCH=arm64`, `CROSS_COMPILE=aarch64-linux-` (Bootlin toolchain `stable-2024.05-1`, GCC `13.3.0`, GNU ld `2.41`).
- **Artifacts produced:** `arch/arm64/boot/Image`, `arch/arm64/boot/dts/broadcom/bcm2711-rpi-4-b.dtb`, and `arch/arm64/boot/dts/overlays/disable-bt.dtbo`.

## Evidence Summary
- **`sha256sum Image`:** `46362dab7aecc92c1f27210669db90896ec29d2319ce51fcde557cdca75b5091  Image`
- **`uname -a`:** `Linux (none) 6.18.70-v8-samiul+ #1 SMP PREEMPT Sat Dec 26 08:47:42 UTC 2026 aarch64 GNU/Linux`
- **`cat /proc/version`:** `Linux version 6.18.70-v8-samiul+ (samiul@yocto) (aarch64-linux-gcc.br_real (Buildroot 2021.11-12449-g1bef613319) 13.3.0, GNU ld (GNU Binutils) 2.41) #1 SMP PREEMPT Sat Dec 26 08:47:42 UTC 2026`
- **`cat /proc/cmdline`:** `console=ttyAMA0 rdinit=/init`
- **Full boot log:** See [`boot.log`](./boot.log).

## QEMU `virt` Minimal Rootfs & Boot Command
Built a standalone RAM-based `initramfs.cpio.gz` in `03-kernel/Output/`:
1. Downloaded `busybox-static_1.37.0-7ubuntu1_arm64.deb` (909.9 KB) from Ubuntu archives and extracted `rootfs/bin/busybox` (verified statically linked `ELF 64-bit LSB executable, ARM aarch64`).
```bash
    mkdir -p rootfs/bin
    cp deb-extract/usr/bin/busybox rootfs/bin/busybox
    chmod +x rootfs/bin/busybox
    file rootfs/bin/busybox
```
2. Created `rootfs/{bin,sbin,etc,proc,sys,dev,tmp,root}`, symlinked core applets into `bin/` and `poweroff`, `reboot`, `halt` into `sbin/`.
```bash
mkdir -p bin sbin etc proc sys dev tmp root

for cmd in sh mount umount mkdir ls cat echo ps dmesg clear sleep cp mv rm; do
  ln -sf busybox "bin/$cmd"
done

for cmd in poweroff reboot halt; do
  ln -sf ../bin/busybox "sbin/$cmd"
done
```
3. Added minimal `etc/passwd`, `etc/group`, and an executable `/init` mounting `proc`, `sysfs`, `devtmpfs`, and `tmpfs` before `exec /bin/sh`.
```bash
cat <<'EOF' > etc/passwd
root:x:0:0:root:/root:/bin/sh
EOF

cat <<'EOF' > etc/group
root:x:0:
EOF

cat <<'EOF' > init
#!/bin/sh
mount -t proc none /proc
mount -t sysfs none /sys
mount -t devtmpfs none /dev
mount -t tmpfs none /tmp
exec /bin/sh
EOF
chmod +x init
```
4. Packed with:
   ```bash
   (cd rootfs && find . -print0 | cpio --null -ov --format=newc | gzip -9 > ../initramfs.cpio.gz)

    Booted directly on QEMU virt:
    Bash

    qemu-system-aarch64 \
    -M virt \
    -cpu cortex-a72 \
    -m 1G \
    -nographic \
    -kernel ~/yocto-prj/linux/arch/arm64/boot/Image \
    -initrd initramfs.cpio.gz \
    -append "console=ttyAMA0 rdinit=/init"
```
Pi 4 Deployment Layout (rpi4-boot/)

For real hardware (FAT32 boot partition + ext4 rootfs on /dev/mmcblk0p2), the required files come from:

    raspberrypi/firmware (boot/): start4.elf, fixup4.dat (shallow sparse clone)

    U-Boot (rpi_arm64_defconfig): u-boot.bin, tools/mkimage (boot.txt → boot.scr)

    Linux kernel (bcm2711_defconfig): Image, bcm2711-rpi-4-b.dtb, overlays/disable-bt.dtbo

    Manual: config.txt (arm_64bit=1, kernel=u-boot.bin, enable_uart=1, dtoverlay=disable-bt)

```

### Problems & Fixes

- Direct QEMU kernel boot without a root filesystem panicked because no rootfs or init was available.
```
Fix: Built a minimal BusyBox initramfs.cpio.gz with an executable /init script and booted with -initrd initramfs.cpio.gz and rdinit=/init.
```
---

### Stretch Goal (Hardware-Only Reasoning)

QEMU does not emulate UART baud timing, so 9600 and 115200 boot at the same time. On real hardware, the synchronous serial console blocks while shifting out every character: at 10 bits/byte (8N1), 115200 baud outputs ~11,520 chars/s whereas 9600 baud outputs ~960 chars/s (~12× slower for console output). In production, it can be keept logged without stalling boot by adding quiet / lowering loglevel, buffering logs in memory (dmesg/journald), or keeping the debug UART off outside service mode.
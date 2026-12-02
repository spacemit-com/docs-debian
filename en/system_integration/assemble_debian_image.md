---
sidebar_position: 2
---

# Create a Debian 13 UEFI image

Start with your board's released system package to preinstall applications or site configuration while keeping the partition layout and boot files. To install a prebuilt image, see [Download and flash a Debian image](../image.md).

## Boot chain

The board's Unified Extensible Firmware Interface (UEFI) firmware starts the GRand Unified Bootloader (GRUB) from the EFI System Partition (ESP). GRUB loads the stubble boot file and the initial RAM filesystem (initramfs) separately. The stubble file contains the Linux kernel and its matching device trees. Stubble selects the device tree for the board and starts the kernel.

```text
Board UEFI firmware → GRUB on the ESP → stubble boot file → Linux → root filesystem
```

When replacing the kernel, update the boot file, kernel modules, and initramfs together. The K1 initramfs also needs the ESOS small-core firmware.

## 1. Extract and customize the root filesystem

On a Linux workstation, get your board's system package from the [image download page](../image.md). Leave enough disk space for the extracted files and the new archive. Set `SYSTEM_ARCHIVE` to the full path of the downloaded package and run the steps in the same terminal. The extraction records the original member order.

```bash
SYSTEM_ARCHIVE=/path/to/debian-system.tar.gz
test -r "$SYSTEM_ARCHIVE" || exit 1
WORK_DIR=$(mktemp -d "$HOME/debian-board-image.XXXXXX") || exit 1
cd "$WORK_DIR" || exit 1
mkdir system root || exit 1
tar -xzvf "$SYSTEM_ARCHIVE" -C system > members.txt || exit 1
```

`rootfs.ext4` is the system's root volume. Mount the working copy to add your applications and configuration. This example adds a line to the terminal login message. Unmount the volume when you finish.

```bash
cd "$WORK_DIR" || exit 1
sudo mount -o loop system/rootfs.ext4 root || exit 1
sudo install -d -m 0755 root/etc/issue.d || exit 1
printf '%s\n' 'Custom Debian 13' | sudo tee root/etc/issue.d/site.issue
sudo umount root || exit 1
```

For application and configuration changes, retain `esp.vfat`, the separate `bootfs.ext4` if present, the partition table, and the flashing configuration. For a full replacement, start with the [root filesystem guide](build_debian_image.md) and prepare your board's kernel boot file, matching modules, and initramfs. Carry over the original volume size, filesystem identifier, and mount configuration. If the package uses a separate `/boot` partition, put the new boot files there.

## 2. Repack the system package

The flasher reads the package's checksum lists. If you changed only the root volume, replace its entry in both lists.

```bash
cd "$WORK_DIR/system" || exit 1
sed -i -E '/  (\.\/)?rootfs\.ext4$/d' SHA256SUMS md5sums.txt || exit 1
sha256sum rootfs.ext4 >> SHA256SUMS || exit 1
md5sum rootfs.ext4 >> md5sums.txt || exit 1
```

Create the compressed archive in the original member order. Use regular tar entries so the flasher can extract every member.

```bash
tar --no-recursion --verbatim-files-from -C "$WORK_DIR/system" \
  -czf "$WORK_DIR/custom-system.tar.gz" -T "$WORK_DIR/members.txt"
```

## 3. Flash and boot

Follow the [flashing instructions](../image.md#flash) to write `custom-system.tar.gz` to a spare system drive. Use the matching firmware package if you also need to flash the firmware. When the serial console reaches the login prompt, run `findmnt /` to confirm you booted from the new drive. Then check the application or configuration you added.

## Troubleshooting and recovery

| Symptom | What to do |
| --- | --- |
| K1 enters the UEFI Shell | Follow the [warm-reset instructions](../release_notes/v1.0.md#k1-enters-the-firmware-shell-after-flashing-or-a-hardware-reset). |
| The firmware sees the drive but lists no bootable partition | In the UEFI Shell, run `map -v` for drive and partition mappings and `bcfg boot dump -v` for boot entries. |
| The kernel cannot mount the root filesystem | At the initramfs prompt, run `cat /proc/cmdline` and `blkid`. Compare `root=` with the partitions that Linux detects. |
| The board boots the old system | Run `findmnt /` and `lsblk` to identify the running root. Select the new drive from the firmware boot menu. |

To roll back, select the original system drive in the firmware boot menu. If the board stopped booting after a firmware change, follow its instructions for entering flashing mode and restore the firmware package previously used on that board.

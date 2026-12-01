---
sidebar_position: 1
---

# Build a Debian 13 root filesystem

Use a Debian 13 (trixie) `riscv64` container to select packages and create a `rootfs.tar` for [image assembly](assemble_debian_image.md). Run the container natively on a RISC-V host or use QEMU user-mode emulation on another Linux host.

## 1. Start the build container

Install Docker on the host. On an x86-64 or Arm64 Debian 13 host, first install `qemu-user` and `qemu-user-binfmt`. On another distribution, follow its instructions for enabling RISC-V user-mode emulation.

Create a working directory on a dedicated build host or virtual machine. It is mounted at `/work`, so the output remains on the host after the container exits. This example runs a privileged container as root to use `chroot` and temporary mounts during the build.

```bash
mkdir -p debian13-work
cd debian13-work
docker run --rm -it --platform linux/riscv64 --privileged \
  --mount "type=bind,source=$PWD,target=/work" \
  --workdir /work debian:13-slim bash
```

Run `dpkg --print-architecture` in the container. It should print `riscv64`. If the container fails to start with `exec format error`, check the host's QEMU `binfmt_misc` registration.

## 2. Install the Debian base packages

Install the build tools inside the container. Run the build commands in order in the same container shell.

```bash
apt-get update
apt-get install -y mmdebstrap debian-archive-keyring ca-certificates
```

`mmdebstrap` installs a minimal system from the Debian archive and configures the Debian updates and security repositories. Choose a fresh output directory and add any packages you want to preinstall to the comma-separated `--include` list.

```bash
ROOT=/work/debian-rootfs
mmdebstrap --mode=root --architectures=riscv64 --variant=minbase \
  --include=ca-certificates,initramfs-tools,iproute2,systemd-sysv \
  trixie "$ROOT" \
  'deb https://deb.debian.org/debian trixie main' \
  'deb https://deb.debian.org/debian trixie-updates main' \
  'deb https://deb.debian.org/debian-security trixie-security main'
```

### Configure the archive on an existing Debian system (optional)

To add packages to the root filesystem for a board image, put the key and archive configuration below under `$ROOT`. On a device already running Debian 13 `riscv64`, work as root there and omit the `$ROOT` prefix from each path. Keep the Debian sources enabled.

Download the archive key into the working directory using the [instructions on the image page](../image.md#verify-downloads). For an image build, copy the key into the target root filesystem from inside the container.

```bash
install -D -m 0644 spacemit-rva22.gpg "$ROOT/usr/share/keyrings/spacemit-archive.gpg"
```

Use the following configuration in `$ROOT/etc/apt/sources.list.d/spacemit.sources`.

```deb822
Types: deb
URIs: https://archive.spacemit.com/debian
Suites: trixie-rva22-stable
Components: main non-free-firmware
Architectures: riscv64
Signed-By: /usr/share/keyrings/spacemit-archive.gpg
```

On a running device, run `apt-get update`. To install a kernel in the root filesystem you are building, run the following commands in the container. This example selects the K3 kernel. Use `linux-image-k1` for K1.

```bash
chroot "$ROOT" apt-get --error-on=any update
chroot "$ROOT" apt-get install linux-image-k3-uefi
```

## 3. Export the root filesystem

Reset the machine ID so each installed device generates its own on first boot. Save a list of the package versions included in this build.

```bash
OUT=/work/debian-base
mkdir -p "$OUT"
rm -f "$ROOT/etc/machine-id" "$ROOT/var/lib/dbus/machine-id"
touch "$ROOT/etc/machine-id"
chroot "$ROOT" dpkg-query -W -f='${binary:Package}\t${Version}\n' > "$OUT/packages.tsv"
tar --numeric-owner -C "$ROOT" -cf "$OUT/rootfs.tar" .
```

On the host, find `rootfs.tar` and `packages.tsv` in `debian13-work/debian-base/`. To make an archive for flashing, continue with [board image assembly](assemble_debian_image.md).

## Using 256-bit vectors by default

Debian 13's QEMU can build the base system. If a program in the emulated container requires a default vector length of 256 bits, install the SpacemiT build on a dedicated x86-64 Ubuntu host. The installer updates the host's `binfmt_misc` registration.

```bash
curl -fLO https://archive.spacemit.com/qemu/install_qemu_user_riscv64.sh
bash install_qemu_user_riscv64.sh
```

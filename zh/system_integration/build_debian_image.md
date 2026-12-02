---
sidebar_position: 1
---

# Debian 13 根文件系统制作

在 Debian 13（trixie）`riscv64` 容器中选装软件包，生成可供[镜像组装](assemble_debian_image.md)使用的 `rootfs.tar`。可在 RISC-V 主机原生运行容器，也可在其他架构的 Linux 主机上通过 QEMU 用户态仿真运行。

## 1. 启动构建容器

主机需要 Docker。若使用 x86-64 或 Arm64 Debian 13 主机，先安装 `qemu-user` 和 `qemu-user-binfmt`。其他发行版按其说明启用 RISC-V 用户态仿真。

在专用构建主机或虚拟机中创建工作目录。它挂载到容器的 `/work`，容器退出后仍可在主机上取出产物。构建会使用 `chroot` 和临时挂载，因此示例以 root 启动特权容器。

```bash
mkdir -p debian13-work
cd debian13-work
docker run --rm -it --platform linux/riscv64 --privileged \
  --mount "type=bind,source=$PWD,target=/work" \
  --workdir /work debian:13-slim bash
```

进入容器后，运行 `dpkg --print-architecture`。输出应为 `riscv64`。若启动容器时报 `exec format error`，回到主机检查 QEMU 的 `binfmt_misc` 注册。

## 2. 安装 Debian 基础包

在容器中安装制作工具，本页的构建命令都在同一个容器终端依次执行。

```bash
apt-get update
apt-get install -y mmdebstrap debian-archive-keyring ca-certificates
```

`mmdebstrap` 从 Debian 官方源安装最小系统，同时配置常规更新和安全更新。用一个尚不存在的目录作为输出，在 `--include` 的逗号分隔列表中加入需要预装的软件包。

```bash
ROOT=/work/debian-rootfs
mmdebstrap --mode=root --architectures=riscv64 --variant=minbase \
  --include=ca-certificates,initramfs-tools,iproute2,systemd-sysv \
  trixie "$ROOT" \
  'deb https://deb.debian.org/debian trixie main' \
  'deb https://deb.debian.org/debian trixie-updates main' \
  'deb https://deb.debian.org/debian-security trixie-security main'
```

### 给现有 Debian 系统配置适配源（按需）

为板卡镜像选装适配包时，把本节的公钥和软件源文件写入 `$ROOT`。若设备已经运行 Debian 13 `riscv64`，在设备上以管理员身份操作，使用去掉 `$ROOT` 的系统路径。保留 Debian 官方源。

按[镜像页的公钥说明](../image.md#校验下载)下载归档公钥并保存到工作目录。构建镜像时，在容器中把公钥复制到目标根文件系统。

```bash
install -D -m 0644 spacemit-rva22.gpg "$ROOT/usr/share/keyrings/spacemit-archive.gpg"
```

在 `$ROOT/etc/apt/sources.list.d/spacemit.sources` 中加入以下配置。

```deb822
Types: deb
URIs: https://archive.spacemit.com/debian
Suites: trixie-rva22-stable
Components: main non-free-firmware
Architectures: riscv64
Signed-By: /usr/share/keyrings/spacemit-archive.gpg
```

在设备上运行 `apt-get update`。要给构建中的根文件系统安装内核，则在容器内运行以下命令。示例选 K3 内核。K1 使用 `linux-image-k1`。

```bash
chroot "$ROOT" apt-get --error-on=any update
chroot "$ROOT" apt-get install linux-image-k3-uefi
```

## 3. 导出根文件系统

清除制作过程中生成的机器标识，让安装后的设备在首次启动时生成自己的标识。软件包清单记录本次实际安装的版本。

```bash
OUT=/work/debian-base
mkdir -p "$OUT"
rm -f "$ROOT/etc/machine-id" "$ROOT/var/lib/dbus/machine-id"
touch "$ROOT/etc/machine-id"
chroot "$ROOT" dpkg-query -W -f='${binary:Package}\t${Version}\n' > "$OUT/packages.tsv"
tar --numeric-owner -C "$ROOT" -cf "$OUT/rootfs.tar" .
```

回到主机，从 `debian13-work/debian-base/` 取得 `rootfs.tar` 和 `packages.tsv`。需要制作刷机包时，继续[组装板卡镜像](assemble_debian_image.md)。

## 需要默认使用 256 位向量时

制作基础系统可使用 Debian 13 自带的 QEMU。若要在仿真的容器中运行要求默认向量长度为 256 位的程序，可在专用 x86-64 Ubuntu 主机上安装 SpacemiT 版本。该安装程序会更新主机的 `binfmt_misc` 注册。

```bash
curl -fLO https://archive.spacemit.com/qemu/install_qemu_user_riscv64.sh
bash install_qemu_user_riscv64.sh
```

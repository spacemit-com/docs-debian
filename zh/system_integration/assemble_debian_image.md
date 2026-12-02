---
sidebar_position: 2
---

# Debian 13 UEFI 镜像制作

从同一板型的发布系统包开始，可以在保留分区布局和启动文件的情况下预装应用或加入站点配置。要安装成品，请看[镜像下载与刷写](../image.md)。

## 启动链路

板卡的统一可扩展固件接口（Unified Extensible Firmware Interface，UEFI）固件从 EFI 系统分区（EFI System Partition，ESP）启动 GRUB（GRand Unified Bootloader，启动加载器）。GRUB 加载用 stubble 封装的内核启动文件，并单独加载初始内存文件系统。这个启动文件包含 Linux 内核和同版设备树。stubble 为当前板型选用设备树，再把控制权交给内核。

```text
板上 UEFI 固件 → ESP 中的 GRUB → stubble 内核启动文件 → Linux → 根文件系统
```

更换内核时，将内核启动文件、对应的模块和初始内存文件系统一起更新。K1 的初始内存文件系统还需要保留小核固件 ESOS。

## 一、解包并修改根文件系统

在 Linux 工作站上，从[镜像下载页](../image.md)取得目标板型的系统包。预留解包和存放新归档的空间。把 `SYSTEM_ARCHIVE` 改成下载的系统包绝对路径。以下步骤在同一终端执行，解包时会保存原包的成员顺序。

```bash
SYSTEM_ARCHIVE=/path/to/debian-system.tar.gz
test -r "$SYSTEM_ARCHIVE" || exit 1
WORK_DIR=$(mktemp -d "$HOME/debian-board-image.XXXXXX") || exit 1
cd "$WORK_DIR" || exit 1
mkdir system root || exit 1
tar -xzvf "$SYSTEM_ARCHIVE" -C system > members.txt || exit 1
```

`rootfs.ext4` 是系统根卷。挂载成功后即可写入自己的应用和配置。下面以添加一行终端登录提示为例。修改完成后先卸载，再打包。

```bash
cd "$WORK_DIR" || exit 1
sudo mount -o loop system/rootfs.ext4 root || exit 1
sudo install -d -m 0755 root/etc/issue.d || exit 1
printf '%s\n' 'Custom Debian 13' | sudo tee root/etc/issue.d/site.issue
sudo umount root || exit 1
```

如果只改应用或配置，保留系统包里的 `esp.vfat`、独立 `bootfs.ext4`（如有）、分区表和刷写配置。整卷替换时，从[根文件系统制作指南](build_debian_image.md)开始，配齐本板的内核启动文件、同版模块和初始内存文件系统。沿用原根卷的容量、文件系统标识及挂载配置。如果原包使用独立 `/boot` 分区，把新启动文件放在该分区。

## 二、重新打包

刷机工具读取系统包内的文件摘要。只改根卷时，在原清单中更新 `rootfs.ext4` 对应的两行，其余条目可沿用。

```bash
cd "$WORK_DIR/system" || exit 1
sed -i -E '/  (\.\/)?rootfs\.ext4$/d' SHA256SUMS md5sums.txt || exit 1
sha256sum rootfs.ext4 >> SHA256SUMS || exit 1
md5sum rootfs.ext4 >> md5sums.txt || exit 1
```

按原顺序生成新归档。使用普通压缩打包，避免刷机工具跳过以稀疏格式存储的成员。

```bash
tar --no-recursion --verbatim-files-from -C "$WORK_DIR/system" \
  -czf "$WORK_DIR/custom-system.tar.gz" -T "$WORK_DIR/members.txt"
```

## 三、刷写并启动

按[镜像刷写说明](../image.md#刷机)将 `custom-system.tar.gz` 写到备用系统盘。如需同时刷入固件，请使用配套固件包。在串口看到登录提示后，运行 `findmnt /` 确认根卷来自新系统盘，再检查新增应用或配置。

## 启动排查与恢复

| 现象 | 处理方法 |
| --- | --- |
| K1 进入 UEFI Shell | 按[首启恢复步骤](../release_notes/v1.0.md#k1-刷写后或硬复位后进入固件-shell)执行暖复位。 |
| 固件识别整盘，启动菜单没有对应分区 | 在 UEFI Shell 用 `map -v` 查看盘和分区映射，用 `bcfg boot dump -v` 查看启动项。 |
| 内核找不到根卷 | 在初始内存文件系统的命令行运行 `cat /proc/cmdline` 和 `blkid`，比较 `root=` 指定的根卷与系统实际识别的分区。 |
| 能登录，但进了旧系统 | 用 `findmnt /` 和 `lsblk` 查当前根卷，再从固件启动菜单选新系统盘。 |

需要回退时，从固件启动菜单选回原系统盘。如果刚更新过固件且启动失败，按板卡说明进入刷机模式，刷回该板原先使用的固件包。

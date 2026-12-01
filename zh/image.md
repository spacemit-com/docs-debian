---
sidebar_position: 2
---

# Debian 镜像

从 Debian 13 v1.0 起，系统和启动固件分成两个 `.tar.gz` 刷机包。**OS** 包写入系统盘，**Firmware** 包用于刷写板载启动固件。板上已有兼容固件时，重装系统只需要刷 OS 包。

## 下载

在资源中心按板型和版本下载对应的 OS 或 Firmware 包。

| 板型 | 资源中心 |
| --- | --- |
| K1 MUSE Pi Pro | [K1 下载](https://spacemit.com/community/resources-download/Images%20Collects/K1/Debian) |
| K3 Pico-ITX、K3 CoM260 IFX | [K3 下载](https://spacemit.com/community/resources-download/Images%20Collects/K3/Debian) |

## 刷机

1. 按板卡说明进入刷机模式。首次安装或需要整包更新、恢复启动固件时，用 Titan Flasher 先刷对应的 Firmware 包。旧版在 Linux 系统里用 `dd` 直接写启动闪存的方式已移除。
2. 安装系统时，用 Titan Flasher 将 OS 包写入选定的系统盘。如果上一步结束后板卡退出了刷机模式，请重新进入。

制作自定义固件时，解压对应板型的 Firmware 包。按 `partition_nor.json` 中的 `image` 字段找到要替换的文件，例如 `edk2.itb`。新文件须适配该板型并放得进原分区。保留文件名和分区布局，更新 `md5sums.txt` 和 `SHA256SUMS` 中对应的条目，再在刷机模式下用 Titan Flasher 刷写。 [Titan Flasher 使用手册](https://www.spacemit.com/community/document/info?lang=zh&nodepath=tools/user_guide/flasher_user_guide.md)

## 在系统中更新固件

后续为板型和组件提供签名更新时，可在运行中的 Debian 用 fwupd 安装。运行 `fwupdmgr refresh` 刷新更新列表，再用 `fwupdmgr get-updates` 查看适用更新。用 `fwupdmgr update <设备标识>` 安装所选更新，按提示重启。 [fwupdmgr 命令说明](https://fwupd.github.io/libfwupdplugin/fwupdmgr.html)

## 校验下载

从对应的 v1.0 归档下载 `SHA256SUMS` 和 `SHA256SUMS.sig`，与刷机包放在同一目录。在 Linux 主机用 `gpgv` 验证清单签名，再检查已下载文件。 [K1 版本归档](https://archive.spacemit.com/image/k1/version/debian/v1.0/) · [K3 版本归档](https://archive.spacemit.com/image/k3/version/debian/v1.0/)

把[归档公钥](https://archive.spacemit.com/debian/spacemit-rva22.gpg)也放到同一目录。运行 `sha256sum spacemit-rva22.gpg`，确认公钥的 SHA-256（Secure Hash Algorithm 256，256 位安全哈希算法）摘要为 `2dc5158e12da241b8ce387ef410cbda3cc577149b3d114d4b3234952840e3543`，再执行以下命令。

```bash
gpgv --keyring "$PWD/spacemit-rva22.gpg" SHA256SUMS.sig SHA256SUMS &&
  sha256sum -c --ignore-missing SHA256SUMS
```

准备刷写的每个包都应在输出中显示 `OK`。

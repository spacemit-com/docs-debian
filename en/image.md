---
sidebar_position: 2
---

# Debian Images

Starting with Debian 13 v1.0, the system image and boot firmware ship as separate `.tar.gz` archives. The **OS** archive writes to the system drive. The **Firmware** archive programs the onboard boot firmware. If compatible boot firmware is already installed, use just the OS archive to reinstall Debian.

## Download

Select your board and release in the Download Center, then download the OS or Firmware archive you need.

| Board | Download Center |
| --- | --- |
| K1 MUSE Pi Pro | [K1 downloads](https://spacemit.com/community/resources-download/Images%20Collects/K1/Debian) |
| K3 Pico-ITX, K3 CoM260 IFX | [K3 downloads](https://spacemit.com/community/resources-download/Images%20Collects/K3/Debian) |

## Flash

1. Follow your board's instructions to enter flashing mode. For a first installation, a full firmware update, or firmware recovery, use Titan Flasher to write the matching Firmware archive first. The previous method of writing directly to boot flash with `dd` from Linux has been removed.
2. To install Debian, use Titan Flasher to write the OS archive to the selected system drive. Re-enter flashing mode if the board left it after the previous step.

For custom firmware, extract the Firmware archive for your board. The `image` fields in `partition_nor.json` identify the files you can replace, such as `edk2.itb`. Make sure each replacement matches your board and fits its partition. Keep the filenames and partition layout, update the corresponding entries in `md5sums.txt` and `SHA256SUMS`, and flash the package with Titan Flasher. [Titan Flasher user guide](https://www.spacemit.com/community/document/info?lang=en&nodepath=tools/user_guide/flasher_user_guide.md)

## Update firmware from Debian

When a signed update is available for your board and component, install it from Debian using fwupd. Run `fwupdmgr refresh` to refresh the update list, then run `fwupdmgr get-updates` to see applicable updates. Run `fwupdmgr update <device-id>` to install the selected update and reboot when prompted. [fwupdmgr manual](https://fwupd.github.io/libfwupdplugin/fwupdmgr.html)

## Verify downloads

Download `SHA256SUMS` and `SHA256SUMS.sig` from the matching v1.0 archive and put them beside the files you downloaded. On a Linux host, use `gpgv` to verify the signed checksum list, then check the downloaded files. [K1 release archive](https://archive.spacemit.com/image/k1/version/debian/v1.0/) · [K3 release archive](https://archive.spacemit.com/image/k3/version/debian/v1.0/)

Save the [archive public key](https://archive.spacemit.com/debian/spacemit-rva22.gpg) in the same directory. Run `sha256sum spacemit-rva22.gpg` and confirm that the SHA-256 (Secure Hash Algorithm 256) digest is `2dc5158e12da241b8ce387ef410cbda3cc577149b3d114d4b3234952840e3543`, then run these commands.

```bash
gpgv --keyring "$PWD/spacemit-rva22.gpg" SHA256SUMS.sig SHA256SUMS &&
  sha256sum -c --ignore-missing SHA256SUMS
```

Each file you intend to flash should show `OK`.

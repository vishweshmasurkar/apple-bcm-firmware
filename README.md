# apple-bcm-firmware

Arch Linux PKGBUILD that packages Broadcom Wi-Fi and Bluetooth firmware
extracted from macOS, for Linux on Apple T2 and M1 Macs.

> **Note:** The firmware is proprietary Apple/Broadcom material. The PKGBUILD
> declares `license=('LicenseRef-custom')`, so check redistribution terms before sharing
> built packages.

## What it does

1. Downloads the Wi-Fi and Bluetooth firmware archives (see [Sources](#sources)).
2. Converts each one with the Asahi firmware tools
   (`asahi_firmware.wifi` and `asahi_firmware.bluetooth`).
3. Installs the results under `/usr/lib/firmware`.

The package replaces `apple-bcm-wifi-firmware`.

## Installation

From a release package:

```sh
sudo pacman -U apple-bcm-firmware-*.pkg.tar.*
```

Or build it yourself on Arch Linux:

```sh
git clone https://github.com/NoaHimesaka1873/apple-bcm-firmware.git
cd apple-bcm-firmware
makepkg -si
```

Build requirements: `python3`, `tar`, `git` (for the git source) and
`base-devel`.

## Sources

| Item | Location |
|---|---|
| Wi-Fi firmware | `https://mirror.funami.tech/arch-mact2/firmware/wifi.tar.gz` |
| Bluetooth firmware | `https://mirror.funami.tech/arch-mact2/firmware/bluetooth.tar.gz` |
| Conversion tools | [asahi-installer fork](https://github.com/NoaHimesaka1873/asahi-installer) |

All three sources currently use `sha256sums=('SKIP')`, so downloads are not
verified. Review the mirror and fork before trusting the output.

## Compatibility

Intended for Apple T2 and M1 Macs. The firmware comes from macOS
**<version>** (the PKGBUILD description says Big Sur). Whether a given Mac
works depends on its Broadcom chip, kernel and distribution setup.

## Other distributions

The package is Arch-specific, but the extracted tree
(`usr/lib/firmware/brcm/`) can be copied to `/lib/firmware/brcm/` on other
distributions. File names may need adjusting to match what your kernel
requests (check `dmesg | grep brcmfmac`).

## License

No license is declared (`license=('LicenseRef-custom')`). The firmware is subject to
Apple and Broadcom terms.

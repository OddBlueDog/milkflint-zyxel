# MilkFlint for the Zyxel EX5601-T0 / T-56

This repository hosts [experimental MilkFlint builds](https://github.com/OddBlueDog/milkflint-zyxel/releases)
for the Zyxel EX5601-T0, EX5601-T1 and T-56.

For [licence information](https://github.com/OddBlueDog/openwrt#licence),
source code, documentation and Flint 2 downloads, visit the
**[main MilkFlint repository](https://github.com/OddBlueDog/openwrt)**.

> [!CAUTION]
> **Flashing this image could brick your router.** We don't have an EX5601
> to test it on. It may fail to boot, or the network ports or Wi-Fi may
> fail to work. Only proceed if you have a serial console and know how to
> follow [OpenWrt's recovery steps](https://openwrt.org/toh/zyxel/t-56#debricking).
> There's no warranty and no guarantee that you can recover the router.
> Try one router first.

## Which image

[MilkFlint 1.0.0b13 for Zyxel](https://github.com/OddBlueDog/milkflint-zyxel/releases/tag/milkflint-1.0.0b13)
uses OpenWrt 25.12.7 with Linux 6.12.124. See the
[main project's release notes](https://github.com/OddBlueDog/openwrt/releases/tag/milkflint-1.0.0b13)
for what's changed. **Never flash a Flint 2 image on a Zyxel.**

On the router, run `cat /tmp/sysinfo/board_name` in OpenWrt to check the
flash layout.

| `board_name` | Which file to use |
|---|---|
| `zyxel,ex5601-t0-ubootmod` (OpenWrt's U-Boot) | The Zyxel `…-ubootmod-squashfs-sysupgrade.itb` from the release above |
| `zyxel,ex5601-t0-stock` (Zyxel's bootloader) | **No compatible image. Do not flash MilkFlint.** |

> [!CAUTION]
> **MilkFlint has outgrown the stock layout's 64 MB partition.** Even a
> build you make yourself could pass the size check, erase the old system
> and then run out of room, leaving the router unable to start.

## Installing

1. Install OpenWrt on the router first, following
   [OpenWrt's device page](https://openwrt.org/toh/zyxel/t-56#installation)
   (listed under T-56) and the
   [EX5601-T0 forum thread](https://forum.openwrt.org/t/adding-openwrt-support-for-zyxel-ex5601-t0/155914).
   Confirm you can recover the router and that it uses OpenWrt's U-Boot
   layout. Changing the layout replaces the bootloader. Use OpenWrt's own
   files and instructions for that step.
2. Under [Zyxel release assets](https://github.com/OddBlueDog/milkflint-zyxel/releases/tag/milkflint-1.0.0b13),
   download the `.itb` image and its `.sha256` file. Ignore GitHub's
   automatic “Source code” archives. In the download folder, run the
   following command and check that it reports `OK` before continuing.

   ```sh
   sha256sum -c milkflint-1.0.0b13-r33553-be3d18fc70-mediatek-filogic-zyxel_ex5601-t0-ubootmod-squashfs-sysupgrade.itb.sha256
   ```

3. Flash the image **without keeping settings**. In LuCI, go to
   System → Backup / Flash Firmware → Flash image and untick "Keep settings".
   From a shell, use `sysupgrade -n` with the path to the downloaded `.itb`.
4. Plug a cable into a LAN port (`lan1` to `lan4`) and open
   <http://192.168.1.1>. Leave the password empty for the first sign-in and
   set one under System → Admin Password. Wi-Fi is off until you set it up
   on the Wi-Fi page, with your country.

The MilkFlint sysupgrade image leaves the bootloader in place. OpenWrt's
preloader and bl31-uboot images replace it. Never flash either unless
OpenWrt's device page tells you to. Keep OpenWrt's recovery image on the
router. MilkFlint's own is too big for this router's U-Boot.

To go back, flash OpenWrt's sysupgrade image for your layout, again without
keeping settings.

## Newer versions

**Check for a new release** under System → Upgrade doesn't find Zyxel
images. Download updates from [Zyxel releases](https://github.com/OddBlueDog/milkflint-zyxel/releases)
and install the file on the Upgrade page. Reinstall any packages you added
afterwards.

## As an access point

Connect the Zyxel's WAN port to your main router. Under Network → Operating
Mode, switch to access point (bridge) mode. The Zyxel gets an address from
your main router and checks that it can reach it. If the check succeeds,
use that address to open MilkFlint. If the check fails for two minutes,
the Zyxel returns to router mode. Keep the Zyxel powered on during the
check. A power cut or reboot can prevent the automatic return to router mode.

## Help and reports

Please [open a Zyxel issue](https://github.com/OddBlueDog/milkflint-zyxel/issues)
whether the image works for you or fails. Include the board name and the
output of `ubus call system board`, `dmesg` and `logread`. Remove private
details such as addresses and device names first. Tell us whether devices
can join both Wi-Fi bands and how switching to access point mode and back
went.

For everything else, ask a question in
[MilkFlint Discussions](https://github.com/OddBlueDog/openwrt/discussions)
or report a bug in [MilkFlint issues](https://github.com/OddBlueDog/openwrt/issues).

## Source and licences

The [main MilkFlint repository](https://github.com/OddBlueDog/openwrt#licence)
explains which licences apply to each part of the firmware. For this build,
see [OpenWrt's licence](https://github.com/OddBlueDog/openwrt/blob/milkflint-1.0.0b13/COPYING),
[MilkFlint's MIT licence](https://github.com/OddBlueDog/openwrt/blob/milkflint-1.0.0b13/milkflint/LICENSE)
for the web interface, router services and DNS filter, and the
[third-party notices](https://github.com/OddBlueDog/openwrt/blob/milkflint-1.0.0b13/milkflint/THIRD-PARTY-NOTICES.txt).
Other packages retain their own licences. The
[MilkFlint name and logo](https://github.com/OddBlueDog/openwrt/blob/milkflint-1.0.0b13/milkflint/TRADEMARKS.md)
have separate terms.

### Building the Zyxel image

Use the [MilkFlint 1.0.0b13 source](https://github.com/OddBlueDog/openwrt/tree/milkflint-1.0.0b13)
at commit [`5aacc54b9e`](https://github.com/OddBlueDog/openwrt/commit/5aacc54b9e1ee5bc3ec59cc615a86deb7cbd6c48).
Follow the [build instructions](https://github.com/OddBlueDog/openwrt/tree/milkflint-1.0.0b13#building).
After copying `milkflint/diffconfig` to `.config` and before running
`make defconfig`, enable this line in `.config` to build the Zyxel image
alongside the Flint 2 image.

```text
CONFIG_TARGET_DEVICE_mediatek_filogic_DEVICE_zyxel_ex5601-t0-ubootmod=y
```

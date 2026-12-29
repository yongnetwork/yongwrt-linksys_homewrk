![Yongwrt for Linksys HomeWRK](https://www.getpicion.com/wp-content/uploads/2026/12/image-9.png)

# Yongwrt for Linksys HomeWRK

[简体中文](README.md) | [繁體中文](README.zh-TW.md) | **English**

Yongwrt firmware source for the Linksys HomeWRK (IPQ8174) with a 950 MiB system partition, in two builds:

- [`main` branch](https://github.com/yongnetwork/yongwrt-linksys_homewrk/tree/main): normal build, based on [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) openwrt-25.12 (upstream commit `3a0f609352e0`)
- [`nss` branch](https://github.com/yongnetwork/yongwrt-linksys_homewrk/tree/nss): NSS build, based on [JuliusBairaktaris/openwrt-ppe-nss](https://github.com/JuliusBairaktaris/openwrt-ppe-nss) (upstream commit `276a87d594`)

This repository holds firmware source only. U-Boot and the partition table are not included.

**Downloads: <https://github.com/yongnetwork/yongwrt-linksys_homewrk/releases/latest>**

**Flashing guide (Chinese): <https://www.getpicion.com/archives/8826>**

## Before you flash

- Flash the custom U-Boot and the 950 MiB partition table from the guide first, then the firmware. The stock system has no known root password, so the first install needs the case opened and a TTL serial cable.
- Neither stock system boots once the big partition table is written. Back up every partition first. Going back to stock has not been tested on the test unit.
- Tested on **two HomeWRK units** only (Micron 1 GiB NAND, stock system TanazaOS). On any other MX4300 / MX4301, compare the partition layout first and do not flash if it differs.
- To switch between the two builds, flash from the U-Boot web page and do not keep settings.
- To open the U-Boot web page: unplug the power, hold reset, plug the power in, release after the light has blinked for about 3 seconds, then open http://192.168.1.1. If it does not open, give the computer the fixed address `192.168.1.3`.

## Hardware

| Item | Details |
| --- | --- |
| SoC | Qualcomm IPQ8174, 4x Cortex-A53 |
| RAM / flash | 2 GiB / 1 GiB NAND (4 KiB pages, 256 KiB blocks) |
| Ethernet | WAN + LAN1-3, all gigabit (QCA8075) |
| Wi-Fi | 2.4 GHz, lower 5 GHz (36-64), upper 5 GHz (149-165 with country code CN), ath11k |
| LED | one RGB LED (PCA9633 on I2C) |

## Normal and NSS builds

| Item | Normal | NSS |
| --- | --- | --- |
| System / kernel | ImmortalWrt 25.12 / 6.12 | OpenWrt development snapshot / 7.3 |
| Forwarding | CPU + kernel flow offload | wired through the PPE hardware, Wi-Fi through the NSS 12.5 firmware |
| Free RAM after boot | about 1.65 GB | about 1.56 GB |
| Space for packages | about 821 MB | about 818 MB |
| Wi-Fi by default | on, **no password** | off until you set a password |
| File names | `Yongwrt-*` | `openwrt-*-nss-*` |
| Online packages | ImmortalWrt 25.12 (PKU mirror) | ImmortalWrt snapshots (PKU mirror) |
| App store | iStore 0.2.1 | iStore 0.2.1 |
| Pick it for | stability and a full package set | CPU headroom, if a development snapshot is fine |

## Changes

- **MAC addresses (both)**: the WAN port uses the factory address from the devinfo partition and the LAN ports use that address plus 1. The NSS build sets them in an early boot script, because the custom U-Boot rewrites the partition node of the device tree.
- **Upper 5 GHz band (normal)**: upstream picks channel 100, which country code CN does not allow, so the radio did not start. The default is now 149.
- **Default Wi-Fi (NSS)**: three bands on channels 36 / 1 / 149, all off and without a password.
- **Package source (NSS)**: ImmortalWrt snapshots through the Peking University mirror, with the ImmortalWrt signing key included. `dnsmasq-full` and `ip-full` replace the small versions so that PassWall, OpenClash and similar apps can be installed. Do not upgrade all packages at once, because that replaces parts of the web interface with other versions. Outside China you can replace `https://mirrors.pku.edu.cn/immortalwrt` with `https://downloads.immortalwrt.org` in `/etc/apk/repositories.d/distfeeds.list`.
- **Package source (normal)**: ImmortalWrt 25.12 through the Peking University mirror, same content as the official server. The replacement above works here too.
- **Both**: the [iStore](https://github.com/istoreos/istore) app store (`package/istore/`, commit `326d21c5a924`, unmodified), Argon as the default theme, Chinese interface, hostname Yongwrt, self-hosted kernel module feed.

## Test results

Tested on real hardware on 2026-12-26:

- **Passed on both**: flashing from the U-Boot web page, all four ports, all three bands, sysupgrade with settings kept, installing kernel modules online.
- **NSS under load**: 761 Mbps average into the router over the LAN for 10 minutes, with repeated full-speed downloads over the WAN: no reboot, no errors, 47 °C at most.
- **NSS package source (2026-12-27)**: PassWall, OpenClash, HomeProxy, ZeroTier, DiskMan, AdGuard Home and Docker were installed online on a second HomeWRK. All pages open and the main programs run, except that the OpenClash core, which is downloaded separately from its page, was not tested; the router was fine after a reboot. Real proxy nodes were not tested. A kernel module download can occasionally fail to connect; run `apk fix` to retry.
- **iStore (2026-12-28)**: on both builds, DDNSTO, Lucky, LinkEase, OpenList, Homebox, Tailscale, Aria2, SmartDNS, DiskMan and iStoreX (which also brings in Docker) were installed from iStore on real hardware. All pages open, and uninstalling and rebooting work. The apps were not tested with real accounts. Aria2 only starts once its download folder exists.
- **2026-12-29 build**: only adds `lsblk` and its dependencies to the 2026-12-28 build; the kernel is identical. `lsblk` runs fine on real hardware, but the complete firmware was not flashed again for testing.
- **Not tested**: running for several days, gigabit internet, PPPoE, going back to stock.

China Mobile 300M/50M line, WAN connected to the main router; phone results from speedtest.cn, one run each. The NSS build was booted from RAM for the speed tests and its Wi-Fi was encrypted; the normal build's Wi-Fi was open.

| Mbps, down / up | Normal | NSS |
| --- | --- | --- |
| Wired PC | 349 / 35 | 348 / 35 |
| Phone, upper 5 GHz (149) | 397 / 37 | 378 / 35 |
| Phone, lower 5 GHz (36) | 318 / 37 | 386 / 36 |
| Phone, 2.4 GHz | 106 / 25 | 130 / 36 |
| Router CPU while downloading | 3-27% | 0-7% |

Both builds fill the 300M line. The reliable difference is the CPU load.

## Building

You need a Linux build host with the usual OpenWrt dependencies.

```sh
# normal build
git clone https://github.com/yongnetwork/yongwrt-linksys_homewrk.git
cd yongwrt-linksys_homewrk
cp linksys_homewrk.diffconfig .config

# NSS build
git clone -b nss https://github.com/yongnetwork/yongwrt-linksys_homewrk.git yongwrt-linksys_homewrk-nss
cd yongwrt-linksys_homewrk-nss
cp linksys_homewrk-nss.diffconfig .config

# then, for either one
./scripts/feeds update -a
./scripts/feeds install -a
make defconfig
make download -j8
make -j$(nproc) IGNORE_ERRORS=m
```

- `CONFIG_ALL_KMODS` builds every kernel module and takes a long time. Remove that line if you only want the images.
- A few optional modules do not build. `IGNORE_ERRORS=m` skips them; the firmware does not use them.
- `CONFIG_KMODS_REPO` points to the author's module feed, which only works with the exact same kernel vermagic (normal `6f580f40…`, NSS `cd910537…`). Remove the line for your own builds, or point it to your own feed.
- The normal build used these feed commits: packages `84bd86384928`, luci `d6167ea0645c`, routing `cc66db23430a`, telephony `2618106d5846`. The NSS branch pins its feeds in `feeds.conf.default`.

## Defaults

- Address `192.168.1.1`, user `root`, no password: set one right after flashing
- Hostname `Yongwrt`
- Wi-Fi is on and open in the normal build, so set a password right away; it is off in the NSS build

## About iStore

- Menu "iStore"; it needs an internet connection. The apps come from iStore's own server and are not maintained here. The store and most apps are in Chinese.
- In a simulation on a PC, 146 of the 149 iStore apps can be installed on the normal build and 145 on the NSS build. The exceptions are `codex-istore` (x86 only), `pgyvpn`, `virtualdog` and, on NSS, `netdata`.
- `lsblk` is included because KSpeeder from iStore needs it; without it, its settings page fails with an error. The 2026-12-28 build lacks it: run `apk update && apk add lsblk` to add it.
- iStore creates a device ID from the MD5 of a port's MAC address, stores it in `/etc/.app_store.id`, and its web page can read it.
- To leave it out, remove `CONFIG_PACKAGE_luci-app-store=y` from the config before building.

## Credits

- App store: [istoreos/istore](https://github.com/istoreos/istore) (MIT)
- NSS / PPE forwarding: [JuliusBairaktaris/openwrt-ppe-nss](https://github.com/JuliusBairaktaris/openwrt-ppe-nss) and [Qualcommax_NSS_Builder](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder)
- Theme: [jerrykuku/luci-theme-argon](https://github.com/jerrykuku/luci-theme-argon) (Apache-2.0)

## License

GPL-2.0, like OpenWrt and ImmortalWrt. See [COPYING](COPYING).

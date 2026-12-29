![Yongwrt for Linksys HomeWRK](https://www.getpicion.com/wp-content/uploads/2026/12/image-9.png)

# Yongwrt for Linksys HomeWRK

**简体中文** | [繁體中文](README.zh-TW.md) | [English](README.en.md)

Linksys HomeWRK(IPQ8174)的 Yongwrt 固件源码，950 MiB 大分区，分普通版和 NSS 版：

- [`main` 分支](https://github.com/yongnetwork/yongwrt-linksys_homewrk/tree/main):普通版，基于 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) openwrt-25.12(上游提交 `3a0f609352e0`,原说明见 [README-ImmortalWrt.md](https://github.com/yongnetwork/yongwrt-linksys_homewrk/blob/main/README-ImmortalWrt.md))
- [`nss` 分支](https://github.com/yongnetwork/yongwrt-linksys_homewrk/tree/nss):NSS 版，基于 [JuliusBairaktaris/openwrt-ppe-nss](https://github.com/JuliusBairaktaris/openwrt-ppe-nss)(上游提交 `276a87d594`,原说明见 [README-openwrt-ppe-nss.md](https://github.com/yongnetwork/yongwrt-linksys_homewrk/blob/nss/README-openwrt-ppe-nss.md))

本仓库只有固件源码，不含 U-Boot 和分区表。

**固件下载:<https://github.com/yongnetwork/yongwrt-linksys_homewrk/releases/latest>**

**刷机教程:<https://www.getpicion.com/archives/8826>**

## 刷之前先看

- 要先按教程刷入定制 U-Boot 和 950 MiB 大分区表，再刷固件。原厂系统没有 root 密码，第一次只能拆机接 TTL 刷。
- 刷入大分区表后，两个原厂系统都不能启动。请先备份全部分区;恢复原厂没有在测试机上实测。
- 只在**两台 HomeWRK**(美光 1 GiB 闪存，原厂系统 TanazaOS)上实测过。其他 MX4300 / MX4301 请先核对分区布局，不一样的不要刷。
- 两版互换请在 U-Boot 网页刷，不要保留配置。
- 进 U-Boot 网页：拔电，按住 reset 插电，灯闪约 3 秒后松开，打开 http://192.168.1.1 。打不开就把电脑设成固定 IP `192.168.1.3`。

## 硬件

| 项目 | 参数 |
| --- | --- |
| SoC | Qualcomm IPQ8174,4 核 Cortex-A53 |
| 内存 / 闪存 | 2 GiB / 1 GiB NAND(页 4 KiB,块 256 KiB) |
| 网口 | WAN + LAN1-3,全千兆(QCA8075) |
| 无线 | 2.4 GHz、5 GHz 低频段(36-64)、5 GHz 高频段(国家码 CN 时为 149-165),ath11k |
| 指示灯 | 1 个 RGB 灯(PCA9633,I2C) |

## 普通版和 NSS 版

| 项目 | 普通版 | NSS 版 |
| --- | --- | --- |
| 系统 / 内核 | ImmortalWrt 25.12 / 6.12 | OpenWrt 开发版 / 7.3 |
| 转发 | CPU + 内核流量卸载 | 有线走 PPE 硬件转发，Wi-Fi 走 NSS 12.5 固件 |
| 开机后可用内存 | 约 1.65 GB | 约 1.56 GB |
| 插件空间 | 约 821 MB | 约 818 MB |
| Wi-Fi 默认状态 | 开启，**没有密码** | 关闭，设好密码再打开 |
| 固件文件名 | `Yongwrt-*` | `openwrt-*-nss-*` |
| 在线软件源 | ImmortalWrt 25.12(北大镜像) | ImmortalWrt snapshots(北大镜像) |
| 应用商店 | iStore 0.2.1 | iStore 0.2.1 |
| 适合 | 求稳、软件包齐全 | 想要 CPU 余量，能接受开发版系统 |

## 改动

普通版(`main`):

- **MAC 地址**:从 devinfo 分区读取原厂 MAC,WAN 用原厂 MAC,LAN 加 1。上游 25.12 没有设置，网口会用随机地址。
- **5 GHz 高频段**:上游默认选 100 信道，国家码 CN 下不开放，起不来。现在默认改用 149。
- **内核配置**:补上几个 AN8855 选项，避免编译时停下来询问。
- **软件源**:默认用 ImmortalWrt 25.12 的北京大学镜像，内容和官方相同，国内下载更快。

NSS 版(`nss`):

- **MAC 地址**:定制 U-Boot 会改写设备树的分区节点，读不到 devinfo 里的 MAC,所以在启动早期由脚本设置，规则和普通版相同。
- **默认无线**:`files/etc/config/wireless` 预设三个频段(36 / 1 / 149 信道),都默认关闭、没有密码。
- **默认设置**:时区上海，国内 NTP 服务器。
- **软件源**:默认用 ImmortalWrt snapshots 的北京大学镜像，内置 ImmortalWrt 签名公钥。为了能装 PassWall、OpenClash 等插件，`dnsmasq` 换成 `dnsmasq-full`,`ip-tiny` 换成 `ip-full`。不要"全部升级",会把固件自带的部分界面换成别的版本，只装需要的插件即可。
- **feeds**:`feeds.conf.default` 锁定到当时编译用的提交。

两版都有:内置 [iStore](https://github.com/istoreos/istore) 应用商店(`package/istore/`,提交 `326d21c5a924`,没有改动)、Argon 主题并设为默认、中文界面、主机名 Yongwrt、`CONFIG_KMODS_REPO` 选项(内核模块源指向自建仓库，见下文)。分区都从闪存里的分区表读取。

源码树里还有同一作者其他 qualcommax 机型的改动，一起保留。

## 实测

2026-12-26 在真机上实测：

- **两版都通过**:U-Boot 网页刷入闪存、四个网口、三个频段、保留配置的系统内升级、在线安装内核模块。
- **NSS 版满载**:局域网平均 761 Mbps 持续灌入 10 分钟，同时多次跑满宽带下载，没有重启和报错，最高 47 °C。
- **NSS 版软件源(2026-12-27)**:在另一台 HomeWRK 上在线安装了 PassWall、OpenClash、HomeProxy、ZeroTier、DiskMan、AdGuard Home 和 Docker，后台页面都能打开，除 OpenClash 外主程序都能运行(OpenClash 的内核要在它的页面里另外下载，没有测)，重启后正常。没有测代理节点的实际效果。内核模块下载偶尔连接失败，运行 `apk fix` 重试即可。
- **iStore(2026-12-28)**:两版都在真机的 iStore 里安装了 DDNSTO、Lucky、易有云、OpenList、Homebox、Tailscale、Aria2、SmartDNS、DiskMan 和 iStoreX(会一起装上 Docker 等),后台页面都能打开，卸载和重启后正常。没有登录账号测试各应用的实际功能。Aria2 要先设置存在的下载目录才能启动。
- **2026-12-29 版**:只比 2026-12-28 版多了 `lsblk` 和它的依赖，内核相同。`lsblk` 在真机上运行正常，整个固件没有重新刷机测试。
- **还没测**:连续运行几天的稳定性、千兆宽带、PPPoE 拨号、恢复原厂。

测速条件：中国移动 300M/50M,WAN 接主路由;手机安卓 17、插电、约 2 米,speedtest.cn,每项一次;有线是电脑经路由器上网，两版用同一个程序和同一批站点。NSS 版测速时从内存启动，Wi-Fi 有加密;普通版测速时没有加密。

| 项目(Mbps,下载 / 上传) | 普通版 | NSS 版 |
| --- | --- | --- |
| 电脑有线 | 349 / 35 | 348 / 35 |
| 手机 5G 高频段(149) | 397 / 37 | 378 / 35 |
| 手机 5G 低频段(36) | 318 / 37 | 386 / 36 |
| 手机 2.4G | 106 / 25 | 130 / 36 |
| 下载时路由器 CPU | 3-27% | 0-7% |

两版都能跑满 300M 宽带，速度高低不能说明谁更快。可靠的区别是 CPU 占用。

## 编译

需要 Linux 编译环境，依赖和 OpenWrt 官方要求相同。

普通版:

```sh
git clone https://github.com/yongnetwork/yongwrt-linksys_homewrk.git
cd yongwrt-linksys_homewrk
./scripts/feeds update -a
./scripts/feeds install -a
cp linksys_homewrk.diffconfig .config
make defconfig
make download -j8
make -j$(nproc) IGNORE_ERRORS=m
```

NSS 版:

```sh
git clone -b nss https://github.com/yongnetwork/yongwrt-linksys_homewrk.git yongwrt-linksys_homewrk-nss
cd yongwrt-linksys_homewrk-nss
./scripts/feeds update -a
./scripts/feeds install -a
cp linksys_homewrk-nss.diffconfig .config
make defconfig
make download -j8
make -j$(nproc) IGNORE_ERRORS=m
```

产物在 `bin/targets/qualcommax/ipq807x/`:

- `*-initramfs-uImage.itb`:内存启动用
- `*-squashfs-factory.ubi`:在定制 U-Boot 网页里首次刷入用
- `*-squashfs-sysupgrade.bin`:在系统里升级用

关于编译配置:

- 开了 `CONFIG_ALL_KMODS`,会把全部内核模块都编出来，耗时很长。只想要固件镜像的话，删掉这一行。
- 有几个可选模块编译不过，所以要加 `IGNORE_ERRORS=m` 跳过，不影响固件。
- `CONFIG_KMODS_REPO` 指向作者发布的内核模块源。只有内核 vermagic 完全一致的固件才能装那里的模块(普通版 `6f580f40…`,NSS 版 `cd910537…`)。自己编的固件 vermagic 一般不同，请删掉这一行，或者改成你自己的源。发布脚本是 [scripts/publish-kmods.sh](scripts/publish-kmods.sh)。

普通版编译时用的 feeds 版本:

| feed | 提交 |
| --- | --- |
| packages | `84bd86384928` |
| luci | `d6167ea0645c` |
| routing | `cc66db23430a` |
| telephony | `2618106d5846` |

## 默认设置

- 管理地址 `192.168.1.1`,用户 `root`,无密码，刷完请马上设置
- 主机名 `Yongwrt`
- 普通版的 Wi-Fi 默认开启且没有密码，请马上设置;NSS 版默认关闭

## 关于 iStore

- 菜单「iStore」,要先联网。应用来自 iStore 自己的服务器，不由本仓库维护;依赖的软件包来自 ImmortalWrt 源。
- 在电脑上模拟安装 iStore 的 149 个应用:普通版 146 个、NSS 版 145 个可以装。装不上的是 `codex-istore`(只支持 x86)、`pgyvpn`、`virtualdog`,NSS 版还有 `netdata`。
- 固件自带 `lsblk`,iStore 里的 KSpeeder 要用它，没有的话它的设置页会报错。2026-12-28 版没有带，运行 `apk update && apk add lsblk` 补上即可。
- iStore 会用网口 MAC 地址的 MD5 生成设备标识，存在 `/etc/.app_store.id`,它的网页可以读取。
- 不需要的话，编译前删掉配置里的 `CONFIG_PACKAGE_luci-app-store=y`。

## 致谢

- 应用商店来自 [istoreos/istore](https://github.com/istoreos/istore)(MIT)
- NSS / PPE 硬件转发来自 [JuliusBairaktaris/openwrt-ppe-nss](https://github.com/JuliusBairaktaris/openwrt-ppe-nss) 和 [Qualcommax_NSS_Builder](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder)
- Argon 主题来自 [jerrykuku/luci-theme-argon](https://github.com/jerrykuku/luci-theme-argon)(Apache-2.0)

## 许可

和 OpenWrt / ImmortalWrt 一样，以 GPL-2.0 发布，见 [COPYING](COPYING)。

![Yongwrt for Linksys HomeWRK](https://www.getpicion.com/wp-content/uploads/2026/12/image-9.png)

# Yongwrt for Linksys HomeWRK

[简体中文](README.md) | **繁體中文** | [English](README.en.md)

Linksys HomeWRK(IPQ8174)的 Yongwrt 韌體原始碼，950 MiB 大分區，分普通版和 NSS 版：

- [`main` 分支](https://github.com/yongnetwork/yongwrt-linksys_homewrk/tree/main):普通版，基於 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) openwrt-25.12(上游提交 `3a0f609352e0`)
- [`nss` 分支](https://github.com/yongnetwork/yongwrt-linksys_homewrk/tree/nss):NSS 版，基於 [JuliusBairaktaris/openwrt-ppe-nss](https://github.com/JuliusBairaktaris/openwrt-ppe-nss)(上游提交 `276a87d594`)

本倉庫只有韌體原始碼，不含 U-Boot 和分區表。

**韌體下載:<https://github.com/yongnetwork/yongwrt-linksys_homewrk/releases/latest>**

**刷機教學:<https://www.getpicion.com/archives/8826>**

## 刷之前先看

- 要先依教學刷入客製 U-Boot 和 950 MiB 大分區表，再刷韌體。原廠系統沒有 root 密碼，第一次只能拆機接 TTL 刷。
- 刷入大分區表後，兩個原廠系統都不能開機。請先備份全部分區;恢復原廠沒有在測試機上實測。
- 只在**兩台 HomeWRK**(美光 1 GiB 快閃記憶體，原廠系統 TanazaOS)上實測過。其他 MX4300 / MX4301 請先核對分區配置，不一樣的不要刷。
- 兩版互換請在 U-Boot 網頁刷，不要保留設定。
- 進 U-Boot 網頁：拔電，按住 reset 插電，燈閃約 3 秒後放開，打開 http://192.168.1.1 。打不開就把電腦設成固定 IP `192.168.1.3`。

## 硬體

| 項目 | 參數 |
| --- | --- |
| SoC | Qualcomm IPQ8174,4 核 Cortex-A53 |
| 記憶體 / 快閃記憶體 | 2 GiB / 1 GiB NAND(頁 4 KiB,區塊 256 KiB) |
| 網路埠 | WAN + LAN1-3,全 Gigabit(QCA8075) |
| 無線 | 2.4 GHz、5 GHz 低頻段(36-64)、5 GHz 高頻段(國家碼 CN 時為 149-165),ath11k |
| 指示燈 | 1 個 RGB 燈(PCA9633,I2C) |

## 普通版和 NSS 版

| 項目 | 普通版 | NSS 版 |
| --- | --- | --- |
| 系統 / 核心 | ImmortalWrt 25.12 / 6.12 | OpenWrt 開發版 / 7.3 |
| 轉發 | CPU + 核心流量卸載 | 有線走 PPE 硬體轉發，Wi-Fi 走 NSS 12.5 韌體 |
| 開機後可用記憶體 | 約 1.65 GB | 約 1.56 GB |
| 套件空間 | 約 821 MB | 約 818 MB |
| Wi-Fi 預設狀態 | 開啟，**沒有密碼** | 關閉，設好密碼再打開 |
| 韌體檔名 | `Yongwrt-*` | `openwrt-*-nss-*` |
| 線上套件來源 | ImmortalWrt 25.12(北大鏡像) | ImmortalWrt snapshots(北大鏡像) |
| 應用商店 | iStore 0.2.1 | iStore 0.2.1 |
| 適合 | 求穩、套件齊全 | 想要 CPU 餘裕，能接受開發版系統 |

## 改動

- **MAC 位址(兩版)**:WAN 用 devinfo 分區裡的原廠 MAC,LAN 加 1。NSS 版由開機早期的腳本設定。
- **5 GHz 高頻段(普通版)**:上游預設選 100 頻道，國家碼 CN 下不開放，無法啟動，現在預設改用 149。
- **預設無線(NSS 版)**:預設三個頻段(36 / 1 / 149 頻道),都關閉、沒有密碼。
- **套件來源(NSS 版)**:預設用 ImmortalWrt snapshots 的北京大學鏡像，內建 ImmortalWrt 簽章公鑰;`dnsmasq` 換成 `dnsmasq-full`,`ip-tiny` 換成 `ip-full`,這樣才裝得上 PassWall、OpenClash 等外掛。不要「全部升級」,只裝需要的外掛即可。
- **套件來源(普通版)**:預設用 ImmortalWrt 25.12 的北京大學鏡像，內容和官方相同。
- **兩版都有**:內建 [iStore](https://github.com/istoreos/istore) 應用商店(`package/istore/`,提交 `326d21c5a924`,沒有改動)、Argon 主題並設為預設、中文介面、主機名 Yongwrt、自建核心模組源。

## 實測

2026-12-26 在實機上測試：

- **兩版都通過**:U-Boot 網頁刷入快閃記憶體、四個網路埠、三個頻段、保留設定的系統內升級、線上安裝核心模組。
- **NSS 版滿載**:區域網路平均 761 Mbps 持續灌入 10 分鐘，同時多次跑滿寬頻下載，沒有重啟和報錯，最高 47 °C。
- **NSS 版套件來源(2026-12-27)**:在另一台 HomeWRK 上線上安裝了 PassWall、OpenClash、HomeProxy、ZeroTier、DiskMan、AdGuard Home 和 Docker，後台頁面都能打開，除 OpenClash 外主程式都能執行(OpenClash 的核心要在它的頁面裡另外下載，沒有測)，重啟後正常。沒有測代理節點的實際效果。核心模組下載偶爾連線失敗，執行 `apk fix` 重試即可。
- **iStore(2026-12-28)**:兩版都在實機的 iStore 裡安裝了 DDNSTO、Lucky、易有雲、OpenList、Homebox、Tailscale、Aria2、SmartDNS、DiskMan 和 iStoreX(會一起裝上 Docker 等),後台頁面都能打開，解除安裝和重啟後正常。沒有登入帳號測試各應用的實際功能。Aria2 要先設定存在的下載目錄才能啟動。
- **2026-12-29 版**:只比 2026-12-28 版多了 `lsblk` 和它的相依套件，核心相同。`lsblk` 在實機上執行正常，整個韌體沒有重新刷機測試。
- **還沒測**:連續執行幾天的穩定性、Gigabit 寬頻、PPPoE 撥號、恢復原廠。

中國移動 300M/50M,WAN 接主路由;手機用 speedtest.cn,每項一次。NSS 版測速時從記憶體開機、Wi-Fi 有加密，普通版沒有加密。

| 項目(Mbps,下載 / 上傳) | 普通版 | NSS 版 |
| --- | --- | --- |
| 電腦有線 | 349 / 35 | 348 / 35 |
| 手機 5G 高頻段(149) | 397 / 37 | 378 / 35 |
| 手機 5G 低頻段(36) | 318 / 37 | 386 / 36 |
| 手機 2.4G | 106 / 25 | 130 / 36 |
| 下載時路由器 CPU | 3-27% | 0-7% |

兩版都能跑滿 300M 寬頻，可靠的區別是 CPU 佔用。

## 編譯

指令和說明見 [README.md 的「编译」](README.md#编译)。普通版用 `main` 分支的 `linksys_homewrk.diffconfig`,NSS 版用 `nss` 分支的 `linksys_homewrk-nss.diffconfig`。

`CONFIG_KMODS_REPO` 指向作者發布的核心模組源，只有 vermagic 完全一致的韌體才能用。自己編譯的韌體請刪掉這一行，或改成自己的源。

## 預設設定

- 管理位址 `192.168.1.1`,使用者 `root`,無密碼，刷完請馬上設定
- 主機名 `Yongwrt`
- 普通版的 Wi-Fi 預設開啟且沒有密碼，請馬上設定;NSS 版預設關閉

## 關於 iStore

- 選單「iStore」,要先連網。應用來自 iStore 自己的伺服器，不由本倉庫維護。
- 在電腦上模擬安裝 iStore 的 149 個應用:普通版 146 個、NSS 版 145 個可以裝。裝不上的是 `codex-istore`(只支援 x86)、`pgyvpn`、`virtualdog`,NSS 版還有 `netdata`。
- 韌體自帶 `lsblk`,iStore 裡的 KSpeeder 要用它，沒有的話它的設定頁會出錯。2026-12-28 版沒有帶，執行 `apk update && apk add lsblk` 補上即可。
- iStore 會用網路埠 MAC 位址的 MD5 產生裝置識別碼，存在 `/etc/.app_store.id`,它的網頁可以讀取。

## 致謝

- [istoreos/istore](https://github.com/istoreos/istore)(MIT)
- [JuliusBairaktaris/openwrt-ppe-nss](https://github.com/JuliusBairaktaris/openwrt-ppe-nss) 和 [Qualcommax_NSS_Builder](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder)
- [jerrykuku/luci-theme-argon](https://github.com/jerrykuku/luci-theme-argon)(Apache-2.0)

## 授權

和 OpenWrt / ImmortalWrt 一樣，以 GPL-2.0 發布，見 [COPYING](COPYING)。

# 总览 · Overview

本仓库只是索引：按类别列出全部项目，点名字直接进对应仓库。这里不放代码，也不放除本文件之外的东西。

**分类跳转：** [网络芯片](#网络芯片) · [安卓手机 App](#安卓手机-app) · [安卓手表 App](#安卓手表-app) · [静态编译工具](#静态编译工具) · [其他项目](#其他项目) · [捐赠](#donate)

共 60 个项目。

---

## 网络芯片

交换机、PHY、PON 与厂商 SDK 的命令手册、寄存器研究和控制面工具。

| 项目 | 说明 |
|---|---|
| [an758x-pon-docs](https://github.com/ricklou2/an758x-pon-docs) | Airoha AN7581 / AN7583 PON 线路、内置交换机与以太网 PHY 命令手册（诺基亚 XG-040G 光猫），三语 |
| [rtl8101-8125-8168-pcie-ethernet-research](https://github.com/ricklou2/rtl8101-8125-8168-pcie-ethernet-research) | RTL8101 / RTL8125 / RTL8168 PCIe 网卡家族深度手册，附厂商驱动与 datasheet |
| [rtl815x-usb-ethernet-research](https://github.com/ricklou2/rtl815x-usb-ethernet-research) | RTL815x USB 以太网：传输协议、免驱模型、寄存器速查、RTCT 与微码 |
| [rtl8201-8211-8221-phy-research](https://github.com/ricklou2/rtl8201-8211-8221-phy-research) | RTL8201 / RTL8211 / RTL8221 六颗 PHY 的寄存器手册、datasheet 与主线驱动 |
| [rtl8372n-switch-research](https://github.com/ricklou2/rtl8372n-switch-research) | RTL8372N / RTL8373 交换控制栈（RTK API + DAL）与板级胶水驱动；厂商 SDK 归档放在 Release 附件 |
| [rtl8198d-router-research](https://github.com/ricklou2/rtl8198d-router-research) | RTL8198D（RTL9607C 核）路由交换机控制面 diagshell 与文件系统参考，基于 BPI-RT2 BSP |
| [rtl9617c-pon-research](https://github.com/ricklou2/rtl9617c-pon-research) | RTL9617C（Taurus）PON / 路由 SoC 交换控制面，debugfs 节点与完整命令参考 |
| [QCA-SSDK-Guide](https://github.com/ricklou2/QCA-SSDK-Guide) | 高通 SSDK 交互式 shell（ssdk_sh）三语命令参考与编译指南，附内核交换驱动源码 |
| [MTK-Filogic-Utils-Guide](https://github.com/ricklou2/MTK-Filogic-Utils-Guide) | MediaTek Filogic MT798x 固件内建工具（8021xd、mii_mgr、regs、switch 等）源码级指南 |
| [Openwrt-DSA-Control-Guide](https://github.com/ricklou2/Openwrt-DSA-Control-Guide) | MT7531 交换机 OpenWrt DSA 控制指南：标准工具、switchdev 特性表、驱动坑 |
| [mtk-switch-dsa](https://github.com/ricklou2/mtk-switch-dsa) | MT753x 用户态交换机配置工具（MDIO netlink，不打内核补丁），附 aarch64 静态二进制 |

---

## 安卓手机 App

手机端应用、定制播放器与需要在手机上装的模块。

| 项目 | 说明 |
|---|---|
| [ricklou-notes](https://github.com/ricklou2/ricklou-notes) | 本地优先的 Markdown 便签，带文件浏览、备份恢复与置顶 |
| [audio-extractor](https://github.com/ricklou2/audio-extractor) | 从视频提取高音质音频（MP3 / M4A / WAV / FLAC），基于 ffmpeg-kit |
| [easycopy](https://github.com/ricklou2/easycopy) | 离线屏幕取词复制工具（无障碍服务），不联网 |
| [VLC-Android-Next](https://github.com/ricklou2/VLC-Android-Next) | 定制 VLC：音轨切换、内嵌歌词等增强 |
| [MPV-Android-Next](https://github.com/ricklou2/MPV-Android-Next) | 基于 libmpv 的手机版播放器 |
| [Ruffle-Android-32bit-Fix](https://github.com/ricklou2/Ruffle-Android-32bit-Fix) | 32 位 ARM 的 Ruffle（Flash / SWF）原生构建，修 Adreno GPU 驱动崩溃 |
| [lsusb-android](https://github.com/ricklou2/lsusb-android) | 静态 lsusb 的图形前端，内置四 ABI 原生二进制 |
| [calculator](https://github.com/ricklou2/calculator) | Fossify 计算器去广告定制版 |
| [calendar](https://github.com/ricklou2/calendar) | Fossify 日历去广告定制版，内建农历与节假日 |
| [contacts](https://github.com/ricklou2/contacts) | Fossify 通讯录去广告定制版，姓名姓氏在前 |
| [gallery](https://github.com/ricklou2/gallery) | Fossify 图库去广告定制版，最高画质与原系统播放器 |
| [messages](https://github.com/ricklou2/messages) | Fossify 短信去广告定制版，带字数统计 |
| [paint](https://github.com/ricklou2/paint) | Fossify 画板去广告定制版 |
| [phone](https://github.com/ricklou2/phone) | Fossify 拨号去广告定制版，修拨号与键盘问题 |

---

## 安卓手表 App

Wear OS 手表端的应用与 Magisk / LSPosed 模块，多数在 OnePlus Watch 2 上验证。

| 项目 | 说明 |
|---|---|
| [gps-test-watch](https://github.com/ricklou2/gps-test-watch) | 手表 GNSS / GPS 测试，移植自 gpstest 3.10.6 |
| [wearos-heartrate-telnet](https://github.com/ricklou2/wearos-heartrate-telnet) | 心率数据经 TCP 10000 端口输出，免 root |
| [watch-timesync](https://github.com/ricklou2/watch-timesync) | NTP / GPS 校时，设系统时间需 root |
| [watch-flashlight](https://github.com/ricklou2/watch-flashlight) | 全屏手电筒 + SOS，不占相机、不要权限 |
| [MPV-Android-Watch](https://github.com/ricklou2/MPV-Android-Watch) | 圆表硬适配的 mpv 播放器 |
| [Ruffle-Android-Watch](https://github.com/ricklou2/Ruffle-Android-Watch) | 圆表版 Ruffle（Flash / SWF），32 位 ARM |
| [oplus-wear-tool](https://github.com/ricklou2/oplus-wear-tool) | 一加 / Oplus 手表 LSPosed 工具箱，14 项开关（root + LSPosed） |
| [oplus-wear-virtualhome](https://github.com/ricklou2/oplus-wear-virtualhome) | 虚拟 Home 键，呼出 Oplus 全部应用列表，免 root |
| [oplus-wear-healthbackup](https://github.com/ricklou2/oplus-wear-healthbackup) | 健康数据 SQLCipher 钩子 + 本地 CSV 备份（root + LSPosed） |
| [wear-nfc-reader](https://github.com/ricklou2/wear-nfc-reader) | Magisk 模块：手表开启 NFC 读卡模式 |
| [wearos-webview-enable](https://github.com/ricklou2/wearos-webview-enable) | Magisk 模块：启用 WebView 与门户 WiFi 登录 |
| [wearos-tinkering-notes](https://github.com/ricklou2/wearos-tinkering-notes) | Wear OS 折腾笔记：root、Magisk、settings / appops / setprop 调整 |

---

## 静态编译工具

全静态编译的命令行小工具，丢进任何设备就能跑，不依赖目标机的 libc。除特别标注外均为四种架构：x64 / x86 / arm64 / armhf。

| 项目 | 版本 | 构建目标 | 用途 |
|---|---|---|---|
| [busybox-static](https://github.com/ricklou2/busybox-static) | 1.38.0 | 八目标：Linux musl ×4 + Android NDK ×4 | 全套 Unix 工具 |
| [btop-static](https://github.com/ricklou2/btop-static) | 1.4.1 | 四架构：x64 / x86 / arm64 / armhf | 资源监视器 |
| [htop-static](https://github.com/ricklou2/htop-static) | 3.3.0 | 四架构 | 进程查看器 |
| [fastfetch-static](https://github.com/ricklou2/fastfetch-static) | 2.57.1 | 四架构 | 系统信息展示 |
| [nmap-static](https://github.com/ricklou2/nmap-static) | 7.95 | 四架构 | 端口与主机扫描 |
| [tcpdump-static](https://github.com/ricklou2/tcpdump-static) | 4.99.5 | 四架构 | 抓包 |
| [arp-scan-static](https://github.com/ricklou2/arp-scan-static) | 1.10.0 | 四架构 | 局域网 ARP 扫描 |
| [nano-static](https://github.com/ricklou2/nano-static) | 8.7（ncurses 6.4） | 八目标 | 终端文本编辑器 |
| [minicom-static](https://github.com/ricklou2/minicom-static) | 2.12-dev | 四架构 | 串口终端 |
| [parted-static](https://github.com/ricklou2/parted-static) | 3.6 | 四架构 | 分区工具 |
| [lshw-static](https://github.com/ricklou2/lshw-static) | B.02.20 | 四架构 | 硬件信息 |
| [lspci-static](https://github.com/ricklou2/lspci-static) | pciutils 3.13.0 | 四架构 | PCI 设备列表 |
| [lsusb-static](https://github.com/ricklou2/lsusb-static) | usbutils 017 + libusb 1.0.27 | 八目标 | USB 设备列表 |
| [bfs-static](https://github.com/ricklou2/bfs-static) | 4.0.4 | 四架构 | 文件搜索 |
| [highlight-static](https://github.com/ricklou2/highlight-static) | 3.43 | 四架构 | 源码语法高亮 |

---

## 其他项目

协议逆向、反编译研究、跨平台小工具与素材样本。

| 项目 | 说明 |
|---|---|
| [xinyi-xy-la01-ble-protocol](https://github.com/ricklou2/xinyi-xy-la01-ble-protocol) | 信艺 XY-LA01 解码板（杰理方案）BLE 控制协议逆向 |
| [xposed-edge-pro-8.0.1-decompiled](https://github.com/ricklou2/xposed-edge-pro-8.0.1-decompiled) | Xposed Edge Pro 8.0.1 反编译（jadx + apktool），仅供研究 |
| [lywsd02mmc-read](https://github.com/ricklou2/lywsd02mmc-read) | 米家温湿度计 Pro（LYWSD02MMC）跨平台 BLE 读取，不走云端 |
| [logd-disable](https://github.com/ricklou2/logd-disable) | 通用 Magisk 模块，关闭 Android logd，设备无关 |
| [disable-android-verify](https://github.com/ricklou2/disable-android-verify) | 关闭 Android 17 开发者校验，两个包名变体，仅测试用 |
| [mihome-ble-gatt-logger](https://github.com/ricklou2/mihome-ble-gatt-logger) | LSPosed 模块：记录米家 BLE GATT 通信与加解密（仅测试用） |
| [nfc-hce-uid-changer](https://github.com/ricklou2/nfc-hce-uid-changer) | 运行时不重启改 HCE UID（NCI CORE_SET_CONFIG），附完整 Java 源码 |
| [subtitle-samples](https://github.com/ricklou2/subtitle-samples) | SRT / LRC / ASS 字幕与歌词样本，用于测试解析与渲染 |

---

## Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`

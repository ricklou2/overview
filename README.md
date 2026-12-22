# Overview

**English** · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)

This repository is an index only: all projects are listed by category below and each name links straight to its repository. No code lives here — only these README files. English is the default entry point; 简体中文 and 繁體中文 editions are linked at the top.

**Jump to:** [Network silicon](#network-silicon) · [Android phone apps](#android-phone-apps) · [Android watch apps](#android-watch-apps) · [Static CLI tools](#static-cli-tools) · [Other projects](#other-projects) · [Donate](#donate)

60 projects in total.

---

## Network silicon

Switches, PHYs, PON and vendor SDKs: command references, register research and control-plane tooling.

| Project | Description |
|---|---|
| [an758x-pon-docs](https://github.com/ricklou2/an758x-pon-docs) | Airoha AN7581 / AN7583: command reference for the PON line, internal switch and Ethernet PHY (Nokia XG-040G ONTs), trilingual |
| [rtl8101-8125-8168-pcie-ethernet-research](https://github.com/ricklou2/rtl8101-8125-8168-pcie-ethernet-research) | RTL8101 / RTL8125 / RTL8168 PCIe NIC family deep-dive manuals, with vendor drivers and datasheets |
| [rtl815x-usb-ethernet-research](https://github.com/ricklou2/rtl815x-usb-ethernet-research) | RTL815x USB Ethernet: transfer protocol, driver-free model, register map, RTCT and microcode |
| [rtl8201-8211-8221-phy-research](https://github.com/ricklou2/rtl8201-8211-8221-phy-research) | Six PHYs (RTL8201 / RTL8211 / RTL8221): register manuals, datasheets and mainline drivers |
| [rtl8372n-switch-research](https://github.com/ricklou2/rtl8372n-switch-research) | RTL8372N / RTL8373 switch control stack (RTK API + DAL) with the board glue driver; the vendor SDK archive ships as a Release asset |
| [rtl8198d-router-research](https://github.com/ricklou2/rtl8198d-router-research) | RTL8198D (RTL9607C core) router switch control plane: diagshell and filesystem reference from the BPI-RT2 BSP |
| [rtl9617c-pon-research](https://github.com/ricklou2/rtl9617c-pon-research) | RTL9617C (Taurus) PON / router SoC switch control plane: debugfs nodes and the full command reference |
| [QCA-SSDK-Guide](https://github.com/ricklou2/QCA-SSDK-Guide) | Qualcomm SSDK shell (ssdk_sh): trilingual command reference and build guide, with the kernel switch driver source |
| [MTK-Filogic-Utils-Guide](https://github.com/ricklou2/MTK-Filogic-Utils-Guide) | MediaTek Filogic MT798x in-house utilities (8021xd, mii_mgr, regs, switch and friends): source-level guide |
| [Openwrt-DSA-Control-Guide](https://github.com/ricklou2/Openwrt-DSA-Control-Guide) | MT7531 switch under OpenWrt DSA: standard tools, switchdev feature matrix and driver pitfalls |
| [mtk-switch-dsa](https://github.com/ricklou2/mtk-switch-dsa) | MT753x userspace switch configuration tool (MDIO netlink, no kernel patch), with a static aarch64 binary |

---

## Android phone apps

Phone-side apps, customized players and modules that get installed on a phone.

| Project | Description |
|---|---|
| [ricklou-notes](https://github.com/ricklou2/ricklou-notes) | Local-first Markdown notes with a file browser, backup/restore and pinning |
| [audio-extractor](https://github.com/ricklou2/audio-extractor) | Extract high-quality audio (MP3 / M4A / WAV / FLAC) from videos, built on ffmpeg-kit |
| [easycopy](https://github.com/ricklou2/easycopy) | Offline on-screen text copy tool (accessibility service), no network |
| [VLC-Android-Next](https://github.com/ricklou2/VLC-Android-Next) | Customized VLC with audio channel switching and embedded lyrics |
| [MPV-Android-Next](https://github.com/ricklou2/MPV-Android-Next) | Phone media player built on libmpv |
| [Ruffle-Android-32bit-Fix](https://github.com/ricklou2/Ruffle-Android-32bit-Fix) | Native Ruffle (Flash / SWF) build for 32-bit ARM, with an Adreno GPU driver crash fix |
| [lsusb-android](https://github.com/ricklou2/lsusb-android) | GUI front-end for the static lsusb build, bundling four-ABI native binaries |
| [calculator](https://github.com/ricklou2/calculator) | Ad-free customized Fossify Calculator |
| [calendar](https://github.com/ricklou2/calendar) | Ad-free Fossify Calendar with the Chinese lunar calendar and holidays |
| [contacts](https://github.com/ricklou2/contacts) | Ad-free Fossify Contacts with surname-first names |
| [gallery](https://github.com/ricklou2/gallery) | Ad-free Fossify Gallery with highest-quality images and the system video player |
| [messages](https://github.com/ricklou2/messages) | Ad-free Fossify Messages with a character counter |
| [paint](https://github.com/ricklou2/paint) | Ad-free customized Fossify Paint |
| [phone](https://github.com/ricklou2/phone) | Ad-free Fossify Phone with dialing and dial-pad fixes |

---

## Android watch apps

Wear OS apps plus Magisk / LSPosed modules, most of them validated on the OnePlus Watch 2.

| Project | Description |
|---|---|
| [gps-test-watch](https://github.com/ricklou2/gps-test-watch) | Wear OS GNSS / GPS test, ported from gpstest 3.10.6 |
| [wearos-heartrate-telnet](https://github.com/ricklou2/wearos-heartrate-telnet) | Heart-rate stream over TCP port 10000, no root required |
| [watch-timesync](https://github.com/ricklou2/watch-timesync) | Time sync over NTP or GPS; root is needed to set system time |
| [watch-flashlight](https://github.com/ricklou2/watch-flashlight) | Full-screen flashlight with SOS, no camera flash and no permissions |
| [MPV-Android-Watch](https://github.com/ricklou2/MPV-Android-Watch) | mpv player hard-adapted for round watches |
| [Ruffle-Android-Watch](https://github.com/ricklou2/Ruffle-Android-Watch) | Ruffle (Flash / SWF) for round watches, 32-bit ARM |
| [oplus-wear-tool](https://github.com/ricklou2/oplus-wear-tool) | OnePlus / Oplus watch LSPosed toolbox with 14 toggles (root + LSPosed) |
| [oplus-wear-virtualhome](https://github.com/ricklou2/oplus-wear-virtualhome) | Virtual Home button that opens the Oplus all-apps list, no root |
| [oplus-wear-healthbackup](https://github.com/ricklou2/oplus-wear-healthbackup) | Health data SQLCipher hook with local CSV backup (root + LSPosed) |
| [wear-nfc-reader](https://github.com/ricklou2/wear-nfc-reader) | Magisk module that enables NFC tag-reader mode on Wear OS |
| [wearos-webview-enable](https://github.com/ricklou2/wearos-webview-enable) | Magisk module that enables WebView and captive-portal Wi-Fi login |
| [wearos-tinkering-notes](https://github.com/ricklou2/wearos-tinkering-notes) | Wear OS tinkering notes: root, Magisk, settings / appops / setprop tweaks |

---

## Static CLI tools

Fully static command-line tools: drop them on any device, no target libc needed. Four architectures unless noted otherwise.

| Project | Version | Build targets | Purpose |
|---|---|---|---|
| [busybox-static](https://github.com/ricklou2/busybox-static) | 1.38.0 | eight targets: 4 Linux musl + 4 Android NDK | full Unix toolbox |
| [btop-static](https://github.com/ricklou2/btop-static) | 1.4.1 | four architectures (x64 / x86 / arm64 / armhf) | resource monitor |
| [htop-static](https://github.com/ricklou2/htop-static) | 3.3.0 | four architectures | process viewer |
| [fastfetch-static](https://github.com/ricklou2/fastfetch-static) | 2.57.1 | four architectures | system information |
| [nmap-static](https://github.com/ricklou2/nmap-static) | 7.95 | four architectures | port and host scanning |
| [tcpdump-static](https://github.com/ricklou2/tcpdump-static) | 4.99.5 | four architectures | packet capture |
| [arp-scan-static](https://github.com/ricklou2/arp-scan-static) | 1.10.0 | four architectures | LAN ARP scan |
| [nano-static](https://github.com/ricklou2/nano-static) | 8.7（ncurses 6.4） | eight targets | terminal text editor |
| [minicom-static](https://github.com/ricklou2/minicom-static) | 2.12-dev | four architectures | serial terminal |
| [parted-static](https://github.com/ricklou2/parted-static) | 3.6 | four architectures | partitioning |
| [lshw-static](https://github.com/ricklou2/lshw-static) | B.02.20 | four architectures | hardware information |
| [lspci-static](https://github.com/ricklou2/lspci-static) | pciutils 3.13.0 | four architectures | PCI device listing |
| [lsusb-static](https://github.com/ricklou2/lsusb-static) | usbutils 017 + libusb 1.0.27 | eight targets | USB device listing |
| [bfs-static](https://github.com/ricklou2/bfs-static) | 4.0.4 | four architectures | file search |
| [highlight-static](https://github.com/ricklou2/highlight-static) | 3.43 | four architectures | source syntax highlighting |

---

## Other projects

Protocol reverse engineering, decompilation research, cross-platform helpers and sample material.

| Project | Description |
|---|---|
| [xinyi-xy-la01-ble-protocol](https://github.com/ricklou2/xinyi-xy-la01-ble-protocol) | Reverse-engineered BLE control protocol for the XINYI Siny Audio XY-LA01 decoder board (JieLi solution) |
| [xposed-edge-pro-8.0.1-decompiled](https://github.com/ricklou2/xposed-edge-pro-8.0.1-decompiled) | Decompiled Xposed Edge Pro 8.0.1 (jadx + apktool), research only |
| [lywsd02mmc-read](https://github.com/ricklou2/lywsd02mmc-read) | Cross-platform BLE reader for the Mi Temperature / Humidity Monitor Pro (LYWSD02MMC), no cloud |
| [logd-disable](https://github.com/ricklou2/logd-disable) | Generic Magisk module that disables Android logd, device-independent |
| [disable-android-verify](https://github.com/ricklou2/disable-android-verify) | Disable Android 17 developer verification, two package-name variants, testing only |
| [mihome-ble-gatt-logger](https://github.com/ricklou2/mihome-ble-gatt-logger) | LSPosed module that logs Mi Home BLE GATT traffic and crypto, testing only |
| [nfc-hce-uid-changer](https://github.com/ricklou2/nfc-hce-uid-changer) | Change the HCE UID at runtime without a reboot (NCI CORE_SET_CONFIG), full Java source included |
| [subtitle-samples](https://github.com/ricklou2/subtitle-samples) | SRT / LRC / ASS subtitle and lyric samples for testing parsing and rendering |

---

## Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`

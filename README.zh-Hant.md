# 總覽

[English](README.md) · [简体中文](README.zh-Hans.md) · **繁體中文**

本倉庫只是索引：按類別列出全部專案，點名字直接進對應倉庫。這裡不放程式碼，也只有這幾個 README 檔案。英文版 `README.md` 是預設首頁，本檔案是它的繁體中文版。

**分類跳轉：** [網路晶片](#網路晶片) · [安卓手機 App](#安卓手機-app) · [安卓手錶 App](#安卓手錶-app) · [靜態編譯工具](#靜態編譯工具) · [其他專案](#其他專案) · [捐贈](#donate)

共 60 個專案。

---

## 網路晶片

交換機、PHY、PON 與廠商 SDK 的命令手冊、暫存器研究和控制面工具。

| 專案 | 說明 |
|---|---|
| [an758x-pon-docs](https://github.com/ricklou2/an758x-pon-docs) | Airoha AN7581 / AN7583 PON 線路、內建交換機與乙太網 PHY 命令手冊（諾基亞 XG-040G 光貓），三語 |
| [rtl8101-8125-8168-pcie-ethernet-research](https://github.com/ricklou2/rtl8101-8125-8168-pcie-ethernet-research) | RTL8101 / RTL8125 / RTL8168 PCIe 網絡卡家族深度手冊，附廠商驅動與 datasheet |
| [rtl815x-usb-ethernet-research](https://github.com/ricklou2/rtl815x-usb-ethernet-research) | RTL815x USB 乙太網：傳輸協議、免驅模型、暫存器速查、RTCT 與微碼 |
| [rtl8201-8211-8221-phy-research](https://github.com/ricklou2/rtl8201-8211-8221-phy-research) | RTL8201 / RTL8211 / RTL8221 六顆 PHY 的暫存器手冊、datasheet 與主線驅動 |
| [rtl8372n-switch-research](https://github.com/ricklou2/rtl8372n-switch-research) | RTL8372N / RTL8373 交換控制棧（RTK API + DAL）與板級膠水驅動；廠商 SDK 歸檔放在 Release 附件 |
| [rtl8198d-router-research](https://github.com/ricklou2/rtl8198d-router-research) | RTL8198D（RTL9607C 核）路由交換機控制面 diagshell 與檔案系統參考，基於 BPI-RT2 BSP |
| [rtl9617c-pon-research](https://github.com/ricklou2/rtl9617c-pon-research) | RTL9617C（Taurus）PON / 路由 SoC 交換控制面，debugfs 節點與完整命令參考 |
| [QCA-SSDK-Guide](https://github.com/ricklou2/QCA-SSDK-Guide) | 高通 SSDK 互動式 shell（ssdk_sh）三語命令參考與編譯指南，附核心交換驅動原始碼 |
| [MTK-Filogic-Utils-Guide](https://github.com/ricklou2/MTK-Filogic-Utils-Guide) | MediaTek Filogic MT798x 韌體內建工具（8021xd、mii_mgr、regs、switch 等）原始碼級指南 |
| [Openwrt-DSA-Control-Guide](https://github.com/ricklou2/Openwrt-DSA-Control-Guide) | MT7531 交換機 OpenWrt DSA 控制指南：標準工具、switchdev 特性表、驅動坑 |
| [mtk-switch-dsa](https://github.com/ricklou2/mtk-switch-dsa) | MT753x 使用者態交換機配置工具（MDIO netlink，不打核心補丁），附 aarch64 靜態二進位制 |

---

## 安卓手機 App

手機端應用、定製播放器與需要裝在手機上的模組。

| 專案 | 說明 |
|---|---|
| [ricklou-notes](https://github.com/ricklou2/ricklou-notes) | 本地優先的 Markdown 便籤，帶檔案瀏覽、備份恢復與置頂 |
| [audio-extractor](https://github.com/ricklou2/audio-extractor) | 從影片提取高音質音訊（MP3 / M4A / WAV / FLAC），基於 ffmpeg-kit |
| [easycopy](https://github.com/ricklou2/easycopy) | 離線螢幕取詞複製工具（無障礙服務），不聯網 |
| [VLC-Android-Next](https://github.com/ricklou2/VLC-Android-Next) | 定製 VLC：音軌切換、內嵌歌詞等增強 |
| [MPV-Android-Next](https://github.com/ricklou2/MPV-Android-Next) | 基於 libmpv 的手機版播放器 |
| [Ruffle-Android-32bit-Fix](https://github.com/ricklou2/Ruffle-Android-32bit-Fix) | 32 位 ARM 的 Ruffle（Flash / SWF）原生建置，修 Adreno GPU 驅動崩潰 |
| [lsusb-android](https://github.com/ricklou2/lsusb-android) | 靜態 lsusb 的圖形前端，內建四 ABI 原生二進位制 |
| [calculator](https://github.com/ricklou2/calculator) | Fossify 計算器去廣告定製版 |
| [calendar](https://github.com/ricklou2/calendar) | Fossify 日曆去廣告定製版，內建農曆與節假日 |
| [contacts](https://github.com/ricklou2/contacts) | Fossify 通訊錄去廣告定製版，姓名姓氏在前 |
| [gallery](https://github.com/ricklou2/gallery) | Fossify 相簿去廣告定製版，最高畫質與原系統播放器 |
| [messages](https://github.com/ricklou2/messages) | Fossify 簡訊去廣告定製版，帶字數統計 |
| [paint](https://github.com/ricklou2/paint) | Fossify 畫板去廣告定製版 |
| [phone](https://github.com/ricklou2/phone) | Fossify 撥號去廣告定製版，修撥號與鍵盤問題 |

---

## 安卓手錶 App

Wear OS 手錶端的應用與 Magisk / LSPosed 模組，多數在 OnePlus Watch 2 上驗證。

| 專案 | 說明 |
|---|---|
| [gps-test-watch](https://github.com/ricklou2/gps-test-watch) | 手錶 GNSS / GPS 測試，移植自 gpstest 3.10.6 |
| [wearos-heartrate-telnet](https://github.com/ricklou2/wearos-heartrate-telnet) | 心率資料經 TCP 10000 埠輸出，免 root |
| [watch-timesync](https://github.com/ricklou2/watch-timesync) | NTP / GPS 校時，設系統時間需 root |
| [watch-flashlight](https://github.com/ricklou2/watch-flashlight) | 全屏手電筒 + SOS，不佔相機、不要權限 |
| [MPV-Android-Watch](https://github.com/ricklou2/MPV-Android-Watch) | 圓表硬適配的 mpv 播放器 |
| [Ruffle-Android-Watch](https://github.com/ricklou2/Ruffle-Android-Watch) | 圓表版 Ruffle（Flash / SWF），32 位 ARM |
| [oplus-wear-tool](https://github.com/ricklou2/oplus-wear-tool) | 一加 / Oplus 手錶 LSPosed 工具箱，14 項開關（root + LSPosed） |
| [oplus-wear-virtualhome](https://github.com/ricklou2/oplus-wear-virtualhome) | 虛擬 Home 鍵，撥出 Oplus 全部應用列表，免 root |
| [oplus-wear-healthbackup](https://github.com/ricklou2/oplus-wear-healthbackup) | 健康資料 SQLCipher 鉤子 + 本地 CSV 備份（root + LSPosed） |
| [wear-nfc-reader](https://github.com/ricklou2/wear-nfc-reader) | Magisk 模組：手錶開啟 NFC 讀卡模式 |
| [wearos-webview-enable](https://github.com/ricklou2/wearos-webview-enable) | Magisk 模組：啟用 WebView 與門戶 WiFi 登入 |
| [wearos-tinkering-notes](https://github.com/ricklou2/wearos-tinkering-notes) | Wear OS 折騰筆記：root、Magisk、settings / appops / setprop 調整 |

---

## 靜態編譯工具

全靜態編譯的命令列小工具，丟進任何裝置就能跑，不依賴目標機的 libc。除特別標註外均為 x64 / x86 / arm64 / armhf 四架構。

| 專案 | 版本 | 建置目標 | 用途 |
|---|---|---|---|
| [busybox-static](https://github.com/ricklou2/busybox-static) | 1.38.0 | 八目標：Linux musl ×4 + Android NDK ×4 | 全套 Unix 工具 |
| [btop-static](https://github.com/ricklou2/btop-static) | 1.4.1 | 四架構：x64 / x86 / arm64 / armhf | 資源監視器 |
| [htop-static](https://github.com/ricklou2/htop-static) | 3.3.0 | 四架構 | 行程檢視器 |
| [fastfetch-static](https://github.com/ricklou2/fastfetch-static) | 2.57.1 | 四架構 | 系統資訊展示 |
| [nmap-static](https://github.com/ricklou2/nmap-static) | 7.95 | 四架構 | 埠與主機掃描 |
| [tcpdump-static](https://github.com/ricklou2/tcpdump-static) | 4.99.5 | 四架構 | 抓包 |
| [arp-scan-static](https://github.com/ricklou2/arp-scan-static) | 1.10.0 | 四架構 | 區域網 ARP 掃描 |
| [nano-static](https://github.com/ricklou2/nano-static) | 8.7（ncurses 6.4） | 八目標 | 終端文字編輯器 |
| [minicom-static](https://github.com/ricklou2/minicom-static) | 2.12-dev | 四架構 | 串列埠終端 |
| [parted-static](https://github.com/ricklou2/parted-static) | 3.6 | 四架構 | 分割槽工具 |
| [lshw-static](https://github.com/ricklou2/lshw-static) | B.02.20 | 四架構 | 硬體資訊 |
| [lspci-static](https://github.com/ricklou2/lspci-static) | pciutils 3.13.0 | 四架構 | PCI 裝置列表 |
| [lsusb-static](https://github.com/ricklou2/lsusb-static) | usbutils 017 + libusb 1.0.27 | 八目標 | USB 裝置列表 |
| [bfs-static](https://github.com/ricklou2/bfs-static) | 4.0.4 | 四架構 | 檔案搜尋 |
| [highlight-static](https://github.com/ricklou2/highlight-static) | 3.43 | 四架構 | 原始碼語法高亮 |

---

## 其他專案

協議逆向、反編譯研究、跨平台小工具與素材樣本。

| 專案 | 說明 |
|---|---|
| [xinyi-xy-la01-ble-protocol](https://github.com/ricklou2/xinyi-xy-la01-ble-protocol) | 信藝 XY-LA01 解碼板（傑理方案）BLE 控制協議逆向 |
| [xposed-edge-pro-8.0.1-decompiled](https://github.com/ricklou2/xposed-edge-pro-8.0.1-decompiled) | Xposed Edge Pro 8.0.1 反編譯（jadx + apktool），僅供研究 |
| [lywsd02mmc-read](https://github.com/ricklou2/lywsd02mmc-read) | 米家溫濕度計 Pro（LYWSD02MMC）跨平台 BLE 讀取，不走雲端 |
| [logd-disable](https://github.com/ricklou2/logd-disable) | 通用 Magisk 模組，關閉 Android logd，裝置無關 |
| [disable-android-verify](https://github.com/ricklou2/disable-android-verify) | 關閉 Android 17 開發者校驗，兩個包名變體，僅測試用 |
| [mihome-ble-gatt-logger](https://github.com/ricklou2/mihome-ble-gatt-logger) | LSPosed 模組：記錄米家 BLE GATT 通訊與加解密（僅測試用） |
| [nfc-hce-uid-changer](https://github.com/ricklou2/nfc-hce-uid-changer) | 執行時不重啟改 HCE UID（NCI CORE_SET_CONFIG），附完整 Java 原始碼 |
| [subtitle-samples](https://github.com/ricklou2/subtitle-samples) | SRT / LRC / ASS 字幕與歌詞樣本，用於測試解析與渲染 |

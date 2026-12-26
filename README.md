# TNB Kali NetHunter Kernel for Poco X2 / Redmi K30 4G (`phoenix` / `phoenixin`)

**Author:** TechyNoob  
**Kernel Version:** `4.14.357-tnb-nethunter`  
**SoC:** Qualcomm Snapdragon 730G (`sm6150` / `sdmmagpie`)  
**Supported Devices:** Poco X2 (`phoenixin` / `phoenix_in`) & Redmi K30 4G (`phoenix`)  
**Supported Android Versions:** Android 16 (and Android 17 custom ROMs)

---

## Features
- **Wi-Fi Packet Injection & Monitor Mode:**
  - `mac80211` / `cfg80211` monitor & injection patches (`CONFIG_MAC80211=y`, `CONFIG_CFG80211_WEXT=y`)
  - Qualcomm `qcacld-3.0` internal Wi-Fi monitor & injection patchset
- **External USB Wi-Fi Adapters (OTG):**
  - Realtek `rtl88xxau` 5.6.4.2 (`RTL8812AU` / `RTL8821AU` / `RTL8814AU`, built-in)
  - Realtek `rtw88` (`RTL8822BU` / `RTL8822CU` / `RTL8821CU` / `RTL8723DU`)
  - Realtek `rtl8xxxu` (`RTL8188EU` / `RTL8188FU` / `RTL8192CU` / `RTL8723AU` / `RTL8723BU`)
  - Atheros `ath9k_htc` & `carl9170`
  - Ralink `rt2800usb` (`RT33XX` / `RT35XX` / `RT53XX` / `RT55XX`)
  - Realtek `rtl8187` & ZyDAS `zd1211rw`
- **USB Gadget / BadUSB / HID:**
  - ConfigFS USB HID (`CONFIG_USB_CONFIGFS_F_HID=y`, `CONFIG_HIDRAW=y`, `CONFIG_UHID=y`) for DuckHunter & HID attacks
  - RNDIS, CDC ACM, ECM, NCM, and Mass Storage USB gadgets
- **Bluetooth Arsenal (External USB BT Adapters via OTG):**
  - `CONFIG_BT_RFCOMM=y`, `CONFIG_BT_BNEP=y` (with MC/Proto filters), `CONFIG_BT_HIDP=y`, `CONFIG_BT_HCIBTUSB=y` (`BCM`, `RTL`, and TP-Link UB500 support), `CONFIG_BT_HCIVHCI=y`
  - *Note:* Internal Qualcomm WCN3990 Bluetooth uses Android's userspace HAL over SLIMbus; use an external USB Bluetooth adapter via OTG for raw BlueZ tools.
- **External USB NFC Readers:**
  - `CONFIG_NFC=y`, `CONFIG_NFC_NCI=y`, `CONFIG_NFC_HCI=y`, `CONFIG_NFC_PN533_USB=y` (e.g. ACR122U) alongside internal `CONFIG_NFC_NQ=y`
- **CAN Bus / Car Hacking:**
  - `CONFIG_CAN=y`, `CONFIG_CAN_RAW=y`, `CONFIG_CAN_BCM=y`, `CONFIG_CAN_GW=y`, `CONFIG_CAN_VCAN=y`, `CONFIG_CAN_SLCAN=y`
  - USB-to-CAN adapters: `gs_usb` (CANable), PEAK, EMS, Kvaser, 8devices, Microchip (`mcba_usb`)
- **Android 16/17 Compatibility:**
  - Preserves eBPF (`CONFIG_BPF_SYSCALL`, `CONFIG_CGROUP_BPF`), FBE (`CONFIG_FS_ENCRYPTION`), `CONFIG_ION`, `CONFIG_SELINUX`, `CONFIG_AUDIT`, BinderFS, and Seccomp.

---

## Installation (AnyKernel3)
> **Warning:** Always back up your current `boot.img` and `dtbo.img` in TWRP/OrangeFox (or via `adb`) before flashing!

1. Download the latest `TNB-NetHunter-sm6150-4.14.357-*.zip` from the [Releases](../../releases) page.
2. Reboot to **TWRP / OrangeFox** recovery.
3. Flash the AnyKernel3 `.zip` file (no need to wipe data).
4. Reboot to system and verify in **Settings → About phone → Kernel version** or `uname -a`.

---

## Source Code
- Kernel source (`nethunter` branch): [`TechyNoob18/tnb-kernel-sm6150` (`nethunter`)](https://github.com/TechyNoob18/tnb-kernel-sm6150/tree/nethunter)

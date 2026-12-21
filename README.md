# ASUS VivoBook A412FA - OpenCore EFI (macOS Sonoma)

OpenCore EFI configuration for the **ASUS VivoBook A412FA** (also compatible with similar **X412FA** variants) running **macOS Sonoma**.

> **Disclaimer:** Use this EFI at your own risk. Always keep a backup of your working EFI on a separate USB drive before making changes.

---

## 💻 Hardware Specifications

| Component | Specification |
| :--- | :--- |
| **Model** | ASUS VivoBook A412FA |
| **CPU** | Intel Core i3-8145U (Whiskey Lake, 2 Cores / 4 Threads) |
| **iGPU** | Intel UHD Graphics 620 |
| **RAM** | 4 GB DDR4 (Onboard) |
| **Storage** | 256 GB NVMe SSD |
| **Audio** | Realtek ALC256 |
| **Wi-Fi / Bluetooth** | Realtek RTL8822BE |
| **Display** | 14" FHD / HD *(Update to match your panel)* |
| **Trackpad** | I2C HID Trackpad |

---

## ⚙️ Software & Bootloader

* **macOS Version:** macOS Sonoma 14.x
* **Bootloader:** OpenCore **1.0.9** (Release)
* **SMBIOS:** `MacBookPro15,2`

---

## ✅ What Works & ❌ What Doesn't

### Working
* [x] **Graphics Acceleration:** Intel UHD Graphics 620 (Full QE/CI)
* [x] **Wi-Fi:** Working via JoMei9019's `AirportRTW` fork + **OpenCore Legacy Patcher (OCLP)** root patches (occasional minor drops, otherwise stable for daily use)
* [x] **Internal Audio:** Built-in speakers work via `AppleALC` (Realtek ALC256, `layout-id = 41`)
* [x] **Keyboard & Function Keys:** Volume and screen brightness shortcuts
* [x] **Trackpad:** Multi-touch gestures via `VoodooI2C`
* [x] **USB Ports:** USB-A and USB-C ports (plus Android USB tethering via `HoRNDIS`)
* [x] **Battery Status:** Accurate percentage and charging status

### Not Working / Untested
* [ ] **Bluetooth:** Not supported on the Realtek RTL8822BE card
* [ ] **External Audio:** 3.5mm headphone jack / external audio output not working
* [ ] **Webcam:** Untested / likely not working

---

## 🚀 How to Use This EFI

1. **Download** the latest ZIP from the [Releases](../../releases) page (or clone this repository) and extract the `EFI` folder.
2. **Generate your own SMBIOS (Required):**
   * Personal serial numbers have been removed from `config.plist`.
   * Download **GenSMBIOS** (`corpnewt/GenSMBIOS` on GitHub) and generate new serials for **`MacBookPro15,2`**.
   * Open `EFI/OC/config.plist` using **ProperTree** (`corpnewt/ProperTree` on GitHub) and paste your generated values under `PlatformInfo -> Generic`:
     * `MLB`
     * `ROM`
     * `SystemSerialNumber`
     * `SystemUUID`
3. **BIOS Settings:**
   * Disable **Fast Boot**
   * Disable **Secure Boot**
   * Set **SATA Mode** to **AHCI**
   * Disable **VT-d** *(or keep `DisableIoMapper` enabled in `config.plist`)*
4. **Copy the `EFI` folder** to your USB installer or internal drive's EFI partition and boot into macOS.
5. **Enable Wi-Fi with OpenCore Legacy Patcher (Required after install):**
   * Because macOS Sonoma removed legacy Wi-Fi drivers, `AirportRTW` requires root patching to work.
   * Download **OpenCore Legacy Patcher** (`dortania/OpenCore-Legacy-Patcher` on GitHub).
   * Open OCLP, click **Post-Install Root Patch**, apply the **Modern Wireless** patch, and reboot. *(Note: You will need to re-run Post-Install Root Patch after every macOS system update).*

---

## 🙏 Credits
* **Acidanthera** (`acidanthera` on GitHub) for OpenCore and essential kexts (`Lilu`, `VirtualSMC`, `WhateverGreen`, `AppleALC`, etc.).
* **JoMei9019** (`JoMei9019-real/AirPort-RTW` on GitHub) for the `AirportRTW` Realtek Wi-Fi driver.
* **Dortania** (`dortania.github.io/OpenCore-Install-Guide`) for the OpenCore Install Guide and **OpenCore Legacy Patcher**.

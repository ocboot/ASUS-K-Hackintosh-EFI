# ASUS K — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-2-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **ASUS K** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ASUS K45 Series** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-K-Hackintosh-EFI/releases/download/latest/ASUS-K45-Series-EFI.7z) · [Details](https://ocboot.com/asus-k45-series-efi/) |
| **ASUS K46 Series** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-K-Hackintosh-EFI/releases/download/latest/ASUS-K46-Series-EFI.7z) · [Details](https://ocboot.com/asus-k46-series-efi/) |

## Model Notes & BIOS Settings

### ASUS K45 Series

Older laptops are actually harder to Hackintosh nowadays. First, do not replace the display panel, or macOS will fail to boot/install.

The 3rd-gen CPU only supports up to macOS 10.15.7; newer versions are unsupported and perform poorly even if forced.

The stock AR9485 Wi-Fi card is unsupported; replacing it with an Intel or OOB Broadcom Wi-Fi card is recommended.

One USB port does not work.

### ASUS K46 Series

Supports up to macOS Catalina 10.15. The Wi-Fi card has been replaced with an OOB Broadcom card, as the stock card is unsupported.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/ASUS-K-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.

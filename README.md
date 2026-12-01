# LG Laptop — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-3-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **LG Laptop** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **LG gram 2018 Z980 Z990** | - | - | macOS | [Download 7z](https://github.com/ocboot/LG-Laptop-Hackintosh-EFI/releases/download/latest/LG-gram-2018-Z980-Z990-EFI.7z) · [Details](https://ocboot.com/lg-gram-2018-z980-z990-efi/) |
| **LG gram Z90N** | - | - | macOS | [Download 7z](https://github.com/ocboot/LG-Laptop-Hackintosh-EFI/releases/download/latest/LG-gram-Z90N-EFI.7z) · [Details](https://ocboot.com/lg-gram-z90n-efi/) |
| **LG Ultra PC 17U70N R AAS7U1** | - | - | macOS | [Download 7z](https://github.com/ocboot/LG-Laptop-Hackintosh-EFI/releases/download/latest/LG-Ultra-PC-17U70N-R-AAS7U1-EFI.7z) · [Details](https://ocboot.com/lg-ultra-pc-17u70n-r-aas7u1-efi/) |

## Model Notes & BIOS Settings

### LG gram 2018 Z980 Z990

Compatible with:

LG gram 2018 13 / 14 / 15 / 17 Z990 GA56J

LG gram 2018 13 / 14 / 15 / 17 Z980 G.AA53C

Modify BIOS settings (press F2 at boot to enter BIOS, then press Ctrl + Alt + F7 to unlock hidden BIOS options):

BIOS -> Main -> Boot Features:

- CMS Support [No]
- Quick Boot [Disabled]

BIOS -> Advanced -> Intel Advanced Menu -> Power&Performance-CPU Power Management Control:

- CFG Lock [Disabled]

BIOS -> Advanced -> System Agent(SA) Configuration:

- VT-d [Disabled]
- Above 4GB MMIO BIOS assignment [Enabled]

BIOS -> Advanced-System Agent(SA) Configuration -> Graphics Configuration:

- DVMT Pre-Allocated [64M]

BIOS -> Advanced -> Platform Settings:

- System Time and Alarm Sourse [Legacy RTC]

Installation may fail if these BIOS settings are not applied.

### LG gram Z90N

Hackintosh for LG gram 17Z90N (10th Gen Ice Lake i7-1065G7, 17-inch 2K display, 24GB RAM). Only suitable for macOS Monterey; verified on 12.6.8.

Be sure to check the BIOS settings guide in the EFI package carefully, otherwise it will fail to boot into macOS. Not recommended for beginners to install on their own.

Press F2 at boot to enter BIOS, then press Ctrl + Alt + F7 to unlock hidden BIOS options.

BIOS -> Advanced -> System Agent (SA) Configuration -> Graphics Configuration: DVMT Pre-Allocated [160M]

That's the only setting you need to change; everything else can basically stay at default.

Compatible with: 17Z90N V.AA75A1, 17Z90N V.AA77C.

### LG Ultra PC 17U70N R AAS7U1

17U70N-R.AAS7U1

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/LG-Laptop-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.

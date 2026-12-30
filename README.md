# Holool Dental downloads

This public repository distributes Holool Dental for Windows and Linux Mint. It also provides the update feed for both platforms.

- **Windows x64** — [Open the latest stable release](https://github.com/MohamedFadlala/holool-hms-dental-releases/releases/latest) and download the file ending in `-Setup.exe`. The 0.1.1 installer is unsigned. Check the SHA-512 against `release-info.json`.
- **Linux Mint 22.x x64** — [Open the Mint 0.1.1 release](https://github.com/MohamedFadlala/holool-hms-dental-releases/releases/tag/linux-v0.1.1) and download `install-mint.sh` or the self-contained `Holool-HMS-Mint-0.1.1-setup.sh`. Review the script and run `bash install-mint.sh` or `bash Holool-HMS-Mint-0.1.1-setup.sh` as your normal desktop user on a dedicated workstation. The installer requests sudo and configures hotspot networking, firewall rules and desktop startup. The selected Wi-Fi adapter will disconnect. The Mint channel uses `linux-v` prerelease tags to keep the Windows feed separate.

## Before installation

The dental version has reset to 0.1.1. Existing 0.1.27 hosts will not automatically downgrade. The Mint installer is for fresh installations and refuses to overwrite an existing server.

This edition uses the same installation and data locations as general Holool HMS. Do not install it over a hospital deployment. Back up existing dental data before an upgrade. Activation is required. Older builds that use the hospital release feed cannot switch automatically.

Windows capture requires the manufacturer's TWAIN driver. Linux capture requires a supported 16-bit grayscale SANE backend or a separately supplied vendor adapter. Verify compatibility, calibration and image fidelity on the actual sensor before clinical use. Original PNG and JPEG import is available without a driver.

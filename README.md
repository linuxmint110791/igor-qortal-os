# IgorCoin-Qortal OS

**IgorCoin-Qortal OS** is an x86_64 Arch Linux live image built from the current official Arch Linux repositories and the upstream Archiso `releng` profile.

The goal is a Qortal-centred KDE desktop. No general-purpose web browser (including Brave or Firefox) is installed. Qortal Hub is the primary network interface.

## Download one file

**[Latest rolling ISO — GitHub Releases](https://github.com/linuxmint110791/igor-qortal-os/releases/tag/rolling)**

The release provides one compressed image file:

- `igorcoin-qortal-os.iso.zst` — the complete ISO in one download.
- `igorcoin-qortal-os.iso.zst.sha256` — checksum of the downloaded compressed file.
- `igorcoin-qortal-os.iso.sha256` — checksum of the ISO after decompression.

Decompress and verify:

```bash
zstd -d igorcoin-qortal-os.iso.zst -o igorcoin-qortal-os.iso
sha256sum --check igorcoin-qortal-os.iso.sha256
```

The checksum must report `OK`. Then write the resulting `.iso` file to a USB drive using a suitable image writer. Writing an image erases the selected USB drive.

The original uncompressed ISO and both checksums are also stored in the GitHub Actions build artifact for 90 days. The release download itself is a single compressed file, not numbered parts.

## Qortal-centred KDE desktop

- Official Arch Linux repositories and package signatures.
- KDE Plasma desktop with SDDM login.
- No Brave, Firefox, or other general-purpose browser package is included.
- Qortal Hub is included as a native AppImage and appears in the application menu.
- NetworkManager, Wi-Fi firmware, PipeWire audio, and Bluetooth support.
- Manjaro-derived Calamares graphical installer, adapted for the Archiso squashfs layout and GRUB.
- A desktop installer shortcut launches Calamares; the installer provides graphical partitioning, locale, keyboard, user setup, and bootloader steps.

This is a Qortal-centred KDE live environment, not a browser-based desktop. The live ISO can be used to test the desktop before installing IgorCoin-Qortal OS to disk. The Calamares configuration is adapted from Manjaro's Calamares configuration; Manjaro-specific image placeholders and hardware-detection steps are not copied unchanged.

## Qortal installer

The existing upstream Qortal installer wrapper is preserved in `scripts/install-qortal.sh` and copied unchanged into the live image as:

```bash
igorcoin-qortal-install
```

It downloads and runs the official Qortal Linux installer from `https://link.qortal.dev/linux-script` when the user explicitly starts it. The first-time Core installation remains an explicit action; the ISO does not silently install or initialize a wallet.

## Qortal login integration

After the user has installed Qortal Core once and the Core start script exists at `~/qortal/start.sh`, desktop login runs `igorcoin-qortal-session`. It starts the local Core if it is not already running, then opens the native Qortal Hub AppImage. The Core log is written to `~/.local/state/igorcoin-qortal/core.log`.

Qortal Hub is the central interface for the Qortal network. Its local-node features require the local Core to be installed and running. Wallet unlock and account authentication are not bypassed: users must unlock their Qortal account inside Qortal Hub when required. Linux login does not expose or automatically unlock wallet secrets.

## Rolling-release details

- Daily ISO rebuild from current official Arch repositories.
- Full package refresh with `pacman -Syu` inside the clean Arch build container.
- ISO and compressed archive integrity checks.
- SHA-256 verification before publishing.
- Failed builds do not replace the previous successful `rolling` release.
- The release workflow publishes one compressed ISO file and fails rather than silently publishing split parts if the file exceeds GitHub's 2 GB asset limit.

The daily job updates the downloadable ISO; it does not remotely update an already installed computer. On an installed Arch system, use the normal full system upgrade command:

```bash
sudo pacman -Syu
```

Arch is a rolling-release distribution. Read Arch news before large upgrades and keep backups.

## Security and status

This is an experimental community image, not an official Arch Linux release. The ISO uses upstream Archiso boot components and does not currently provide a signed Secure Boot chain. Secure Boot may need to be disabled to boot it.

A successful build and checksum do not replace testing on a UEFI virtual machine and physical hardware. Always review the build logs and verify the checksum before installation.

## Project links

- Source: https://github.com/linuxmint110791/igor-qortal-os
- Latest rolling ISO: https://github.com/linuxmint110791/igor-qortal-os/releases/tag/rolling
- All releases: https://github.com/linuxmint110791/igor-qortal-os/releases
- Build status: https://github.com/linuxmint110791/igor-qortal-os/actions/workflows/build-igorcoin-qortal.yml

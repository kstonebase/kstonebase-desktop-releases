# Kstonebase Desktop

Downloads of Kstonebase Desktop, the app of [Kstonebase](https://kstonebase.com) for your computer.

- **System:** Ubuntu 24.04 LTS and 26.04 LTS, 64-bit (x64).
- **Download:** the newest version is under [Releases](../../releases/latest).

## Install

1. Download the `.deb`, `SHA256SUMS` and `SHA256SUMS.asc` of the same release into one folder.
2. Check that they come from Kstonebase:

   ```bash
   curl -fsSO https://kstonebase.com/desktop/kstonebase-desktop-release-key.asc
   gpg --import kstonebase-desktop-release-key.asc
   gpg --verify SHA256SUMS.asc SHA256SUMS
   sha256sum --check --ignore-missing SHA256SUMS
   ```

   The signature must be good, and the primary key fingerprint must be:

   `8315 0E17 EE83 B33F B302 C735 95E5 D435 B0B9 EB5F`

3. Install it:

   ```bash
   sudo apt install ./kstonebase-desktop_*_amd64.deb
   ```

The app does not update itself. To get a newer version, download and install it in the same way. Your settings stay.

This repository has only the packages. For help, write to support@kstonebase.com.

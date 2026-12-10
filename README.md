# KWin Old Wobbly Windows (Fedora COPR)

A custom build of KDE Plasma's `kwin` for Fedora that reverts the Wobbly Windows physics changes introduced in Plasma 6.8.4, restoring the classic animation behavior.

## Installation (Fedora)

1. Enable the COPR repository:
   ```bash
   sudo dnf copr enable dawid205/kwin-old-wobblywindows
   ```

2. Update/reinstall KWin from this repository:
   ```bash
   sudo dnf upgrade --refresh
   ```
   *(If you already have the same KWin version installed from the official Fedora repos, force a switch to the COPR package using:)*
   ```bash
   sudo dnf distro-sync --repo="*dawid205:kwin-old-wobblywindows*"
   ```

3. Log out and log back in (or reboot) to apply the changes.

## Revert to Official Fedora KWin

If you ever want to go back to the default Fedora KWin package:

```bash
sudo dnf copr disable dawid205/kwin-old-wobblywindows
sudo dnf distro-sync kwin*
```

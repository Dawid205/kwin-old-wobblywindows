# KWin Old Wobbly Windows physics (Fedora COPR)

A custom build of KDE Plasma's `kwin` for Fedora that reverts the Wobbly Windows physics changes introduced in Plasma 6.8.4, restoring the classic animation behavior.

*note: When kde releases a newer version of kwin before this COPR repository is rebuilt, a regular system update for example (`dnf upgrade`) may temporarily revert KWin to the official version until the COPR build catches up.*

## Installation (Fedora)

1. Enable the COPR repository:
   ```bash
   sudo dnf copr enable dawid205/kwin-old-wobblywindows
   ```

2. Update/reinstall KWin from this repository:
   ```bash
   sudo dnf upgrade --refresh
   ```

3. Log out and log back in (or reboot) to apply the changes.

## Revert to Official Fedora KWin

If you ever want to go back to the default Fedora KWin package:

```bash
sudo dnf copr disable dawid205/kwin-old-wobblywindows
sudo dnf distro-sync kwin*
```

## Build Status & Transparency
All packages are built publicly on Fedora COPR from official Fedora sources with only `revert-wobbly.patch` applied:
* **Fedora COPR:** [dawid205/kwin-old-wobblywindows](https://copr.fedorainfracloud.org/coprs/dawid205/kwin-old-wobblywindows/builds/)

[![Copr build status](https://copr.fedorainfracloud.org/coprs/dawid205/kwin-old-wobblywindows/package/kwin/status_image/last_build.png)](https://copr.fedorainfracloud.org/coprs/dawid205/kwin-old-wobblywindows/package/kwin/)

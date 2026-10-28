# Coffer on Linux

Coffer runs on 64-bit Linux and works like the Windows version, with a few differences.

## Which download

From the [newest release](https://github.com/ItIsMrDanish/Coffer/releases/latest):

- **`coffer_<version>_amd64.deb`** for Ubuntu, Debian, Linux Mint, Pop!_OS and other systems based on them. Open it
  with your software installer, or run:

  ```
  sudo apt install ./coffer_<version>_amd64.deb
  ```

  **Use the .deb on Ubuntu 24.04 and newer.** It comes with the AppArmor profile that lets Coffer's sandbox start
  there.

- **`Coffer-<version>.AppImage`** for any other distribution. Make it executable (`chmod +x Coffer-<version>.AppImage`,
  or Properties → *Allow executing as a program*) and run it.

  Ubuntu 24.04 and newer block the sandbox that AppImages of apps like Coffer need, so the AppImage may not start
  there. That isn't a fault in your download: use the .deb.

## What's different on Linux

- **The start key is always on.** Linux has no safe place that every desktop provides for an app's master key, so
  your start key is what keeps the vault locked. You choose it the first time Coffer opens, and it can't be turned
  off. Make a **recovery key** too (Settings → Security): see [Keys and the recovery key](Keys-and-the-recovery-key).
- **No hiding from screenshots.** Linux doesn't let apps hide from screenshots and screen sharing, so that setting
  isn't there.
- **Locking with the screen** works where your desktop tells apps that the screen is locked (most do). Locking on sleep
  and after a while without input work as usual.
- **Updates:** Coffer still checks GitHub for a new version when it starts. When there is one, *Release page* opens it,
  and you download the new .deb or AppImage there. Your vault and settings are kept.
- **Start with system** adds Coffer to your desktop's autostart. *Minimised* needs a tray icon area: on GNOME that
  takes the *AppIndicator* extension. Without it, open Coffer from the app menu.
- File names in some texts read "your file manager" instead of "File Explorer"; that's all.

## Where Coffer keeps things

The vault and settings are in `~/.local/share/Coffer`, readable only by your user. Files you open in another program
are put in a private temporary folder, and wiped again when you're done with them. Uninstalling Coffer keeps the vault;
delete that folder (and any backups) to remove everything.

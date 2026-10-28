# FAQ and troubleshooting

## Installing and updating

**Windows says "Windows protected your PC".**
The installer from GitHub isn't code-signed. Click **More info → Run anyway**. The Microsoft Store version doesn't
show this.

**How do I update?**
The GitHub version checks for a new version when it starts. When there is one, the gear in the side bar gets a green
dot, and **Settings → General** offers *Download and install*, which checks the download before starting it. The
Microsoft Store updates its version by itself. Your vault and settings are always kept.

**I have both the GitHub and the Store version. Where are my files?**
They keep separate vaults. To move files from one to the other, back up in one and restore in the other: see
[Backups and moving to a new PC](Backups-and-moving-to-a-new-PC).

**The AppImage doesn't start on Ubuntu.**
Ubuntu 24.04 and newer block the sandbox it needs. Use the .deb instead: see [Coffer on Linux](Coffer-on-Linux).

## Keys and access

**I forgot my start key or a folder's access key.**
Use your recovery key: *Forgot your start key?* on the lock screen, or *Forgot the access key?* in the folder. Without
the recovery key, there is no way to open them. See [Keys and the recovery key](Keys-and-the-recovery-key).

**I reinstalled Windows (or got a new PC). Can I open my vault?**
Yes, with your start key or recovery key and a backup (or the old vault folder): see
[Backups and moving to a new PC](Backups-and-moving-to-a-new-PC).

**Can you (the developer) open my vault or reset my key?**
No. Nothing about your vault ever leaves your PC, and there is no backdoor.

## Files

**Where are my files on disk?**
In the vault folder (shown in Settings → Other → About), encrypted, and without readable names. Open them through
Coffer. To get a normal copy, select the files and choose **Export**.

**I deleted a file by mistake.**
Look in **Recently removed** (bottom of the side bar), and choose *Put Back*. **Ctrl+Z** also undoes the last removal.
How long removed files are kept is set in Settings → Backup.

**Does Coffer upload my files or use them for AI?**
No. Everything, including recognising tags, sorting by Similar and reading watermarks, runs on your PC with models
built into Coffer. See the [privacy policy](https://github.com/ItIsMrDanish/Coffer/blob/main/PRIVACY.md).

**How do I remove everything?**
Uninstalling keeps your vault so nothing is lost by accident. To remove everything, delete the vault folder shown in
Settings → Other → About, and any backups you made.

**A watched folder doesn't add my files.**
- Coffer must be open and unlocked. Files that arrived meanwhile are added as soon as it is.
- A file is only added once it has stopped changing, so downloads still in progress wait.
- Temporary and hidden files (`.crdownload`, `.part`, `~$…`, names starting with a dot) are skipped.
- A folder on a drive that isn't connected shows *Can't be found* in Settings → General, and carries on when the drive
  is back.

## Display and speed

**Coffer is black in screenshots or when I share my screen.**
*Hide Coffer* is on (Settings → Security). Click the eye in the status bar, or press **Ctrl+Shift+H**, to show it for
a while.

**The window is blank, flickers, or other programs stutter while Coffer works.**
Set **Settings → General → Hardware Acceleration** to *Reduced*, or to *Off* (needs a restart). If the window stays
blank so you can't reach Settings, start Coffer with `--no-gpu` (for example in a shortcut's *Target*).

**The first duplicate check or the Similar sort takes a long time.**
The first time, Coffer reads every image and video once (videos take longest). After that, only new files are read.
Both run in the background: the **Activity** button in the status bar shows the progress, and you can keep working.

## Something else

Click **Report a bug or issue** at the bottom of Coffer's side bar. It opens a form on GitHub with your Coffer version
filled in, and can add details about your PC (you see them first; never file names or keys). Or open an
[issue](https://github.com/ItIsMrDanish/Coffer/issues) directly.

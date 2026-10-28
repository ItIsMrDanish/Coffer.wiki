# Backups and moving to a new PC

## Why back up

Coffer's encryption keeps others from reading your files, but it can't stop a broken drive, a lost PC or an
accidentally deleted folder. A backup on another drive can.

## Set up a backup

1. Open **Settings → Backup** and click **Choose…** next to *Backup location*. Pick an external drive, another disk, or
   a synced folder. Coffer makes a **Coffer Backup** folder there.
2. Click **Back up now**. The first backup copies everything; after that, only new and changed files are copied.
3. Choose how often:
   - **When I choose**: you click *Back up now* yourself. *Remind me after* makes the status bar remind you when the
     last backup is older than a week (or another time you pick).
   - **Automatically**: while Coffer is open and the backup drive is connected, it backs up changes, at most once an
     hour.

The backup is **still encrypted**, just like the vault, so it's safe on a USB drive or in a synced folder.

**Check the backup** from time to time. *Quick check* makes sure every file is there and complete. *Check every file*
also decrypts each one. A damaged copy is copied again by the next backup.

Files you delete for good leave the backup the next time it runs. **Remove…** next to the backup location stops
backing up there. You can keep the backup, or delete it too (you type *delete backup* to confirm).

> **Important:** a backup of a vault **without a start key and without a recovery key** can only be opened by the
> Windows installation that made it. Coffer warns you about this in the backup check. Make a recovery key (Settings →
> Security), or set a start key, so the backup can be restored anywhere.

## Restore a backup

**Settings → Backup → Restore from a backup…**, then pick the backup folder (or the folder that contains *Coffer
Backup*). Coffer shows when the backup was made and asks you to confirm.

- The backup is first copied next to your vault. Your vault is only swapped once that copy is complete.
- Your current vault isn't deleted. It's kept beside the restored one as *"… (before restore …)"* until you delete it
  yourself.
- Anything added after the backup was made won't be in it.
- Coffer restarts when it's done. Don't close it while it restores.

## Move to a new PC (or after reinstalling Windows)

1. **On the old PC:** make sure you have a **recovery key** or a **start key**. Then make a fresh backup to an external
   drive.
2. **On the new PC:** install Coffer and open it.
3. Go to **Settings → Backup → Restore from a backup…** and pick the backup on the drive.
4. After Coffer restarts, enter your **start key**, or use the **recovery key** when asked. Without a start key, the
   vault is then protected by Windows for your account on the new PC.

The same steps move your vault between the **GitHub version and the Microsoft Store version** of Coffer, which keep
separate vaults.

## Move the vault to another drive

**Settings → Backup → Move vault…** puts the whole vault in another folder or drive, for example when C: is getting
full. Coffer copies the vault into a *Coffer Vault* folder there and decrypts every file to check the copy. Only then
does it delete the old one and restart. Make sure there's enough free space first. Coffer can't be closed while it
moves.

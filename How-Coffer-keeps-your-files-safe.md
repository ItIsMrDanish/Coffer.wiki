# How Coffer keeps your files safe

This page explains how Coffer protects your files, and just as importantly, what it can't protect against.

## The short version

- Every file you add is **encrypted** and stored in Coffer's vault folder. In File Explorer, the vault is just
  unreadable data: no file names, no types, no thumbnails.
- Without a start key, Windows itself protects the vault, so it only opens on **your Windows account on this PC**. A
  **start key** adds a password and makes the vault portable to other PCs.
- **Folders with an access key** are encrypted with that key as well. Their files can't be read until the folder is
  unlocked, not even by someone using your Windows account while Coffer is open.
- Coffer works **offline**. Nothing about your vault is ever sent anywhere. See the
  [privacy policy](https://github.com/ItIsMrDanish/Coffer/blob/main/PRIVACY.md).

## How the encryption works

**Each file has its own key.** When you add a file, Coffer makes a random 256-bit key for it and encrypts the
contents with **AES-256-GCM**, in 1 MiB pieces. Each piece is checked when it's read back, so a damaged or changed file
is noticed. Because the pieces can be read separately, videos can be played and skipped through without anything
decrypted ever being written to disk. The file's name, type and thumbnail are encrypted too, with keys made from the
file's own key.

**The file keys are locked with the vault's master key.** How the master key itself is protected depends on your
setup:

- **No start key (Windows):** the master key is protected by Windows (DPAPI) for your Windows account. Coffer opens
  by itself when you're signed in, but the vault can't be opened on another account or another PC, or after Windows is
  reinstalled, without the recovery key.
- **With a start key:** the master key is locked with your start key through **scrypt** (N = 2¹⁷, r = 8). This is a
  deliberately slow calculation that makes guessing keys expensive. A vault with a start key can be opened on any PC
  that has Coffer, by whoever knows the key. On Linux, a start key is always required.

**Folders with an access key** get their own key pair (**X25519**). The folder's private key is locked with its
access key. Files in the folder are encrypted *only* for that folder (not for the master key), and that includes files
that are in it through Auto Add. So without the access key, the master key alone can't open them. A file in several
locked folders opens when any one of them is unlocked.

**The recovery key** is a 24-character code. It can open the vault's master key and every locked folder's key. That's
why it works when you forget a key, and why anyone who has it can do the same. See
[Keys and the recovery key](Keys-and-the-recovery-key).

## Other protections

- On Windows, the vault folder is hidden and its permissions are limited to your account (and the system). On Linux,
  only your user can open Coffer's folders.
- Wrong keys are slowed down after a few attempts.
- Temporary copies for other programs are kept in a private folder and wiped when you're done with them: when the
  program is closed, when Coffer locks, when their folder locks, and at the next start at the latest.
- Coffer can **lock by itself** when Windows locks, when the PC sleeps, or after a while without input
  (Settings → Security).
- On Windows, Coffer can **hide from screenshots and screen sharing**, so it shows as black until you choose to show it.
- Deleting a file *for good* removes its encrypted copy and its key, so it can't be read again. Originals Coffer
  deletes for you are overwritten first.

## What Coffer can't protect against

Being honest about the limits matters for an app like this:

- **A forgotten key means lost files.** There is no backdoor, not even for the developer. Without the start key or
  the recovery key, a vault with a start key can't be opened. The same goes for a locked folder without its access key
  or the recovery key. Make a recovery key and keep it somewhere safe.
- **Someone who can sign in to your Windows account** can open a vault that has no start key, and see everything that
  isn't in a locked folder. Add a start key if other people use your account.
- **While Coffer is unlocked**, anyone at your PC can see what's on the screen, and malware running on your PC could
  read what Coffer has open. Lock Coffer (**Ctrl+L** with a start key) when you step away, or let it lock by itself.
- **An administrator can delete the vault folder.** Encryption stops them reading it, not removing it. That's what
  backups are for.
- **SSDs may keep old copies of overwritten data**, so an original deleted by Coffer could in theory still be
  recovered from the drive with special tools.
- **Hiding from screenshots** only works on Windows. Linux doesn't let apps do it.
- **Files you export or open in another program** are normal files while they're outside Coffer: exported copies stay
  until you delete them.

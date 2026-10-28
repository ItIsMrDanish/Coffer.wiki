# Getting started

## Install

- **Windows (from GitHub):** download `Coffer-Setup-<version>.exe` from the
  [newest release](https://github.com/ItIsMrDanish/Coffer/releases/latest) and run it. It installs for your Windows
  user only, without admin rights. The installer isn't code-signed, so Windows may say *"Windows protected your PC"*:
  click **More info → Run anyway**. Coffer then checks GitHub for updates when it starts, and installs them when you
  choose to.
- **Microsoft Store:** search for *Coffer* by Sleeping Shield Studio. The Store keeps it up to date, a little later
  than GitHub.
- **Linux:** see [Coffer on Linux](Coffer-on-Linux).

The GitHub version and the Store version keep **separate vaults**. To move your files from one to the other, see
[Backups and moving to a new PC](Backups-and-moving-to-a-new-PC).

The first time Coffer opens, a short tour shows you around. You can start it again any time from Settings → Other →
**Show the tutorial**.

## Add files

- Drag files or whole folders into the window, or click **Add Files**.
- Drop files onto a folder in the side bar to add them to that folder too.
- Copy files in File Explorer (or copy an image) and press **Ctrl+V** in Coffer.
- **Watched folders** (Settings → General → **Watch a Folder…**) add new files from a folder on your PC by
  themselves, such as your Downloads folder.

Each file is encrypted and copied into the vault. Coffer then asks what to do with the **originals** on your disk:
**Keep** them or **Delete** them. Delete first checks Coffer's own copy, then overwrites each original before deleting
it. You can make your choice stick in Settings → General.

New files wear a **New** tag until you click them, and the status bar counts them.

## Organise

A file can have any number of **folders**, **categories** and **tags**. Nothing is moved around on your disk: folders
in Coffer are views, so one file can be in several of them.

- **Folders**: right-click a file → *Add to Folder*, or drag files onto a folder. A folder's **Auto Add** puts every
  file with certain categories or tags in it by itself.
- **Categories** are broad (*Video game*, *Original art*); **tags** are specific (a character, an artist, *#sunset*).
  A tag can *bring* others, and a category or tag can be **smart**: it then gives itself to every file that matches
  your rules.
- **Groups** (select files, then **Ctrl+G**) keep related files together at the top of a folder.

## Find

- **Search** (**Ctrl+F**) looks at names, categories, tags, folders and descriptions. It understands more too:
  `tag:kitty`, `cat:Games`, `kind:video`, `size:>10mb`, `added:<7d`, `-word` and `a OR b`.
- **Filters** (the funnel button) narrow by type, date, size, category or tag.
- **Sort** by name, date, size, type, category, tag, or **Similar**, which puts look-alike images and videos next to
  each other.
- The **command menu** (**Ctrl+K**): type a few letters to jump to any folder, category or tag, or to run an action.

## Open

Double-click a file. Images, videos, music, PDFs and text open in Coffer's own viewers, decrypted only in memory.
Other files open in their own program through a temporary copy that Coffer wipes again afterwards. **Export** writes
a normal, unencrypted copy wherever you choose.

## Keep it safe

Two things are worth doing on the first day:

1. **Make a recovery key** (Settings → Security → Recovery key) and keep it away from the PC. It is the only way back
   in if you forget a key or Windows has to be reinstalled. See [Keys and the recovery key](Keys-and-the-recovery-key).
2. **Set up a backup** (Settings → Backup) to an external drive. See
   [Backups and moving to a new PC](Backups-and-moving-to-a-new-PC).

You can also add a **start key**, so Coffer asks for a password every time it starts, and **access keys** for single
folders.

# Keys and the recovery key

Coffer has three kinds of keys. Only the recovery key can bring back access when another key is forgotten, so please
make one.

## Start key

A password Coffer asks for every time it starts, and after it locks. Turn it on in **Settings → Security**.

- **Without a start key (Windows)**, Windows protects the vault for your account, so Coffer opens by itself when you
  sign in. The vault can't be opened on another PC, or after Windows is reinstalled, without the recovery key.
- **With a start key**, the vault can be opened on any PC with Coffer, by whoever knows the key.
- On **Linux**, the start key is always on, and you choose it the first time Coffer opens.

**Ctrl+L** locks Coffer right away when a start key is set.

## Folder access keys

Any folder can have its own **access key** (in the folder's window: *New Folder* or *Edit Folder*). Its files are then
encrypted with that key as well, and stay hidden until you unlock the folder, even while Coffer itself is open.
**Settings → Security → Require folder key** decides how long a folder stays unlocked: every time, once per start, or
for a number of minutes.

**Lock All** (right-click an empty part of the side bar) locks every unlocked folder at once.

## Recovery key

The recovery key is a 24-character code, like `ABCD-EFGH-…`. Make it in **Settings → Security → Recovery key**, then
**save it as a file** or **copy it**, and keep it somewhere safe and away from the PC: printed, in a password manager,
or on a USB stick.

It can:

- open the vault when you've **forgotten the start key**,
- open the vault on **a new PC or after Windows is reinstalled** (from a backup; see
  [Backups and moving to a new PC](Backups-and-moving-to-a-new-PC)),
- reset a **locked folder's forgotten access key**.

Keep in mind:

- **Anyone who has it can do the same**, so treat it like the most important password you have.
- It's **shown only once**. Making a new one stops the old one working.
- With a start key set, making, replacing or turning off the recovery key asks for the start key.
- **Copy** keeps it out of Windows' clipboard history and cloud clipboard, and takes it off the clipboard again after 2
  minutes.

## I forgot a key

- **The start key:** on the lock screen, click **Forgot your start key?** and enter the recovery key. Coffer then asks
  you to choose a new start key.
- **A folder's access key:** open the folder, click **Forgot the access key?** and enter the recovery key. You then
  choose a new access key for the folder.
- **Without the recovery key**, there is no way back. Coffer has no backdoor, and nobody can open the vault for you.

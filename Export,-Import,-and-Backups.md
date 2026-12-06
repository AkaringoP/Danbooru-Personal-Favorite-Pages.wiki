Your list lives in the browser, so another browser or device starts empty. **Export** and **Import** carry the list by hand, as a file or as text on the clipboard. They are on the list page (`e` / `i`; on a phone, in Danbooru's menu `☰`).

To keep several devices the same without exporting, see [Sync through GitHub](Sync-through-GitHub). A Backup now and then is worth taking either way.

## Export

Pick what to take, then how.

| Choice | What the file holds | For |
|---|---|---|
| **Backup** | Everything: titles, memos, folders, order, pins, watches and the records of recent removals. | Keeping a copy, or carrying the list to another device of yours. |
| **Share** | The saved pages' addresses and titles, in your order (each folder's pages where the folder stands). Memos only if you tick **Include memos**. No folders, pins, dates or account id. | Another user. |

| Button | What it does |
|---|---|
| **Download** | Saves `danbooru-favorite-pages-<name>-<date>.json` (a Share file ends in `-share.json`). |
| **Copy** | Puts the same text on the clipboard, to paste into Import elsewhere. |
| **Protect** | Asks the browser not to clear this list when disk space runs low (below). |

**Export selected…**, in the bar for ticked rows on the list page, makes a Share file of just those pages, with **Include memos** to tick. A ticked folder stands for its pages.

Import reads at most 20 MB of text. A list too large for that (thousands of pages with long memos) is still exported, but Export says so first: `Too large to import again: Import reads at most 20 MB, and this is … MB. Remove some pages or shorten long memos and addresses.` A file that fits only on one line is written on one line.

## Import

Choose the file, drop it anywhere on the list page, or paste the copied text. **Nothing changes until you press Apply**, under a preview of what would happen.

What Import does depends on whose file it is:

| File | What happens |
|---|---|
| **Your own Backup** (this Danbooru account's) | It is **merged** into the list here. |
| **Anything else** (a Share file, another account's export) | It only **adds** pages. |

### Your own Backup: merge

- **For each page, the newer change wins**: titles, memos, order, pins and removals alike. A page you removed later stays removed. Importing the same file twice changes nothing.
- **Folders merge the same way**, and two folders with one name become one.
- **Watches** come with the Backup, like pins. What you have seen stays on each device: a watch from another device starts from what is there when it is first checked.
- **The preview lists every page** the file would add, change or remove: the first 20 under each heading, then **Show … more**.
- "Newer" goes by each device's clock when the change was made, so keep your devices' clocks right. A time later than now in a file is read as now, so a device whose clock runs fast cannot win every merge from then on.

Importing your own Backup also offers to turn sync on, until you dismiss the hint.

### Any other file: add

- **The pages go into a folder named Imported**, made when needed.
- **Pages you already have are skipped**, and nothing you saved changes. Pins, folders and watches in the file are ignored.
- **Untick the pages you do not want** in the preview. A long preview shows them 200 at a time, with **Show … more** below.
- **Include memos** shows when a page you do not have yet comes with a memo; untick it to take the pages without their memos.
- **Upload and message-writing pages** (`/uploads/new`, `/uploads/batch`, `/dmails/new`) come without what follows their `?`, so opening one never starts an upload or fills in a message.

### Messages

| Message | Meaning | What to do |
|---|---|---|
| `Nothing to import.` | The file or the box is empty. | Choose the exported file, or paste the copied text. |
| `This is not a Favorite Pages export.` | The text is not a file Export wrote. | Export again and import that file. |
| `This is too large to import (over 20 MB).` / `This file is too large (over 20 MB).` | Import reads at most 20 MB. | For your own Backup: remove some pages or shorten long memos, then export again. |
| `This has more than 10,000 pages, the most Favorite Pages keeps.` | The file holds more saved pages than a list can. | It is not a file Export wrote as it is; split it. |
| `This has too many entries.` | Far more entries than any export holds (over 50,000 with removals). | The same. |
| `… left out (invalid URLs: 2, other sites: 1)` | Some entries in the file cannot be saved, and why. | Nothing; the rest is imported. |
| `It names the account @name, not @you. Apply only if you made this export.` | The file says it is this account's Backup but carries another name. | Apply only if it is your own file (you may have renamed your account). |
| `Only N more pages fit (the limit is 10,000). Untick some to go on.` | Adding them all would pass the limit. | Untick some, or remove pages first. |
| `This would make N pages, over the limit of 10,000. Remove some pages first.` | Merging your Backup would pass the limit. The same goes for folders, at 1,000. | Remove pages (or folders) first. |
| `0 to add · N already saved`, and **Apply** is off | Every page in the file is in your list. | Nothing. |
| `Nothing added: the pages are saved already.` | The pages were saved somewhere else between the preview and **Apply**. | Nothing. |
| `Close the open window first, then drop the file again.` | A file was dropped while a dialog was open. | Close the dialog and drop it again. |

### Imported files are not trusted

A file may come from anyone, so Import checks it as it would a stranger's:

- Its size is checked before it is read.
- Every address goes through the same checks as a page you save yourself: Danbooru only, no `javascript:` links, keys removed.
- Text is stripped of hidden and direction-changing characters, and everything is shown as plain text.
- Only your own account's Backup can change or remove what you saved; any other file can only add.

## Where your list is kept

- **In the browser's own storage** (IndexedDB) on `danbooru.donmai.us`, separately for each Danbooru account.
- **Nothing is sent anywhere else** unless you turn sync on; then the list goes, encrypted, to your own Gists only.
- **Up to 10,000 pages and 1,000 folders** for each account.
- **Removed pages** are kept as removal records for 30 days (a year while sync is on), so that a Backup or a sync carries the removal to your other devices. A removal record keeps the address but neither the title nor the memo; a removed folder's keeps no name.

### Protecting the list

When disk space runs low, browsers may clear a site's data. **Export → Protect** asks the browser to keep this list.

| Export says | Meaning |
|---|---|
| `Browser storage: protected.` | The browser will not clear this list to free up space. |
| `Browser storage: not protected. Low on disk space, the browser may clear this list.` | Press **Protect**. Firefox asks you to allow it; Chrome decides by itself. |
| `Browser storage: not protected. The browser said no for now…` | Chrome may agree once the site is used more. |

A Backup keeps a copy either way. Clearing the site's data for `danbooru.donmai.us` yourself removes the list too, protected or not.

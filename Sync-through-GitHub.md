Your list is stored in the browser, so another browser or device starts empty. Sync keeps the list the same on all of them, through your own GitHub account (a free one will do).

Sync is **off until you turn it on**, and while it is off nothing leaves the browser. You do not need it: [Export and Import](Export-Import-and-Backups) carry the list by hand, and the script works the same without sync.

## What it does

- **Two secret Gists** are made in your GitHub account: your list, encrypted, and the key that opens it. A Gist is a small file GitHub keeps for you.
- **Only you can change or delete them.** A secret Gist opens for anyone who has its link, so never share those links.
- **Your list leaves the browser only for those Gists**, and only while sync is on.
- **Each device connects once**, the same way, and finds the list your other devices synced.

## Turning it on (first device)

1. On the list page (`/favorite_pages`), open **Help & Settings** (on a phone, in Danbooru's menu `☰`, under **Favorite Pages**), then the **Settings** tab, and press **Turn on…** under **Sync through GitHub**.
2. The window says what sync does. Press **Connect with GitHub**.
3. The window shows a code. Press **Open GitHub**: GitHub's page opens in a new tab, and the code is on your clipboard.
   - **PC**: paste the code into GitHub's boxes.
   - **Phone**: pasting may fill only GitHub's first box. Type the code as the window shows it, then come back to the Danbooru tab.
4. Sign in to GitHub if it asks, and approve **PFP Sync**. GitHub asks for access to your Gists only, and notes that PFP Sync is not an app of its own: it is this script. The code works for 15 minutes, and the window waits for you.
5. The window makes the two Gists, syncs once and says what came in. Press **Close**.

### Using a token instead

**Use a token instead** (on the first two screens) connects with a token you make on GitHub's page, if you would rather not use the code.

1. Follow the window's link to GitHub's token page. The name and the Gists permission are filled in.
2. Pick an expiry, then press **Generate token**.
3. Copy the token and paste it into the window, then press **Connect**.

The token stays in your userscript manager on that device. A token with an expiry has to be made again when it runs out; the script points it out from 7 days before.

## The second device, and the ones after

Install the script there, log in to the same Danbooru account, and turn sync on the same way with the **same GitHub account**.

The device finds the list your other devices synced and merges its own into it. Nothing on either side is lost, and for a page changed on both, the newer change wins.

**Another Danbooru account in the same browser** turns sync on with one press of **Turn on**, in the same Gists, without asking GitHub again. Each account's list stays its own.

## Once it is on

**When it syncs:** when a Danbooru page opens or you come back to the tab (at most once every 5 minutes; a minute after the last sync if the list changed), and a few seconds after you change the list. A tab left open and untouched does not sync by itself. A page on `http://` does not sync; open Danbooru over `https://`.

**Help & Settings → Settings** shows the GitHub account, the last sync and, if it failed, why and what to do.

| Button | When it shows | What it does |
|---|---|---|
| **Sync now** | Unless one of the next two rows takes its place | Syncs at once and says what changed (`Synced: 2 added, 1 updated here.`). |
| **Start afresh** | The key Gist was deleted | Makes a new key and a new encrypted list from the list on this device, or joins the ones another device made meanwhile. The old encrypted list, which nothing can open any more, is deleted. |
| **Merge all** / **Follow the synced list** | This device last synced over a year ago | See [Removed pages](#removed-pages) below. |
| **Connect again…** | GitHub refused the token, the token lacks the Gists permission, or a token you made has expired or expires within 7 days | The same steps as turning on. Your Gists and your list stay as they are. |
| **Turn off…** | Always | See [Turning it off](#turning-it-off) below. |

On an `http://` page the row has no buttons at all.

A token from **Connect with GitHub** does not expire. One you made on GitHub's page may; the quick panel says so too, from 7 days before.

### What is merged

Sync merges as [Import merges your own Backup](Export-Import-and-Backups#your-own-backup-merge): for each page, the newer change wins, and folders with one name become one. A move to a folder on one device and a new title on another both stay.

"Newer" goes by each device's clock, so keep your devices' clocks right.

**Not synced**, on purpose: the labels from the daily checks, what you have seen of watched pages (NEW), and the settings. Each device has its own.

### Removed pages

Removed pages are kept as removal records for **a year** while sync is on, so every device hears of the removal.

A device that has not synced for over a year may still hold pages the others removed long ago, and it asks first:

| Choice | What it does |
|---|---|
| **Merge all** | An ordinary sync. Such pages come back, here and on your other devices. |
| **Follow the synced list** | Pages here that the synced list lacks, and that have not changed since this device last synced, are removed here; so are folders it lacks that are left empty. It asks first, with the count and the first few titles. |

### Backups

Take a Backup now and then all the same (**Export → Backup**). It is your own copy, whatever happens to the Gists.

## Turning it off

**Turn off…** in Settings stops sync for this account on this device. The list here stays as it is, and so do the Gists: your other devices go on syncing.

Tick **Also delete the two Gists** to delete them too. Every device and account then stops syncing, and the synced list is gone from GitHub; the lists on your devices stay. The other devices say the key Gist was deleted and offer **Start afresh**.

The script never takes its own access away on GitHub. To do that, revoke **PFP Sync** in GitHub's **Settings → Applications → Authorized OAuth Apps** (the Turn off window links there), or delete the token you made.

## Messages

| Message | Meaning | What to do |
|---|---|---|
| `GitHub could not be reached. Check the connection and try again.` | No answer from GitHub. | Check the connection. Sync tries again by itself: after a minute, then twice as long each time, up to an hour. **Sync now** tries at once. |
| `GitHub had trouble answering. Try again in a while.` | GitHub's own trouble. | Wait. |
| `GitHub asks to wait until 10:30 before more requests.` | GitHub's rate limit. | Wait until then; sync goes on by itself. |
| `GitHub did not accept the token: it was revoked or has expired. Connect again.` | | Press **Connect again…**. |
| `The token lacks the "gist" scope…` / `The token cannot use your Gists…` | A token you made lacks the Gists permission. | Make a new token with the permission, or use **Connect with GitHub**. |
| `Your synced list was written by a newer version of Favorite Pages. Update the script, then try again.` | Another device runs a newer version. | Update the script on this device. See [Installing and Updating](Installing-and-Updating). |
| `Your synced list could not be opened, so nothing was changed or overwritten.` | The file on GitHub does not open with the key. Your list here is as it was. | If it keeps happening, turn sync off and on again. If that does not help, turn it off with **Also delete the two Gists**, then on: the list here becomes the synced list. |
| `The key Gist, which holds the key your synced list is encrypted with, was deleted from your GitHub account.` | Someone (you, on GitHub, or another device with **Also delete the two Gists**) deleted it. | Press **Start afresh**. The list on this device becomes the synced list; your other devices then start afresh the same way. |
| `This device last synced over a year ago.` | See [Removed pages](#removed-pages). | Choose **Merge all** or **Follow the synced list**. |
| `Your list is too large to sync as one file. Remove some pages or shorten some memos, then sync again.` | | The same. |
| `Merging would pass the 10,000 pages Favorite Pages keeps. Remove some pages, then try again.` | This device's list and the synced one together are too many. | Remove pages here or on another device. |
| `Merging would pass the 1,000 folders Favorite Pages keeps. Remove some folders, then try again.` | The same, for folders. | Remove folders here or on another device. |
| `GitHub refused a request. Try again later; if it keeps failing, report it…` | GitHub answered in a way the script does not expect. | Try later; if it stays, open an issue. |
| `Something went wrong. Nothing was changed; try again.` | Anything else. | Try again; if it stays, open an issue with what you were doing. |
| `Another tab is syncing this list: try again in a moment.` | **Sync now** was pressed while another tab was syncing. | Wait a moment. |
| `Sync runs on https pages only: open this page over https.` | The page is on `http://`. | Open Danbooru over `https://`. |
| `Sync failed: see Settings.` | A sync you asked for failed. | Open **Help & Settings → Settings** for the reason. |

While connecting:

| Message | Meaning | What to do |
|---|---|---|
| `You declined on GitHub. Nothing was connected.` | | **Try again**, if it was a slip. |
| `The code expired before it was approved.` | 15 minutes passed. | **Get a new code**. |
| `This is not a GitHub token: one starts with github_pat_ or ghp_.` | What you pasted is something else (a password, the code). | Paste the token GitHub showed. |
| `GitHub did not accept this token. If you pasted it, check that it was copied whole and has not expired.` | | Copy it again, or make a new one. |
| `Could not copy: type the code` | The browser did not allow the clipboard. | Type the code as shown. |

## Questions

**What is a secret Gist?**
A Gist is a small file GitHub keeps for you at gist.github.com. A secret one is not listed on your profile and does not show up in searches, but anyone who has its link can open it. Only you can change or delete it.

**Why two Gists?**
One holds your list, encrypted (AES-GCM, 256-bit); the other holds the key that opens it. Neither says where the other is, and the list's file is named by a code made from the key, not by your Danbooru account. One link alone gives no one your list.

**What if I shared a link by mistake?**
The list's Gist alone cannot be read; the key's Gist alone does not lead to the list. If both got out, turn sync off with **Also delete the two Gists**, turn it on again (a new key is made), and press **Start afresh** on your other devices.

**Can the script see my other Gists?**
GitHub's Gist permission covers all your Gists; GitHub has none narrower. The script lists them only to find its own two, and changes or deletes no other.

**What is sent to GitHub?**
The encrypted list (your Backup: titles, memos, folders, order, pins, watches and removal records, but not the labels from the daily checks or what you have seen). Nothing is sent to any other site.

**Where are the token and the key kept?**
In your userscript manager's storage on each device. Never in the list, an export or a log.

**Do all my devices need the same version?**
From v2.5.0 the synced list carries folders. A device still on v2.4.x stops syncing once another device has written the list with v2.5.0 or later, and says to update the script; after the update it syncs again. Update every device.

**Two devices changed the list at the same moment. Is something lost?**
No. Each device keeps its whole list and merges at every sync, so a change one device wrote over shows up again at that device's next sync: late, never lost.

**I deleted a Gist on GitHub by hand.**
The list's Gist: the next sync makes it again from the device's list. The key's Gist: every device says so and offers **Start afresh**; press it on one device, then on the others, which join the new key.

**Do I need it?**
No. Export and Import carry the list over by hand, and the script works the same without sync.

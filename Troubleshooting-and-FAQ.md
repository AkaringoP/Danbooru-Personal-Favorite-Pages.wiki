## Messages and what they mean

Messages about one feature are on that feature's page:

| About | Page |
|---|---|
| A page that cannot be saved | [Saving Pages](Saving-Pages#what-is-saved-and-what-is-not) |
| A page that cannot be watched | [Changes and New Items](Changes-and-New-Items#messages-when-turning-a-watch-on) |
| Import | [Export, Import and Backups](Export-Import-and-Backups#messages) |
| Sync | [Sync through GitHub](Sync-through-GitHub#messages) |

### Saving and editing

| Message | Meaning | What to do |
|---|---|---|
| `Log in to use Favorite Pages.` | The list is kept for each Danbooru account. | Log in to Danbooru. |
| `Another saved page already uses this URL.` | Each address is saved once. | Edit the page that has it; the filter finds it by its address. |
| `Favorite Pages is full (10,000 pages). Remove some to save more.` | | Remove pages you no longer need. |
| `You have 1,000 folders, as many as Favorite Pages keeps. Remove some to add more.` | | Remove folders (move their pages out first to keep them). |
| `Give the folder a name.` | The name is empty, or holds nothing that shows. | Type a name. |
| `Another folder already has this name.` | Names differ by more than capitals. | Pick another name, or use that folder. |
| `This page was already removed.` | It was removed in another tab or by a sync while the dialog was open. | Nothing; save it again if you want it back. |
| `This folder was removed meanwhile.` | The folder you picked was removed in another tab or by a sync. | Pick another folder. |
| `That folder is not there any more.` | You opened a removed folder's address, or the quick panel was in it. The whole list shows instead. | Nothing. |
| `The memo was changed meanwhile, so it was left as it is.` | The memo changed somewhere else after you opened it. | Open the memo again and decide. |
| `Could not find the latest page; showing page 1.` | A forum topic saved at its latest page could not ask Danbooru how long it is. | Reload, or use the topic's own page links. |

### On the list page

| Message | Meaning | What to do |
|---|---|---|
| `The list changed meanwhile, so the page was not moved.` | A sync or another tab changed the list while you were dragging. | Move it again. |
| `Could not undo: …changed since…` | What you removed or moved was changed again (saved again, synced) before you pressed Undo. | Nothing was written over; put it right by hand. |
| `No saved pages in the folders ticked.` | **Export selected…** with only empty folders ticked. | Tick pages, or folders that hold some. |
| `N saved pages need a look: …` | The day's check found pages that changed on Danbooru. | See [Changes and New Items](Changes-and-New-Items). |
| `Not checked` | More than 30 pages are watched; this one is past the first 30. | Turn off a bell above it in custom order. |
| `Hidden on this page. Settings can turn the memo band off.` | You pressed **Hide** on the memo band. | Nothing. It is back on the next page. |

### Storage

| Message | Meaning | What to do |
|---|---|---|
| `Favorite Pages was updated in another tab. Reload this page.` | The script was updated while this tab was open. | Reload the tab. If it stays, an older version of the script is installed: update it. See [Installing and Updating](Installing-and-Updating). |
| `Browser storage is full.` | The browser has no room left for this site. | Free up disk space, or remove pages. |
| `Could not access browser storage.` | The browser refused to open the list. | See "The list is empty" below. |

## Questions

**The buttons are not in the navbar.**
Check that your userscript manager shows the script as enabled for `danbooru.donmai.us`, and that you are logged in to Danbooru. On a phone, the buttons are inside Danbooru's menu (`☰`). The script does not run on other Danbooru sites.

**`/favorite_pages` shows "Page not found".**
That is Danbooru's own answer; the script draws the list over it. If you see it, the script is not running: check the manager, as above.

**My list is empty.**
- **Another account, browser or device?** Each Danbooru account has its own list, and each browser keeps its own. See [Sync through GitHub](Sync-through-GitHub) or [Export, Import and Backups](Export-Import-and-Backups).
- **A private window?** Private windows keep their own storage, and drop it when closed.
- **Site data cleared?** Clearing the browser's data for Danbooru removes the list; so can the browser itself when disk space runs low (**Export → Protect** asks it not to). Import your last Backup, or turn sync on again: the synced list comes back.
- **`http://` and `https://`** keep separate storage. Open Danbooru over `https://`.

**`Shift+B` or `Shift+L` does nothing.**
The keys do nothing while you type in a text box. On the upload page they are Danbooru's own (they dock the upload window), so use the navbar buttons there.

**Can I save pages of other sites?**
No. The list holds `danbooru.donmai.us` pages only.

**Why was my saved address changed a little?**
Addresses are tidied as they are saved: keys and one-off markers are removed, empty search fields dropped, and the rest put in one order, so the same search is never saved twice. The page it opens is the same.

**I removed a page by mistake.**
Press **Undo** on the message that follows the removal. Once the message is gone, save the page again. Its memo is not kept by the script; if you have a Backup file from before, the memo's text is in it.

**Can I get back a page I removed weeks ago?**
Not by importing: your own Backup merges, the removal is the newer change, and it wins while the removal is remembered (30 days; a year with sync on). A removal keeps the address, so other devices hear of it, but neither the title nor the memo. Open an older Backup file to read what the page was, and save it again.

**A page shows NEW, but I see nothing new.**
NEW goes by what you saw **on this device**. Items you read on another device still count here until you open the page or click NEW. For a search, a new post that was then deleted may also have counted for a moment.

**A page has new posts, but no NEW.**
- Watched pages are asked about only when you open the list page or the quick panel, each at most once every 10 minutes.
- New means **made after** the newest item you saw: an old post that gains the tag is not new.
- Past 30 watches, the rest say **Not checked**.

**Why is there no bell on this page?**
Only post searches, lists Danbooru shows newest first, and a tag's wiki or artist page can be watched. A faint bell means the page could be watched if saved another way; click it for the reason. See [What can be watched](Changes-and-New-Items#what-can-be-watched).

**A page is faded, or struck through.**
The daily check found it changed on Danbooru: the label next to its title says how. The page is still saved. See [Pages that changed on Danbooru](Changes-and-New-Items#pages-that-changed-on-danbooru).

**A wiki page's entry moved by itself.**
An artist's entry follows its tag when the tag is aliased, and an artist merged into another. Any other aliased wiki page asks first.

**The memo flags do not show while I tag.**
A flag shows for a tag whose saved **wiki page** or **artist page** has a memo, with **Show this memo while tagging** ticked, and **Memo flags while tagging** on in Settings. Memos on searches and other pages show in the band instead.

**The table/cards buttons are missing.**
They show on screens wider than 660 pixels. A phone always shows its own cards.

**I cannot drag rows.**
Dragging works in **Custom order** only. Pinned pages and the rest each keep to their own part. With a finger, rest it on `≡` until the row pops out.

**Does the script send my list anywhere?**
No, unless you turn sync on; then it goes, encrypted, to two Gists in your own GitHub account. Otherwise the script talks only to Danbooru, for small answers about your saved pages. See [What is asked of Danbooru](Changes-and-New-Items#what-is-asked-of-danbooru).

**Does it slow Danbooru down, or risk my account?**
The checks are few and batched: a handful of requests once a day (a pending BUR at most once an hour), and one a second at most for watched pages, only while the list page or the panel is open. They are ordinary reads with your login, as the site's own pages make.

**Can two people use it in one browser?**
Yes. Each Danbooru account that logs in has a list of its own, and none can see another's.

**Where do I report a problem or ask for something?**
Open an issue at [github.com/AkaringoP/Danbooru-Personal-Favorite-Pages/issues](https://github.com/AkaringoP/Danbooru-Personal-Favorite-Pages/issues). Say which browser and userscript manager you use, the script's version, and what the message said.

The list tells you two things about saved pages without your opening them: **what changed on Danbooru** (a post deleted, a topic locked, a tag aliased) and **what is new** (new posts in a search, new replies in a topic).

Both show as labels next to a page's title, on the list page and in the quick panel. Both are kept on this device only: exports and sync leave them out, and each device asks for its own.

## Pages that changed on Danbooru

Once a day, when you open the list page, it asks Danbooru about what your saved pages point at: posts, pools, forum topics and forum posts, comments, artists, BURs, and the tags of wiki pages. Searches and other lists are not checked.

| Label | Means | The page is |
|---|---|---|
| **Deleted**, **Banned** | Deleted or banned on Danbooru. | Faded |
| **Locked** | A forum topic that takes no new posts. | Faded |
| **Unavailable** | Danbooru no longer lists it: gone for good, or hidden from your account (a deleted forum post, a topic above your level). | Faded |
| **PENDING**, **APPROVED**, **REJECTED**, **FAILED** | A BUR's status, or that of the BUR a forum post made. | Faded once approved or rejected |
| **2 PENDING** | A forum topic's pending BURs. | — |
| **DEPRECATED**, **EMPTY** | A wiki page's tag can no longer be added, or is on no posts. | Struck through (still worth reading) |
| **ALIASED → tag** | A wiki page's tag was aliased (below). | — |

- **Stale** (a chip by the filter) keeps just the pages that need a look: faded, struck through or aliased. A folder's row says how many it holds.
- **After a check**, a line above the list names the pages that newly need a look, and what moved on its own, until you dismiss it or leave the page.
- **A page saved, edited or moved since the day's check**, or brought in by a sync, is asked about the next time you open the list page or the quick panel, whatever the day (at once, if a sync brings it in while one of them is open).
- **A BUR still pending** (**PENDING**, or **2 PENDING** on a topic) is asked about again an hour after its last check, when you open the list page or the quick panel, so the label changes soon after the request is approved or rejected.

### Aliased tags and merged artists

- **An artist follows on its own.** When an artist's tag is aliased, its saved wiki page moves to the new tag's wiki, and an artist entry merged into another moves to that artist. A title you wrote yourself stays as it is.
- **Any other aliased wiki page asks first**, since an alias can change what a tag means. Click **ALIASED → tag** (on a phone, `⋯`), then choose:

| Choice | What it does |
|---|---|
| **Replace with** the new tag | The entry moves to the new tag's wiki page, memo, place and pin kept. When that wiki page is saved already, the choice is off and says so. |
| **Keep as it is** | The entry stays on the old wiki page and the label goes. Asked again only if the tag is later aliased somewhere else. |
| **Remove** | Removes the entry. The message has **Undo**. |

Opening the old wiki page shows the same choice in a band at the top of the page, as **Replace**, **Keep** and **Remove**.

## New items

The **bell** on a row of the list page watches the page for new items. Up to **30** pages can be watched.

### What can be watched

| Kind of page | What is watched |
|---|---|
| **Post searches** | New posts, when the search is in Danbooru's usual newest-first order. `order:id_desc` is fine; any other `order:`, `random:` and the like are not. |
| **Lists Danbooru shows newest first** | Post, note, wiki, artist and commentary versions; notes; comments (searched, or listed by comment); forum posts; dmails; tag aliases and implications; BURs; flags, appeals, approvals and disapprovals; replacements; favorites; votes; mod actions; artists; users; bans. Sorted any other way, a list cannot be watched. |
| **A tag's wiki page, or an artist page** | The posts with that tag. |

- **A faint bell** means the page could be watched if it were saved another way (without its `order:`, without `random`…). Click it to see what to change.
- **No bell** means no address of that page can be watched: a single post, the forum's topic list, a wiki page that is not about a tag.

### NEW

| | |
|---|---|
| **What NEW means** | The page has items made after the newest one you saw on this device. Turning a watch on starts from what is there now, so nothing is new at first. |
| **Click NEW** | Opens only the new items (`id:>N` added to a search, `search[id_gt]=N` to a list). That counts as seeing them. |
| **Open the page as you saved it** | Counts as seeing them too. For a wiki or artist page: the first page of the posts with its tag. |
| **New items** chip | Keeps only the pages marked NEW. The number says how many. |
| **Quick panel** | Lists the pages marked NEW first, under **New** (with **NEW pages first in the panel** on in Settings, and nothing typed in the filter); a dot on the navbar's list button says there are some. |

Things to know:

- **New means made after.** An old post that gains the tag, or a list item that changes, is not new. To catch tags added to old posts, save and watch `/post_versions?search[added_tags_include_any]=tag`.
- **Only posts the search shows you count.** A deleted post does not make a search NEW, unless your Danbooru settings show deleted posts or the search names a `status:`; nor does a banned post, unless you are an approver. Danbooru hides them from the search too.
- **What you have seen stays on each device.** A watch that comes from another device (a Backup, sync) starts from what is there when it is first checked.
- **More than 30 watches** can arrive through a Backup or sync. Those past the first 30 in your custom order say **Not checked**.
- **Editing a watched page** into an address that cannot be watched stops the watch; the dialog says so first.

### Messages when turning a watch on

| Message | Meaning |
|---|---|
| `Watching for new posts: checked when this list or the panel opens.` | The watch is on. (The word after "new" follows the kind of list.) |
| `At most 30 pages can be watched. Stop watching one first.` | Turn another bell off first. |
| `Only the newest-first order can be watched.` | The search or list is sorted. Save it without the order. |
| `A random pick cannot be watched. To watch its new posts, save this search without random.` | |
| `Comments grouped by post cannot be watched. Search them, or list them by comment.` | |
| `This list puts your account first. To watch its new items, save this list without current_user_first.` | A users list. |
| `Danbooru does not list this page newest first, so it cannot be watched.` | Danbooru's answer was not in the order a watch needs. |
| `Danbooru gave no name for this artist, so its posts cannot be watched.` | The artist entry is gone or hidden. |
| `This account may not see this page on Danbooru (HTTP 403), so it cannot be watched.` | Danbooru does not show this page to your account. |
| `Danbooru refused this search (HTTP 422): too many tags for this account, or a value it cannot read. It cannot be watched as it is.` | The search has more tags than your account may search at once (three below Gold), or a value Danbooru cannot read. Shorten or fix the search. |
| `Danbooru could not be asked. Try again later.` / `Danbooru could not be asked (HTTP 500). Try again later.` | The request failed. Check the connection, or wait if Danbooru is having trouble. |
| `This page changed meanwhile. Try again.` | The entry was edited or removed while the watch was being turned on. |

## Unread forum topics

**Saved forum topics need no bell.** They show **NEW** while Danbooru has them as unread for your account, just like the **New** label on the forum.

- They are checked with the watches, all topics in one request (a few, past about 500 topics).
- Opening any page of the topic clears it.
- A topic read on another device clears at the next check.

## When to use something else

Favorite Pages only asks when you open the list or the panel, and only whether something is new. For each new comment, wiki edit or pool change on the things you follow, as it happens, use [EventListener](https://github.com/BrokenEagle/JavaScripts) instead.

## What is asked of Danbooru

The script asks Danbooru only for small JSON answers, and asks no other site anything (sync aside, which talks only to GitHub and only while it is on).

| Request | When |
|---|---|
| **Daily checks** | Once a day when the list page opens: a few requests for each kind of saved page, many pages to a request. Pages never checked on this device are asked about when the list page or the quick panel opens, and pages with a pending BUR at most once an hour. |
| **Watched pages** | When the list page or the quick panel opens: each watched page at most once every 10 minutes, one request a second across all your tabs. One more when you turn a watch on, and one when you open a watched page, to note the newest item you saw. |
| **Forum topics** | With the watches: one request for all saved topics (a few, past about 500), at most once every 10 minutes. |
| **Memo flags and watched artists** | The names of saved artists and the categories of tags with memos, each remembered for a week. |
| **A forum topic opened at its latest page** | Its post count, to find that page. |

What the checks find, and what you have seen, stay on this device.

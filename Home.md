**Danbooru Personal Favorite Pages** is a userscript that keeps your own list of [Danbooru](https://danbooru.donmai.us/) **pages**: searches, wiki pages, forum topics, reports, users, posts, API addresses, anything you open again and again. Each one has a title, a memo and a place in an order of your choosing.

Danbooru's favorites hold posts, and saved searches hold tag searches. This holds the rest: `/post_versions?search[updater_name]=…`, a forum thread you follow, `/reports/posts?…`, the wiki page you keep checking.

This wiki is the user manual. To **install** the script, start with the [README](https://github.com/AkaringoP/Danbooru-Personal-Favorite-Pages#readme). The install link there is the only official copy.

## Pages

| Page | What's in it |
|---|---|
| [Saving Pages](Saving-Pages) | The bookmark button, quick save, a message's `…` menu, **New page**, the save dialog, latest pages and dates, pages that cannot be saved. |
| [The List Page](The-List-Page) | Filtering and sorting, pins, custom order, removing and **Undo**, ticking several pages, table / cards / small cards, type colours, **Help & Settings**. |
| [Folders](Folders) | Making folders, moving pages in and out, ticking folders, folders in the quick panel, backups and sync. |
| [The Quick Panel](The-Quick-Panel) | `Shift+L` over any page: filter, pick, open, folders, the **New** group. |
| [Memos](Memos) | The memo band on a saved page, memos while tagging, the memo box on small cards. |
| [Changes and New Items](Changes-and-New-Items) | Labels for pages that changed on Danbooru, aliased wiki pages, watching pages for new items, unread forum topics, what is asked of Danbooru. |
| [Export, Import and Backups](Export-Import-and-Backups) | Backup and Share files, importing your own and others', where the list is kept, keeping it safe. |
| [Sync through GitHub](Sync-through-GitHub) | Turning it on, more devices, what it sends, turning it off, questions. |
| [Phones and Keyboard](Phones-and-Keyboard) | The phone layout, the drawer, keyboard shortcuts. |
| [Troubleshooting and FAQ](Troubleshooting-and-FAQ) | What each message means and what to do about it; common questions. |
| [Installing and Updating](Installing-and-Updating) | Requirements, updates, the `build` and `testbuild` channels, moving from the old repository, uninstalling. |

## How it works, in one paragraph

Your list lives in your browser, on `danbooru.donmai.us`, separately for each Danbooru account you log in with. Save the page you are on with the bookmark in the navbar (or `Shift+B`), find it again in the quick panel (`Shift+L`) or on the list page at `/favorite_pages`, and arrange it with pins, folders and your own order. The list page checks once a day what your saved posts, topics, BURs and tags have become, and can watch searches and lists for new items. Nothing leaves the browser except small requests to Danbooru, unless you turn on [sync through GitHub](Sync-through-GitHub), which keeps the list the same on your devices through two secret Gists in your own GitHub account.

## Where things live

- **Install link, permissions, privacy, compatibility, license:** the [README](https://github.com/AkaringoP/Danbooru-Personal-Favorite-Pages#readme).
- **What changed in each version:** the [CHANGELOG](https://github.com/AkaringoP/Danbooru-Personal-Favorite-Pages/blob/main/CHANGELOG.md).
- **Bugs and requests:** the repository's [Issues](https://github.com/AkaringoP/Danbooru-Personal-Favorite-Pages/issues).
- **A short guide inside the script:** **Help & Settings** on the list page.


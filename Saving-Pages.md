You need to be logged in to Danbooru: each account has a list of its own.

## Ways to save

| Where | What it does |
|---|---|
| **Bookmark button** in the navbar, or `Shift+B` | Opens the save dialog for the page you are on. On a page already saved the bookmark is filled, and the dialog edits the entry instead. |
| **Double-click the bookmark** (PC) / **hold it for a second** (phone) | Quick save: saves at once with the suggested title, no memo, in no folder. On a saved page it opens the edit dialog instead, so a slip never removes anything. |
| A forum post's or comment's **`…` menu** | **Save to Favorite Pages**, under Copy Link (on a message already saved, **Edit in Favorite Pages**). The title names the topic or post and the author; the memo holds the message's own words (quotes left out, spoilers hidden), up to a memo's 1,000 characters. A longer message ends on …. |
| **New page** on the list page | Adds any Danbooru address by hand, including `.json` API addresses. In a folder, it starts in that folder. |

Quick save can be turned off in **Help & Settings → Settings** on the list page.

On the upload page, `Shift+B` is Danbooru's own key (it docks the upload window), so use the navbar button there.

## The save dialog

| Field | What it holds |
|---|---|
| **Title** | Up to 300 characters. A title is suggested from the page. |
| **URL** | The page's address, with a chip that names the kind of page, in that kind's colour. Opened from the list page (**New page**, a row's `✎`), the address can be edited; it has to stay a Danbooru address that can be saved (below). Opened on the page itself, it is shown as text. |
| **Memo** | Up to 1,000 characters, line breaks kept. See [Memos](Memos) for where it shows. |
| **Folder** | **No folder (Unfiled)**, one of your folders, or **New folder…**, which asks for a name. See [Folders](Folders). |
| **Show this memo while tagging** | For wiki and artist pages with a memo: whether the memo gets a flag on the upload page and the post edit form. |
| **Open the latest page** / **End on the latest date** | For forum topics and reports (below). |

- **Save** (or `Ctrl+Enter`) saves; on a page already saved the button reads **Update**. **Cancel** (or `Esc`) closes.
- If you typed something and close with `Esc` or a click outside, the dialog asks first: **Discard this page?** for a new page, **Discard your changes?** for an edit, with **Discard** and **Keep editing**. **Cancel** never asks.
- On a saved page the dialog also has **Remove**. Removing asks first, unless you turned the question off, and the message that follows has **Undo**.

A save or an edit that changes nothing writes nothing, so the entry keeps its place and date.

## Pages that follow their newest state

- **Forum topics** can **open the latest page** (on by default): the entry opens at the topic's newest page, however long it has grown.
- **Reports** (`/reports/…`) can **end on the latest date**, so a report you saved last month still includes today. On by default when the report already runs up to today.

**Help & Settings → Settings** chooses whether these boxes start ticked.

## One entry per artist

An artist has two pages on Danbooru: its artist page and its wiki page. When you save one while the other is saved, the dialog offers **Move it here** (the saved entry moves to this page with its memo, place and pin) or **Cancel**. A quick save opens the dialog in that case.

## What is saved, and what is not

Anything worth opening again can be saved. A few kinds of page are refused, with a reason:

| Message | Why |
|---|---|
| `Only danbooru.donmai.us pages can be saved.` | The address is on another site. |
| `Login and logout pages are not saved.` | |
| `Account security pages are not saved.` | Password, email, API keys and the like. |
| `Writing and editing forms are not saved.` | Edit forms change with what they edit. The upload page and the message composer can be saved. |
| `This page carries a one-time token.` | A link that works once. |
| `This is an error page.` | Danbooru answered with an error. Pages other userscripts draw over Danbooru's "page not found" page can be saved: MistypedTagFixer's typo list (`/typo_list`) and HighlightImportantTags' admin page (`/important_tags`). |
| `This is the Favorite Pages list itself.` | |
| `Open Favorite Pages and use New to save API addresses.` | You are looking at a JSON or XML document. Add its address with **New page** instead. |
| `Not a valid URL.` | The URL field does not hold an address. |
| `Another saved page already uses this URL.` | Each address is saved once. |

Saved addresses are tidied: `api_key`, `login`, `commit=Search`, the `z=` search marker and link secrets are removed, and empty search fields dropped, so the same search is never saved twice under two spellings.

## Limits

Up to **10,000** saved pages for each account. Past that, saving says `Favorite Pages is full (10,000 pages). Remove some to save more.`

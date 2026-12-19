The script works the same on a phone and on a PC, but it looks different on a narrow screen, and a PC has keys for most of it.

## On a phone

A screen 660 pixels wide or less gets the phone layout.

### Where things are

Everything sits in Danbooru's menu (`☰`):

| In the menu | What it does |
|---|---|
| **Bookmark** | Opens the save dialog. **Hold it for a second** to quick save. |
| **List button** | Slides the quick panel in from the right. |
| **Favorite Pages** | Opens the list page. **Favorite Pages in the menu** in Settings hides it; the list then opens from **Manage** at the foot of the panel. |
| **New page**, **New folder**, **Export**, **Import**, **Help & Settings** | On the list page, under **Favorite Pages**. An empty list also offers **New page** and **Import** in the page itself. |

To open the quick panel without the menu, **double-tap the Danbooru logo** at the top left. A single tap still goes to the front page, after a short wait for a second tap.

### The list page

The list is always cards, one to a line; the table and the view buttons are for wider screens.

| Part of a card | What it does |
|---|---|
| **Round mark** on the left | Ticks the card. With one card ticked, slide along the marks to tick the ones you pass. |
| **Title** | Opens the page. A folder's card opens from its name. |
| **Memo** button | Unfolds the whole memo in a box under the card. |
| **Bell** | Watches the page for new items. |
| `⋯` | **Edit**, **Remove**, the moves, **Move to folder…**, and the choice for an **ALIASED** page. |
| `≡` (custom order) | Rest a finger on it until the card pops out with a coloured ring round it (a phone that can buzzes once), then drag. |

A long address shows in two lines; **Edit** shows it whole.

With cards ticked, the line above the list turns into the count (`2 / 11`) with **Move…** and **Remove**; its `⋯` has **Export selected…** and **Clear**.

### The quick panel

- **Double-tap the Danbooru logo** to open it without the menu. **Logo double tap** (*opens this panel*) at its foot, between **Close** and **Manage**, turns that off (the logo then goes to the front page at once) and back on.
- It is a drawer on the right edge. **Swipe it to the right**, press **Back** or **Close**, or tap beside it, to close it.
- Inside a folder, **Back** comes out of the folder first.
- The filter is on a line of its own, with the order chips under it.

### Dialogs and memos

- Dialogs follow the on-screen keyboard, so the buttons stay in reach while you type.
- Memo flags while tagging: **tap** a flag for its memo; **hold and slide** along the row to read the tags' names. See [Memos](Memos#memos-while-tagging).

### Tablets

A tablet wider than 660 pixels gets the PC layout, with larger buttons for a finger. The table, cards and small cards all work by touch; dragging `≡` needs the same short rest as on a phone.

## Keyboard shortcuts

| Key | Where | Action |
|---|---|---|
| `Shift+B` | Any page¹ | Save this page (or edit it) |
| `Shift+L` | Any page¹ | Open the quick panel |
| `q` | List page | Focus the filter (Danbooru's own "focus search box") |
| `e` / `i` | List page | Export / Import |
| `Ctrl`+click (`⌘`+click) | List page | Tick or untick a row (not on its links and buttons) |
| `Shift`+click | List page | Tick the rows from the last one pressed |
| `↑` `↓` | Quick panel | Pick a row |
| `Enter` / `Shift+Enter` | Quick panel | Open / open in a new tab |
| `→` / `←` | Quick panel | Into a folder / back out (while the filter is empty) |
| `Ctrl+Enter` | Save dialog | Save |
| `Esc` | Any window of the script | Close it (the save dialog asks first if you typed something) |
| `↑` `↓` `Home` `End` | A `⋯` menu | Move through the menu |

¹ Except where Danbooru has the same key: on the upload page `Shift+B` and `Shift+L` dock its window to the bottom and to the left, so use the navbar buttons there.

The keys also show in Danbooru's own keyboard shortcuts window (`?`), under **Favorite Pages**.

### How the keys behave

- **They do nothing while you type** in a text box, and nothing while one of Danbooru's modal windows is open.
- **While a window of the script is open**, Danbooru's shortcuts are held back, so a letter typed in a memo never runs one. `Tab` stays inside the window.
- **Korean and other input methods**: the keys go by their place on the keyboard, so `Shift+B` works whatever the input language.
- **`Enter` and `Space`** press the button that has the focus, as everywhere. A question (Remove? Discard?) answers **no** on `Esc`.

### Without a mouse

Every control can be reached with `Tab`. In custom order, where a mouse drags `≡`, the keyboard uses `⋯` → **Move up**, **Move down**, **Move to previous list page**, **Move to next list page**, **Move to top of list**, **Move to bottom of list** and **Move to folder…**.

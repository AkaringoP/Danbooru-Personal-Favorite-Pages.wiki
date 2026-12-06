## Requirements

- A userscript manager: [Tampermonkey](https://www.tampermonkey.net/) (recommended) or [Violentmonkey](https://violentmonkey.github.io/).
- A Danbooru account. The script uses your existing login, and each account has a list of its own.
- A current browser. It is tested with Tampermonkey on Chrome (Windows) and a userscript manager on Firefox for Android.

The script runs on `danbooru.donmai.us` only. Other Danbooru sites have separate storage, and the script does not run there.

## Installing

Use the install link in the [README](https://github.com/AkaringoP/Danbooru-Personal-Favorite-Pages#readme). It points at the `build` branch of the repository, which is the only official copy. Don't install a script with the same name from anywhere else: a userscript runs with your Danbooru login.

### Permissions

The list itself needs no permission. **Sync through GitHub**, off until you turn it on, needs two things from the manager:

| Permission | For |
|---|---|
| Requests to `github.com`, `api.github.com` and `gist.githubusercontent.com` | The sign-in and your two Gists. |
| The manager's own storage | The sync token and key, kept apart from the list. |

Your manager may show these when it installs or updates the script, or ask the first time sync reaches GitHub. With sync off, no request goes to GitHub at all.

## Checking your version

Your userscript manager's script list shows the version. This manual says which version it describes at the foot of every page.

## Updating

Your userscript manager checks for new versions on its own schedule and installs them from the same official link.

To update right away, either:

- use the manager's "check for updates" command, or
- open the install link again and confirm.

Reload any open Danbooru tabs afterwards. A tab still running the older version may say `Favorite Pages was updated in another tab. Reload this page.`

What changed in each version is in the [CHANGELOG](https://github.com/AkaringoP/Danbooru-Personal-Favorite-Pages/blob/main/CHANGELOG.md).

### Things to know before updating

- **Update every synced device.** From v2.5.0 the synced list carries folders; a device still on v2.4.x stops syncing, and says to update, once another device has written the list with a newer version.
- **There is no going back.** Once v2.5.0 or later has run in a browser, an older version can no longer open the list there. Your list is not harmed; install the current version again.

### If updates don't arrive

- **You installed a test build.** It is a separate script (below) and updates on its own; the released script beside it updates as usual.
- **You installed from the old repository.** Until v2.4.0 the script lived in [AkaringoP/JavaScripts](https://github.com/AkaringoP/JavaScripts). An install from there moves here by itself over one or two updates, and the list stays as it is. If it seems stuck on v1.1.1 or v2.4.1, use the manager's "check for updates" command once more, or reinstall from the official link.
- **The script is disabled, or the manager's update check is turned off.** Check the manager's settings.

## Channels

| Channel | What it is | For |
|---|---|---|
| **`build`** | The released version. This is what the install link and automatic updates use. | Everyone. |
| **`testbuild`** | The latest work in progress, published automatically before review. It installs as a separate script named "Danbooru Personal Favorite Pages (dev)". | Testing a specific change on purpose. |

If you try `testbuild`, disable the released script while you do. Running both at once puts two sets of buttons on the page. Both read the same list, so what you save with one shows in the other; sync is turned on for each separately. A test build can be ahead of the release in how it stores the list: once it has run, the released script may say `Favorite Pages was updated in another tab. Reload this page.` until the release catches up.

## Moving to another browser or device

Installing the script elsewhere starts with an empty list. Carry yours over with a Backup ([Export, Import and Backups](Export-Import-and-Backups)), or keep the devices the same with [Sync through GitHub](Sync-through-GitHub).

## Uninstalling

Remove the script in your userscript manager.

| What | Where it is | What happens to it |
|---|---|---|
| **Your list** | The browser's storage for `danbooru.donmai.us` | It stays, and does nothing without the script. Installing the script again finds it. Clearing the site's data removes it; that also signs you out of Danbooru. |
| **The sync token and key** | The userscript manager's storage | Removed with the script. |
| **The two Gists** | Your GitHub account | They stay. To delete them, turn sync off with **Also delete the two Gists** before uninstalling, or delete them on gist.github.com. |
| **PFP Sync's access** | Your GitHub account | It stays until you revoke it in GitHub's **Settings → Applications → Authorized OAuth Apps**. |

Take a Backup first if you may want the list again on a browser that will not keep it.

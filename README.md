# omalauncher setup

This repository is the whole configuration of omalauncher on this phone: the home layout, the face, every widget, the
drawer, the swipe-down controls, the terminal key bar, the recent-apps strip, the style, the hand-installed fonts, and the
pi setup around them.
It is kept in git and uploaded to Google Drive so a new phone, a reinstall, or a bad edit costs nothing.

It also carries the tools that make that true: `save.sh`, `restore.sh`, `drive.js`, `owl-config`, and the **backup** and
**restore** tiles/app. Read **Backup and restore** below before changing anything important.

---

## At a glance

| | |
| --- | --- |
| Phone | Pixel 9a running Arch Linux ARM inside omalauncher |
| Launcher | omalauncher 1.14.0 (`versionCode` 50), OWL language level 28 |
| Theme | `nz-mountains-and-lakes` |
| Wallpaper | `image-1795998692932.png` from the `nz-mountains-and-lakes` theme's backgrounds |
| Font | `Maple Mono NF`, terminal `Maple Mono NF:style=SemiBold` |
| Grid | 8 columns, 16 rows |
| Swipe up | `drawer.owl` — the app drawer (left at the default) |
| Swipe down | `controls.owl` — toggles, volume, battery, screen, media, alarm, notifications |
| Home | a face, then nine pages of tiles |
| Strip | `strip.owl` — the recent apps above home's prompt bar |
| Backups | local git plus Google Drive → `omalauncher-backups`, newest 10 |

---

## What is in this repository

| here | lives at |
| --- | --- |
| `omalauncher/widgets/*.owl` | `~/.config/omalauncher/widgets/` — widgets, the face, the drawer, the controls panel, the key bar, the recent-apps strip, the backup app |
| `omalauncher/style/style.toml`, `defaults.toml` | `~/.config/omalauncher/style/` — theme, background, tiles, terminal font, gestures |
| `omalauncher/home/layout.toml` | `~/.config/omalauncher/home/` — pages, faces, every tile and its cell |
| `omalauncher/agent` | `~/.config/omalauncher/agent` — the default coding agent (`pi`) |
| `omarchy/themes/`, `omarchy/backgrounds/` | `~/.config/omarchy/` — the nine Omarchy themes installed here (`nz-mountains-and-lakes` in use) and their wallpapers |
| `fonts.tar.zst` | `~/.local/share/fonts/` — the hand-installed Maple Mono NF family, zstd-compressed |
| `pi/agent/extensions/`, `settings.json`, `keybindings.json`, `open-tui.json`, `themes/` | `~/.pi/agent/` — pi's setup |
| `pi/agent/skills/google-workspace/` | `~/.pi/agent/skills/` — the OAuth + Google APIs skill the agenda uses |
| `AGENTS.md` | `~/AGENTS.md` — what pi reads about this phone |
| `bin/owl-agenda` | `~/.local/bin/` — the calendar CLI behind `30-agenda.owl` |
| `bin/owl-mail` | `~/.local/bin/` — the Gmail CLI behind `20-mail.owl` |
| `bin/owl-config` | `~/.local/bin/` — the backup/restore CLI behind the tiles and the app |
| `bin/owl-usage` | `~/.local/bin/` — today's pi spend, read from pi's session logs, behind `40-pi-spend.owl` |
| `bin/owl-papers` | `~/.local/bin/` — what's new on arXiv, behind `50-papers.owl` |
| `omalauncher/papers/queries` | `~/.config/owl-papers/queries` — the arXiv searches the papers tile runs |
| `bin/omarchy-sshd` | `/usr/local/bin/` — starts sshd on port 2222 for `sshd.owl` |
| `drive.js`, `drive-backup.sh` | the Google Drive side of the backup |
| `save.sh`, `restore.sh` | snapshot to git, and apply a snapshot |

Deliberately **not** saved:

- `~/.pi/agent/auth.json` (API keys) and `~/.pi/agent/sessions/` (conversations);
- Google OAuth tokens in `~/.pi/google-workspace/tokens/`;
- widget `persist` state and `secret` values — the launcher keeps those in Android app data, not in files;
- `~/.config/owl-repos/repos`, the repos tile's list of repositories (`save.sh` does not copy it yet — put it back by
  hand, one `owner/name` per line);
- caches: `widgets/.preview`, `.check`, `.errors`, `.inbox`, `.market*.json`, `.removed/`, and `.stock-*` files;
- Android apps and their data, icon caches, and the launcher APK itself.

---

## Style — `style/style.toml`

The file follows the Omarchy look. `defaults.toml` next to it lists every setting, its default and its range; when
something here is ignored, `style/errors.txt` says why.

- `theme = "nz-mountains-and-lakes"` — an Omarchy theme directory under
  `~/.config/omarchy/themes/nz-mountains-and-lakes`.
- `background = "image-1795998692932.png"` — from `~/.config/omarchy/backgrounds/nz-mountains-and-lakes/`.
- `font = "Maple Mono NF"` — all launcher and widget text.
- `[home] columns = 8` — the grid is eight cells wide, not the stock six. Every tile's width below is in these cells.
- `[home] recent-apps = false`, `empty-page-left = false` — no recents row of the launcher's own above the grid and no
  empty page kept on the left; `05-recent.owl` is the recents tile instead, and the face is the page on the left.
- `[widgets] opacity = 0.93`, `frost = true`, `border-width = 0` — the tiles' glass, frosted, without a border.
- `[screens] gaps-out = 4`, `border-width = 1` — the launcher's own full-screen panels (settings, style, the stores) sit
  closer to the edges, with a thinner outline.
- `[icons] monochrome = true` — app icons are silhouettes in the theme's foreground.
- `[corners] scale = 1` — round, stock-Android corners. Omarchy's own default is square (`0`).
- `[status-bar] shown = false` — the Android status bar is hidden on home; the face has its own bar.
- `[terminal] font = "Maple Mono NF:style=SemiBold"` — the font inside terminal windows and terminal tiles.
- `[gestures] swipe-down = "controls.owl"` — swipe up is left at its default, `drawer.owl`.

The theme's colours give every widget `accent`, `foreground`, `muted`, `background`, `surface`, `red`, `green`,
`yellow`, `orange`, `blue`, `cyan`, `magenta` and the rest, so a theme change retints everything.

---

## Home — `home/layout.toml`

`layout.toml` is home, in order. `x` and `y` count cells from the top left; `w` and `h` are the tile's size. The phone
rewrites the file when a tile is moved; edits here show within a second, and `home/errors.txt` says what was ignored.

| Page | What is on it |
| --- | --- |
| 1 | the **omarchy** face (a whole page left of page 2) |
| 2 | quick settings 8×2 at (0,0); agenda 8×14 at (0,2) |
| 3 | mail 8×13 at (0,0); recent apps 8×3 at (0,13) |
| 4 | notifications 8×5 at (0,0); today 8×7 at (0,5); now-playing 8×4 at (0,12) |
| 5 | hacker news 8×16 at (0,0) |
| 6 | papers 8×16 at (0,0) |
| 7 | pi spend 8×6 at (0,0); dev logs 8×5 at (0,6); GitHub inbox 4×5 at (0,11); repos 4×5 at (4,11) |
| 8 | power 8×6 at (0,0); widget drain 8×10 at (0,6) |
| 9 | speedtest 8×10 at (0,0); netbird 8×4 at (0,10); sshd 8×2 at (0,14) |
| 10 | storage 8×9 at (0,0); backup 4×4 at (0,9); restore 4×4 at (4,9); maintenance 8×3 at (0,13) |

Every page fills all 16 rows, and each file declares a starting size of its own, so a tile dropped somewhere new keeps
that size. Every tile can be dragged anywhere, including onto another page. `home/page-names.txt` gives the pages names
for `owl-pages` (the drawer's page strip); its entries are all commented out right now, so a page takes the name of what
it holds.

---

## The face — `market-face-simonschubert-omarchy.owl`

An Omarchy session as a whole home page: a workspace bar, tiled glass windows, fastfetch, and the phone's apps.

- **Workspace 1 — desktop.** Fastfetch with user@host, OS, host, kernel, uptime, package count, shell, launcher version,
  theme, CPU, memory and battery; the theme's 16-colour palette; and a **recent apps** grid.
  Recent apps show **icons only** — the names were removed on purpose.
- **Workspace 2 — apps.** The full app list with icons and names.
- **Workspace 3 — agents.** The coding agents installed in Linux (currently `pi`), with a Manage link. There is **no
  notifications workspace**; it was removed.
- **Bar.** Workspace numbers 1–3, weekday/date/time, DND, and battery percentage with charging/low colours.
- **Media strip.** When something plays, the bar adds artist/app, title, and a play/pause tap.
- **Sources.** `android.device`, `system`, `battery`, `modes`, `media`, `apps`, `recent`, `agents`; one optional hourly
  Linux `cmd` for the OS name, pacman package count and `$SHELL`.
- **Taps.** Workspace numbers switch views; the ● opens the style screen; the gear opens launcher settings.

The face is a store file. Its two local changes are the icon-only recents and the removed notifications pane. A store
update could overwrite them; the backup keeps this edited version.

---

## The widgets

### `market-rat0sh1-quick-settings.owl` — quick settings
Page 2, 8×2. Wi-Fi, mobile data, media, the torch, Do Not Disturb and Bluetooth in one row of square tiles, set in the
theme's font. The switches read `android.modes`, `android.volume` and `android.sim`, so no adb is involved; where a
launcher may not switch something itself, the tile opens the Android panel that can. Long-press the torch for a
brightness slider, DND for its levels. A tile taller than it is wide (home on its side in landscape) stacks them
instead. No packages needed.

### `30-agenda.owl` — Google Calendar
Page 2, 8×14. The next days of every selected Google calendar, today first. `owl-agenda json` runs every 10 minutes (90 s
timeout), so the tile does not need pi running. Tapping opens a two-week screen; pull down to refresh. With no account,
it shows the `owl-agenda login` command. Requires `python` and `nodejs`.

### `20-mail.owl` — Gmail
Page 3, 8×13. The inbox through `owl-mail` every 5 minutes (90 s timeout), in two parts: messages from a person that the
subject or snippet suggests want a reply, then the rest. A tap opens the message, a pull refreshes, and with no account
the tile shows the `owl-mail login` command. Requires `python` and `nodejs`.

### `05-recent.owl` — recent apps
Page 3, 8×3. The apps you opened last, from `android.recent` with no shell involved: as many icons as the tile has room
for, spread evenly, one per grid column up to eight and up to three rows, so a wide tile does not pack them into a strip.
A tap opens the app; a tile too short for the title shows the icons alone.

### `market-simonschubert-notifications.owl` — notifications
Page 4, 8×5. The phone's notifications newest first, with a count per app: a tap opens one, **×** dismisses it. Tapping
the tile lists them by app, with **earlier** for the older ones, **clear**, and an **all caught up** when nothing is left.
Android leaves ongoing/foreground notifications out, as in `controls.owl`. No packages needed.

### `10-today.owl` — date and weather
Page 4, 8×7. Date, current conditions, feels-like, high/low, and the next days, with sun times. Weather comes from
Open-Meteo and the location from `ipwho.is` by IP; tap to set a city instead. Tapping opens the 24-hour, 3-day, wind, UV,
sun and moon screen; °C/°F switch on the tile. Text is in English (`strings { en { … } }`); no Linux needed.

### `market-simonschubert-now-playing.owl` — now playing
Page 4, 8×4. Album art, title/artist, a seek bar, and previous/play/next, from `android.media`, so it needs the
notification access media widgets need. The title scrolls when it does not fit, the last track is kept when Android ends
the session, and a tap opens the app that plays it. With nothing playing it says so.

### `market-simonschubert-hacker-news.owl` — hacker news
Page 5, 8×16. The front page in HN's own rank order, with points, comments and site, fetched every 5 minutes, and under it
the week's top stories: **load 20 more** asks for a longer list (a pull starts again at 20), fetched every 15 minutes.
The list scrolls, a tap opens the story in the browser, and a pull at the top asks again; a failed fetch keeps the last
list. Requires `curl` and `jq`.

### `50-papers.owl` — papers
Page 6, 8×16. What's new on arXiv for software testing: the flaky tests, test generation, regression testing, mutation
testing, test oracles, fault localization and program repair work, LLM agents at testing, and cs.SE's newest testing
papers. `owl-papers` asks arXiv's own API for each search in `~/.config/owl-papers/queries`, newest first, and prints
the newest of each as JSON every 20 minutes (150 s timeout). The tile's list scrolls, as the hacker news tile's does:
each paper shows how long ago it came out, its first author and the search that found it, dotted while it's newer than
the last time you opened the list; a swipe moves through them, a pull at the top asks arXiv again, **load 20 more** under
the list asks for more, and the ↻ beside **papers** checks at once. The screen (tap the tile) has the same list wider —
authors, a few lines of abstract, the arXiv id, the category and the paper's comment — with filter chips per search,
**refresh** in its header or a pull, and **load 20 more** at its foot; a paper opens on arxiv.org. A failed fetch keeps
the last list and says **offline**. Requires `python` and `coreutils`.

### `40-pi-spend.owl` — pi spend
Page 7, 8×6. What pi cost today: dollars, tokens and sessions, the last seven days as a sparkline, the most-used model,
and whether pi is running now. `owl-usage` reads pi's own session logs (`~/.pi/agent/sessions`), adding up the cost and
tokens pi recorded for each message by the phone's local day — no API key, no network, about a quarter of a second for a
week of logs. When `pi-quotas` is set up for OpenCode Go (`~/.config/opencode/opencode-quota/opencode-go.json` with a
workspace id and auth cookie), the tile also shows the 5-hour and weekly quota windows as bars. A failed run keeps the
last good numbers. Requires `python`; tapping opens the agents screen.

### `market-weebowiz-dev-logs.owl` — dev logs
Page 7, 8×5. The dev log of this setup and of a project: its entries, the project's Markdown files and Linux diagnostics,
with a terminal so the coding agent can explain an error or fix it. It reads `~/.local/share/oma-devlogs` (written with
`oma-devlogs log --project …`) and offers **Set up**/**Update** when the programs under it are missing or old, without
touching the entries. Requires `python`, `bash`, `git`, `less`, `micro` and `coreutils`.

### `market-simonschubert-github.owl` — GitHub inbox
Page 7, 4×5, beside the repos tile. Three counts from `gh api` every 5 minutes: unread notifications, reviews waiting on
you and your open pull requests. A tap on a count opens its list, a tap on an item opens it on GitHub. Requires
`github-cli` and `jq`, and `gh` signed in on this system (it says **sign in** when it is not).

### `47-repos.owl` — repos
Page 7, 4×5, beside GitHub's inbox. Your own work rather than your notifications, one block per repository: a dot for
where it stands, the name, **success**/**failure** and when, then what the newest run built (the commit or pull request
title), its branch and how long it took. The **config** block on top is this setup's own git: what is changed but not
saved, what is committed but not pushed, the last commit, and a tap to its `git status` in a terminal. **↻** or a pull
in the screen asks again; a failed fetch keeps the last answer and says **offline**. The screen (tap the tile) has more
per repository: the full `owner/name` (a tap opens the repository), the workflow, the branch, the duration, the run
number and event, how many of the last five runs failed, the older runs with their own results — each opening the run —
and the config's changed files by name. Which repositories is `~/.config/owl-repos/repos`, one per line as
`owner/name` and, after a space, the name the tile shows it under (`gkapfham/curriculum-vitae cv`); without the file it
watches the website and the CV. Each repository costs one `gh api` call every fifteen minutes. Requires `git`,
`github-cli` and `jq`, and `gh` signed in on this system.

### `46-power.owl` — power
Page 8, 8×6. The battery: the level in the theme's colour for it, **charging**, **full** or **on battery**, the watts
going in or out, the time to full or, from the charge and the current, how long it has left, what the charger offers (a
slow brick or cable shows), the temperature, the health and the cycles, and the level over the last hours as a sparkline
scaled to what it did rather than to 0–100. Reads `android.battery` and `android.power` only, so it works with Linux
closed; a tap opens Android's battery settings. No packages needed.

### `market-rwdpena-widget-drain.owl` — widget drain
Page 8, 8×10. What each widget, panel and app in the folder costs, worst first: frames, commands, network and
terminals. The tile carries its own `owl-usage` analyser, installs it into `~/.cache/owl-usage/` on first run and after
a version bump, and runs it: it measures what it can (command CPU, the launcher's own half-rate warnings in `.errors/`)
and estimates the rest, writing `~/.cache/owl-usage/costs.json`, which the tile reads each minute. Tapping it opens the
model behind the estimate, what it noted for each file, and **analyze now**, **measure** and **recalculate**. Requires
`python`.

### `market-nicomaure-speedtest.owl` — speed test
Page 9, 8×10. One tap tests the connection through Fast.com (Netflix's CDN) and Cloudflare, drawn in the theme's colours:
download, upload, ping, jitter, the client's IP, city and provider, and the last twenty runs as history. The same test
runs from the tile's CLI. Requires `curl`, `jq` and `ncurses`.

### `market-nyaadesu-netbird.owl` — netbird
Page 9, 8×4. Whether this phone's NetBird VPN is up, the exit node it routes through and its public IP from `ipinfo.io`,
and your net's peers, subnets, DNS and latency from NetBird's API, with their exit nodes switched on or off. The API
token is a `secret` state, so it lives in Android's app data and never in this repository. Requires `iproute2` and
`iputils`.

### `sshd.owl` — SSH into the phone
Page 9, 8×2. Whether sshd runs, the address to reach it on (the NetBird tunnel first, then Wi-Fi) and the port, with a
tap to start it. `/usr/local/bin/omarchy-sshd` starts it on **2222**, because Android won't let the launcher's Linux bind
a port below 1024, and with passwords off: only keys in `~/.ssh/authorized_keys` get in. While that file is empty the tile
says `no key` and a tap opens it in the editor, so there is a way in before the first key is pasted. The server is
started again by the tile if it ever goes, and `omarchy-sshd stop` stops it. Requires `openssh`, `iproute2` and
`procps-ng`.

### `market-rcrohmana-storage.owl` — storage
Page 10, 8×9. A treemap of the Linux folders two levels deep, the phone's data partition free/used, and the caches that are
safe to clean, with per-item and **Clean** buttons. Android's own storage (photos, apps) is not visible from Linux, so the
folders are Arch's. It scans hourly (120 s timeout) and detaches cleaning with `setsid`. Requires `coreutils`,
`findutils`, `util-linux`, `gawk`, `sed`, `jq` and `pacman-contrib`.

### `backup-tile.owl` — backup
Page 10, 8×4. Shows the current backup state, the newest saved setup's date/time/size, and a **back up** button; the tile's
screen has **back up now**, **refresh list**, and the same saved-setups list as the app.

### `restore-tile.owl` — restore
Page 10, 4×4. Shows the newest saved setup and a **restore** button; the screen has **check newest**, **refresh list**, the
full saved-setups list, and **undo last restore** after a restore. Restoring is checked and can roll itself back — see
**Backup and restore**.

### `45-maintenance.owl` — maintenance
Page 10, 8×3. Four rows that would otherwise go unnoticed: pending Arch updates (counted against a private copy of the
databases in `/tmp`, so pacman's lock is never taken), Android's system updates, setup files changed but not saved yet,
and whether the last backup to Drive worked. Green at zero, yellow above it, red for a failure. Each row acts: Arch opens
`pacman -Syu` in a terminal, Android opens the launcher's settings, config runs `save.sh`, and backup runs
`owl-config save` (which also refreshes `status.json`). Requires `git`, `pacman` and `coreutils`.

### `backup.owl` — backup & restore app
In the app drawer. The same backup/restore screen as the tiles, for when home is not showing. It is an OWL app, not part
of the launcher APK.

---

## Panels and gestures

### `drawer.owl` — swipe up
The app drawer: your apps in one column, search as you type in the prompt bar, work-profile tab, folders, rename, hide,
grid/list and a–z/most-used/recent orders, an app's own icon or initials, and a long-press menu for
pin/info/uninstall/shortcuts/settings. The gear opens launcher settings and carries the update dot. It reads
`android.drawer` and `android.agents`. The stock version is `.stock-drawer.owl`; the launcher falls back to it if this one
is missing or broken, so the drawer cannot lock you out.

### `controls.owl` — swipe down
A control centre:

- **toggles** — torch (long-press for brightness), Do Not Disturb (long-press for priority/alarms/total silence), sound.
- **levels** — media volume.
- **battery** — percentage, bar, charging/plugged/on-battery, temperature, watts, current, and time to full while charging.
- **screen** — brightness percentage and bar, with `auto` when auto-brightness is on. Brightness is **read-only** for a
  launcher; tapping opens Android's display settings.
- **media** — art, title, artist, and previous/play/next.
- **next alarm** — the next alarm and when it is.
- **notifications** — non-ongoing notifications, with snooze 1 h, action buttons, reply, clear, swipe/long-press dismiss,
  and an explicit `none` when empty.

Android's notification source deliberately leaves out ongoing/foreground notifications (music, downloads, charging), so
those never appear as rows. The media card covers the music one. The panel's outer opacity is 0.97.

---

## Key bar and terminal

`keybar.owl` is the bar over the keyboard while typing in a terminal: esc, tab, ctrl, alt, shift, arrows, home/end/pgup/
pgdn, copy (`ctrl+insert`), paste (`shift+insert`) and photos. Ctrl/alt/shift latch for one key, or lock until tapped
again. The prompt line types into the terminal with `typeText`/`pressKey`; photo picks paste their Linux paths. It reads
`android.modifiers`. Above the keys sits this setup's own prompt line: a real text field where the keyboard's
suggestions, glide typing and microphone work, which a terminal's own field has none of — swipe the strip above the keys
up or tap it to open it, **send** types what it holds into the window that has the keyboard, and its backspace deletes in
the line rather than in the terminal. Terminal windows and terminal tiles use the `[terminal] font` from `style.toml` —
Maple Mono NF SemiBold — which is why the font is in the backup.

`strip.owl` is the strip of recent apps above home's prompt bar: tap one to open it, long-press for its menu (add to
home, app info, uninstall, share, and editing it by voice). It reads `android.strip`, and `.stock-strip.owl` is the
launcher's own copy, so a broken edit cannot leave home without a strip.

---

## Fonts

`Maple Mono NF` is not a pacman package here: the 16 TTFs are in `~/.local/share/fonts/maple-mono-nf`, installed by hand.
The 37 MB of TTFs compress to about 2.5 MB with zstd, so `save.sh` packs the whole `~/.local/share/fonts` into
`fonts.tar.zst` and every backup carries it. `restore.sh` extracts it and runs `fc-cache -f`; the restore snapshot also
includes it, so **undo last restore** puts back the previous font. Add another font to `~/.local/share/fonts` and the
next save includes it too.

Check what is visible with:

```sh
fc-list | grep -i 'Maple Mono NF'
fc-match 'Maple Mono NF'
fc-cache -f ~/.local/share/fonts
```

---

## Google Calendar — `owl-agenda`

`30-agenda.owl` reads Google Calendar through `owl-agenda`, which uses the pi `google-workspace` skill and its OAuth
token. pi does not have to be running.

```sh
owl-agenda                                  # next week, in the terminal
owl-agenda 14                               # two weeks
owl-agenda json                             # what the widget reads
owl-agenda accounts                         # signed-in accounts
owl-agenda whoami                           # the account a run would use
owl-agenda login --email you@example.com    # one-time sign-in, in the browser
```

Tokens live in `~/.pi/google-workspace/tokens/`, never in this repository. Optional defaults (account and days) can go
in `~/.config/owl-agenda/config`:

```
email=you@example.com
days=14
```

---

## Gmail — `owl-mail`

`20-mail.owl` reads Gmail through `owl-mail`, which uses the same skill and token as `owl-agenda`. A message is put
under **needs a reply** when a person wrote to you (not a list, a no-reply address or a machine notice) and the subject
or snippet asks something; the rest of the inbox follows.

```sh
owl-mail                                    # the inbox, in the terminal
owl-mail json --limit 30                    # what the widget reads
owl-mail accounts                           # signed-in accounts
owl-mail whoami                             # the account a run would use
owl-mail login --email you@example.com      # one-time sign-in, in the browser
```

Optional defaults (account and how many messages to fetch) can go in `~/.config/owl-mail/config`:

```
email=you@example.com
limit=30
```

---

## arXiv papers — `owl-papers`

`50-papers.owl` reads arXiv through `owl-papers`, which asks arXiv's API directly: no account, no key, nothing to sign
in to. The searches it runs live in `~/.config/owl-papers/queries`, one per line, `label: arXiv search`, and each
label becomes a filter chip in the tile's screen; `max:` is how many papers the answer holds and `per:` how many each
search asks for. Without that file it uses its own defaults (software testing, flaky tests, program repair, LLM agents,
and cs.SE's newest testing work).

```sh
owl-papers                                  # the newest, in the terminal
owl-papers 25                               # that many
owl-papers json                             # what the widget reads
owl-papers json --force                     # fetch again, past the five-minute cache
owl-papers json --max 60                    # 60 papers, for "load 20 more" in the tile's screen
owl-papers queries                          # what it watches
```

arXiv asks for one request every three seconds, so a fetch of five searches takes about fifteen; the answer is cached
in `~/.cache/owl-papers/last.json`, which is also what the tile shows when arXiv can't be reached. `--max` asks for a
longer list than `max:` in the queries file, and the cache is refetched whenever it holds fewer papers than were asked
for, so growing the list is one command. Nothing personal is asked for, so the searches can be anyone's.

---

## Dependencies

Every widget declares what its commands need in `requires { pacman: [ … ] }`. The set for this setup:

| package | used by |
| --- | --- |
| `python` | `owl-config` (backup/restore safety), `owl-usage` (pi spend and widget drain), `owl-papers`, `owl-agenda`/`owl-mail`'s helpers, dev logs' setup |
| `nodejs`, `npm` | `owl-agenda`, `owl-mail`, `drive.js`, the Google Workspace skill and its dependencies |
| `git` | `save.sh`, `owl-config`, the maintenance tile's config row, the repos tile, dev logs |
| `github-cli`, `jq` | the repos tile and the GitHub inbox, and `jq` shapes what storage, speedtest, hacker news and repos print |
| `curl` | speedtest (Fast.com, Cloudflare) and hacker news |
| `ncurses` | the speedtest tile's CLI |
| `iproute2`, `iputils` | netbird (interfaces, latency) and the address `sshd.owl` prints |
| `procps-ng` | `sshd.owl` |
| `util-linux` | `setsid` (storage clean), `flock` (backup/restore) |
| `zstd`, `tar` | `fonts.tar.zst` and the Drive archives |
| `fontconfig` | `fc-cache` after a font restore |
| `coreutils`, `findutils`, `gawk`, `sed`, `pacman-contrib` | the storage widget's scan and clean |
| `pacman` | the face's package count, the maintenance tile's pending updates |
| `openssh` | `sshd.owl` and `omarchy-sshd` (port 2222, keys only) |
| `less`, `micro`, `bash` | dev logs: reading and editing an entry |

Install anything missing with (there is no sudo in this container: the shell is root already):

```sh
pacman -S --needed python nodejs npm git github-cli jq curl ncurses iproute2 iputils \
  procps-ng util-linux zstd tar fontconfig coreutils findutils gawk sed pacman-contrib \
  openssh less micro bash
```

`owl-check` comes with the launcher; `fc-cache` comes with `fontconfig`. The Google skill installs its own npm
dependencies on first use (`restore.sh` does it after a restore).

---

## Backup and restore

### Saving to git

```sh
~/omalauncher-config/save.sh                 # dated message
~/omalauncher-config/save.sh "new keybar"    # your own message
```

`save.sh` copies the live setup into the repository, rebuilds `fonts.tar.zst`, commits, and pushes if a remote exists. If
nothing changed it says so and stops.

### Saving to Google Drive

```sh
~/omalauncher-config/drive-backup.sh
~/omalauncher-config/drive-backup.sh "before the layout change"
```

It saves to git, packs `HEAD` into `omalauncher-config-YYYYmmdd-HHMMSS.tar.gz`, and uploads to Drive →
**omalauncher-backups**, keeping the newest 10. `OWL_AGENDA_ACCOUNT` picks another signed-in Google account.

### From the launcher

- **backup** tile on page 10: **back up** now; tap for the list.
- **restore** tile on page 10: **restore** the newest; tap for check, list and undo.
- **backup & restore** app in the drawer: the full screen.

### The CLI

```sh
owl-config save "message"                 # save + upload
owl-config list                           # refresh the cached Drive list
owl-config contents latest                # what is inside one backup
owl-config check latest                   # download, validate, change nothing
owl-config restore latest                 # apply, with checks and a snapshot
owl-config restore <id|name> --dry-run    # same as check
owl-config undo                           # put back the pre-restore snapshot
owl-config status                         # what the last run said
```

### Why a restore cannot silently break things

1. **Check first.** `check newest` / `owl-config check latest` downloads the archive and validates it without touching
   the live setup: the tar is unpacked safely, `layout.toml` and `style.toml` are parsed, every widget the layout names
   is present, every `.owl` file starts with a real OWL kind, and `fonts.tar.zst` is integrity-tested with `zstd -t`.
2. **Snapshot first.** Before applying, the whole current setup is copied to
   `~/.local/share/omalauncher-restored/before-restore-<date>/`: widgets, style, home, themes, backgrounds, fonts, pi
   settings/extensions/themes, the CLI, and `AGENTS.md`.
3. **Check after applying.** `owl-check` runs on every live widget/app. A check is also made just before, so a widget that
   was already broken does not count against the restore. If a file that compiled before now says **“doesn't compile”**,
   the snapshot is put back **automatically**.
4. **Undo.** If the restore succeeds but you do not like it, **undo last restore** (or `owl-config undo`) puts the
   snapshot back. The snapshot also preserves fonts.
5. **One at a time.** `flock` stops a backup and a restore from overlapping. Everything is logged in
   `~/.cache/owl-config/log.txt`; the tiles and app read progress from `~/.cache/owl-config/status.json`.
6. **The tool survives old backups.** If an old backup contains an older `owl-config`, the current one is kept, so the
   check and undo commands stay available.

What this cannot guarantee: a widget's external service (offline weather, expired Google token), widget `persist` values
or `secret` values (kept in Android app data), and Android app data. Those show as runtime problems, not a broken home.

### Restoring on this phone, or a new one

- From the launcher: **restore** tile or **backup & restore** app → **check newest** → **restore**.
- From the terminal: `owl-config restore latest`.
- By hand: download the newest `.tar.gz` from Drive, extract it in `~`, run
  `~/omalauncher-config/restore.sh`; or clone the repository and run `restore.sh`.

`restore.sh` also sets its own copy aside under `~/.local/share/omalauncher-restored/<date>/` and `owl-check`s every
restored widget. It installs the fonts and runs `fc-cache`. After a new-phone restore, sign in to Google again:

```sh
owl-agenda login --email you@example.com
```

Re-enter any widget secrets (they are never in files) and check `fc-list` if text looks wrong.

---

## The repository on GitHub

`origin` is <https://github.com/gkapfham/omalauncher-config>, branch `main`, and it is **public**. The setup has
personal paths, calendar and repo settings and pi setup in it, but no tokens: pi's `auth.json`, the Google tokens and
every widget `secret` stay out (see **What is in this repository**). Keep that in mind before adding anything private.

`save.sh` commits and pushes every save. The push works because the GitHub CLI is signed in as `gkapfham` and git asks it
for the credentials:

```sh
gh auth status               # who is signed in, and with which scopes
gh auth setup-git            # what save.sh needs: git's credential helper, pointed at gh
```

Without that helper `save.sh` still commits, and says the push was skipped. To use a token instead:

```sh
git config --global credential.helper store
printf 'https://<token>@github.com\n' > ~/.git-credentials
```

A **fine-grained personal access token** for only this repository with **Contents: Read and write** is enough; revoke it
on GitHub if the phone goes away.

### Starting again on a new phone

```sh
gh auth login                                              # or the token above
gh repo clone gkapfham/omalauncher-config ~/omalauncher-config
~/omalauncher-config/restore.sh                            # then owl-check, then owl-agenda login
```

`restore.sh` works from the repository directory and writes into `~`. `drive-backup.sh` does the git save and the Drive
upload together; if the repository is ever lost, `gh repo create omalauncher-config --private --source=. --remote=origin
--push` makes it anew from the directory.

---

## Editing and checking

After editing a widget, style or layout, save the file and run:

```sh
owl-check ~/.config/omalauncher/widgets/my-widget.owl
```

It waits for the launcher to load the saved file, prints compile errors, and gives a preview PNG (the tile and its screen,
or an app's view) at the real size. Look at it for text that overflows. Terminal tiles are not previewed.

Where errors appear:

- `~/.config/omalauncher/style/errors.txt` — style settings that were ignored.
- `~/.config/omalauncher/home/errors.txt` — layout entries that could not be read.
- `~/.config/omalauncher/widgets/.errors/<file>.txt` — compile/runtime errors for a widget; the tile shows them too.
- `~/.config/omalauncher/widgets/.preview/` — the PNGs from `owl-check`.
- `~/.cache/owl-config/log.txt` and `status.json` — backup/restore.

Scripts can set a widget's state or refresh it:

```sh
owl-send ~/.config/omalauncher/widgets/build.owl set status passing
owl-send ~/.config/omalauncher/widgets/build.owl refresh
```

After changes you want to keep:

```sh
~/omalauncher-config/save.sh "what changed"
```

or tap **back up** on page 10.

---

## Troubleshooting

| Problem | Look at |
| --- | --- |
| a widget shows `…` or part of it is missing | `widgets/.errors/<file>.txt`, then `owl-check` it |
| extra counts or an estimate look wrong in the GitHub inbox or repos | `gh auth status`; both say **sign in** without a session |
| a style change was ignored | `style/errors.txt`; compare with `defaults.toml` |
| a tile is missing or in the wrong cell | `home/errors.txt`; edit `layout.toml` or move it on the phone |
| the drawer is broken | swipe up falls back to `drawer.owl`; `.stock-drawer.owl` is the shipped one |
| no notifications in controls | ongoing/foreground notifications are hidden by Android; media appears as the media card |
| no brightness slider in controls | Android lets a launcher read brightness but not set it; tap opens Display settings |
| text is in a fallback font | `fc-list \| grep -i 'Maple Mono NF'`; restore fonts with `restore.sh` or `fc-cache -f` |
| the agenda says "offline" | `owl-agenda accounts`, `owl-agenda login --email …`, or `owl-agenda` in a terminal |
| a backup says error | `owl-config status`, `~/.cache/owl-config/log.txt` |
| a restore went wrong | **undo last restore**, or `owl-config undo`; snapshots are in `~/.local/share/omalauncher-restored/` |

---

## Limits

- Widgets have at most 500 nodes (a face/page 1000), 4000 drawing calls per frame, 64 images and 128 SVGs on show at
  once, and a step budget per update.
- A widget's sources run only while its page is visible (or a neighbour is), except for a widget whose screen is open.
- Ongoing notifications, the launcher's own service, and system background services are never in `android.notifications`.
- Brightness, Wi-Fi, Bluetooth, airplane mode and location are readable but not switchable by a launcher; taps open
  Android's own panels.
- Widget `persist` and `secret` values live in Android app data and are not in file backups.
- Google OAuth tokens are not in this repository; sign in again on a new phone.
- Android app data, photos, downloaded files and installed APKs are not backed up.

---

## Credits

The face is Simon Schubert's **omarchy** face; quick settings is rat0sh1's; storage is rcrohmana's; notifications, the
GitHub inbox, hacker news and now playing are Simon Schubert's; speedtest is nicomaure's; netbird is nyaadesu's; widget
drain is rwdpena's; dev logs is weebowiz's; today is from the widget store. The agenda and mail widgets, `owl-agenda`,
`owl-mail`, `owl-papers`, `owl-usage`, the `backup`/`restore` app and tiles, the controls panel edits (battery,
brightness, notifications header), the recent-apps tile, the key bar's prompt line, the font bundle and `owl-config` are
this phone's own. The drawer, key bar and strip are the launcher's stock ones, edited here (the strip not at all). The OWL
docs are in `~/.config/omalauncher/widgets/docs/`; the launcher is at <https://github.com/SimonSchubert/omalauncher>.

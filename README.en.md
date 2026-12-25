# dsh-novel-shelf

**Office-sloof reading**: keep a local txt novel in the DSH (DeepSeek Harness) right sidebar while you keep working on your project. Since v0.2.0 it also ships an **AI companion** that comments on whatever you just read.

![plugin](https://img.shields.io/badge/dsh--plugin-4d6bfe)

![The AI companion: character in the corner with a speech bubble](docs/screenshot-ai-companion.png)

![The "小说书架 / Novel Shelf" panel in the DSH right sidebar](docs/screenshot-right-panel.png)

![The whole DSH window with the "小说书架 / Novel Shelf" tab open in the right sidebar](docs/screenshot-full.png)

## What's new in v0.4.4

- **DSH 0.3.0 support**: `engines.dsh` is now `>=0.2.0-0 <0.3.0-0 || >=0.2.1-0 <0.3.0-0 || >=0.3.0-0 <0.4.0-0`, so 0.3.0-rc.1 through 0.3.0-rc.4 and the 0.3.0 release install directly; `dsh.compatibility.dshReleases` now lists 0.3.0-rc.4.
- **Followed the WebServer admission migration**: since DSH 0.2.2-rc.2 `connection.requestRejection` is gone and route admission is decided by `webServer.register`'s `auth` option (default `required`). Both routes now declare `auth: 'required'` explicitly, so 0.3.x no longer relies on the removed hook and 0.2.x behaviour is unchanged (stricter, never looser).
- Added `dsh.manifestVersion: 1`. Feature-identical to the previous release; `hosttest` / `smoke` pass and the plugin loads on a real 0.3.0-rc.4 install.

## What's new in v0.4.3

- **Corrected version declaration**: `engines.dsh` used to be `>=0.2.0-rc.2`, which under semver **does not cover** prereleases such as `0.2.1-rc.5` (a prerelease only matches when its major.minor.patch equals the baseline). It is now `>=0.2.0-0 <0.3.0-0 || >=0.2.1-0 <0.3.0-0`, covering the prereleases of both the 0.2.0 and 0.2.1 lines while explicitly excluding the untested 0.3.0.
- **Added `dsh.compatibility`**: lists the DSH versions actually tested (0.2.0-rc.2 / 0.2.1-rc.1 / 0.2.1-rc.5) so the market and the plugin manager can read them directly.
- Feature-identical to the previous release; no code changes.

## What's new in v0.4.0

This release fixes the most fundamental problem: **readers should not have to hunt for books themselves**.

- **A built-in public-domain Chinese library, 434 titles**: the shelf toolbar gains a library button. Open it and you get a catalogue — *Journey to the West*, *Dream of the Red Chamber*, *Romance of the Three Kingdoms*, *Water Margin*, *Investiture of the Gods*, *Strange Tales from a Chinese Studio*, *The Scholars*, *The Travels of Lao Can* are all in there. Search by title or author, hit "Download", and the book lands on your shelf ready to read. No txt hunting, no paths, no book-source config.
- **Sourced from Project Gutenberg's Chinese collection**: the plugin ships only the **catalogue** (a 44 KB JSON); the text is fetched from a CDN when you click download, so it costs nothing in package size.
- **Download lands straight on the shelf**: stored under `%APPDATA%/novel-reader/public-domain/` and fully readable offline afterwards; downloading the same book twice does not create a duplicate.
- **Four CDNs with automatic fallback**: `cdn.jsdelivr.net` → `gcore` → `testingcf` → `fastly`, whichever answers.
- **Gutenberg's header and footer are stripped automatically**: the licence blurb, the `Produced by` line, the `*** START/END OF THE PROJECT GUTENBERG EBOOK ***` markers and the file-naming note all go away, so the book opens at chapter one. Measured on *Journey to the West*: 2.24 MB, 90 chapters, about one second to download.

## What's new in v0.3.0

This release fills in what the shelf was missing most: **you can bring your own books in**, without first digging an absolute path out of a file manager.

- **Three import routes**: the `+` button in the toolbar opens the import panel — **pick a file** (or drag a txt onto it), **browse folders**, **type a path** — all landing in the same shelf.
- **Browsing is zero-copy**: the host does its own `readdir` and gets the real path, so clicking "Import" records that path in the shelf — nothing is moved, copied, or duplicated on disk. One level only, `.txt` only (web-novel folders hold thousands of files; recursing would stall the panel), with "up one level" and "home" navigation.
- **Only file-picking stores a copy**: the browser cannot hand a page a real path any more (`File.path` is long gone), so this route sends the bytes to the host, which stores a copy under `%APPDATA%/novel-reader/imported/` whose name carries the content hash. Importing the same file twice hits the same name instead of creating a second book.
- **Removing a book cleans up its copy**: removing from the shelf deletes only copies under `imported/`; **the original file you picked is never touched**.
- **Uploads up to 100 MB**: novel txt files are routinely tens of megabytes, so the upload route gets its own limit instead of the 1 MiB one the config routes use; every other endpoint stays as it was.

## What's new in v0.2.0

This release turns the AI reading companion into something you actually use, and fixes a few things that got in the way:

- **The companion is no longer hidden behind the panel**: the polling used to live inside the "AI 陪读" panel, so closing it stopped the polling and the avatar vanished. Now switching it on makes it **say something right away**, then keeps going on your chosen interval; the little character and its speech bubble stay in the corner while the panel is closed.
- **A floating character with a speech bubble** in the bottom-right corner of the reader.
- **Pick your own model**: the "模型" panel lists the providers registered inside DSH together with their models; pick one, or fill in your own **OpenAI-compatible endpoint + API key** (baseURL / apiKey / model id) and bill it to your own account.
- **Errors that say what is wrong**: instead of a bare "模型没有返回内容", you now get the **route** that failed and the **reason** (invalid key / not signed in / unknown model / quota), and a provider that is not configured yet shows its own error right in the panel.
- **Switching conversations no longer loses your page**: leaving for another session used to drop you back on the shelf; the open book is now remembered per session.
- **The reading position is restored across sessions**, and the progress file is written back reliably.

## Features

- **Right-sidebar reading**: opens as a native DSH right-sidebar tab — no new window, no app switch. Your project stays on screen while the novel rides along.
- **Local txt shelf**: three ways to add a book — pick a file, browse folders, or type an absolute path. Picking a file has the host store a copy; browsing and typing are zero-copy and read your original file in place. The plugin never uploads anything.
- **Built-in public-domain library (434 titles)**: the catalogue ships with the plugin; the text is fetched only when you click download, and is fully offline afterwards. Sourced from Project Gutenberg. See [how the public-domain library works](#how-the-public-domain-library-works).
- **Three books built in**: three novels land on the shelf automatically the first time you open the sidebar — no file hunting, no path config. Remove them if you want; they stay removed.
- **Chapter splitting**: recognises `第 N 章 / 节 / 回 / 卷 / 篇` headings, with a length-based fallback.
- **Encoding detection**: UTF-8 / UTF-8 BOM / UTF-16LE / UTF-16BE / GB18030.
- **Full-text search**: matches within chapters and reports the chapter name plus a context snippet.
- **Reading progress**: chapter index and scroll ratio are written back and restored on reopen.
- **Five colour schemes**: white / eye-care green / sepia / dark grey / pure black, matching novel-reader's `body[data-theme]` names and colours.
- **Shares data with novel-reader**: reads and writes `books.json`, `settings.json` and `annotations/*.json` under `%APPDATA%/novel-reader`, so theme and progress stay in sync with the desktop app.
- **Zero runtime dependencies**: only Node built-ins and services the DSH host already provides. No third-party dependency. The plugin goes online in exactly two cases: you switch the AI companion on, or you click "Download" in the public-domain library.
- **AI companion (off by default)**: once switched on, the AI roasts whatever you just read every few minutes, in four styles (roast / warm / detective / slacker), or on demand with "say it now". Switching it on makes it speak immediately — you do **not** have to open the panel first — and the companion character plus its speech bubble stay in the corner. Pick a model from the providers registered in DSH, or supply your own OpenAI-compatible endpoint and API key. Off means the model is never called. See [docs/ai-companion.md](docs/ai-companion.md).
docs/public-domain-library.md  public-domain library: how the catalogue is generated, the naming rule, text unwrapping

### How the bundled books work

The bundle ships a `books/` directory (about 7.3 MB, three txt files). The plugin **never writes a machine-local `D:\...` absolute path into the shelf** — on another machine that path does not exist and the shelf breaks. So instead:

1. On the first shelf read (`library.get`), the host side checks which bundled books are missing from `books.json`.
2. The missing ones are **copied** out of the bundle's `books/` into `%APPDATA%/novel-reader/books/<title>.txt`.
3. That **in-data-dir copy path** is what goes into `books.json`, so the shelf shows them.

Three hard rules: idempotent (dedup by title, never added twice), never breaks the shelf (a failed copy only logs a `console.warn`), and **once you delete a bundled book it stays deleted** (its title is recorded in `removed-bundled.json`). Tests point the bundle directory at a sandbox via the `NOVEL_SHELF_BOOKS_DIR` environment variable, so the unit tests do not depend on the real novels in the repo.

### How the public-domain library works

Behind the library button in the shelf toolbar is `catalog/zh.json` — **a catalogue only, no text**: 44 KB, 434 entries, each `{id, title, author, downloads, repo}`. The text is fetched on demand:

1. Click "Download" → `catalog.download` looks the entry up by `id`.
2. It tries four jsDelivr edges in turn (`cdn` → `gcore` → `testingcf` → `fastly`) at `https://<host>/gh/GITenberg/<repo>@master/<id>-0.txt`.
3. The bytes come back with Gutenberg's licence header, `Produced by` line, `*** START/END ***` markers and file-naming note stripped, leaving only the text.
4. It is stored at `%APPDATA%/novel-reader/public-domain/<id>-<title>.txt` and enters the shelf through the same `addBookAt` path local imports use.

**Why GITenberg**: the official Project Gutenberg site and the usual mirrors are unreachable on some networks, while GITenberg is its GitHub mirror organisation, so jsDelivr's CDN can serve the files. Repo names are built by replacing every non-alphanumeric character in the title with one `-`; titles with subtitles miss that rule, so catalogue generation falls back to a GitHub search (345 of 434 resolved by rule, 89 by search). The generation approach is documented under `docs/`; it does not run at runtime.

**Why a catalogue and not the texts**: the 434 texts come to roughly 900 MB — too big to ship and pointless, since most people read a handful of them.

## Install

### Option 1: plugin market (recommended)

Search `dsh-novel-shelf` in the DSH plugin market and click install.

### Option 2: command line

```sh
dsh plugin --profile desktop add good-saltfish/dsh-novel-shelf
```

### Option 3: from a checkout

```sh
git clone https://github.com/good-saltfish/dsh-novel-shelf
dsh plugin --profile desktop add link:<repo path>
```

### Option 4: manual tarball

Download `dsh-novel-shelf-<version>.tgz` from [Releases](https://github.com/good-saltfish/dsh-novel-shelf/releases), then:

```sh
dsh plugin --profile desktop add file:<tgz path>
```

> **Refresh the DSH page after installing.** The plugin's client half loads with the page; neither an install nor an upgrade hot-swaps an already loaded module. After the refresh a "小说书架 / Novel Shelf" tab appears in the right sidebar.

## Usage steps

1. **Open the right sidebar**: click the right-column button in the top-right of the DSH window.
2. **Pick the "小说书架" tab**: choose it in the tab bar at the top of the right sidebar to reach the shelf.
3. **Three books are already there**: on the first open the three bundled novels are copied out of the plugin and added to the shelf automatically. Click one to start reading right away.
4. **Want a classic: use the library button**. The book icon in the toolbar opens the **public-domain library** with all 434 titles; search by title or author (say "Red Chamber"), click "Download" on a row, and a second later the book is on your shelf. Downloaded rows are marked as already on the shelf, and clicking again will not add a duplicate.
5. **Add more books**: hit the **`+`** button in the toolbar and pick one of three routes —
   - **Pick a file**: click "Pick file", or just drop a txt onto the panel. The browser only hands the page bytes (it stopped exposing real paths long ago), so this route has the host store a copy under `%APPDATA%/novel-reader/imported/` and register that. The copy carries the first 16 hex digits of the content hash in its name, so importing the same file twice will not create a second book.
   - **Browse folders**: click "Browse folders"; the host lists the directory itself (one level, `.txt` only) and clicking "Import" adds the real path with **zero copying**. Web-novel folders often hold thousands of files, hence one level and no recursion.
   - **Type a path**: enter an absolute path in the shelf's bottom input (e.g. `D:\books\foo.txt`) and press Enter — exactly equivalent to browsing.
6. **Start reading**: click a title — the chapter text appears directly in the right sidebar.
7. **Navigate**: "上一章 / 下一章" switch chapters, the catalogue button next to the title opens the chapter list, and the search box runs a full-text search over the book (press Enter; a hit reports the chapter name plus a context snippet).
8. **Tune the page**: the bottom slider changes the font size, the five swatches switch the background (white / eye-care / sepia / dark grey / pure black).
9. **Progress is saved for you**: the chapter index and scroll ratio are written to `%APPDATA%/novel-reader/annotations/<id>.json`, so reopening lands you where you left off.
10. **Want the companion**: click **"AI 陪读"** at the bottom, flip the switch, and the first remark arrives right away; the companion character shows up in the corner and clicking it opens the bubble. The interval and the style live in the same panel.
11. **Change the model**: click **"模型"** at the bottom, pick one of the providers registered in DSH, or fill in your own OpenAI-compatible endpoint and API key. "测试" sends one real minimal request — a sample on success, and on failure it names the route and the reason. With nothing configured you get the DSH default model.

> The right sidebar is narrow — widen the window for a more comfortable reading column.

## How it works

Useful background if you want to modify the plugin yourself:

1. **Host half (`lib/host.js`)** registers a prefix route inside `ctx.effect()` with `ctx.webServer.register({kind:'prefix', path:'/novel-shelf/api'})`, exposing 19 methods: shelf `library.get` / `library.add` / `library.remove`, text `book.open` / `book.chapter` / `book.save` / `book.search`, settings `settings.save`, model `model.options` / `model.save` / `model.reset` / `model.test`, companion `companion.get` / `companion.config` / `companion.tick` / `companion.nudge` / `companion.clear`, plus `reader.session.get` / `reader.session.set` which remember the open page per session.
2. **Every request passes a trust fence first**: `ctx.connection.requestRejection(req)` decides whether the call comes from a trusted browser session (a bare command-line call is always 403), backed by a `Sec-Fetch-Site` cross-site rejection. Method names are allow-listed with `Object.hasOwn(api, method)` so prototype members such as `POST /novel-shelf/api/constructor` cannot be reached. Request bodies are capped at 1 MiB.
3. **The host half does the real IO**: disk reads, encoding detection, chapter splitting, full-text search and JSON persistence (write to a temp file then rename; a corrupt JSON is first backed up as `*.corrupt-<timestamp>` and then falls back instead of being silently overwritten). Paths are always normalised with `path.resolve`.
4. **Client half (`lib/client.js`)** mounts through `window.__ModuleLoader__.load({id:'dsh-novel-shelf', factory})`. It first calls `ctx.inject(['sidebarRight','sidebarRightTabs'], ...)` to obtain the right-sidebar tab registry, registers a tab type (`id = dsh-novel-shelf/reader`, `kind = dsh-novel-shelf:reader`), then occupies two keyed slots through `ctx.slots.inject('sidebar.right.pane.tab', ...)` (body and title).
5. **A slot injection callback must return a cleanup function** — otherwise the host never occupies the slot and the panel degrades to the host placeholder "这类内容还没有可用的查看方式" ("this kind of content has no viewer yet"). This is the most common pitfall when writing a DSH right-sidebar plugin.
6. **The panel calls the API**: the client builds `novel-shelf/api/<method>` (leading slash removed, resolved against `document.baseURI`), POSTs JSON, and receives `{ok:true,value}` or `{ok:false,error}`.
7. **Settings are shared**: theme, font size and line height are written to `%APPDATA%/novel-reader/settings.json`, which the novel-reader desktop app also reads, so the two stay in sync.

## Data layout

| File | Content |
| --- | --- |
| `%APPDATA%/novel-reader/books.json` | Shelf (path, name, size, added time) |
| `%APPDATA%/novel-reader/books/` | Local copies of the three bundled books (copied out of the bundle on first shelf read) |
| `%APPDATA%/novel-reader/imported/` | Copies of books added via "Pick file" / drag-and-drop; removing such a book from the shelf deletes its copy here — **your original file is never touched** |
| `%APPDATA%/novel-reader/public-domain/` | Books downloaded from the public-domain library, named `<Gutenberg id>-<title>.txt`; fully readable offline once downloaded, and the copy is deleted when you remove the book from the shelf |
| `%APPDATA%/novel-reader/removed-bundled.json` | Titles of bundled books you removed — they are never auto-installed again |
| `%APPDATA%/novel-reader/settings.json` | Theme, font size, line height, last read book |
| `%APPDATA%/novel-reader/annotations/<id>.json` | Highlights and reading progress per book |
| `%APPDATA%/novel-reader/plugin-client.log` | Runtime diagnostics of the client half (tags and counters only, no text) |

Windows uses `%APPDATA%`, macOS `~/Library/Application Support/novel-reader`, Linux `~/.config/novel-reader`.

When a JSON file is corrupt the plugin first backs it up as `*.corrupt-<timestamp>` and then falls back to an empty value — it never silently overwrites the original data.

## Privacy

- All data stays in the local plugin data directory.
- **With the AI companion off and no library download running, the plugin makes no network request at all.** With the companion on, only the short passage you just read (about six paragraphs, 1200 characters at most) is sent to the one model provider you configured inside DSH — no third-party relay. If the text must not leave your machine, leave the switch off.
- **Library downloads only touch a CDN**: when you click "Download", the plugin asks a jsDelivr edge (`cdn` / `gcore` / `testingcf` / `fastly`) for that one public-domain text. The request carries the Gutenberg book id and repo name only — no machine details, no shelf, no reading history. Once downloaded the book stays local and the plugin goes quiet again.
- The host route uses the official trust fence (`ctx.connection.requestRejection`) and rejects cross-site requests, so a bare command-line call is denied.
- Only `.txt` is accepted, request bodies are capped at 1 MiB, and the API method allow-list uses `Object.hasOwn` so prototype members cannot be reached.
- The companion log `%APPDATA%/novel-reader/plugin-client.log` records tags and counters only, never the text.

## Development

### Layout

```
lib/host.js            host half: file IO, encoding detection, chapter splitting, full-text search, JSON persistence, HTTP route, model catalog, companion
lib/client.js          client half: right-sidebar tab registration, shelf / reader / companion panel / model panel, five theme palettes
assets/reader-avatar.png  the companion character (floating in the corner, ~114 KB PNG)
books/                 the three bundled txt files (~7.3 MB, shipped with the bundle, copied to the data dir on first run)
catalog/zh.json        public-domain catalogue (434 titles, 44 KB, metadata only — no text)
locale/zh.json         Chinese strings
locale/en.json         English strings
docs/ai-companion.md    how the AI companion is configured and what it sends out
docs/screenshot-*.png  screenshots
test/hosttest.mjs      host-half unit tests
test/smoke.mjs         client-half interaction smoke test (self-contained minimal React stub)
screenshots.json       plugin-market screenshot declaration
```

### Run the tests

```sh
npm test        # host-half unit tests + client-half interaction smoke test (self-contained minimal React stub, no DSH runtime needed)
```

### Pack and install locally

```sh
npm pack --pack-destination .
dsh plugin --profile desktop add file:.\dsh-novel-shelf-0.2.0.tgz
```

After changing the client half, **refresh the page** before verifying. After changing the host half, reinstall the bundle.

### Cut a release

```sh
npm version patch
npm pack --pack-destination .
gh release upload v0.2.0 dsh-novel-shelf-0.2.0.tgz --repo good-saltfish/dsh-novel-shelf
```

Name the release asset with its version (`dsh-novel-shelf-<version>.tgz`) and reference it from the catalog entry with a pinned path `releases/download/v<version>/<asset>`, so `latest/download/` does not 404 on the next release.

### After submitting to the market: that red check will not clear on its own

`Submission gate` blocks repositories younger than one day. That is a hard rule and it passes once the day is up. But **the verdict is a snapshot, and it is only recomputed on push**.

There is a `regate.yml` that re-runs red gates every six hours, but it caps each pass at `MAX_RERUNS=20` and works through pull requests in ascending number order. Pull request numbers in this list are already past eight thousand and the queue is long, so yours is very likely beyond the cap — the "clears in about 24h" promise does not hold for a pull request at the tail, and the red just sits there with nothing pushing it.

So once the repository is a day old, **push an empty commit to your fork branch** to trigger a re-run:

```sh
git commit --allow-empty -m "chore: re-trigger the submission gate (repository is now a day old)"
git -c http.version=HTTP/1.1 push origin <branch>
```

The empty commit changes no file; it only asks CI to judge again. If the age bar is met the gate turns green at once and the PR moves from `UNSTABLE` to `CLEAN`.

If a push fails with `Recv failure: Connection was reset`, add `-c http.version=HTTP/1.1` — that fixes it in practice.

One more thing: merging is a maintainer's manual act. With everything green and no review, the PR is simply waiting in the queue, and a polite comment on the PR is the only legitimate way to move it along. Until the entry lands on upstream `main`, the market cannot find it — the market reads `data/plugins/*.yml`, and anything not on `main` is a 404.

## License

MIT

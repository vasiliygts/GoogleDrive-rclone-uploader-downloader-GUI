# RcloneSync GUI

*[Українською](README.md) · English*

A visual front end for [rclone](https://rclone.org) and Google Drive: two trees
side by side, a job queue, live progress, uploads and downloads.
Python + tkinter, no pip dependencies at all.

![Application window](Screenshot/Screenshot_engl3.png)

In the shot the lower blocks are collapsed: each leaves a single line with a
summary of what is inside, and Dry-run being on announces itself in red.

The interface speaks both languages: pick **Language** in the top bar, the
choice is remembered.

The program runs on your computer only and collects nothing about you — the
details are in the [privacy policy](PRIVACY.en.md).

## What you need

Two third-party things, both free:

* **Python 3.9 or newer** — the program itself is written in it
* **rclone** — it does the transfers; **it is not in this repository**,
  it is an 85 MB third-party binary

Below is how to install both from scratch. If you already have them, go
straight to [authorising with Google Drive](#authorising-with-google-drive).

## Installing Python

The simplest way is the installer from
[python.org/downloads](https://www.python.org/downloads/), the **Download
Python** button at the top of the page.

On the **first** installer screen tick **«Add python.exe to PATH»** — it is
at the bottom and is cleared by default. Without it the `python` command will
not work in a console. Then **Install Now**; nothing else needs touching:
tkinter, which draws the program's window, is part of the standard set and is
installed along with it.

With `winget` instead:

```
winget install --id Python.Python.3.13
```

The version is at the end of the identifier — put a newer one there if it has
been released.

To check, open a command prompt (Win+R → `cmd`) and type:

```
python --version
```

It should answer `Python 3.13.x` or similar. If the Microsoft Store opens
instead, Windows did not find Python and offered its own shortcut: either the
PATH box was not ticked, or the console was opened before the installation
(closing and reopening it is enough).

## Installing rclone

The program looks for it in this order: next to the script → in `PATH` → in
the usual installation folders. So any of these will do.

**Option 1, one command:**

```
winget install Rclone.Rclone
```

Close the console and open it again afterwards, otherwise it does not yet know
about the new program.

**Option 2, portable** — installing nothing into the system:

1. Open [rclone.org/downloads](https://rclone.org/downloads/)
2. Take **Windows · AMD64 · 64 Bit** (for an ordinary PC; ARM64 is only for
   tablets and laptops with ARM processors)
3. Unpack the zip and put `rclone.exe` into the same folder as
   `Rclone_sync_gui.py`

The program will pick it up by itself, no path to configure.

It is worth checking the downloaded archive against `SHA256SUMS` on the site.

To check:

```
rclone version
```

If it answers `rclone v1.7x.x`, you are done. If it says the command is not
recognised while you put `rclone.exe` next to the script, that is normal: from
an arbitrary folder the console does not see it, but the program does.

## Getting the program itself

Without git: on the repository page use the green **Code** button →
**Download ZIP**, then unpack it anywhere. Updates will have to be downloaded
the same way by hand.

With git:

```
git clone https://github.com/vasiliygts/GoogleDrive-rclone-uploader-downloader-GUI.git
```

## Authorising with Google Drive

A one-off procedure, done **before** the first run of the program:

```
rclone config
```

Answers for the wizard: `n` → name `gdrive` → storage `drive` → leave
`client_id` and `client_secret` empty → scope `1` (full access) →
`service_account_file` empty → advanced `n` → auto config `y`.

A browser opens: pick the account → **Advanced** → **Go to rclone (unsafe)** →
allow. The `Waiting for code...` line in the console can be ignored — rclone
collects the code itself through a local web server on `127.0.0.1:53682`. Then
`n` (not a Shared Drive) → `y` → `q`.

To check: `rclone lsd gdrive:` should list the folders from Drive.

The token lands in `rclone.conf` (`rclone config file` prints the path).
**It is the key to the account — never publish it or put it in a
repository.** It is already in `.gitignore`.

## Your own client_id — worth doing straight away

While `client_id` and `client_secret` are left empty in `rclone config`,
rclone talks to Google under a **shared** account, one for all of its users
worldwide. The API quota is shared as well, so at a busy hour an upload runs
into `403 rate limit` even when you yourself make only a few requests per
second. Your own `client_id` gives you a quota of your own — and that is the
only thing that really cures the 403.

On top of that, Google is retiring the shared `client_id` during 2026, so
sooner or later this has to be done anyway.

The procedure is free and takes about a quarter of an hour. The official
description:
[rclone.org/drive/#making-your-own-client-id](https://rclone.org/drive/#making-your-own-client-id).

### Step by step

1. Open [console.cloud.google.com](https://console.cloud.google.com/) under
   the account whose Drive you are going to use.
2. Create a project: the project switcher at the top left → **New project** →
   any name → **Create**. Then make sure that project is the one selected at
   the top.
3. Enable the API: **APIs & Services → Library** → find **Google Drive API** →
   **Enable**. Without this step nothing else will work.
4. Fill in the consent screen: **APIs & Services → OAuth consent screen** →
   type **External** → the application name, your support email and developer
   contact email. For the privacy policy field you may use a link to this
   repository's [PRIVACY.en.md](PRIVACY.en.md).
5. Add the permission: at the **Scopes** step → **Add or remove scopes** →
   `https://www.googleapis.com/auth/drive` (full access to Drive).
6. **Publish the app** — the **Publish app** button. This matters: while the
   state stays *Testing*, Google revokes the token every 7 days and you would
   have to authorise again every week.
7. Create the keys: **APIs & Services → Credentials → Create credentials →
   OAuth client ID** → type **Desktop app** → any name → **Create**. A dialog
   appears with the `client_id` and the `client_secret`.
8. Put them into rclone:

   ```
   rclone config
   ```

   `e` (edit existing remote) → pick your remote → paste the values into the
   `client_id` and `client_secret` fields → leave everything else as it is →
   answer `y` when asked about re-authorising, and sign in again in the
   browser.

Use `e`, not `n`: that way the rest of the remote's settings (including
`root_folder_id`, if you have one) are preserved.

During sign-in Google will warn that the app is not verified —
**Advanced → Go to … (unsafe)**. That is expected: verification is for public
services, whereas here the app is your own and you are granting access to
yourself.

To check that it worked: `rclone lsd gdrive:` should still list your folders,
and rclone's warning line about the shared `client_id` will disappear from
the program's log.

## Running it

From the program's folder:

```
python Rclone_sync_gui.py
```

A black console opens together with the window — that way you can see it if
the program fails to start and prints an error. Once everything works the
console is in the way: run it through `pythonw` and it does not appear.

```
pythonw Rclone_sync_gui.py
```

To avoid typing that every time, make a shortcut: right-click
`Rclone_sync_gui.py` → «Create shortcut», then in the shortcut's properties
prepend the path to `pythonw.exe` in the «Target» field. `where pythonw` shows
where it lives.

## How to use it

1. Select files/folders on the left (Ctrl+click for several)
2. Select the **parent** destination folder on the right
3. **⬆ Upload** — the pair goes into the queue
4. **▶ Start**

Step 3 transfers nothing, it only queues. Start begins the transfer.

The «Destination» column shows the resulting path — it is worth checking
against it. Selecting a folder on the right with the same name as the source
gives a nested duplicate (`Archive/Archive/Archive`); select the parent instead.

Leave **Dry-run** on for the first run — it shows what would be done without
changing anything. Especially before `sync` mode.

### Columns and folder sizes

Both trees have a **Size** and a **Modified** column. For files they are
filled in straight away. For folders the size stays empty until it is
measured: Google Drive does not report a folder's size while browsing, it has
to be walked recursively, and doing that for every folder just in case would
be expensive.

There are three ways to measure:

| Action | What it measures |
|---|---|
| **Space** | the selected folders (as in Total Commander) |
| **Shift+Alt+Enter** | every folder inside the one the cursor is on |
| `Σ Folder size` | the same as Space, as a button |

Folders are measured **one after another**. Walking a dozen of them in Drive
at once hits the request limit and yields a `403`, and a local disk gains
nothing from it either. Past twenty folders the program asks first.

A measured folder fills both columns — **Size** and **Files** — and counts
towards the summary under the tree from then on.

The file count is a column of its own on purpose: next to the size it made
`814.1 MB · 1` and `0.0 B · 1` jumble together in one strip, unreadable at a
glance. For the same reason rows are coloured by magnitude:

| Size | Row colour |
|---|---|
| from 1 GB | brown — the heavy ones show at once |
| 1 MB to 1 GB | ordinary |
| under 1 MB | grey — the small fry does not distract |

### Sorting

A click on a column heading — **Name**, **Size**, **Files** or **Modified** —
sorts the level the cursor is on, not the whole tree.

The first click on a column sorts **descending**: the largest, the newest and
the most numerous end up on top, which is usually what one is after. Clicking
again reverses the order. The arrow in the heading shows what it is sorted by
and which way.

Folders always stay above files whatever the order, just as in a file
manager.

Every other row has a lighter background: without it, on a wide window it is
hard to follow a name across to the right-hand columns. Colouring the size
column itself is not possible in `ttk` — in its table the colour belongs to a
whole row, not to a single cell.

### Collapsing the blocks

Every block of the form — **Disks and cloud**, **Job queue**, **What to do
with the files**, **Transfer settings**, **Log** — collapses with a click on
its heading. Collapsed it leaves one line and a grey summary:

```
+ What to do with the files  Copy (never deletes) · Overwrite changed files
+ Transfer settings          Mixed · two passes — faster · 12 threads
+ Job queue                  jobs: 7
```

The point is not to scroll past the trees and the settings during the
transfer itself, when they are no longer needed: collapsed trees take 19 px
instead of 521, and the whole form 189 px instead of 1092 — it fits on screen
without scrolling, progress and log included.

Each block's state is remembered between runs. «What to do with the files»
starts collapsed: it is changed rarely, and the summary shows what is picked
anyway.

**Transfer settings** collapsed with Dry-run on carries a red warning beside
the heading:

```
+ Transfer settings  Mixed · two passes   ⚠  Dry-run — a check only, nothing is copied
```

Otherwise it is easy to press Start, watch a busy log go by and conclude that
everything was copied — when nothing was.

### The height of the lists

Under the trees, under the job queue and under the log there is a grey strip:
drag it up or down with the mouse and the block grows or shrinks. None goes
below its floor: the trees 160 px, the queue 72 px (a heading and one row),
the log 60 px. All three heights are remembered between runs.

### How much is selected

Under each tree there is a summary of the selected rows:

```
Selected: 3 (1 folders, 2 files)   ·   3.9 KB   ·   size unknown: 1 — «Σ Folder size» counts them
```

File sizes are known straight away. Folders are not counted until measured:
Google Drive does not report a folder's size while browsing, it has to be
walked recursively. The **Σ Folder size** button does that for the selected
folders, after which they count towards the total.

### Comparing: did it all arrive

After a large upload one question remains that the log answers poorly: is
everything there. The **⇄ Compare selected** button between the trees checks
the selection on the left against the one on the right.

The order is this: expand the folder on both sides, select in the left tree
the subfolders that were copied, in the right one what ended up there, and
press the button. Rows are paired **by name**; when exactly one row is
selected on each side, those two are compared whatever they are called.

Folders not measured yet are measured by the program itself, one after
another, the same way the «Σ Folder size» button does it. On Google Drive
that is the longest part.

In the window every row carries a colour:

| Colour | What it means |
|---|---|
| green | the size and the file count match |
| orange | there is a difference — the last column says how much |
| red | the row is missing on one side, or a folder faces a file |

The problem rows come first, so there is no hunting for them:

```
📁 Documents     131.0 KB     12         —      —   missing on the right
📁 Photos        871.0 MB   3922   869.0 MB   3922   size −2.0 MB
📁 Music          12.5 MB   1006    12.5 MB   1000   files −6
📁 Archive         5.7 GB   1630     5.7 GB   1630   matches
```

The table is monospaced on purpose: **GB**, **MB** and **KB** line up one
under another in a column of their own, and the magnitude shows without
reading the digits. Colouring the units themselves is not possible in `ttk` —
there the colour belongs to a whole row, and here the row already carries the
verdict.

The **Copy the list** button puts the whole table on the clipboard, column
headers included — it pastes straight into a spreadsheet. The two «Files»
columns are labelled «Files left» and «Files right» there, since nothing
neighbouring tells which is which once pasted.

What this comparison does **not** do: it does not check the contents of the
files. Matching size and count mean that in all likelihood everything is
there, but they do not prove every byte is the same — `rclone check` is for
that. One special case is Google's own documents (Docs, Sheets): they have no
ordinary size, so a folder holding them will never add up.

### Deleting

The **🗑 Delete** button on both panes removes what is selected — with a
confirmation and a list of what will disappear. Folders go together with their
contents.

Nothing is erased for good:

| From | To | Kept for |
|---|---|---|
| local disk | Windows Recycle Bin | until you empty it |
| Google Drive | Drive trash | 30 days |

Locally this uses the same system call as Explorer (`SHFileOperationW` with
`FOF_ALLOWUNDO`), in the cloud the `purge` and `deletefile` commands, which
respect `--drive-use-trash`. A drive root cannot be deleted.

### Transfer type

File size decides which settings give the better speed. The threshold is
8 MiB: smaller files go in a single request, larger ones are cut into chunks
of `--drive-chunk-size`, and every chunk is a separate API request.

| Transfer type | Threads | What for |
|---|---|---|
| Large files (100 MB – 1 GB) | 2 | big chunks, fewer requests per file |
| Small files (a few MB at most) | 12 | the bottleneck is the API, parallelism helps |
| Mixed · one pass — simpler | 4 | averaged set, the queue runs once |
| Mixed · two passes — faster | — | Start runs the queue twice by itself |
| Separately · small only (≤64 MB) | 12 | one half of «two passes», on its own |
| Separately · large only (≥64 MB) | 2 | the other half, on its own |

### Which of the two mixed types to take

| | one pass | two passes |
|---|---|---|
| Files of similar size | ✔ | pointless |
| Both hundred-MB videos and lots of small files | loses | ✔ |
| Very many files in the tree | ✔ | the tree is scanned twice |
| A small one-off transfer | ✔ | no visible difference |

In short: two passes win where the size spread is large and there is something
to transfer. If a folder holds tens of thousands of files, double scanning
eats more than the optimisation gives — then one pass.

The transfer type sets both the flags and the thread count. An explanation
appears under the list, and the **? Flag reference** button opens a
description of the switches themselves.

On folders with mixed contents two passes are noticeably faster than one. The
flags and the thread count are shared by the whole queue, so a single run
cannot use different settings for different files — that is exactly what the
two passes are for.

You do not have to do it by hand. The **«Mixed · two passes — faster»** type
takes care of it: build the queue once, press Start, and the program runs it
twice with the right settings. The button then reads `▶ Start (2 passes)`, and
the flag and thread fields are disabled because the passes set them.

The progress line shows which pass is running:

```
[2/4] pass 2 · large ⬆ E:\Example → gdrive:Backup/Photos
```

The counter is cumulative: two jobs in the queue × two passes = `/4`.

If you need control between the passes, or only one half of them, the same
passes are in the list as **«Separately · small only»** and **«Separately ·
large only»**. Order does not matter, the size filters pick what belongs.

The «Extra flags» field stays yours: the transfer type only fills it in, and
you can edit it by hand for a particular case.

### Total Commander keys

The usual file-manager keys work:

| Key | What it does |
|---|---|
| **F5** | queue the selection for copying into the folder selected on the opposite pane |
| **F6** | the same, but as a move — the source is deleted after the transfer |
| **Ctrl+C** / **Ctrl+X** | take the selection into the buffer: to copy or to move |
| **Ctrl+V** | paste the buffer into the folder selected on this pane |
| **Tab** | switch to the other pane |
| **Space** | measure the selected folders |
| **Shift+Alt+Enter** | measure every folder inside the current one |
| **Ctrl+R** | re-read the selected folder without collapsing the tree |

The keys transfer nothing straight away — they only **queue**, exactly like
the arrow buttons. Start still begins the transfer, so a stray keystroke
spoils nothing: the job is visible in the queue and can be removed.

Jobs from **F6** and **Ctrl+X** carry scissors in the queue (`⬆✂`) and move
regardless of what «What to do with the files» says: the move mode belongs to
that job alone, the rest of the queue stays a copy. Before the start the
program asks anyway, since a move deletes the source.

Ctrl+V works only **into the opposite pane**: the program transfers between
the disk and the cloud, not within one side. Copying inside Google Drive
itself is a separate thing, not there yet.

Ctrl+R instead of F5 — because F5 now does the copying. F5 used to refresh
the tree.

The keys do not depend on where the cursor is: they look at the **active
pane**, not at focus. The active one is whichever you touched last — its
`Selected:` caption turns blue. Tab switches. So F5 fires even when you
have just clicked a button or a checkbox in the form.

Inside text fields and the log the keys stay ordinary: Ctrl+C there copies
the text instead of putting a folder into the buffer.

### Access and the link to a cloud folder

A right click on a row of the right-hand tree opens a menu:

| Item | What it does |
|---|---|
| **🔗 Copy link** | puts the Google Drive link to the folder or file on the clipboard |
| **🔒 Check access** | shows who they are open to |
| **🌐 Open access by link** | lets anyone holding the link view it |
| **🔑 Close access by link** | revokes that permission |
| **Σ Folder size**, **⬇ Download**, **＋ New folder**, **🗑 Delete** | the same as the buttons above the tree |

The link is built from the identifier that arrives together with the folder
listing, so copying makes no request at all and is instant. Several rows can
be selected — then the clipboard gets a `name ⇥ link` column.

The access check reads the real Google Drive permissions and colours the
rows:

| Colour | What it means |
|---|---|
| orange | **open by link** — anyone holding the link can get in; next to it says whether they are only a reader or a writer |
| orange | **open to the domain** — the whole organisation sees it |
| blue | closed by link, but shared with specific people — their addresses are shown |
| green | closed, the owner alone |
| grey | no permissions came back, or the row is no longer in the cloud |

Rows open by link come first: those are what people are looking for. At the
bottom — how many were found, and two buttons: copy the table (headers
included) or just the links.

The check makes **one request per folder**, not per row, so a dozen
neighbouring folders cost the same as one.

#### Opening access by link

When the check says `Closed · owner only` and you need to share it after
all — the same right click, the **🌐 Open access by link** item. The program
asks first and lists exactly what it is about to open, and once you agree it
puts the ready links on the clipboard.

Access is opened **for viewing only**: whoever holds the link sees the
contents but can change or delete nothing. They do not need to sign in to a
Google account. Writer rights are not granted this way — that is done in
Google Drive itself.

**🔑 Close access by link** revokes the permission: links already handed out
stop opening. Access granted to specific people by name stays — that is also
removed in Google Drive.

Both actions work on several selected rows at once, and the outcome for each
one is visible in the log.

### Small things

* the mouse wheel over combo boxes and spin boxes scrolls the form instead of
  changing the value — otherwise scrolling past them would silently change
  the transfer type
* `Transfer type` is a menu rather than a plain list: the chosen item carries
  a dot
* `Add folder…` pins an arbitrary folder as a top-level row of the left tree,
  so you do not have to walk to it from the drive root every time;
  `✕ Remove from tree` removes that row while the folder stays on disk
  (the other button, `🗑 Delete`, is the one that deletes from disk)
* `⟳` or **Ctrl+R** — re-read the selected folder without collapsing the tree
* the grey strips under the trees and under the queue are draggable, the
  whole form scrolls
* the window size, the tree and queue heights and the splitter position are
  remembered; if a
  saved position would end up off screen (after unplugging a second monitor,
  for example) the window comes back to a visible place
* the log can be copied: Ctrl+C, Ctrl+A, right-click, or the button below
* Ctrl+C/V/X/A work on a Cyrillic keyboard layout too
* folders with `\` in the name cannot be opened by rclone on Windows — the
  program says so right away, such folders need renaming in Google Drive

### Progress

There are three bars, because one does not describe a mixed queue:

```
████████▏
File    30.0%  240.0 MB / 800.0 MB  (+1)  ·  Archive/Video part 7.5.mp4

██▍                                ████▎
Size  queue 7.8%  240 MB / 3.0 GB    Files  queue 16.9%  204 / 1205
       · job 23%                            · job 17%

6.1 MB/s now · 5.8 MB/s in the job · 4.9 MB/s for the session · ETA 15m 00s
Queue: job 1 of 2 · actually transferred 200 files, 240.0 MB
```

There are three speeds because they measure different things. **Now** is the
sum over the files in flight and jumps every second. **In the job** is the
average since the current job started; rclone computes it, and it restarts
from zero with every new job. **For the session** is the average since Start
was pressed, over the whole queue — that is the one to judge the remaining
wait by.

**Queue** and **job** are two different percentages. A job is one
source → destination pair from the queue (and in two-pass mode, one pass over
it). So 7.8% of the queue and 23% of the job in the example above do not
contradict each other: the first of two jobs is a quarter done.

The top bar is about the file going right now and takes the full width. The
name is written out in full, including the subfolder inside the job. When
there are several threads the bar shows the largest file, because that is what
decides how long the wait is; how many files are going alongside is in
brackets before the name, and their names are on the line below.

The two lower bars are about the whole queue, half the width each. By count it
can be nearly everything while by volume it is a fifth, because one large file
weighs more than hundreds of small ones. With a single bar the picture would
be either too optimistic or too gloomy.

The **Measure the queue** checkbox (on by default) runs `rclone size` over
every job before the transfer, so from the first second the bars show a share
of the whole queue rather than of what rclone has walked so far. The current
job stays in brackets next to it. Clearing the checkbox avoids that extra
walk — the bars then show the current job only, its denominator grows while
rclone walks, and the percentage jumps about in the first seconds.

Measuring runs in parallel with the transfer and re-reads the queue, so
folders added on the fly are counted: the denominator grows and the percentage
drops accordingly. In two-pass mode each pass is measured with its own size
filter, so the sum matches the real volume.

A job where everything was already in place counts towards the bar in full —
by its measured size, not by what was transferred. Otherwise the bar would
never reach the end. How much actually went over the network is in the
«Queue» line.

### Log

Above the log itself there is a **Level** with three values; next to it stands
what the chosen level shows.

| Level | What it shows |
|---|---|
| Brief | only the start of each job and its summary |
| Normal | plus a line per transferred file: name, size, duration |
| Detailed | plus skipped and excluded files — you see what was left alone |

The duration appears only where a file took longer than a second. The level is
taken at the start of a run — switching while it works applies next time.

The job summary names the reason:

* `4 match by name and size` — that many files are already in the destination.
  If the modification times differ, rclone also compares the checksum, and
  with an equal checksum it still does not overwrite the file
* `no files >64 MB` — the bound comes from the pass's flags
* `empty folder`

**Service details** is a checkbox. While it is clear, the log shows neither
the rclone command nor the mode's set of flags. Ticked, it shows them; that is
needed only when something went wrong and you need to see what rclone was
actually run with.

**Log file…** picks a file to write everything into, regardless of the level
and without trimming. Until a file is chosen the log is simply shown in the
window. Clicking the button again (it then reads **Stop writing to file**)
turns writing off. The window keeps the last 5000 lines, the file keeps all.

### Modes

| Mode | Action |
|---|---|
| `copy` | adds and updates, deletes nothing |
| `sync` | mirror — **deletes** everything in the destination that is not in the source |
| `move` | transfers and deletes the source |

Mode and overwrite sit in a frame of their own, **«What to do with the
files»**, as radio buttons: every option is visible together with the chosen
one, and there is no way to switch them by accident. These are the most
expensive settings — `sync` can delete — so they are deliberately kept out of
the same row as the rest.

Settings are stored in `%APPDATA%\RcloneSyncGUI\settings.json`. If the panel
layout ever gets messed up, that file can be deleted.

## Finding large files

`find_big.ps1` is a separate script, outside the program. It finds the largest
files in a storage and lists them sorted. Handy when you need to understand
what is taking up the space.

It takes three arguments in order: **storage**, **minimum size** and,
optionally, **a file to save into**.

From cmd:

```
powershell -ExecutionPolicy Bypass -File find_big.ps1 gdrive: 5000M
```

From PowerShell:

```
.\find_big.ps1 gdrive: 5000M
```

Examples:

```
.\find_big.ps1 gdrive: 1G                      # the largest on «My Drive»
.\find_big.ps1 gdrive: 1G big_files.txt        # the same, written to a file
.\find_big.ps1 "gdrive:Archive/Lectures" 100M  # within one folder only
.\find_big.ps1 "E:\Example" 500M               # works locally too
```

The result:

```
    830,2 MB   Record-20240121_091116-meeting.mp4
     64,8 MB   Record-20240121_091116-meeting 1.mp4

Files found: 2   total 0,87 GB
```

A few notes:

* run it from the project folder — `rclone.exe` is looked for next to the
  script, otherwise in `PATH`
* the size is written without a space: `500M`, `1G`, `250k`
* protection against the 403 error is already inside (`--tpslimit`,
  `--drive-skip-shortcuts`), nothing needs adding
* **the filter does not speed up the search**: rclone walks the whole tree
  anyway and only then filters. Over the `gdrive:` root that is about a
  quarter of an hour, so when you roughly know where to look, narrow it down
  to a folder

The script's own messages are Ukrainian; it is a separate tool and the
language switch in the program does not reach it.

## If something does not start

**`python` is not found, or the Microsoft Store opens** — the «Add python.exe
to PATH» box was not ticked during installation. The quickest fix is to run
the installer again, choose **Modify** and enable it.

**The window flashed and disappeared** — the program crashed with an error,
but the console closed with it. Run it from an already open console
(`python Rclone_sync_gui.py`) and the error text stays on screen.

**No window appears at all** — a rare case where Python was installed without
tkinter. To check: `python -m tkinter` should open a small window with a
button. If it does not, reinstall Python from python.org.

**The program says rclone was not found** — either put `rclone.exe` next to
`Rclone_sync_gui.py`, or point to it with the `…` button to the right of the
`rclone:` field at the top of the window.

**The Remote list is empty** — rclone is installed but Google Drive has not
been connected to it yet. That is the
[«Authorising with Google Drive»](#authorising-with-google-drive) section.

**The window opened somewhere off screen** — this happens after unplugging a
second monitor. The program brings it back to a visible place on the next
start.

**«Drives that answered with an error» in the log** — Windows could tell
nothing about that drive letter. Usually an empty card reader or a virtual
drive (Google Drive for desktop, for instance) that has not mounted yet. The
drive stays in the tree: if it comes up everything works, and until then
expanding it shows «no access».

**`403 rate limit` errors in the log** — what limits you is Google's quota,
not your connection. With an empty `client_id` that quota is shared by all
rclone users, and your own `--tpslimit` barely changes anything. The cure is
a key of your own:
[«Your own client_id»](#your-own-client_id--worth-doing-straight-away).

# Changelog

## 0.34.1
- **Setting up slskd no longer fails when the downloads folder doesn't exist yet.** The suggested `Downloads/Soulseek` was handed to slskd without being created, and slskd refuses to start without it. The folder is now created whenever slskd starts, so deleting it later is fine too. This needs the next Viboplr version; on an older one the setup now says which folder to create.

## 0.34.0
- **An assistant can cancel a download.** The new `cancel_download` tool stops queued or running Soulseek transfers by the `id` that `list_downloads` now gives each row, so "not that one" or a sharer stuck at queue position 400 no longer means a trip to the Downloads tab. It touches only transfers still on their way — finished, failed and already-cancelled ones are reported and left alone, and no file is ever deleted. A download a job is running — an upgrade, or a Download of a song you don't have yet — stops that job the way its own Cancel does, and the answer names the job. `remove: true` also drops the cancelled transfers from slskd's list.
- **Search Soulseek from Cmd+K.** Viboplr's global search offers "Search “x” in Soulseek", which opens the Soulseek view and runs the search. Older Viboplr versions don't show it.

## 0.33.1
- The code behind the removed "Fill missing tracks…" is gone too. A download you started from it before still keeps its album name.
- In Upgrade mode, the button that goes back from "Show everything found" now reads **Only upgrades** (it said "Only what's missing").

## 0.33.0
- **Download**, **Download and let me choose…** and **Search…** now say which shared action they are, so Viboplr groups them with the other plugins' versions ("Download ▸ … Soulseek ▸ Download / Download and let me choose…", "Find downloads ▸ …"). Older Viboplr versions show the menu as before.
- **"Fill missing tracks…" is gone from the album menu.** The album page's "Not in library" rows are where missing tracks are found now.

## 0.32.0

- **Search in results.** A second box sits over the Search tab's results and
  narrows them as you type, without asking Soulseek again. Every word must
  appear in the file's path, its sharer or its quality ("flac 24",
  "remaster 2011", a sharer's name), accents and case aside, and it works on
  the Files and Folders views alike (a folder is found by a track inside it).
  It searches the whole result set, including the files past the 1,000 shown,
  and says how many of how many match; **Clear filter** brings the full list
  back, and a new search starts with an empty box.

## 0.31.0

- **Downloads keep a quiet History.** A song saved to your library leaves the
  Downloads list, and a failure goes when you clear it, so nothing said what
  had happened. Now a folded **History** line sits at the foot of the tab —
  "14 saved · 1 replaced · 2 failed" — and **Show** lists each download that
  ended: what came of it, the file and who sent it (or why it didn't work
  out), and when. A saved or replaced song has **Play**; one that failed or
  was cancelled has **Download again**; any row can be removed, and **Clear**
  empties the list. The last 50 are kept. It replaces the old **Finished**
  line, and starts from the finished upgrades that line listed.
- **The Fallback tab says what it's for.** Two sentences open it: when a song
  can't play from anywhere else, Viboplr asks Soulseek, which finds the song,
  downloads it and plays it; and each file is kept so the song plays at once
  next time — cleaned up automatically by the limits in Settings, or, while
  no limits are set, a note that cleanup is off and where to turn it on.
- **No Delete for songs already in your library.** A kept song your library
  has (its file is in a collection, or the library has its own copy) is the
  library's to manage, so its row offers only **Play**. **Delete kept
  files…** (was "Delete all files…") deletes only the files that exist
  nowhere else, and says how many library songs it leaves alone.

## 0.30.0

- **A search shows how it's going.** While it runs, the Search tab shows
  how long it has been searching on a bar that fills toward the 30-second
  limit (results come by then at the latest), with what has arrived so far
  ("1,234 files from 28 users"). **Stop and show results** ends it early and
  ranks what arrived. A search waiting behind another (slskd runs one at a
  time) says so, with **Cancel**.
- **Downloads that are working look like it.** A download's chip pulses
  while it searches, downloads, checks or saves. Its bar sweeps while the
  plugin works with no figure to show (its search, the file check), and
  fills while bytes arrive. A download that is only waiting, in a sharer's
  queue or behind other searches, stays still.
- **The sidebar shows how many downloads are under way.** A count stays on
  the Soulseek item until they finish, so a Download started from a right-click
  menu shows progress with the view closed. A running search shows a dot.
- The pulse and sweep need a Viboplr with them. Older versions show the same
  chips and text without the motion.

- **All settings are on the Settings tab.** **Look for** (the quality a
  download looks for) moved from the top of the Downloads tab to the start of
  **Settings → Downloads**. The Fallback tab's settings are now **Settings →
  Playback fallback**. The Downloads and Fallback tabs show only their lists.
- **A download's details open in place.** Click its title (or Details) and
  its steps, files and buttons open right under its row; click again, or
  **Hide details**, to fold them. They used to show in a panel on top of the
  tab, and one opened by itself. Now only the download you open (or just
  started) shows its details.
- **A download saved to your library leaves the Downloads list.** Once
  Save to library (or the automatic save) has put the song in your
  library, the job is done and goes; the toast's **Play** still plays it,
  under the song's names. Saved jobs kept by earlier versions are cleared
  once. An upgrade's finished replace stays listed, as before.
- **A song moved to your library leaves the Fallback list.** Its plays still
  count in the numbers on top, and asking for it again brings it back.
- **The Fallback tab is one list.** Each song the fallback was asked for is
  one row: how its last request went and the file it kept, together. It used
  to be three blocks (Last resolve, Recent and Kept files) that showed the
  same song up to three times. A search still running is the top row, with
  its progress. The numbers are one line at the top, and the last search's
  step-by-step trace is folded under **Last search → Show steps**.
- **Move to library.** A kept file can be moved into your library from its
  row: it's copied into a collection through Viboplr (tagged as the song
  that was asked for, filed by your layout), then deleted from slskd's
  folder. It's offered only when the file is still in slskd's folder and
  your library doesn't already have the song as a file. The tab checks both
  when you open it, and a file that's gone says so and offers only Delete.
  This replaces "Add to library…", which copied the file and left the kept
  copy behind.
- **A file you download from Search is a job too, and the Transfers tab is
  gone.** Download on a search result, a selection or a whole folder now
  starts one job per file on the **Downloads** tab. The job already holds the
  file you picked: it skips its own search, then checks the file and saves it
  into your library like any other download. In Upgrade mode it's that
  track's upgrade, ending in the compare dialog. A file from a plain search
  is named by its tags once it lands; the filename was only a guess. Before,
  such a file was a bare transfer you followed on the Transfers tab and added
  with **Add to library…** yourself. So the tab and its actions (Retry,
  Another source, Add to library, Replace in library, Clear from list) are
  gone. A search row still shows Queued / Downloading / Done and now offers
  **Show download**. A job's file list says why each sharer it tried didn't
  send the file ("tried: failed — remote client error"). slskd's own transfer
  list is on slskd's page (Settings → Open slskd's page).
- **Finished downloads no longer hang at "downloading" on the slskd this
  plugin installed.** slskd lets only administrators read where it saves
  files, and the key the install writes isn't one, so the plugin never
  learned the folder and every finished file waited for it. It now asks with
  slskd's web sign-in, and for the slskd it installed it uses the folder it
  wrote into slskd's settings. A refused lookup waits a minute before asking
  again instead of asking once per download every 3 seconds. While a
  finished file is still being located, the row says so instead of "queued".

## 0.28.0

- **Every download is a job that ends in your library.** Right-click a song →
  **Soulseek: Download**, or type one on the **Downloads** tab. The job finds
  the best file (at the **Look for** quality), downloads it — moving on to
  the next sharer when one stalls — checks it, and saves it into your
  library: next to the album or the artist you already have, else your
  default collection, as Artist › Album › NN Title, tagged as the song you
  asked for. One toast says it's there, with **Play**. No second "Add to
  library" step, and nothing to look for on another tab. Saving on its own
  needs a Viboplr with `api.library.importFile` (the release after
  1.0.114-beta3); older versions open their Add to library dialog for it.
- **A song you already have becomes a replace, never a duplicate.** A
  Download on a song in your library as a file looks only for copies better
  than yours; one whose copy turns up at the save step is offered the same
  way. Either way the job waits under **Needs you** with **Compare &
  replace** (Viboplr's dialog) and **Save as copy**. Nothing is replaced
  without you.
- **Take over any download.** **Take over** stops the automation where the
  job is and waits for you at every step from there: pick the file from
  what the search found, keep waiting on a stalled sharer or choose another,
  and save when you say. **Let it run again** hands it back.
  **Soulseek: Download and let me choose…** starts a job taken over.
  Settings → **How far a download goes on its own**: all the way, stop
  before saving, or always let me choose.
- **Each row says where the file will go** ("→ Music · next to your
  Radiohead tracks", or the file it replaces) from the moment it starts.
- The **Downloads** tab is now the jobs (it was the Upgrades tab; upgrades
  are jobs now) and comes first; slskd's own list of transfers is the
  **Transfers** tab. Search is unchanged.
- Finding your copy of a song now uses Viboplr's own library match (accents
  and case ignored, a clearly different length left out) where Viboplr has
  it.

## 0.27.0

- **Download a song that isn't in your library from Soulseek.** The Download
  button on an artist's or album's "Not in library" rows now offers Soulseek
  (when it comes first among your playback sources in Settings → Providers):
  it searches Soulseek, fetches the best-matching file and adds it like any
  other download, with live progress in the download dialog. Pick **Best
  available**, **Lossless only** or **MP3 320 / V0 only**. A song already
  fetched for playback is copied as it is. A sharer who hasn't sent a byte
  in 90 seconds is dropped for the next one (up to six). After 15 minutes the
  dialog gives up, but slskd keeps downloading, and the next Download of that
  song uses the file.
- **Right-click → Soulseek: Download…** on a song replaces *Search…* for
  tracks. It opens the Search tab showing only the files that are that song
  (other songs, other artists and live versions you didn't ask for are left
  out), with the best one marked **Best match**; **Show everything found**
  lifts the filter. The file is tagged as the song you asked for, and when it
  arrives a notification offers **Add to library…** (or says it's on its way
  in, when slskd's folder is inside a collection). Albums and artists keep
  **Search…**.
- **Download… is a song's only Soulseek action** — the **Upgrade** menu item
  is gone. Downloading a song you already have works the same way, and the
  choice comes when the file arrives: **Add to library…** on a song you
  already have as a file opens Viboplr's comparison of the two copies, where
  you **Replace** yours or **Save as copy**. That applies anywhere you add a
  single finished file (Downloads tab, the notification, kept fallback
  files). Upgrades already under way carry on in the **Upgrades** tab, and
  the AI assistant's `upgrade` tool can still start an automatic one; there
  is no menu item to start one yourself any more.
- The **Move slskd to Viboplr's copy** step for a slskd installed by plugin
  0.25.0 or older is gone. Such a copy is no longer started; the plugin shows
  its setup page and installs Viboplr's copy instead.

## 0.26.2

- The AI tools that only read — status, search, list_downloads and
  list_upgrades — are now marked read-only, so an AI assistant can use them
  without the "Plugin actions" permission and without asking you first.
  Downloading and starting an upgrade still ask.

## 0.26.1

- Each AI tool now says what it is about (its category), so Viboplr's in-app
  assistant can offer it alongside the app's own tools of the same kind instead
  of sending every tool at once. Viboplr versions that don't know the field
  ignore it.

## 0.26.0

Needs Viboplr 1.0.113.

- **Viboplr installs and updates slskd.** *Install automatically* now asks
  Viboplr for its own copy of slskd (the manifest declares slskd under
  `binaryDependencies`, from slskd's GitHub releases, checked against GitHub's
  checksum). slskd shows in Extensions → Tools, and its updates come through
  Viboplr's update notice, installed when you click — Viboplr restarts slskd on
  the new version. The plugin no longer downloads, pins or updates slskd itself.
- **A slskd installed by an earlier version keeps working.** It starts from the
  plugin's folder as before, and the Settings card offers **Move slskd to
  Viboplr's copy**: same settings, data and account, on Viboplr's copy, and the
  old folder is removed. If the new copy won't start, the old one starts again.
- **Downloads folder starts as Downloads/Soulseek.** No folder to pick before
  installing; *Change…* opens the picker there. The row says whether finished
  files reach your library (only inside one of your collections) instead of
  telling you to pick a folder in one.
- **Install works on Windows again.** *Install automatically* stopped with
  "Ports 5030–5039 are all taken" on a computer where all of them were free:
  Windows refuses a connection to a closed port only after about 2 seconds, and
  the port check gave up after 0.8. It now waits up to 4 seconds and checks
  every port at once, so finding a free one takes about 2 seconds. Looking for
  a slskd already running checks its ports at once too, instead of one after
  another (up to 18 seconds on Windows before the install options appeared).
- **No more waiting on a dialog that never comes.** When Viboplr has no
  definition for slskd — e.g. this plugin running from a development folder in
  a release build of Viboplr — it shows no Install dialog. Setup used to say
  "press Install" for five minutes and then fail with "slskd wasn't installed";
  after a few seconds it now says why there is nothing to press, and the
  failure names it. If the wait was Viboplr asking whether to trust this
  plugin's tool, answering it now brings up the Install dialog.
- **The install form remembers your Soulseek account.** The username and
  password you type are kept across restarts (in the plugin's storage, as
  plain text, like slskd.yml keeps them), so an install that failed can be
  tried again later without typing them again. *Remove* on the slskd card
  forgets them.
- **The Upgrades tab is grouped by what each upgrade needs.** *Needs you*
  (ready to replace, or a better copy below your target) comes first, with
  *Replace all ready* even for one; then *In progress*; then *Didn't work out*,
  with *Search all again* and *Clear*. Upgrades waiting for their turn to
  search say "Waiting to search · 3 ahead" instead of all reading *Searching*.
  The *Upgrade to* setting is back at the top, and says that new upgrades use
  it. The details panel is titled by where the upgrade stands, can be closed,
  and shows the time left on a download. Plainer words throughout: *Better copy
  found* with a *Take MP3 320* button, "None of the 3 sources sent the file",
  *Try another source*.
- **Quitting Viboplr with "Keep slskd running" off** stops slskd through its
  own shutdown first.
- "Don't allow" in Viboplr's "Run slskd in the background?" dialog returns to the
  form instead of failing the install.
- **A start you said no to says so.** If you turn down running programs when
  the plugin starts slskd, the banner reads "You didn't allow Soulseek to run
  programs, so slskd wasn't started", and *Start slskd* asks again. It used to
  claim nothing was installed, in small text on the Settings card.
- **Install automatically and Move work on a side-loaded copy too.** An
  unsigned copy's slskd definition waits for your consent; both now ask
  Viboplr for slskd and let it ask, instead of staying greyed out.

## v0.25.0
- **Install slskd without Roadie.** Viboplr no longer ships Roadie. On Viboplr versions that can run programs for a plugin, *Install automatically* installs slskd itself: your Soulseek account and a downloads folder, then Viboplr asks you to allow it and confirms the download. slskd comes from its official GitHub release and is kept only if it matches the checksum pinned in this plugin. It runs in the background on this computer only, keeps running when Viboplr quits, and is started again whenever Viboplr opens — both switches are on the *slskd on this computer* card in Settings, with Start / Restart, Update, sharing more folders, slskd's files and Remove. Viboplr doesn't add it to your login items; do that yourself to run it without Viboplr.
- **Running your own slskd needs no extra permission.** The permission to run programs is optional: it is asked only when you choose the install, so connecting to a slskd you run (here, in Docker, on a NAS) works exactly as before.
- **A slskd that Roadie installed** keeps its address: the plugin now treats it as a slskd you run. Viboplr removes Roadie and the slskd it installed when it updates, so install again from the Settings tab if that was yours — your Soulseek username and password are asked again; your downloads are untouched.

## v0.24.0
- **Folders is a table now, like Files.** Each folder is a row with sortable Quality, Tracks, Size and Availability columns (it used to be a grid of cards whose picture was only the format, with everything else squeezed into one cut-off line). Click the folder's name to open it. Hover the row for **Download folder** (in *Fill missing tracks*: **Download the ones you don't have**) to fetch it without opening it. Once its files are on their way, the row says how far it got (Queued 3 of 12 · Downloading 5 of 12 · Done). Right-click no longer offers track actions on a folder.
- **Downloads are listed newest first** within each group, by when each file last moved (finished, started, or asked for).
- **Add to library everywhere a finished file shows.** A search row that says Done now offers it next to Play, a selection in search or Downloads adds every finished file in it at once, and the Finished group has **Add all N to library…**. Its icon is now ♫ — the old ＋ looked like Enqueue.
- **The Add to library dialog says what it does.** On Viboplr versions that support it, the dialog reads "Add to library" and "Added to library" instead of "Download", since the file is already on this computer and is only copied into a collection. Older Viboplr versions still say Download.
- **Big result lists lag less.** Rows in Files no longer carry the format picture, since the Quality column already shows the format. With 1,000 results that picture made up about 60% of what the plugin sent to Viboplr on every refresh. A cover Viboplr already has still shows.

## v0.23.0
- **"Not in library" downloads no longer land on Soulseek.** Soulseek's download by name only hands over a copy it already kept from the playback fallback; it never searches. Viboplr used to pick it for the Download button on "Not in library" rows whenever Soulseek came first in your provider order, and that download then failed on almost every row. The plugin now declares `findsByName: false`, so the button goes to the next provider that can find a track by name (yt-dlp, for example). A track Soulseek itself played still downloads through Soulseek. Older Viboplr versions ignore the flag.

## v0.22.1
- Requests to slskd now identify themselves as `Vibo` instead of using the app's browser-style default, which some company networks (Zscaler) block from a non-browser client.

## v0.22.0
- **Upgrades pick the album's own copy.** An automatic upgrade now prefers a file from a folder named for your copy's album, then other folders, then compilations and vinyl rips. It never takes a multichannel mix (5.1, Atmos, DVD-Audio, or a FLAC with more data than stereo can hold — a Blu-ray rip passed as an upgrade before) or another recording (a folder saying live, BBC, sessions, demo, tribute…, unless your own album says the same). Searching with `upgradeFor` lists results in that order and says where each came from.
- **A file that can't be read is never offered.** A finished download Viboplr can't read (damaged, truncated) is rejected and the next sharer is tried — a file of zero bytes once reached Ready.
- **A file downloaded by hand for an upgrade takes over its track's upgrade** once it lands, checked like an automatic pick, so the upgrade offers that file instead of the one the automatic search had found.
- **Assistant tools**: `list_upgrades` leaves replaced entries out (`includeReplaced` lists them) and takes a `state` filter; `list_downloads` shows the newest 50 and filters by `upgradeFor`, `user`, `phase` or name; `download` takes result ids from any of the last five searches, each keeping its own upgrade stamp.

## v0.21.0
- **Greek, Cyrillic and other non-Latin names.** Track searches used to keep only the letters a–z, so a Greek or Cyrillic title turned into an empty search that slskd refused ("SearchText can not be null or empty"), and Icelandic or Danish letters were cut out of the middle of words ("Lágnætti" became "lagn tti"). Every script's letters now survive. Soulseek peers match letters literally, so a track search tries the name as spelled, then the same letters without accents (Greek filenames are often written without them). Matching a result to the track ignores accents and folds æ/ð/þ/ø/ß/œ/ł and the Greek final ς, so "Lágnætti" matches a file named "Lagnaetti" and "Τσιγάρο ατέλειωτο" one named "Τσιγαρο ατελειωτο".

## v0.20.0
- **Artists Soulseek won't search for.** Soulseek's server refuses searches containing some artist names (after takedown requests): "Linkin Park Numb" gets no answers at all while "Meteora Numb" gets hundreds, most of them filed under Linkin Park. When an upgrade, the playback fallback or the assistant's `search` with `upgradeFor` gets no answer from anyone for a track's artist + title, it now searches again by album + title, and a folder named for the album then counts as the artist's. The artist is remembered until the plugin restarts, so later tracks of theirs skip the dead search. Title, length (±5 s) and the live/remix/cover checks still apply. A track with no album says the artist is blocked instead of "Nothing on Soulseek matched", and the Search tab says so when nobody answered a search at all.

## v0.19.0
A UX pass around three jobs — finding new files, upgrading the ones you have, and seeing what the playback fallback does — with fewer popups throughout.

- **Download from the results without leaving them.** Download no longer shows a toast or switches to the Downloads tab: the row itself turns Queued (with your place in line), then Downloading with a progress bar, then Done with Play — or Failed with Retry.
- **An upgrade picked by hand finishes on its own row**: when a file from an Upgrade search is done, its row offers *Replace in library…* (no trip to Downloads).
- **Actions on a selection only touch the rows they fit**: Retry re-queues what failed or was cancelled, Cancel stops what is still on its way — no refusal toast per file, no cancel sent for a finished download.
- **Look inside a folder first.** A folder card opens the folder: its tracks with sizes and lengths, the songs your library already has marked *In library*, and one button for what you don't have (or for all of it). Select rows to take only some. *Search…* on an album opens on Folders.
- **Tabs reordered**: Search, Upgrades, Fallback, Downloads, Settings. The Downloads count shows only downloads that are moving or failed, not finished ones.
- **Upgrades**: choosing the source yourself stays inside the upgrade — *Choose the source myself* unfolds what the search found and *Use this* switches the download. The *Upgrade to* setting moved to the foot of the tab.
- **Fallback: a song Viboplr retries is listed once.** When a track fails, Viboplr asks again right away; those tries used to fill Recent with the same song and count as separate plays. Now they are one row ("tried 4 times") with the last try's outcome, and *played N of M* counts plays.
- **Selection bars offer only what applies**: a fresh search offers Download alone; Cancel, Play or Retry appear once some row can use them. Same on the Upgrades list.
- **Test server**: `--length "Artist - Title=4:24"` pins a song's real length. The fallback drops files more than 5 s off the playing track's length, so without it a fallback against the fake never found anything.
- **Fallback**: the tab says when the fallback was last used, or warns that it never has been and where to switch it on. Recent resolves are track rows with how each ended, and one that didn't play offers *Search Soulseek for it*. While it is finding a track, the Soulseek sidebar item shows a dot.
- When Upgrade or Fill turns into a plain search (the track isn't in your library, isn't a local file, or the album has no tracks), the reason now shows in the Search tab above the results instead of as a toast. It stays until the next search.

## v0.18.2
- Each permission now says why the plugin needs it, shown under it when Viboplr asks. No functional changes.

## v0.18.1
- Releases are now signed with the Viboplr plugin-signing key, so Viboplr allows the permissions this plugin asks for without prompting. No functional changes.

## 0.18.0

- **Test server, easier to start.** The fake slskd now runs without a copy of
  the repository: `npx github:outcast1000/viboplr-slskd` (needs Node.js).
  Settings always has a **Test server** section: with no fake running it
  shows that command, a **Look again** button and a link to how it works.
  A fake started on another port from 5039 to 5049 is found by itself.

## 0.17.0

- **State at a glance.** Rows on Upgrades and Downloads now carry a short
  state chip, such as Searching, Queued, Downloading, Ready, Below target or
  Failed, and a progress bar while a file is moving. Upgrade files are marked
  on the Downloads tab. Needs Viboplr 1.0.91 or newer to show them; older
  versions keep the same facts in the row's text.
- **Test server, for developing the plugin.** A fake slskd
  (`npm run fake-slskd` in the plugin's repository) can stand in for slskd
  where the Soulseek network can't be reached. When one is running,
  Settings shows a **Test server** section with a switch. Your own slskd
  connection is kept, and its downloads are kept apart from the test
  server's. Nobody else sees the section.

## 0.16.0

- **Upgrade many tracks at once.** Select several tracks and choose
  Soulseek: Upgrade — each local track gets its own entry on the Upgrades
  tab (up to 100 at a time), searched one after another. Tracks that can't
  be upgraded are skipped and named in one notice. Finished files wait at
  Ready instead of each opening the Replace dialog; **Replace all ready…**
  shows Viboplr's compare dialog for each in turn. The Upgrades list now
  takes a selection too, for Cancel, Search again or Remove on many rows.
- **Each tab has one job.**
  - **Search:** your recent searches sit under the box. Files / Folders
    is a switch on the results bar, with the counts and "Best match" to
    undo a column sort. Folder cards say who shares it, how many tracks,
    the size, and whether there's a free slot or a queue.
  - **Downloads** is grouped: Needs attention (with Retry all) first, then
    Downloading, Waiting (and for how long), Finished (with Clear) and
    Cancelled. Failures are in plain words. A file stuck in someone's queue
    can move to Another source. "Remove" is now **Clear from list** — the
    file stays; only Delete file deletes.
  - **Upgrades:** the Upgrade to setting moved here. An upgrade shows its
    four steps and your copy next to the one on its way; Sources found has
    columns.
  - **Fallback** holds the whole feature: how often it played and how fast,
    the last resolve (step-by-step trace on request), recent resolves —
    kept across restarts — the files it kept (moved from Downloads; Delete
    all now asks first) and its settings.
  - **Settings** opens with a status checklist — connected, sharing,
    downloads reaching your library — with the fix on the row that needs it.

## 0.15.0

- **Thumbnails show the format.** Search results, folder cards, an
  upgrade's Sources found and downloads still on their way now carry a small
  tile with the file's format and quality — FLAC 16/44, FLAC 24/96, MP3 320,
  M4A 256 — tinted by quality: violet for hi-res, blue for lossless, teal for
  high-bitrate lossy, amber for lower rates, grey when the sharer reports
  nothing. A folder mixing lossless and lossy files says MIX. These rows used
  to show a blank square (folder cards had no picture at all). Finished
  downloads, kept files and the Upgrades list keep their album covers.

## 0.14.0

- **A pending upgrade is yours to steer.** While an upgrade is searching,
  queued or downloading, its panel now has **Cancel** (stops it in slskd;
  Search again picks it up later), **Try another sharer** (moves on at once
  instead of waiting out the 10-minute stall) and **Choose myself…**. Below
  them, **Sources found** lists every file the search turned up — quality,
  size, sharer, free slot or queue — and **Use this** downloads that one
  instead. The same actions are on the rows, with **Details** to show any
  upgrade in the panel. `upgrade` (assistant tool) takes `action=cancel`.
- **Fallback files can clean up after themselves.** Settings → Playback
  fallback has two new limits, both off until you set them: **Keep at most**
  (1–20 GB) and **Delete if not played for** (7–180 days). Past either, the
  least recently played files are deleted through slskd. Files inside one of
  your collections (they're library tracks too) and anything played in the
  last 15 minutes are never deleted automatically. The last run's result, or
  why slskd refused, shows under the setting instead of a toast.
- **Deleting a kept file whose download record is gone works.** It used to
  forget the file and leave it on disk; the folder is now worked out from the
  file's path, and when it can't be, the delete says so.
- **Finished upgrades step aside.** The Upgrades tab lists what is still
  pending; replaced ones fold into a single History line with Show and Clear.

## 0.13.1

- **An upgrade for a track that left the library says so.** If the library
  track behind an upgrade is gone (deleted, or given a new id by an older
  Viboplr's replace), the upgrade now shows "No longer in your library", with
  where the downloaded copy is, instead of sitting at Ready with a Replace
  that can't work. `list_upgrades` reports it as `gone` with no replace uri,
  so an assistant no longer stages against a track id that doesn't exist.
  Only Remove is offered, and it no longer counts in the Upgrades tab badge.
- **A path rewrite is not a replace.** Viboplr's Windows path repair can
  change a stored `/` to `\` without touching the file; that no longer marks
  a ready upgrade as replaced.

## 0.13.0

- **Upgrade opens the Upgrades tab.** Choosing Upgrade on a track now takes
  you to the Upgrades tab instead of a toast, with a panel for that track:
  your copy and where it lives, the quality it's after, then the file it is
  downloading, from whom, and how far along, and finally the file that will
  replace yours.
- **One question, then it's done.** On a Viboplr that can replace library
  files itself, the finished, checked file opens Viboplr's Replace dialog
  straight away. Replace swaps the file under the same library track (likes,
  playlists and history stay), even while it's playing: playback carries on
  from the same spot. Keep current leaves it ready, with Replace… on the row.
  Older Viboplr versions keep the previous Compare & replace route.
- Upgrades an AI assistant starts don't raise the dialog; the assistant
  replaces them itself.

## 0.12.3

- **One click on Start slskd is enough.** Roadie returns as soon as slskd's
  process is up, but slskd opens its web port a few seconds later. The plugin
  looked once, right away, and showed "not running" until the next minute's
  check, so a second Start seemed to be what fixed it. Start and Restart now
  keep looking every couple of seconds ("Waiting for slskd to answer…", then
  "…to sign in to Soulseek…") until slskd is ready, with the button disabled
  meanwhile.

## 0.12.2

- **Upgrade works on the song that's playing.** From the queue or Now Playing a
  track often carries no library id, so Upgrade fell back to a plain Soulseek
  search: nothing appeared on the Upgrades tab, and the file you then picked
  could not be replaced into the library. The library copy is now found by
  title and artist (a local file first, the closest length when there are
  several).
- **Replace in library works on any finished download.** It said "That file
  isn't a finished upgrade" for a file fetched from a plain search. It now
  matches the file to your library copy by its own title, artist and length,
  and still goes through Viboplr's compare step before anything is replaced.
  With no local copy it says so and points to Add to library.
- **Retry keeps what a download was for.** Retrying rebuilt the download
  without its upgrade stamp or library names, so a retried upgrade could no
  longer be replaced.

## 0.12.1

- **Download works on a track the Playback fallback played.** It failed with
  "Provider could not resolve this track for download": such a track has no
  `slsk://` URI, so Viboplr's download modal asks by title and artist, and the
  plugin had no answer for that. It now copies the file the fallback already
  fetched — the one that played — and never starts a new search for it.

## 0.12.0
- **Runs in the plugin worker runtime.** It now gets only what it asks for
  — `network:*`, `exec:roadie`, `files:read`, `system:open`, `library:read`, `library:write`, `playback:control` — and can't reach anything else in the app. Viboplr asks
  you to allow these once when you update. Requires Viboplr 1.0.85.
- `network:*` because slskd can run on another machine (a remote daemon is
  supported), not only on this one.

## 0.11.2

- **The status line shows your Soulseek username again.** It read "Connected
  as ?" because the name was looked up under slskd's `server` block, which only
  describes the connection; slskd reports the account under `user`.

## 0.11.1

- **Test and Fix… respond.** Test / Try again / Check again show *Checking…* (and can't be
  pressed twice), then the status line says when the last check ran. Before, a check that found
  the same state redrew the same screen and looked like nothing happened. *Fix…* opens Settings
  scrolled to the top, where the explanation is, and the banner leaves it out on Settings itself,
  where it had nowhere to go.
- **A network that blocks Soulseek is named.** slskd connects and gets cut off before Soulseek
  answers. A work web filter like Zscaler does this, answering the login with an HTTP 403. The
  plugin now says the network is blocking Soulseek and offers *Check again* instead of a restart
  that can't help.
- **The sign-in reason works for any slskd.** It comes from slskd's own log API, so a slskd you
  run yourself also gets the reason, not just one Roadie runs.

## 0.11.0

- **First run finds your slskd by itself.** Before anything else, the plugin looks for a slskd
  already running on this computer (ports 5030–5040, and HTTPS on 5031), with no Roadie involved.
  It connects straight away when the key it has works, as after the setup guide, or when slskd
  needs none. Otherwise it asks for one of slskd's API keys and says where to find it. The whole
  setup works without Roadie. Roadie comes in only when no slskd is found and you choose to
  install it automatically.
- **Roadie 0.6: slskd's setup revision 6.** A newer slskd setup from Roadie shows on the card as
  *Review update…* and is reviewed in Roadie's dialog. The new shared key is then picked up
  without a "Key rejected" screen. When slskd manages its own settings, *Share…* asks you to
  confirm the folders here, then adds them through slskd's own settings, which slskd validates.
  A settings file the plugin won't edit is left alone, with the folders to add by hand.
- **Another slskd already running** is named on the automatic-install page before you install,
  with *Connect to it instead…*.
- An offline Roadie that hasn't loaded slskd's setup yet says so, instead of "unknown tool".

## 0.10.1

- **Windows: a misconfigured slskd is no longer blamed on the source.** slskd rejects every
  download with "Only absolute paths may be specified" when its own download folder mixes `/`
  and `\` (Roadie's slskd recipe wrote `…\Soulseek/.incomplete`; fixed in Roadie 0.5.1). The failed
  row and Settings → Downloads folder now say so and what to do (update Roadie and restart
  slskd), instead of "try another source", and those failures no longer count against the
  sharers.

## 0.10.0

- **An AI assistant can upgrade your tracks from Soulseek.** Over Viboplr's AI control (API or
  MCP), `search` takes `upgradeFor: <library track id>` and returns only files that beat your
  copy, and a download from that search counts as that track's upgrade. The new `upgrade` and
  `list_upgrades` tools run the Upgrades tab's automatic flow. Finished files now come with a
  `uri` that Viboplr's new `replace_track_file` takes: it shows your copy and the new one side by
  side and replaces only after you say yes, sending the old file to the Trash. The `uri` is
  percent-encoded, so an assistant never has to copy the invisible separator inside download
  keys. Replacing needs a Viboplr with `replace_track_file`; everything else works on the
  current one.

## 0.9.7

- **The Soulseek view says whether slskd works, at the top.** On a Viboplr that draws a header on
  plugin views, the header shows one word (*Ready*, *Not running*, *Unreachable*, *Key rejected*,
  *Signed out*, *Connecting…*, *Not set up*) and where slskd is ("Connected as outcast1000 · slskd
  0.26.0", or its address), with **Open slskd** when there's a page to open. Problems and their
  fix stay in the notice under the tabs. Older Viboplr versions show the view as before.

## 0.9.6

- **No more popup when slskd isn't running.** The plugin used to raise a notification at every
  launch without slskd, and again whenever slskd stopped. Now the Soulseek view stays usable
  and shows a notice across the top, like the yt-dlp plugin does when yt-dlp is missing:
  *slskd isn't running* with **Start slskd** for the slskd Roadie installed, *Can't reach slskd*
  with **Try again** for one you run yourself, and *Fix…* for the full explanation in the
  Settings tab. The Downloads, Upgrades, Fallback and Settings tabs stay reachable while slskd
  is down. The red dot on the sidebar entry is still there.

## 0.9.5

- **More Upgrade targets, and FLAC 16-bit is the default.** Settings → Upgrade to now offers
  *FLAC 16-bit (CD quality)*, *Hi-res lossless (24-bit)*, *Any lossless*, *MP3 320*,
  *MP3 320 / V0*, *256 kbps or better* and *Best available*. FLAC 16 skips hi-res files, which
  are several times the size; the Upgrades tab still offers one as "the best found" when nothing
  at the target turns up. If you had already picked a target, your choice is kept.
- **Fixed on Windows: "Only absolute paths may be specified (Parameter 'filename')".** slskd on
  Windows can't save a partial download when the sharer's name, or any folder in the shared path,
  ends in a dot or a space ("R.E.M.", "Vol. 2 "): Windows trims those, and slskd then rejects its
  own path. Such files are no longer offered in Search, and the fallback, Upgrade and Fill skip
  them. A transfer that still fails this way now says why in plain words. Other systems are
  unaffected.

## 0.9.4

- **Your local collections are shared by default, old installs included.** New installs already
  shared them; an slskd installed before Roadie 0.3.0, or a collection added since, was left out.
  The slskd card now lists what isn't shared yet with a *Share…* button. Roadie's dialog shows the
  folders before anything becomes public, and once you approve, slskd is asked to rescan so the
  files count right away. The "not sharing any folders" warning offers the same button.
- **A calmer screen when slskd isn't ready.** For the slskd Roadie runs, the problem and its fix sit
  on top, and everything else is one short "slskd from Roadie" card: address and Test, start at
  login, sharing, slskd's files (folded), connection details (folded: Roadie filled them in, and
  editing them stops using Roadie's slskd), and Remove last. The Settings tab uses the same card.

## 0.9.3

- **"slskd rejected the API key" now fixes itself in one click when Roadie has slskd.** A key
  from the manual setup guide doesn't work on the slskd Roadie installed, and the old advice
  (add it to `slskd.yml`) couldn't stick, because Roadie rewrites that file. The screen now offers
  *Use Roadie's slskd*, which switches to Roadie's address and key without asking anything (Viboplr
  is already allowed).
- **Signed out of Soulseek says why, and Restart slskd signs it back in.** When another app signs
  in with the same account (Nicotine+, SoulseekQt, slskd on another computer), Soulseek signs slskd
  out and slskd stays out. The screen now says so, instead of pointing at your password or a
  firewall, and *Restart slskd* restarts it through Roadie.
- **slskd's files are listed whenever Roadie has slskd**, including while the connection is
  broken, which is when you go looking for them.

## 0.9.2

- **See where slskd lives.** When Roadie installed your slskd, Settings → Connection lists its
  files: the settings file (*Show in folder*), the install folder, Roadie's data folder for it and
  its logs (*Open folder*). The settings file is only ever shown in its folder, never opened: it
  holds your Soulseek password, and Roadie rewrites it, so change settings through Roadie. Needs
  Roadie 0.5.0, which Viboplr fetches on its own; with an older Roadie the list stays hidden.

## 0.9.1

- **Remove slskd from the plugin.** When Roadie installed your slskd, Settings → Connection has a
  *Remove slskd…* button with the same two choices as Roadie's own window: *Remove, keep
  settings* (your Soulseek login stays for a reinstall) or *Remove everything*. Roadie still asks
  you in its dialog before anything is removed, and your downloads and shared folders are never
  deleted. Once it's gone the plugin forgets the connection and returns to the setup screen; a
  declined or failed removal says why under the button.

## 0.9.0

Needs Viboplr 1.0.72 or newer, which names the owning plugin on every plugin menu item — the
menu entries are now just *Search…*, *Upgrade* and *Fill missing tracks…*, shown as
"Soulseek: …".

- **Upgrade finds the better copy for you.** Right-click → Soulseek: Upgrade no longer opens a
  search to pick from. It adds the track to a new **Upgrades** tab and does the rest: one search,
  the same recording only (same length, no live or remix you didn't ask for), better than your
  copy, from the sharer most likely to deliver, with the next sharer asked if one sends nothing for
  10 minutes. The finished file is **checked** before you hear about it: its real size over its
  real length has to match what was advertised and still beat your copy, so a mislabelled "320"
  is set aside. Then *Compare & replace…* opens Viboplr's compare step, and nothing in your library
  changes until you confirm there. *Choose myself…* still opens the filtered search. (The
  *Compare & replace* / *Show* buttons on the notifications arrive with a later Viboplr; until
  then the notification is text only and the same buttons are on the Upgrades row.)
- **Upgrade to: Best available, Lossless only, or MP3 320 / V0** (Settings). When nothing meets
  it, the Upgrades row offers the best better copy that was found.
- **Fallback quality has the same four choices**, set separately: *Fastest start* (default,
  unchanged), *Best available*, *Lossless only* and *MP3 320 / V0 only*. The last two skip the
  track rather than play anything less, and the Fallback tab says when the setting, not the song,
  was why nothing played.
- **Settings moved into the Soulseek view** as its own tab, beside Search, Downloads, Upgrades and
  Fallback. There is no longer a Soulseek page under Viboplr's Settings.

## 0.8.0

- **"slskd not found" is a short screen with three ways forward.** Never set up: *Install
  automatically* (Roadie, recommended), *Install manually* (the guide) or *Connect to your slskd*
  (address and key). Set up but nothing answers: *Try again* and *Connection settings…*, then how to
  start it, then the two ways to reinstall. Each way is its own page with a *Back*, so the account
  form, the guide and the address fields are never on screen together. A slskd Roadie installed
  and still has reads *slskd is stopped* with one **Start slskd** button. An slskd Roadie already
  has is offered first (*Use Roadie's slskd*). Error details show only when they add something (an
  HTTP status), and the self-signed-certificate hint only for an HTTPS address that is failing.
- **The warning says what to do, with the button that does it.** A stopped slskd that Roadie
  installed warns *slskd isn't running* with **Start slskd**, which starts it through Roadie
  ("Starting slskd…", and Roadie's reason if it can't). Any other problem carries **Open Soulseek**.
  Your own first *Connect* that finds nothing no longer adds a toast on top of the screen you
  clicked in. Needs a Viboplr whose notifications take a button; on older ones the text is the same
  and the button is left out.
- **slskd's own web page, and its login.** Settings → Soulseek has an *slskd web page* section:
  **Open** opens it, **Show login** reveals the username and password in selectable fields
  (hidden again with *Hide login*; never stored). For a slskd Roadie installed, the login is the
  one Roadie generated, read from Roadie (Roadie 0.2.0 or newer; older ones say so). For one you
  run yourself it's slskd's default, `slskd` / `slskd`, unless you changed it in `slskd.yml`.
- **Your Viboplr collections are shared by default.** Installing with Roadie now shares your local
  collections as well as the downloads folder: the install form lists them under *Share my Viboplr
  collections*, on unless you turn it off, and Roadie's approval dialog shows the folders. Needs
  Roadie 0.3.0 or newer (it opens slskd's `shares.directories`); with an older Roadie the install
  goes ahead without them. The manual guide already ticked every collection.
- **Search results no longer download artwork.** Rows show album or artist art Viboplr already
  has, but a search never makes it fetch (and keep) a cover for every album that merely appeared in
  the results, since those names are guesses parsed from other people's file paths. Needs a
  Viboplr that knows the list option; older ones fetch as before.
- **Roadie now comes with Viboplr.** Viboplr carries Roadie's command-line release as a managed
  dependency (Settings → Dependencies), so the empty view no longer needs a separate Roadie app
  running. *Install automatically* first offers Viboplr's own install modal for Roadie when it's
  missing. With Roadie present, it shows the install form (Soulseek account and choices): one Roadie run downloads slskd, asks you in Roadie's dialog, starts it on this
  computer only, and grants Viboplr its own key in the same approval. The plugin then connects by
  itself. The account is passed to Roadie once and never stored by the plugin.
- **Setup is one screen with a checklist.** While Roadie sets slskd up, the view shows only
  *Setting up slskd with Roadie*: approve in Roadie's dialog (with a note that it may be behind
  the window), download (with a progress bar), unpack and check, start slskd, connect Viboplr,
  and sign in to Soulseek as your account. Each step turns ✓ on a real signal. A failure stops on
  its step in plain words: a decline or a broken download offers *Back* to the form (typed values
  kept); slskd not starting shows Roadie's reason with *Try again*. No sign-in within 45 seconds
  explains that slskd keeps trying and a VPN or firewall may be blocking the server, with *Check
  again* / *Close*. The address and key fields, the guide links and readiness toasts stay out
  of the way until setup ends; the view then turns into the plugin itself.
- **An account is required to install.** *Install slskd* stays disabled until both the username
  and password are filled in, and the form explains how to get one: Soulseek has no sign-up page,
  so a username nobody else uses plus a password creates the account on slskd's first sign-in.
- **The sign-in step says what it's doing and, if it can't, why.** While it waits it shows slskd's
  own connection state ("Connecting to the Soulseek server… 12s"). If it can't sign in it reads
  slskd's recent log through Roadie (`roadie tool logs slskd`) and reports the reason: a
  connection that timed out, was refused or can't reach the server is explained as a VPN, work
  network or firewall blocking it (slskd keeps retrying), and a refused sign-in (wrong password,
  or a username someone else owns) stops the wait at once instead of after 45 seconds. Any error
  in the steps after the install turns the current step into ✗ with the error rather than
  leaving it spinning.
- **"Start slskd at login" is asked, and off by default.** The install form carries the switch,
  and the plugin always passes the answer (`--set autostart=…`), so Roadie's recipe default (on)
  never decides it. On means Roadie adds a login item, and macOS announces it as background
  activity. For a Roadie-managed slskd the same switch sits in the Connection section and runs
  `roadie tool autostart slskd on|off`.
- A Roadie-managed slskd that isn't running shows **Start slskd**, which runs `roadie tool start
  slskd`.
- The plugin drives Roadie with `api.system.exec` (`tool status`, `tool install --consumer
  viboplr`, `tool connection`, `tool start`) and only asks Roadie for a connection automatically
  once Viboplr is already approved, so Roadie never opens a dialog you didn't click for. The
  `roadie://` deep links, the loopback probe of the desktop app's API and the
  `viboplr://plugin/slskd/roadie` return link are gone.
- Needs a Viboplr whose dependency registry has `roadie`. On an older Viboplr,
  `getDependency("roadie")` answers null, nothing Roadie-related shows, and the setup guide is
  the way to get slskd, as before.

## 0.7.0

- **Install slskd with Roadie.** When [Roadie](https://github.com/outcast1000/roadie), the
  standalone tool manager, is running on this computer, the empty view offers *Install slskd with
  Roadie* (or *Connect through Roadie* when Roadie already has it). The button opens a `roadie://`
  link; Roadie asks you before installing and before letting Viboplr connect, then sends the
  plugin back a `viboplr://plugin/slskd/roadie` link and the plugin reads the address and its own
  API key from Roadie's loopback API. Without Roadie the view offers *Get Roadie* next to the
  existing guide, and nothing else changes. Needs a Viboplr that can open `roadie://` links
  (1.0.71 or newer); on an older Viboplr the button explains.
- A connection that came from Roadie is marked `managedBy: roadie`: it follows Roadie's port if it
  moves, is forgotten when Roadie reports slskd removed, and shows *slskd is stopped — Open Roadie*
  instead of the generic "not reachable" text. Typing an address or key by hand ends the
  management; a hand-typed connection is never overwritten, and Roadie merely being closed never
  releases anything. Pinned by `test/roadie.test.js`.
- **Upgrade with Soulseek…** (right-click a library track). Runs the usual
  search for the track and shows only files that would be an upgrade over the
  copy you have — a higher tier (lossless over lossy, high over medium) or the
  same lossy tier at least 20% faster; a lossless copy is beaten only by more
  bits or a higher sample rate. Results are held to the same length as your
  copy, so a different version can't pose as a better one. Your copy's quality
  is shown above the list (the bitrate is worked out from size and length, and
  marked approximate). *Show everything found* lifts the filter and marks the
  upgrades with ↑. The file you pick is tagged with the library's own title,
  artist and album, and once it lands its Downloads row offers **Replace in
  library…**, which opens Viboplr's download modal with the row to replace —
  compare, then replace or keep both. (Needs a Viboplr that reads
  `libraryTrackId` on that request; an older one runs the ordinary Add to
  library copy instead.)
- **Fill missing tracks with Soulseek…** (right-click an album). Searches for
  the album and compares every folder found with the tracks you already have,
  matching on title words the way the playback fallback does (edition words
  ignored, a "live" or "remix" the library title lacks counts as a different
  recording). Opens on Folders, hides folders with nothing new, and says per
  folder how many files you lack and what they weigh; **Fill** downloads just
  those, tagged with the library's album. The Files view is filtered the same
  way. Both actions fall back to a plain Soulseek search, with a note saying
  why, when the track isn't a local library file or the album has no tracks in
  the library.

## 0.6.0

- **Hedged fetch.** The best sharer is queued at once; if no byte has arrived
  after 5 s the runner-up — always a different sharer — is queued beside it,
  never more than two at once. The first transfer to move wins and the other is
  cancelled on the spot; a transfer that is sending is never second-guessed,
  however slow. An attempt with no data for 12 s is dropped and its place
  refilled, up to four sharers per resolve. A good sharer, the common case,
  still costs exactly one enqueue. On timeout one transfer is kept running for
  next time and the rest are cancelled, so two strangers' slots aren't held for
  a song nobody is waiting on.
- **Sharer ledger.** Every download the plugin watches — the Search tab's, the
  assistant's, the fallback's — records the sharer's deliveries, failures and
  stalls (a delivery is worth two strikes). Sharers who have delivered rank
  first in the Search tab at equal quality and ahead of an advertised free slot
  in the fallback; sharers who only ever fail sink. The Availability column
  says which is which ("free slot · delivered 3×", "queue 12 · unreliable").
  Settings → Soulseek shows the totals and can forget the history.
- **Fallback quality setting** (Settings → Soulseek → Playback fallback): *Fast*
  (default) puts high-bitrate lossy files first, *Best* puts lossless first as
  the Search tab does; a preferred-formats list overrides both.
- A sharer dropped mid-resolve no longer leaves a bookkeeping record behind.
- `CLAUDE.md` / `AGENTS.md`: a guide for AI agents working in this repository —
  how Viboplr runs a plugin, the fallback design and the decisions behind it,
  slskd facts that bit, unit and live testing, releasing.

## 0.5.3

First release after a run against a live slskd, which found the bug below.

- **Stall is measured on bytes, not state.** A sharer that advertised a free
  slot kept the fallback's transfer in "Queued, Remotely" for the whole budget
  while slskd flickered it through Initializing and InProgress at zero bytes;
  the state-based rule took that flicker for a start and waited 51 s. Now "no
  data for 12 s" means the next sharer, whatever the state says.
- **Background downloads are watched.** A fallback download left running past
  the budget is reconciled on every poll: one that finishes becomes a kept file
  and answers the next request instantly; one that fails or vanishes is removed
  from slskd's list and forgotten, so a flaky sharer leaves neither a stray
  "Failed" row in Downloads nor a stale index entry.
- **The `remote_file_management` hint was wrong.** It is a top-level line in
  `slskd.yml`, not one of `flags:`, and slskd picks it up without a restart. The
  refusal message and the README say so now.
- **Setup guide: "Your Soulseek account".** A note above the config block on
  every tab: there is no sign-up, the first login creates the account, write
  the credentials down (no recovery), a taken name just fails, use a throwaway
  password (the protocol sends it essentially in the clear), the name is
  public, and one client per account — sharing a login with SoulseekQt or
  Nicotine+ makes slskd drop in and out.

## 0.5.2

- **macOS guide: the right settings folder.** slskd 0.26 on .NET 10 keeps its
  files in `~/Library/Application Support/slskd`, not `~/.local/share/slskd` as
  slskd's own README (and this guide) said. Every macOS path on the page now
  points there, quoted where it goes through the shell; the Run it once step
  tells you to read the location off the `Using application directory` log
  line, so an older build still works out.
- **macOS guide: Run it once, step by step.** The download step moves the
  whole unzipped folder to `~/slskd` in one line and says why the `config`
  folder must stay beside the binary. The run step explains the three
  commands, names the `Application started` line to wait for, and adds a check
  (`ls` the settings folder) with the two usual reasons it comes up empty. The
  Configure step says a fresh `slskd.yml` is all comments, so the block is
  pasted at the end — nothing to merge.
- **The guide is reachable from every state.** "Open setup guide" now sits
  next to Test connection in the Connection section (the sidebar view and
  Settings → Soulseek), and on the "key rejected" and "not signed in" screens,
  carrying the plugin's own key. Those two screens now say the fix is in
  `slskd.yml` — the key goes into slskd's file, not out of its web UI, which is
  what the old wording implied. The guide says where the button is.

## 0.5.1

- **The Fallback tab says what it is waiting for.** While a fallback resolve
  runs, the Picked file line and the progress bar show the transfer the way the
  Downloads tab would — "Waiting in peer's queue · position 3", then
  "Downloading 44% · 4 MB of 9 MB · ↓ 1 MB/s · about 0:05 left" — instead of a
  bare percentage. The time left is bytes remaining over slskd's reported
  average speed, and is omitted when there is none.

## 0.5.0

- **The playback fallback no longer throws its search away.** slskd ends a
  search only after a stretch with no new answers, so a popular song keeps
  collecting for 35-40 s — past the fallback's 20 s, where the whole search was
  discarded as "no answer in time" even with hundreds of responses in hand. At
  the deadline the search is now stopped and what slskd collected is ranked and
  used. A search nobody wants any more is also stopped in slskd rather than
  abandoned, so it no longer holds slskd's single search slot for the next one.
- **Fallback tab is a read-out.** A **Picked file** block shows the file the
  resolver went for and what became of it (played / downloading with progress /
  still downloading for next time / dropped). The matching files are plain text
  lines — match, name, quality, size, length, availability, sharer — marked
  ✓ played, ↓ downloading, ✗ tried and dropped: no artwork, nothing to click.
- **Kept files moved to Downloads**, as "Fetched by the playback fallback" below
  slskd's own transfers, with Play, Add to library, Delete file and Delete all.
- **No stray "Failed" rows.** A sharer slskd couldn't even connect to is now
  removed from slskd's list like every other dropped attempt, instead of staying
  in Downloads as Failed until removed by hand.
- **Setup guide: shared folders.** The guide lists your Viboplr local
  collections (passed in the link's fragment, never to a server) as checkboxes
  and writes the ticked ones into the `shares:` block; more can be typed in.
  Docker mounts a music folder read-only at `/music` and shares that.
- **Setup guide: HTTPS off on Windows.** The Windows config adds
  `web.https.disabled: true`, working around slskd's HTTPS bug there; the plugin
  talks plain `http` on the same computer.

## 0.4.0

- **Playback fallback.** The plugin is now a stream resolver: when a track has
  no playable source of its own, Viboplr can ask Soulseek for it (Settings →
  Providers → Playback fallback). One bounded search (20 s), a match that
  requires the title in the filename and the artist in the path and marks down
  live / remix / instrumental / cover variants, then the best file from a
  sharer with a free slot — dropped for the next sharer if it hasn't started in
  12 s, up to three. Everything fits in the host's 60 s; what doesn't finish
  keeps downloading and answers the next request for that song instantly.
  Without a preferred-formats setting the fallback favours high-bitrate lossy
  over lossless, since it arrives in a fraction of the time. Audio only; needs
  slskd on this computer.
- **Fallback tab** in the Soulseek view: the last resolve step by step (query,
  every matching file with its match score, ✓ the one that played, ✗ the ones
  tried and dropped, timings), plus the **kept files** the fallback has fetched
  so far, with Play, Add to library and **Delete file** (also a Delete all).
  Fetched files live under `viboplr/fallback/` in slskd's downloads folder and
  are remembered by normalized title + artist.
- **Deleting kept files** goes through slskd's Files API, which slskd gates
  behind `remote_file_management: true`; a refusal says exactly that instead of
  failing quietly. Settings → Soulseek gains a **Playback fallback** section
  with the count and size of kept files and the same delete.
- Tests: the fake host moved to `test/harness/host.js` and is shared by the
  transfers and fallback suites.

## 0.3.1

- **A quieter empty view.** While slskd isn't connected the view is one line
  and two buttons — **What is this?** and **Connect** —
  above the unchanged Connection section. The paragraph, the visible API key
  and the "Generate a new key" button are gone; the key still travels to the
  guide page in the URL, and the Connection section's API key field can be
  edited as before.
- **"What is this?" is its own page** (`docs/what-is-this.html`): what Soulseek
  and slskd are, why you install slskd yourself, what the plugin does once
  connected, what you need, and what to expect — leading on to the setup guide
  with the key carried along. The two pages share `docs/style.css`.
- **The setup page explains the Connection fields** — the address (same
  computer vs. a NAS / server / Docker on another machine, http vs https), the
  API key, the "slskd runs on this computer" toggle and what it changes for
  finished downloads, a Docker-elsewhere checklist (port reachability, sharing
  the downloads folder back), and what each status line means.

## 0.3.0

**A real setup guide.** Installing slskd — especially on Windows, where it is a
console program with no installer — was where most people gave up. The empty
view's "Get slskd" link is replaced by an **Open setup guide** button that opens
[a guide page](https://outcast1000.github.io/viboplr-slskd/) (`docs/index.html`,
GitHub Pages) with a tab per system, auto-selected from the visitor's OS:

- **Windows / macOS / Docker** steps: where to download, how to run it
  the first time (macOS needs `xattr -dr com.apple.quarantine` for an unsigned
  download — that is in there), the exact `slskd.yml` lines to paste, where
  finished downloads land so you can add the folder as a Collection, and an
  optional copy-paste snippet that starts slskd hidden at every login (a Startup
  shortcut on Windows, a launch agent on macOS).
- **The API key is generated by the plugin** and handed to the page in the URL
  fragment (never sent to a server), so it is already filled into the yml
  snippet there and into the API key field here; the last step is one
  **Connect** button that fills in `http://localhost:5030`. Every snippet on the
  page has a Copy button.
- Nothing is downloaded, written or launched by the plugin. slskd stays the
  user's program.
- The setup block is also shown when a configured slskd stops answering.
- Pure `randomApiKey` / `setupGuideUrl` / `setupBlock`, pinned by
  `test/setupGuide.test.js`.

## 0.2.1

- **New icon**: a note inside a ring — music coming off a network. The old one
  was a *filled* note silhouette, and the host draws plugin icons stroke-only
  (`fill: none`, 24×24, stroke-width 2, in both the sidebar and the Extensions
  view), so it rendered as an outline of a note-shaped blob rather than a note.
- **A finished download plays again.** The local path was built by joining
  slskd's downloads folder to the filename its Files API reported — but a
  *targeted* directory listing relativizes names to the directory that was
  asked for, not to the downloads root, so `viboplr/1-Album/04. Track.flac`
  came back as `04. Track.flac` and the album folders were lost. Playback then
  failed on a path that never existed. Targeted listings are now rebased onto
  the downloads root before anything joins them.
- **A stored path that can't be right any more is re-derived.** slskd's
  downloads folder is the user's to repoint, and a tracked record outlives the
  setting — so play and Download… now check that the remembered path still sits
  under the *current* downloads folder and re-locate the file from a fresh
  listing when it doesn't. This also heals paths written by 0.2.0.
- **Search results are capped at the best 1,000.** A broad query really does come
  back with 20,000+ files across 16,000+ folders, which is neither scrollable nor
  cheap to render. Results were already ranked best-first, so the cap only drops
  a tail nobody reaches; a line above the list says how many matched. Folders are
  grouped from the full list before the cap, so a folder that is shown still
  carries every one of its files and "download folder" gets the whole album.
- **A result row shows its filename, with `user · folder` beneath it.** Everyone
  on Soulseek shares the same album, so a column of basenames looked like one
  track repeated forty times — the sharer and the folder they keep it in are what
  actually tell two candidates apart. The whole remote folder path is shown, not
  just its last segment.
- **Quality, size, length and availability are columns now**, in place of the
  fixed Album / Duration pair, so they line up down the list instead of running
  together in a sentence per row. A fact the sharer never reported is left blank
  (an em dash) rather than shown as zero — plenty of Soulseek clients report no
  bitrate and no duration at all.
- **Results are selectable, and a selection downloads in one go.** Pick files
  from several sharers and hit Download: each sharer gets its own batch, because
  slskd addresses an enqueue to one peer. Clicking a row's *name* still starts
  that one file, so nothing that worked before needs a modifier now. (This is
  also what makes the columns above appear at all — the host renders declared
  columns only on a selectable list.)
- **Those columns sort.** Clicking a header re-orders the list, and `desc` means
  *best* first on every column — lossless at the top of Quality, a free slot at
  the top of Availability — rather than merely largest-first. A file the sharer
  reported nothing for sinks to the bottom whichever way the arrow points, since
  unknown is not zero. Sorting happens in the plugin, on the raw numbers; the
  host only ever sees the formatted text. "Back to best match" restores the
  ranking, which the header toggle alone can't do.
- **A search no longer drags its results along on every poll.** The progress
  poll asked for `includeResponses=true` once a second for up to 30 seconds:
  measured against slskd 0.26.0, that is ~254 bytes of counts versus 2.6 MB of
  bodies, so a broad search pulled ~78 MB through the plugin and parsed it 30
  times to read two integers off it. Bodies are now fetched once, after the
  search completes.
- **A finished search that briefly reads as empty is retried.** slskd writes the
  response bodies a moment *after* the search flips to `Completed` (~68 ms), and
  the old code took whatever the completing poll happened to hold — so a search
  that found thousands of files could report "no downloadable audio found".

## 0.2.0

**Brought in line with the current host and with the yt-dlp and qBittorrent
plugins.** Requires Viboplr 1.0.34+.

- **Add to library works again.** The host removed its background download
  queue (`api.downloads.enqueue`) after 0.1.0 shipped, which left the button
  doing nothing. It now opens Viboplr's own download modal
  (`api.ui.requestAction("download-tracks")`) with this plugin as the provider —
  the same path the yt-dlp plugin uses — so destination, tags, cover art and
  file-exists handling are the host's. Select several finished files and add
  them in one batch.
- **Finished downloads reach the library on their own** when slskd's downloads
  folder sits inside one of your collections: the plugin rescans that collection
  as files finish (`api.collections.resync`, the qBittorrent plugin's pattern),
  deduped per collection so an album finishing is one scan, not twelve.
  Settings → Soulseek → Library says which case you are in and what to do about
  it.
- **Real metadata from the file.** Once a download is located, its embedded
  tags are read in one host call (`api.system.readAudioTags`) and win field by
  field over the filename parse — so a track keeps its number off the
  `03 - ` prefix even when the tag lacks one.
- **Downloads tab is a proper list.** Rows carry a playable `slsk://` path, so
  the host's universal right-click menu, drag-to-queue and **Download…** all work
  on a finished file. Per-row hover actions show only what applies: Play / Add to
  library on a located file, Retry / Another source on a failure, Cancel while it
  runs, Remove for anything at rest. A selection plays as one queue. An overall
  progress bar sums what is in flight.
- **Cancel and Remove.** Cancel stops a live transfer in slskd; Remove drops the
  row from slskd's list. Neither deletes a file from disk.
- **AI assistants can drive the plugin.** Four tools on the host's assistant
  surface (`api.assistant`): `status`, `search` (its own search, never the
  sidebar's state; results carry ids), `download` (by result id, through the
  same core as a clicked download, so the file is tracked and imported
  identically) and `list_downloads`. Guarded on `api.assistant` existing.
- **Cmd+K hands its query over.** The view is tabbed, so it handles the host's
  reserved `host:search` action instead of relying on the host seeding a
  top-level search box that is only there on one tab.
- **Searches are serialized.** slskd runs one search at a time (a second
  `POST /searches` gets a 429), so the view, the context menu and the assistant
  now queue behind one another instead of colliding. A search that outlives the
  30 s cap is stopped in slskd so its slot frees up, and whatever had arrived is
  shown rather than discarded.
- **Another source keeps the duration.** Re-searching after a failure rejects
  candidates more than 5 s off the failed copy's length, so a mislabeled file
  can't be the "other source".
- **Batch enqueue reports refusals.** A 207 from slskd (some files refused —
  already queued, bad name) now tracks the accepted ones and says how many were
  refused, instead of treating the whole batch as queued.
- The API key field is masked. The download provider returns a concrete file
  extension (the host no longer sniffs bytes, and `"auto"` is gone).
- Source hygiene: the transfer-key separator was a literal NUL byte in the
  source, which made `index.js` binary to every text tool. It is now the
  `"\u0000"` escape — same value, so records saved by 0.1.0 still resolve.

## 0.1.0

- Initial release. Search and download from the Soulseek network via a
  user-run [slskd](https://slskd.com/) daemon.
- Sidebar view with Soulseek search, ranked results, and a Folders tab for
  whole-album grabs.
- Downloads tab with live progress, queue position, and retry / try-another-source
  on failure.
- Finished downloads play directly and can be imported into a collection when
  slskd runs on the same machine as Viboplr.
- Four-state setup guidance (not configured / unreachable / bad API key / not
  signed in to Soulseek), each with a specific fix, plus a sidebar badge.
- Results ranked by quality tier first, then free upload slot, queue length and
  upload speed. Optional preferred-format list.

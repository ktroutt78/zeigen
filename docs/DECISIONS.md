# Decisions

Append-only log. Newest at top. Don't re-litigate settled decisions — if you want to revisit one, add a new entry that supersedes it.

---

## 2026-12-21 — Area marquee sometimes needed several presses before it would drag

- **Symptom** (Keith): after choosing Area, the first press or two sometimes did not pull out a marquee.
- **Root cause:** there is one marquee overlay per display and only one window can be key. Each overlay asks for focus as it loads, so which one ends up key depends on load order. The overlays were created without `acceptFirstMouse`, so a press on an overlay that is not key was spent making it key and never reached the page (the fault found on the bubble's Stop button, 2026-07-28).
- **Fix:** the marquee overlays are created with `acceptFirstMouse: true`, so the first press starts the drag on any display.
- **Not verified:** not tried with a real mouse in this session. If it still happens on the display that is already key, the cause is something else.

## 2026-12-21 — Display picker closed by itself: the picker read clicks from a counter that runs up to half a second late

- **Symptom** (Keith): clicking the Display tile, the picker lit up and went away at once; it took two or three clicks before a display could be picked.
- **Root cause:** the picker's cursor poller (`macos.rs`) detected clicks from `CGEventSourceCounterForEventType`. macOS refreshes that counter only every 0.5 s (measured 2026-11-15, entry below; the recorder's cursor log was moved off it then, the picker was not). The click on the tile could reach the counter after the poller had started, and the display picker takes any click as "record the display under the mouse", so it picked that display and closed. The window picker hid the same fault: a late click over the Zeigen window is over a window it cannot pick, so it does nothing.
- **Fix:** a click is now the live left button going from up to down (`CGEventSourceButtonState`), polled every 8 ms. The counter is no longer read. Each overlay's "ready" used to restart the poller thread to re-send the cursor position; it now asks the running thread to re-send, so a press held across that moment is not lost. A pick also registers at once, not up to half a second after the press.
- **Not verified:** not reproduced or re-tested with real clicks (this session cannot drive the mouse). The cause rests on the 2026-11-15 measurement and on reading the code. A press shorter than 8 ms would be missed; measured presses were 76 to 217 ms, and tap-to-click was not measured.

## 2026-11-17 — The bubble's moves during a recording are replayed

- **Was:** the bubble was drawn in one zone for the whole take (the corner nearest its average position), by design since V2 Step 2. The timed positions were always recorded; today's start-sequence change did not affect them.
- **Decision** (Keith): the bubble stays where it was until it is moved, then glides. Rest positions snap to the nine Review zones. New recordings only (`bubble_follow` stamped at finalize); older takes keep the single spot so their exports do not change. Review's Position has "Follow recording | Fixed spot"; picking a spot overrides the moves, Follow recording brings them back, and is available (off) on old takes.
- **How:** one zone timeline (`composite::resolve_zones`) feeds the one layout path (`scene::path`) that the preview and the export already share; a move retargets the same springs a scene change uses, so there is no second easing. A rest is two log entries in the same place, and the glide starts when the drag ends.
- **Cancel during the countdown** (same day): the overlay closes on a cancel from anywhere and passes clicks through, Esc works from the capture window, and the capture window's controls are disabled while a take is armed.
- **Checked by Keith, 2026-11-17, installed build:** a bubble moved mid-recording stays put until dropped, then glides, and snapping to the nine spots is fine; Fixed spot holds for the whole take and Follow recording brings the moves back; earlier takes look as before, on Fixed spot; the Cancel button during the countdown works and saves no recording.

## 2026-11-17 — Recordings are armed during the countdown and begin writing at go

- **Symptom** (Keith): with the mic warm, the opening words were still cut off on every take.
- **Measured on the three takes (17:17:32, 17:19:02, 17:19:17):** the file began 135, 158 and 156 ms after go. But the mic then went silent: the surviving take (17:19:02) has exact digital silence for its first 0.55 s and speech only from about 0.70 s, so the first real sound is about 0.85 s after the start sound. Takes from 16:54 show the same 0.55 s; this morning's 08:55 take 0.75 s. It has been there all along.
- **Root cause, from the system log:** the webcam recorder was launched at go. Opening the camera makes macOS renegotiate voice isolation for com.zeigen.app and restart the microphone ("RequestConfigChange ... restarting IO"): the mic stopped 0.28-0.36 s after go and came back about 0.37 s later, in all three takes. This is also the "macOS restarts the mic" seen earlier today; the cause is the camera opening, not the mic opening. Not reproducible from the terminal (other bundle id, no voice isolation), so the proof is the log plus the silence in the files.
- **Fix** (Keith's direction): Start now only arms. The screen stream, the mic and the camera start when the countdown starts and nothing is written; `go` opens the file on the next mic buffer, with the latest screen frame at time zero. The webcam recorder takes `--hold` and begins its file on `go`. The engine reports `armed` when its streams deliver.
- **No countdown:** the button reads "Starting…" until armed, and with a camera until 1.2 s after arming (the restart was over within 0.77 s of the camera opening in all three takes).
- **The throwaway warm-up recording (prewarm.rs) is deleted:** arming during the countdown warms everything it warmed.
- **A cancelled countdown** cancels the armed recording and removes its folder.
- **Bubble position:** positions logged while armed collapse to the position at time zero (they used to be dropped, which was harmless when nothing was logged before the file began).

## 2026-11-17 — Mic kept open while the capture window shows; level meter

- **Problem** (Keith): with the 2 s wait, takes started reliably but clipped his first words, because the recording only begins once mic audio arrives and macOS restarts the mic just after it opens.
- **Decision** (Keith, as Cap does): while the capture window is showing and the mic is On, keep the mic open and show a live level filling the microphone row. Close it when the window hides or the mic is turned Off, so the orange dot is not always on.
- **How:** the engine has one mic owner, `MicMonitor`. The app asks for it with `mic_monitor`; it emits `mic_level` about 15 times a second. A recording no longer opens the mic: it borrows the running monitor's buffers, so macOS's restart has happened long before Start. The app also keeps the mic open from Start (including a hotkey start with the window hidden) until the recording ends, so a countdown warms a cold mic.
- **`started` now means the file has begun.** The engine used to send it when the streams were asked to start; the timer then sat at 0:00 until audio arrived. With the countdown off the Start button reads "Starting…" until then.
- **Not exact to the millisecond:** the file begins at the first screen frame after go, about a tenth of a second on this morning's good take. The 2 s wait stays as the fallback for a mic that is cold at Start (countdown off, window hidden).
- **Camera row:** no preview added. The floating bubble is already the live camera check, and a second camera client risks the iPhone camera-mode restart (CLAUDE.md gotcha).

## 2026-11-17 — Mic start wait raised from 250 ms to 2 s

- **Symptom** (Keith): every take failed with "The microphone produced no audio" on the MacBook Pro Microphone, after working the same morning.
- **Root cause, from the system log:** on every start macOS starts the built-in mic, reports its privacy sensor as "Denied (unexpected)", stops the mic's IO thread, and restarts it about 0.4 s later. The engine gave up 250 ms after the first screen frame. Takes only ever worked because a first buffer slipped out before the restart: the mic ran 117 ms (08:55 today) and 537 ms (20:40 yesterday) before being stopped on good takes, and 9, 8 and 1 ms on the three failed takes at 12:10-12:11.
- **Not shown to be caused by today's builds.** The engine's own sequence is identical in good and failed takes. Why macOS stopped the mic sooner at midday is not known.
- **Fix:** wait 2 s. The recording already begins at the first mic sample, so the only cost is that a take starts up to about half a second after the screen stream does. A mic that never delivers still fails, after 2 s.

## 2026-11-17 — Capture window follow-ups; Export pinned

- **Export is pinned to the bottom of Review's right panel** (Keith): following the settings made it jump per tool. Settings stay at the top.
- **Bubble controls on the bubble** (Keith): hovering the floating bubble before recording shows a pill with circle / rounded square / square and S / M / L (180 / 240 / 320 pt; M is the old size). The pill is a second window attached to the bubble, so the bubble's geometry and position log are untouched; hover is read from the global mouse position because hover events do not reliably reach a window that is not key. It exists only while idle, and Zeigen's windows are excluded from display and area captures and cannot be in a window capture, so it cannot appear in a recording. The size carries into the recording through the logged diameter and is stamped in the sidecar; Review's "Normal / Small" became the same S / M / L. The shape slider left Settings.
- **Identify removed** (Keith), with the display numbers that matched it.
- **Hotkey** shown as symbols and set by pressing keys; a failed registration keeps the old hotkey (it used to be dropped). Cmd+W and Cmd+Q cannot be chosen (the menu takes them first; DEBT).
- **Start says why it is disabled** ("Pick a window to start" etc.).

Implementer-built, reviewed by me from screenshots; not yet seen in the real app.

---

## 2026-11-17 — Review and Recordings feedback from Keith's checks

**Review (built, merged as review-feedback):** Export follows the settings with a fixed gap; labels sit above full-width export controls; the tool icons are a row across the top of the right panel so content has equal margins (Keith); the preview panel has one layer (the background canvas now covers only the picture's box, which also matches the export); the title is the name plus length, with "Window recording" etc. when unnamed; "— edited", ".mp4" and "just now" dropped. Margin and Corners are always shown, disabled until a background is chosen: Margin had never been removed, it only ever appeared with a background. The preview skips the gap before the first real frame on recordings made before the recorder fix (`video_start_time`), which I had missed when fixing the export.

**Recordings (built, merged as recordings-feedback):**
- **Thumbnail did not show the Mark, root cause:** it was remade at the Mark but was the plain screen frame; on Keith's two marked recordings that frame is near-identical to the one a second in (PSNR 48 to 50 dB). The thumbnail is now the finished picture at that moment, drawn by the export's own render (`render_still`), and is remade whenever the edit changes. Cost 0.4 to 1 s typical, up to about 2 s late in a 4-minute webcam take.
- **Keep rule (Keith):** takes never exported are deleted after 7 days, exported ones after 30, both from when the recording was made. Exported = a Save or a Copy to clipboard succeeded (my call on the clipboard; Keith told). Recorded in `.exported.json` in the recording's folder. Exports made before this are recognised by file name in the save folder. Cards carry an "Exported" badge.
- Show in Finder reveals the last exported file when it still exists, else the folder. Delete confirmations are an in-window dialog with a red Delete and focus on Cancel (the native dialog cannot colour a button). A refused rename says to rename from Review's title.
- The Mark can be dragged on the timeline; the preview follows; Esc cancels. Like M, it is not clamped to the trim.

Nothing in this entry has been seen in the real app yet.

---

## 2026-11-17 — Save location built; capture settings remembered

- **Save to folder** (implementer; I reviewed the move code) built as approved: one module (`storage.rs`) answers where files go; a folder on an external drive is recorded to on this Mac and moved at Stop (copy, check every file's length, rename into place, then delete the original); a failed move leaves the recording on this Mac marked "Not yet moved" and retries at launch and when the Recordings list loads; an unavailable folder falls back to `~/Movies/Zeigen` with a warning at Record and at Save. A move never creates the save folder itself (I tightened this in review: with the drive unplugged it must fail, not build the path elsewhere). Choosing a folder Zeigen cannot write to is refused. With no folder chosen, leftover "not yet moved" markers are cleared so a later choice does not move recordings Keith chose to leave.
- **Untested:** a real external drive, unplugging mid-take or before Save, and the app playing video from the chosen folder. Keith tests these on the LaCie.
- **Hotkey, countdown and length cap are remembered across restarts** (Keith). Kept in the capture window's own storage; the remembered hotkey is re-registered at launch and falls back to the default with a message if that fails.

---

## 2026-11-17 — Design pass step 3 (capture window) built

Implementer, reviewed by me from its headless-browser screenshots; not seen in the real app or on real displays.

- The capture window is a compact 380x600 launcher: Recordings and Settings as icons in the header, three source tiles (Webcam only dropped, Keith), one picker line with Identify, camera and microphone rows with On/Off pills, a large Start button showing the hotkey, and one quiet line beneath. Settings (hotkey, countdown, length cap, noise reduction, bubble shape, Refresh devices) are an in-window view behind the gear. The window grows to fit a long message instead of scrolling.
- **Hover to pick on every display.** Keith confirmed the existing window picker highlights windows on BenQ (1): hover runs off the cursor poller, not `mouseMoved`, so the old CLAUDE.md note was out of date (updated). The new display picker uses the same poller and overlay code. Clicking the Display or Window tile starts picking at once; a click picks, Esc or Cancel keeps the previous pick. With one display the tile just selects it.
- **Esc had never worked in the window picker:** it was handled inside overlays that never become the key window. The main window now listens for it while a picker is up. Limit (DEBT): Esc only cancels while Zeigen's main window is the active one.
- The shared segmented-control style lost its outline (track fill, lighter selected segment), which also changes Review's controls.
- Unchanged and noted in DEBT: hotkey, countdown and length cap are remembered only until the app quits.

---

## 2026-11-17 — Design pass step 2 (Recordings library) built

Implementer, reviewed by me from its headless-browser screenshots; not seen in the real app.

- The Recordings window is a grid of compact cards, four across at the default 900x680 and more as it widens, grouped Today / Yesterday / date, with the count, total size and "kept for 30 days" in the header and a search box. Click a card to open; a "…" menu on hover or focus has Rename, Show in Finder and Delete. Rename and Delete refuse while the recording is open in Review.
- Thumbnails are made once per recording and stored in its folder (`thumb-<ms>.jpg`, 480 px wide): the Mark frame if set, otherwise one second in (the midpoint under 2 s). They are the plain screen picture, without the webcam bubble, zoom or background. The list appears at once and thumbnails fill in from a background thread.
- The list no longer probes every recording on each focus: durations are cached in `.probe.json` in each folder.
- Recordings with no name show "Window recording", "Display recording", "Area recording" or "Screen recording".
- Open shortfalls are in DEBT (thumbnail retried on each focus when ffmpeg cannot make one; letterboxed thumbnails for tall recordings; the menu does not flip near the bottom edge).

---

## 2026-11-17 — Fixes from the polish test verified by Keith

All pass on the installed build: names without the doubled app ("Tableau - Book1 (Window)") in the title bar, Review's title and the list; real display names ("Built-in Retina Display (Display)"); no black first frame in new or older exports, nor in the preview at 0:00 (this confirms the recorder half, which I could not run); window corners match between preview and export without zoom; Generate shows no bar over the Scene row or Discard. Keith also accepted the rename rules as described (see the entry below).

---

## 2026-11-17 — Design pass step 1 (Review) built; renaming

- **Review restyle** (implementer, reviewed by me from its headless-browser screenshots; not seen in the real app): the window background is the darkest layer with three panels on it (preview, timeline, right side) and no cards inside them. Timeline rows are borderless and 44px. Settings sit straight on the right panel with sentence-case headings. Export is lighter (segmented choices, 36px Save, copy as an icon button, Record another / Discard as text). Notes and errors sit in the right panel above Export and no longer cover anything; errors wrap so they can be read in full. Keith asked for the mockup's "Recordings" link in the title bar, since the main window is hidden while Review is open.
- **Left out of the mockup:** back-to-start / forward-to-end and a clickable speed (none exist today); Generate stays as the icon in the Zoom row's label.
- **Renaming (Keith):** click Review's title to rename (Return saves, Esc cancels, empty keeps the old name). The name is written to the sidecar at once (`rename_recording`), without marking the recording edited. Exports are named after the recording ("Q3 Sales Walkthrough.mp4", then " 2", " 3"); "/" and ":" become "-" in the file name only; a recording with no name keeps `recording-<stamp>`. Automatic names count, so an unrenamed take exports as "Tableau - Book1 (Window).mp4". "Rename" in the Recordings menu comes with the Recordings step.

---

## 2026-11-17 — Save location setting approved (build after the design pass)

Keith wants to choose where Zeigen saves (Local Documents, or the LaCie external SSD). Approved plan:

- Folder picker in Settings; default stays `~/Movies/Zeigen`. Exports and the library (`.recordings`) both follow it. The Recordings list shows only the current folder's library.
- Folder unavailable at launch, at Record or at Save: warn clearly, naming the folder, and use `~/Movies/Zeigen` for that recording or export. The setting is kept.
- **Record internally, then move** when the chosen folder is on an external drive (Keith: yes). A failed move leaves the recording on the internal drive and says so. Internal folders are written directly.
- Changing the folder offers to move existing recordings (copy, check, then delete the original); never silently. Already-exported mp4s and GIFs stay where they are (Keith).
- The 30-day clean-up runs on the current folder's library only (Keith: yes).
- Keith tests the unplugged cases on the LaCie; they cannot be run from the terminal.

---

## 2026-11-17 — Review polish verified; fixes from Keith's test

Keith passed the three polish items (names, play bar under the picture, row hints). Fixes from his test, built the same day:

- **Names:** the app name is added only when the window title does not already contain it ("Tableau - Book1 (Window)", not "Tableau - Tableau - Book1"). Displays use the name macOS shows ("Built-in Retina Display"), read from `NSScreen.localizedName` in the engine; the picker numbers them only when there is more than one, matching Identify. Review's in-window title shows the name. The list's second line no longer repeats Window/Display/Area when there is a name.
- **Black first frame, root cause:** when the microphone's first sample arrives after the screen's, the recorder dropped the screen frames before it, so the screen file's video started 0.02 to 0.04 s after time zero (12 of the 13 kept recordings). Apple's reader fills such a gap with a black frame at time zero, and the export drew it (first exported frame luma 16 to 29 against about 212 for the second). Fix at both ends: the recorder now writes the latest screen frame at time zero, and the compositor skips the filler in recordings already made (it also measures window corners from the first real frame). Test `late_starting_video_does_not_export_a_black_first_frame` fails without the compositor fix. The recorder half cannot be run from the terminal (no Screen Recording permission) and is unverified until Keith records.
- **Window corners in the preview:** the preview now asks the compositor for the radius it will clip to (`cicompositor --window-corner`, via the `window_corner` command) and draws with that, in place of the fixed 5.5%. On the 17 Nov Tableau recording the measured value is 3.1%. Still open (DEBT): during a zoom the export scales the corner with the zoom and the preview does not.
- **"N zooms suggested" note removed.** The zooms appearing on the row is the feedback. "No zoom-worthy moments detected" stays, since otherwise Generate would appear to do nothing.

---

## 2026-11-16 — Past recordings steps 1 and 2 verified by Keith

All pass on the installed build (a33ac50):

- Webcam regression fixed: the 21:07 recording shows its Full webcam scene in the preview and exports with the bubble and the scene; the 16 Nov 10:08 recording still exports with webcam and scenes.
- Record another without saving keeps the take in the list.
- Open on an open recording brings its Review to the front.
- Discard on a reopened recording asks first; Cancel keeps it.
- Delete from the list works with confirmation, and refuses while the recording is open in Review.
- The preview cursor is clean.

**Accepted by Keith:** the 30 days count from when the recording was made, and Record another keeps the take.

Tagged `v0.1.13-past-recordings` at a33ac50. Step 3 (thumbnails, total space, last exported file) is not built.

---

## 2026-11-16 — Step 2 regression: scenes and the export lost the webcam

Keith's first step 2 recording: lip-sync fine across a pause, but a Full webcam scene did nothing in the preview.

- **Cause (mine):** step 2 writes the webcam as one file, `sources/webcam.mp4`, and removed the numbered pieces (`webcam-00.mp4`). The scene layout and the export find the webcam through `export_inputs_from_source`, which looked only for the numbered pieces and ignored `webcam.mp4`. With no pieces it reported "no webcam": scenes switched off in the preview, and an export would have had no webcam at all. The preview's bubble still showed because Review plays `webcam.mp4` directly. I had assumed the export read `webcam.mp4`; it did not, and nothing I ran exercised that lookup.
- **Fix:** the lookup uses `webcam.mp4` when it exists and the numbered pieces only when it does not. A test covers a new recording, an old one with both, pieces only, and screen only.
- **Older recordings:** unaffected by the bug (they still have their pieces); they now use their joined `webcam.mp4`, which holds the same frames.
- **Keith confirmed the export side:** the export had no webcam at all (no bubble, no scene); zooms were fine. Same cause.
- **Test added at his request** (`new_style_recording_exports_its_webcam_and_scene`): builds a recording folder as it is laid out today, finds its files through the real lookup, exports with a Full webcam scene, and checks the picture: bubble present before the scene, webcam filling the frame inside it. Runs with the normal test suite.
- **Older recordings checked:** in all five kept recordings with a webcam, the joined `webcam.mp4` has exactly as many frames as its pieces (3110, 2083, 1179, 6823, 6868), so reading the joined file changes nothing for them.
- **Checked:** Keith's recording (210755) exported through the test harness shows the Full webcam scene at 0:20 and the bubble at 0:10. The harness passes the webcam file directly, so the lookup itself is proven by the unit test, not by that export. Not checked: the preview in the app.

---

## 2026-11-16 — Past recordings step 1 verified; step 2 built

Keith checked step 1: all five pass. Two asks from the check, both done: a second Open on a recording that is already open brings its Review window to the front (it did nothing visible before), and Discard on a reopened recording asks for confirmation first.

Step 2, as approved:

- **New recordings are made in the library** (`~/Movies/Zeigen/.recordings/`) and stay there. Closing Review and Record another no longer delete anything. Only Discard, the list's Delete button, or the 30-day clean-up remove a recording.
- **30 days** is counted from when the recording was made (the time in its folder name), checked each time Zeigen starts. Not from when it was last opened: every reopen would otherwise extend it.
- **Record another keeps the recording even if it was never saved.** Before, it deleted it. My call as the safer reading of "keep"; Keith to say if he wants the old behaviour.
- **Delete** in the list asks first, and refuses while that recording is open in Review.
- **Less disk per recording:** the webcam is written straight to one file (the per-pause pieces and the joining step are gone now that one recorder runs through pauses), and the preview's processed copy of the screen file is removed when Review closes; it is rebuilt on each open anyway. Together that was about half of each folder.
- `.scratch` is no longer used for recordings; what is in it is still swept after 24 hours.

Not checked by me: anything in the app's windows. Rust tests cover the 30-day rule and the folder scan.

---

## 2026-11-16 — Past recordings: plan approved

Keith approved "Open past recordings in Review" with these calls:

- Recordings are kept **30 days, then deleted automatically**. Discard still deletes at once.
- Entry is an **in-app recordings list**, opened from the main window and the menu bar.
- Three steps, each checked by Keith: (1) the list with Open, on the nine kept recordings; (2) new recordings are kept after Save and close, Delete button, duplicate files dropped; (3) thumbnails, total space, last exported file.

Kept recordings live in `~/Movies/Zeigen/.recordings/` (the nine from `.kept-sources` were moved there).

---

## 2026-11-16 — Drawn cursor made sharp: vector art and a proper shrink

Keith: our drawn cursor looks upscaled and soft next to Cap's (which uses SVG cursor art). Sharp is the default, no toggle.

- **Cause 1, the picture.** The export draws the cursor from the picture macOS gives us, scaled by the capture's backing scale, the cursor size setting (1.7) and the zoom, so up to about 10x its point size. macOS offers the arrow and I-beam in pixel versions up to 10x, but the older cursors (pointing hand, grab hands, copy, resize arrows, zoom) only at 1x and 2x. A 32 pt hand was a 64 px picture stretched to 90 px on a 1x capture at 1.7x zoom and to 200 px or more on Retina. For the arrow we also stored the 5x version when a 10x one was there.
- **Cause 2, the scaling.** The picture was resized with a plain affine transform, which reads only 4 source pixels per output pixel. Shrinking by 3x or more that way gives ragged edges.
- **Fix.** macOS keeps vector art for its standard cursors (PDFs under HIServices). At capture, a cursor whose pixels are exactly one of the 17 standard cursors is drawn from that art at 10x, with the system's own shadow settings; it is used only when the art's canvas and hotspot equal the live cursor's, so it lands where the old picture did. Everything else keeps its largest pixel version (now the largest, not the one nearest 4x). The export shrinks with Lanczos, then places at sub-pixel positions as before.
- **Checked:** all 17 standard cursors match their art side by side; the hand recorded by Chrome is pixel-identical to the standard one, so matching works; an export of recording 221117 with the new pictures shows a visibly crisper hand at 1.7x zoom.
- **Verified by Keith (2026-11-16):** the export is clean on a new Retina recording.
- **Preview follow-up (same day):** Keith found the Review preview cursor jagged, with a broken white outline. Not the `imageSmoothingEnabled = false` line in Review.tsx: that is the redaction mosaic canvas; the cursor is an `<img>`. Cause: the new 10x pictures. A Retina recording previewed on a 1x display shows the 280 px arrow at about 25 px, an 11x shrink, and WebKit's `<img>` shrink does not average that many pixels. Reproduced in a WKWebView at the same sizes: direct shrink is stair-stepped with an uneven outline. Fix: the preview builds half-size copies of each shape (a 2x canvas shrink is an exact average) and shows the smallest one that still covers the cursor's on-screen size, so the browser never shrinks by 2x or more. Checked in the WKWebView test, not in the app.
- **Limits:** recordings made before this keep their old cursor pictures (they still get the better shrink). An app's own custom cursor has no art and stays as sharp as the app's picture. Not checked: a new Retina recording, and the Review preview with the larger pictures.

---

## 2026-11-16 — Dark window recordings got a huge corner radius over a background

Keith's main use (SnowDash, Tableau in window mode with a background) exported with the window's corners rounded so heavily that the tab bar and toolbar ends were cut off.

- **Cause:** the export measures how far the black gap outside a window's rounded corner reaches, by walking inward from each corner while the picture is "near black". Near black was luma under 60, chosen to take in the soft edge of the corner. A dark window is under 60 everywhere along its edges (20-45 in these recordings), so the walk never stopped until its limit, a quarter of the window's shorter side. Five of the six kept window recordings measured 247 px on a 990 px tall window (clip 265 px); the one light window measured 9 px.
- **Fix:** the gap is pure black (luma 0-6), so the walk now counts only pure black (under 12) plus at most 3 px of soft edge, and ignores any run of 64 px or more as black content, not a corner. The five dark recordings now measure 12, 13, 12, 28 (a 3024 px capture) and 36; the light one still 9, so light windows are unchanged.
- **Known leftovers:** a window that is pure black at all four corners falls back to the fixed 5.5% radius. Recording 223348 measures 36 because of a 33 px black strip down its right edge (not looked into). The preview still rounds windows by a fixed 5.5%, which is heavier than the export's measured corner (about 3%); that mismatch is older than this fix and is why the preview never showed the bug.
- **Checked:** recording 221117 exported over a wallpaper before and after, by eye.
- **Verified by Keith (2026-11-16):** a window recording of a dark app with a background, exported from the app: corners match the window and the toolbar is not cut off.

---

## 2026-11-16 — Scene preview checks verified by Keith

The three preview checks left over from the step 5 changes (bf9d3ad) all pass:

1. Split-screen webcam card matches the screen picture's height in the preview.
2. Size during zoom at 120%: the bubble grows during a zoom in the preview.
3. A recording with no scenes looks the same as before in the preview.

With the export side checked earlier from rendered frames, step 5 is verified in both preview and export.

---

## 2026-11-16 — Webcam rewrite and stop fixes verified by Keith

All five checks pass on the installed build (2f95819):

1. iPhone zoom kept when recording starts and in the recorded webcam.
2. Lip-sync at the start.
3. Pause and resume, twice in one recording: in sync after each resume, nothing odd at the cut.
4. MacBook camera: fine, no jump in the bubble at the start.
5. macOS menu-bar stop: ends the recording and opens Review with a playable file.

Tagged at the merge commits, as Keith asked: `v0.1.11-timeline-scenes` (6531312) and `v0.1.12-webcam-native` (e7974d2). Both tags sit before later fixes on main: the split-screen card height and 50-120% slider (bf9d3ad) and the pause sync fix (2f95819).

---

## 2026-11-16 — Webcam stays in step across pauses

Keith's check of the new webcam recorder: zoom kept and lip-sync at the start pass; after a pause and resume the lips ran ahead of the voice. He asked for it fixed now.

- **Cause, from his recording (17:03):** each resume started a new webcam file, and that file's first frame arrived about 0.4 s after the screen resumed (the helper has to start and the camera has to deliver). The pieces were joined end to end, so everything after the pause sat about 0.4 s early. screen.mp4 was 28.80 s, the two webcam pieces 16.60 + 11.83 = 28.43 s.
- **Fix:** one webcam recorder runs for the whole recording. On pause it stops writing; on resume the engine reports the total time its pauses have cut (`resumed.paused_total_s`) and the recorder cuts the same amount from its own timeline. A frame captured at one moment lands at the same place in both files after any number of pauses. The camera is no longer reopened at resume, so an iPhone stream is not touched either.
- **At the seam:** a frame or so either side of the cut can be a repeat (the pause command reaches the two processes a few milliseconds apart). Not visible as sync error.
- **Checked:** helper alone, 3 s pause: file exactly 3 s shorter, 3 repeated frames, steady 30 fps. Not checked by me: lip-sync after a pause in a real recording.

---

## 2026-11-16 — Webcam recorded by our own Swift helper; stop fixes

Keith approved all three after the diagnosis below.

- **Stop always finishes the file**, even when macOS already stopped the stream. **A macOS-side stop is treated as Stop**: the engine clamps the recording there and emits `stream_stopped`, the app runs its normal Stop, Review opens.
- **Join test passed first, as Keith required**: with Zeigen's iPhone preview live, a plain `AVCaptureSession` capture with the 720p preset joined twice with no StopStream/StartStream in ContinuityCaptureAgent's log, and its frames carried the zoom and the background blur.
- **`webcam-recorder`** (`src-tauri/webcam-recorder/main.swift`) replaces ffmpeg for the webcam and for the countdown warm-up. It sets a session preset only. Two things restart the phone and must not come back: choosing `activeFormat`/frame durations, and setting `videoSettings` on the video output (asking for a pixel format made the session pick the 1080p mode; caught in my iPhone test of the implementer's build, 1080p and a restart with it, 720p and none without).
- It writes a fixed 30 fps grid (gaps filled by repeating a frame), because the export matches webcam to screen by frame count.
- **Webcam lead is measured per recording** instead of the fixed 105 ms tuned for ffmpeg: the helper reports its first frame's capture time, the engine reports `screen.mp4`'s time zero (writer start, where the audio starts too), and the difference goes to the preview and into the sidecar (`webcam_lead_ms`) for the export. It can be negative. Only the first segment is measured; after a pause the old behaviour stands.
- Not verified at the time of merge: a recording through the app, the measured lead and lip-sync, prewarm, pause/resume. Keith checks on the installed build.

## 2026-11-16 — iPhone camera: why the zoom is lost on record, and why one recording was unplayable (diagnosis only)

Two reports from Keith with the iPhone as the camera. Nothing is fixed yet; both fixes are proposed to him.

**Zoom lost on record.** Not per-app Video Effects. The phone stream restarts whenever a process asks for a different camera mode, and the restart drops the menu-bar zoom. The preview uses the 1280x720 mode that tops out at 30 fps; ffmpeg's avfoundation input always picks the 1280x720 mode that goes to 60 fps and offers no way to choose. Reproduced with `spikes/webcam-identity/camframe.swift`: a second capture in the same mode joins without a restart and both stay zoomed; ffmpeg joining turns both wide; ContinuityCaptureAgent logs the StopStream/StartStream from FR:30 to FR:60 each time. Background blur did carry into the ffmpeg recording, so the settings themselves reach it. The prewarm ffmpeg triggers the same restart.

**Raw sources.** They are kept while Review is open and deleted when it closes (after a save), on Discard and on Record another. If the app quits with Review open (an install does this), the folder stays in `~/Movies/Zeigen/.scratch` until the launch sweep deletes anything older than 24 hours (`sweep_stale_scratch`). Keith asked to keep the nine leftover folders from 2026-11-15 and 2026-11-16 for the future "Open past recordings" work, so they were moved to `~/Movies/Zeigen/.kept-sources`, which nothing sweeps.

**Unplayable first recording (12:52).** Control Center logged "User clicked module header button to stop all shared streams" three seconds into the recording, and macOS stopped Zeigen's screen stream. The engine creates its `SCStream` with no delegate, so it never noticed; at Stop, `stopCapture` threw -3808 ("already stopped") and `stop()` returned before finalizing the writer, leaving `screen.mp4` without its index. Not a camera handoff problem.

## 2026-11-16 — Timeline rework + Scene track: plan approved, Keith's decisions

`docs/TIMELINE-PLAN.md` approved as written, steps 0 to 5 in that order. Keith's answers to its seven decisions:

1. Hover while playing: the hover line shows, playback continues, a click jumps.
2. Full webcam softness: accept the 720p webcam for now; he judges on a real full-webcam scene.
3. Split screen: 62/38 as a starting point, judged by eye.
4. "No bubble" keeps the Frame padding; "Full screen recording" fills the picture.
5. Transitions: about 0.5s, animated, no hard-cut option.
6. Bubble size during zoom: slider starts at 100% (no shrink); he picks a default after seeing it.
7. The thumbnail popup is removed.

Progress: steps 0 to 2 (own files, labelled rows, hover preview with a parked playhead) verified by Keith on the installed build 2026-11-16: park and sweep, Space from the playhead, block drag and resize, trim, I/O, arrows, Set to playhead, and the look all pass.

Step 5 as built (2026-11-16): `scene.rs` is the one definition of the layout (scenes in, a sampled path of screen and webcam rectangles out, same spring and grid as the camera path, bubble shrink included); `scene_path_for` in `edit.rs` builds it for both the export (`scene.json`, `SCENE_PATH`) and the preview (`scene_path` command); cicompositor's `composeScene` and the preview's scene loop only look it up. With no scenes and no shrink there is no path and both renderers run their old code. Split screen uses 62% of the width for the screen, a 2% gap, and a tall webcam card. A scene releases 0.7s before its end, like a zoom, so the layout is back to default by the end of its block; scenes within 0.7s of each other go straight from one to the next. The layout chooser for a selected scene sits in the timeline header rather than the side panel (my call, flagged to Keith).

Steps 3 and 4 (timeline zoom with slider, pinch, pan, follow and Fit; hover ghost to add; Generate and trash on the Zoom row) verified by Keith 2026-11-16, all pass. His calls: remove the Zoom panel's duplicate Re-suggest and Clear all buttons (done), and the scene layout chooser in the timeline header is fine.

Step 5 (Scene row, layouts, bubble size during zoom, scene export) checked by Keith on the installed build 2026-11-16. Passed: adding with the dashed "+", Full webcam in and out, Split screen, No bubble, Full screen, drag/resize/delete, a scene over a zoom (Zoom row dims, screen returns already zoomed), Size during zoom, preview matches export, lip-sync in a Full webcam export. His calls:

- The roughly half-second animated transition is approved.
- Keep both No bubble and Full screen as separate layouts.
- Size during zoom: default stays 100%. Slider widened from 50-100% to 50-120% so the bubble can also grow during a zoom (done; it grows about the same corner it shrinks toward).
- Split screen: the webcam card is the same height as the screen picture and lined up with it, instead of running nearly top to bottom (done in `scene.rs`, so preview and export both follow).
- Full webcam sharpness is fine for the MacBook camera. Keep 720p.
- Not yet answered: whether a recording with no scenes at 100% looks the same as before (item 9 came back unfilled).

Also settled by the plan: no Add track control (fixed rows: Video, Zoom, Scene with a webcam, Blur with redactions); auto-zoom detection still runs when Review opens, with a Generate button on the Zoom row.

## 2026-11-16 — Overlays are kept out of recordings by the engine, not by hiding the windows

Keith approved. Follows the USB-display entry below.

- No Zeigen window is marked hidden from capture any more; the `make_capture_invisible` command is deleted.
- The recording engine excludes Zeigen's own app from display and area recordings (`RecordingSession.swift`, `ownApps`: the engine's parent process, or the app's bundle id). Window recordings already capture only the picked app.
- Keith's calls: Review and the capture window are not exempted (he does not record Zeigen with Zeigen), and overlays appearing in another app's screen share is fine.
- Verified by Keith 2026-11-16 on the installed build, InstantView-driven BenQ (1): identify number, countdown, timer chip, floating bubble, window picker and area marquee all show on that display; a display recording contains only the screen and the composited bubble; an area recording shows the dashed border on the monitor and not in the recording.

## 2026-11-16 — USB-driven displays: the real cause is "hidden from capture", not window placement

Replaces the conclusion of the 2026-04-26 entry "DisplayLink-driven displays don't get overlay UI".

Keith's BenQ (1) is driven by Silicon Motion InstantView (v3.24), a USB display driver of the same kind as DisplayLink. Zeigen's identify overlay showed nothing there; Cap's showed.

Evidence:
- macOS lists the display as an ordinary NSScreen, and `NSWindow.setFrame` to its frame (-1920, 0, 1920, 1080) is accepted exactly.
- `spikes/overlay-usb-display/overlaytest.swift` puts two boxes on every display: A is an ordinary window, B is identical but with `sharingType = .none`. Keith saw A and B on the built-in and the directly connected BenQ, and only A on the InstantView BenQ.

Cause: these drivers capture a virtual screen and send it over USB, so a window excluded from screen capture never reaches the monitor. Every Zeigen overlay is marked that way (`make_capture_invisible`, added 2026-04-25, one day before the old entry blamed placement).

Fix so far: the two identify overlays (display and window) are no longer marked. They are never up during a recording, so nothing is lost. The remaining overlays are in `docs/DEBT.md` with a proposed fix awaiting Keith.

## 2026-11-15 — Clip 4 (mixed, recorded with rules 1 to 3): reading line lowered; quick zooms on single clicks left open

Keith recorded a fourth clip with rules 1 to 3 installed and marked it. Fixtures as `clip4-mixed` in `src-tauri/tests/fixtures/zoom-rules/`.

- The two zooms it produced (two drags) were right.
- Rule 1 had removed a zoom he wanted: reading along a row at 35.5 to 41.9s, cursor moving 40% of the time. The "moving" line was 50%, set from clip 3 alone. Lowered to 30% (`c63f184`); unwanted pauses measure 8 to 18%. That zoom is back and nothing else changed on any clip or older recording.
- He wanted quick zooms on three single clicks that never zoomed, before or after the rules: a toolbar item at 49.0s, the model toggle at 56.7s, and "going back to analyze" at 68.3s. He did not want one on the two clicks at 5.6s and 6.2s.

**Score now:** right kept 4/4, unwanted gone 2/2, over-long fixed 2/2, wanted-but-missing found 1/4, new unjudged 0.

**Why the three clicks are missing, and why it is not fixed yet.** Each sits in a pause shorter than the 2-second minimum zoom (1.5 to 1.9s). A trial that let clicked pauses zoom from 1.2s found all three, but also added five zooms: clip 1 at 11.5s and 14.5s (inside the stretch Keith said needed none), clip 4 at 5.1s (which he said needed none), and clip 4 at 59.0s and 67.9s (59.0s unjudged; 67.9s is the one he wanted). Nothing in the cursor log separates the wanted clicks from the unwanted ones: stillness before and after the click and the cursor shape all overlap. The only difference is position: the three wanted clicks are in the top fifth of the window (toolbar and navigation), the unwanted ones lower down. That is three examples in one app, so no rule was built on it. Trial discarded; decision is Keith's.

## 2026-11-15 — Auto-zoom rules 1 to 3 approved by Keith and built; marked clips now score 6 of 6

Keith approved three rules after seeing the baseline. Each is one commit with its before/after score on his marked clips (`cargo test --lib marked_clips -- --nocapture`):

| | right kept | unwanted gone | over-long fixed | new unjudged |
|---|---|---|---|---|
| Baseline | 2/2 | 0/2 | 0/2 | 0 |
| Rule 1: a resting cursor with no click never starts or extends a zoom (`059f068`, follow-up `40a9dc4`) | 2/2 | 1/2 | 1/2 | 0 |
| Rule 2: the stop click never causes a zoom (`228c76f`) | 2/2 | 2/2 | 1/2 | 0 |
| Rule 3: scrolling releases a zoom (`7c27e90`) | 2/2 | 2/2 | 2/2 | 0 |

How each rule is defined:
- **Rule 1.** A pause with no click counts only while the cursor is travelling: moving in at least half of the tenth-of-a-second slices between its first and last movement, and for at least 0.8s in total. On the marked clips the unwanted pauses moved 9% of the time and the reading pause 65 to 89%. The follow-up (the 0.8s minimum) closed a gap found while building rule 2: a cursor that glides in and then sits passed on its glide alone.
- **Rule 2.** A click in the last second of the recording is the stop click and no longer backs up a pause. The wait at the stop button is then a plain no-click pause, which rule 1 rejects.
- **Rule 3.** A zoom ends at the first scroll inside it and is never held open by one. This reverses the earlier "scrolling means reading, hold the zoom". A scroll over a no-click pause still cancels it.

**Two scoring ranges were my reading, since confirmed by Keith (2026-11-15):**
- Clip 1's over-long zoom now ends at 29.5s, as he closed the note. Keith: fine. (I had first written 30 to 32s and widened it to 29.)
- Clip 3's first zoom now ends at 8.7s, as the scroll starts. Keith: "(b) is fine. Zooming out when the scroll starts works." The ideal he named, zooming out when the new page loads after the click, is on `docs/BACKLOG.md` with a second idea (zoom out after a click that closes something).

**Effect on the older pinned recordings, which Keith never marked** (so these are changes, not verdicts): the zoom-polish reference recording goes from 11 zooms to 8 (three of its four no-click pauses gone, including the opening one at 0.0s and the last one at the stop button; the fourth starts later); recording 2 from 18 to 15 with two ending earlier; recording 3 from 12 to 10 (one new short zoom at 11.7s, three gone).

**Not verified:** Keith has not yet watched these in the app. The score says the six marked zooms come out as he asked; it cannot say the result feels right, and it rests on six zooms.

## 2026-11-15 — Click times in the cursor log were up to half a second late; fixed in the engine

Found while marking the reference clips: every click in every cursor log sat on a half-second grid. Cause, measured with `spikes/click-timing/clicktiming` (run by Keith, polling 1000 times a second): macOS refreshes the permission-free event counters the engine reads only every 0.5s, and its "seconds since last event" reading is no better. The live "is the button down" reading (`CGEventSource.buttonState`) is prompt: it saw presses and releases 20 to 440 ms before the counter moved.

Fix (`CursorTracker.swift`): presses and releases are logged on the tick the live reading changes (about 8 ms); the counters remain as a backstop for a press too short for any tick to see. No new permission.

Verified in the installed build on a real recording (18.8s, 18 clicks): click times are spread across the half-second, every press has its release 76 to 217 ms later, nothing logged twice. Not exercised in that recording: a long hold, a drag, a right-click, and the backstop path (a press shorter than 8 ms).

Left as is: scroll times stay on the half-second grid (no live reading exists without a permission; the detector only needs to know scrolling is happening). The three marked reference clips and the older pinned logs keep their late click times; the three approved rules do not depend on fine click timing.

## 2026-11-15 — Auto-zoom rules: three reference clips marked by Keith; baseline score pinned

Keith recorded and marked three window recordings in the installed build (v0.1.9). Logs, what the app showed him, and his calls are in `src-tauri/tests/fixtures/zoom-rules/`; videos in `harness/reference/zoom-rules/` (not in git). Six auto zooms in total:

| Clip | Zoom | Reason shown | Keith's call |
|---|---|---|---|
| 1 click-through (39.6s) | 2.8 to 9.9s | pause + 7 clicks | right |
| 1 | 21.5 to 38.3s | drag | right moment, held too long (nothing was happening after he closed the note at about 30s) |
| 2 talking (49.9s) | 43.6 to 48.0s | pause, no click | should not have zoomed (moved the mouse while talking, no clicks) |
| 3 scroll and read (39.3s) | 0.8 to 14.6s | pause + 2 clicks | right to zoom on the click, held too long (wanted it back out soon after the click; it held through the first scroll) |
| 3 | 15.8 to 21.7s | pause, no click | right ("zoomed out some which was nice"; he was moving the mouse along a record as he read it) |
| 3 | 35.4 to 39.3s | pause + 1 click | should not have zoomed (the click was the stop-recording button) |

Nothing missing in any clip. In clip 1, seven clicks and one drag between 10s and 21s got no zoom and needed none. In clip 3 the second scroll got no zoom and none was missed.

**Baseline** (`cargo test --lib marked_clips -- --nocapture`, pinned in `zoom.rs` `marked_clips_score`): right zooms kept 2 of 2, unwanted zooms gone 0 of 2, over-long zooms fixed 0 of 2, new unjudged zooms 0. A second test proves the frozen detector reproduces exactly the zooms Keith was looking at.

**Why each wrong one happened** (read from the detector's own candidates, not guessed):
- Clip 1 over-long: the real activity ended at 29.5s. A separate "pause, no click" (cursor resting 31.8 to 38.2s, 73px of movement in 5.6s) sat within 300px and 3s of it, so the detector bridged it into the drag zoom.
- Clip 2: a "pause, no click" where the cursor arrived, sat perfectly still for 3.2s, and left. The only "activity" was the arrival and departure.
- Clip 3 over-long: the click zoom alone would have ended at 8.7s (cursor kept wandering in place until 8.0s after clicks at 1.7s and 2.2s); the scroll starting at 9.2s then held it to 14.6s under the "scrolling means reading, hold the zoom" rule.
- Clip 3 stop click: the cursor travelled to the stop button and waited there 4s; the stop click itself, in the last tenth of a second, turned that wait into "pause + 1 click".
- The one no-click pause Keith liked (clip 3, 15.8 to 21.7s) differs measurably from the two he did not: the cursor was moving for 2.4 of its 4.7s along a 477px line. The unwanted ones were at rest.

**Limits:** six zooms on three clips of 40 to 50 seconds (the plan asked for 60 to 90). Enough to rank the first rules, thin for tuning thresholds. Keith's wanted end time for clip 3's first zoom is my reading of "earlier" (3 to 9s), flagged as such in the marks file.

**Open before the first rule:** click and scroll times in every cursor log sit on a half-second grid (`docs/DEBT.md`); probe in `spikes/click-timing/`.

## 2026-11-15 — Window-capture popups MERGED (v0.1.9-window-popups): drag accepted as a known limit; new capture measured CHEAPER than the old

**Keith's decisions:**
- **Stop the hybrid capture work** (new capture while still, old single-window capture while the window moves). "I rarely drag windows while recording, so it's not worth switching capture kinds mid-recording." The unfinished changes were discarded; the idea is on `docs/BACKLOG.md` ("Clean window drag while recording").
- **Merge with dragging as a known limit.** The wobble (up to 13px) and the rough display crossing are in `docs/DEBT.md`.
- **Merge condition:** "If the new capture costs about the same as the old, merge window-capture-popups and tag main v0.1.9-window-popups."

**In the installed build, confirmed by Keith's recordings:** a Tableau dialog (calculation editor) is captured for its whole life, including while moved and resized; a dialog pushed past the window's edge is cut off at the edge (as planned).

**Load while recording, measured** (`spikes/capture-load/captureload`, an animated 1200x832 test window on a 1x display, 8s per line, two rounds; CPU as a share of one core):

| | this process | WindowServer | frames |
|---|---|---|---|
| no capture | 0.0% | 31.9% | - |
| OLD capture (single window) | 1.1% / 1.0% | 44.8% / 44.5% | 29.2 fps |
| NEW capture (app on its display, cropped) | 0.6% / 0.6% | 29.6% / 29.4% | 29.0 / 29.1 fps |
| NEW capture + window position check 30/s | 1.5% | 29.2% | 29.1 fps |

So the old single-window capture added about 13 points of WindowServer load; the new capture adds none measurable, at the same frame rate. The two polling loops, measured separately three times: cursor shape check (20/s, on main since the cursor work) 3.2 to 4.2% of a core; window position check (30/s) 0.7 to 0.9%. Conclusion: the choppy Tableau dialog Keith saw live while recording is not caused by the new capture. Caveat: one synthetic workload on a 1x display, not Tableau and not a Retina display.

**Other apps stay out:** observed directly for a Terminal window and a Terminal menu (a menu-layer window of another process) lying over the recorded Chrome window: neither is in the video. A macOS notification banner or a Teams toast was NOT observed directly; they are other processes' windows and are excluded by the same rule. Exceptions that follow from the design: recording Teams itself includes Teams' own pop-ups; a second overlapping window of the recorded app shows.

Process note: the load test was refused Screen Recording three times before it ran. The cause was never established (the run that worked came from the terminal that had been running `appcapture`). Do not treat my explanations in between as findings.

## 2026-11-15 — Window-capture popups: test round 2 = menus PASS; building on the branch, drag to be judged in the installed app

Second round of `spikes/window-app-capture/appcapture` (30 Hz follow, display switch), two runs by Keith on Chrome:

- **Menus PASS (log and video agree).** The right-click context menu and the menu-bar menus are separate windows on layer 101 owned by Google Chrome, and all of them are in the video for as long as they were open. With round 1's print dialog, every kind of app-owned popup tried is captured.
- **Other apps' windows over the recorded window are correctly left out.** A Terminal window and a Terminal menu overlapped the Chrome window during the run and do not appear, same as today's capture.
- **Drag within one display: 43 moves, 0 errors at 30 Hz**, but that run's video was overwritten by the next run, so the picture during the drag was not inspected. In the run whose video was inspected (616 frames, full length, no empty band anywhere) the window did not move.
- **Drag across displays: still untested** (0 display switches in both runs).

Decision (mine, within the standing condition): the approach's core risk, whether popups are captured, is retired, so the engine change is being built on `window-capture-popups`. It is NOT merged until Keith has dragged a window during a real recording in the installed build, within a display and across displays, and the result is clean. If dragging cannot be made clean, that goes back to Keith before any merge.

## 2026-11-15 — Window-capture popups: throwaway test result = popups PASS, window drag FAILS as first written (not shipped; one more test round)

Test: `spikes/window-app-capture/appcapture` (display filter narrowed to one app, cropped to the window, crop re-aimed when the window moves), run by Keith on Chrome, 1920x991 window on a 1x display, with a second display below it.

- **PASS: a separate window owned by the app is captured.** Chrome's print dialog is its own window (1309x864, layer 0, owner Google Chrome) and is in the video for its whole life. A Chrome status bubble (198x22) likewise.
- **Proves nothing: the page's dropdowns.** On that page they are part of the web page, not windows.
- **NOT TESTED: menus.** No menu-layer window appears in the test's log, so no right-click or native menu was opened. Whether macOS menus belong to the app's process (and so are included) is still unknown.
- **FAIL as written: dragging the window.** With a 10 Hz poll the crop lagged: 11, 51 then 67 px of empty black band at the top over three consecutive frames. Then the window was dragged toward the display below and the video simply ENDED (17.2s of a 20s run, no error reported): the filter is tied to one display, and the crop left it. Today's single-window capture follows a dragged window perfectly, including across displays, so this would be a regression.
- Corners: same black gaps at the window's rounded corners as today's capture, so the existing export handling applies.
- Two earlier runs crashed on an uncaught error before recording (most likely Screen Recording permission not yet active in that terminal; not confirmed).

Per the standing condition ("if it fails, stop and bring me what you found") nothing is built on `window-capture-popups`. The test now follows at 30 Hz and switches the filter to the new display when the window crosses over; that is unproven until Keith reruns it.

## 2026-11-15 — zoom-polish: owner test pass in the installed build, ALL GOOD; merged to main

Keith's test pass on the signed install of branch `zoom-polish`, all fine:
- Re-aim works in a real save (the one item not yet judged when the previous entries were written).
- Cursor tile is good.
- Blur in a real save looks right.
- Drawn cursor in WINDOW and AREA recordings, after PAUSE/RESUME, with TRIM and a REDACTION box, and in a GIF export. "GIF is a bit choppy, but that's GIF frame rate, same as before."

That closes the capture-side unknowns recorded earlier (the system cursor really is left out of the video in display, window and area modes, and the cursor log stays aligned across a pause).

Merged to main. What the merge contains: one Rust camera path played by export and preview (spring glide, zooms within 2.5s joined by a pan, one-glide re-aim), auto-zoom depth 1.5x/1.7x, a reason on every auto zoom, cursor captured out of the video and drawn smoothed at export and preview (defaults Smooth, size 1.7; Cursor tile), motion blur 0.25 at export.

NOT in the merge, by decision:
- **Window-capture popups** (problem 3 of `docs/ZOOM-POLISH-PLAN.md`): its own branch, still gated on the throwaway `appcapture` test passing.
- **Auto-zoom rule changes** (pause-with-no-click, no zoom in the first second): wait for Keith's three marked-up reference clips.
- **Wider zoom-segment handles:** moved onto the backlog item "Zoom gets its own timeline row".
- `docs/DEBT.md` items stay as written.

## 2026-11-15 — Motion blur default 0.25; cursor defaults Smooth at size 1.7

Keith judged three renders of his own cursorless test recording (`harness/reference/blur-0.mp4`, `blur-0.25.mp4`, `blur-0.5.mp4`):

- **Motion blur = 0.25, on by default.** "0 looks jagged and 0.5 makes the camera feel like it's rushing; 0.25 smooths it without being noticeable." (0.5 is roughly Cap's amount, so Zeigen deliberately blurs less than Cap.) The value is the fraction of the frame interval the shutter is open; it is one constant in `edit.rs` (`MOTION_BLUR`), passed whenever there is a camera path. Export-only, per `docs/DEBT.md`. Supersedes the 2026-07-15 "blur is out of the value case" finding: that test was a radial blur on the hard 0.6s ramp; this is a blur along the camera's real motion on the spring glide, with a drawn cursor that stays sharp.
- **Cursor defaults for new recordings: Smooth, size 1.7.** The style is stored in the sidecar only when it differs from the default, so a recording saved earlier at the old default size (1.0) with no stored style now reads as 1.7. Only tonight's test recordings are affected.
- Blur cost, measured on that 70s clip: export took 10 to 13s at all three strengths; no measurable increase.

Re-aim (previous entry) is built but NOT yet judged by Keith in the app.

## 2026-11-15 — Camera RE-AIM while zoomed: reopened and approved as a one-glide rule (NOT continuous follow)

Supersedes, for this one case, "continuous cursor-follow stays CLOSED" (2026-11-15 kickoff) and the 2026-07-15 "do not revisit follow-the-cursor" entry. Those still stand for CONTINUOUS follow.

Keith, after testing the installed build: "The camera doesn't follow the mouse after zooming. Several times the cursor left the zoomed view and stayed out." Decision: **when the cursor leaves a box inside the zoomed view, glide the camera once to bring it back, the way Cap does.** It lives in the camera path module (`src-tauri/src/camera.rs`) so preview and export stay identical.

As built (my tuning, Keith judges by eye):
- The box is the middle 70% of the zoomed view. Inside it the cursor moves nothing.
- On leaving it, the camera aims at the time-average of where the cursor goes next (for as long as those positions fit in one box), so one glide lands where the cursor comes to rest, not on the point where it crossed the edge.
- The glide starts 0.2s before the crossing (the recording is finished, so the future is known).
- A cursor that leaves the recorded frame is not chased. Pinned against a frame edge, the camera does not move.
- Active from a zoom's start until it releases, including the gap before a joined next zoom.
- Uses the raw cursor log, so it also works on old recordings with a baked-in cursor.

Measured on Keith's first cursorless test recording (`harness/reference/cursorless-src/`, 70s, 7 zooms): 9 re-aims; time the in-frame cursor is outside the zoomed view drops from 7.6s to 0.0s. On the earlier reference (`zeigen-src`, 104s, 11 zooms): 13 re-aims; 5.1s to 0.1s.

Also from that test: the drawn cursor "works and looks good." Cursor controls move from the bottom of the Zoom panel to their own Cursor tile in the tool rail ("I couldn't find them at the bottom of Zoom, and they aren't zoom settings").

## 2026-11-15 — Cursor smoothing APPROVED and moved ahead of motion blur; cursor-shape test PASSED

Keith, after the camera checkpoint: "What looks crazy is the cursor, not the camera." Cursor smoothing moved up from the backlog to the next priority. Plan: `docs/CURSOR-SMOOTHING-PLAN.md`. His calls:

1. **Cursor smoothing comes BEFORE motion blur.** A drawn cursor is composited after the blur and stays sharp, so blur is judged on strength only.
2. **Every save renders, including recordings with no edits** (~13s per ~100s is fine). New recordings have no cursor in the raw video, so the untouched-copy fast path is gone for them.
3. **Size slider in; custom cursor icon stays on the backlog.**
4. **Every export path must draw the cursor, confirmed one by one**, so none can silently produce a cursorless video.

Also confirmed by Keith in the installed app: the preview glides like the export and the reason labels are readable. "The zoom lane doesn't feel like a real track yet" -> backlog item "Zoom gets its own timeline row", not planned.

**Cursor-shape throwaway test: PASSED** (`spikes/cursor-shape/`). A plain helper process with no app bundle and no window read `NSCursor.currentSystem` with no permission prompt: 143 polls over 8s, none empty, three distinct shapes captured as the owner moved the mouse (arrow, pointing hand, one more), each with a hotspot and multiple pixel sizes, ~2ms per poll. So the engine can log real shapes; the all-arrows fallback is not needed. Not yet proven inside the engine's own process/threading; that is part of the capture step.

**Export paths that actually exist** (checked in code 2026-11-15): Save MP4 and Save GIF (`save_recording`) and Copy to clipboard (`clipboard.rs`). All three go through `edit::run_edit_pipeline`. There is NO LinkedIn or R2 code in the tree (LinkedIn was removed 2026-07, hosted sharing was dropped in Phase 6), although CLAUDE.md's Scope line still lists them.

## 2026-11-15 — Camera-path checkpoint APPROVED; long pans stay (join by time only)

Keith watched `harness/reference/zeigen-new.mp4` (new camera path + 1.5x/1.7x depth, no blur) side by side with the old export: "the new motion looks better than the old." Approved to continue to the preview.

**Long pans are fine.** Two joined zooms in that clip pan ~42% of the frame width at 1.7x (5.9s, 100.8s; peak ~105 px/frame at 1280 wide vs ~57 for Cap's longest pan). Offered the alternative of joining only when targets are also close on screen; Keith chose to keep joining by TIME ONLY (any two zooms within ~2.5s pan into each other). Do not add a distance rule without a new complaint.

## 2026-11-15 — Zoom polish plan APPROVED (docs/ZOOM-POLISH-PLAN.md) with five owner decisions

Keith approved the plan. His calls:

1. **Default auto-zoom depth drops to 1.5x (interior) and 1.7x (edge-clamped)**, from 1.7x / 2.0x. Manual slider still goes to 2.5x.
2. **Motion blur is export-only.** The preview shows the exact camera path but not the smear. Accepted gap, recorded in `docs/DEBT.md`.
3. **Zooms within about 2.5s of each other are joined by a pan** instead of zooming out and back in.
4. **Window capture switches to "everything the app draws, cropped to the window" with no on/off switch — CONDITIONAL on the throwaway capture test passing.** If the test fails: stop and report, do not ship.
5. **Pause-with-no-click zooms: DEFERRED.** Decide only after Keith has seen reasons on his own clips.

Process additions from Keith:
- Check whether the preview can play a glide smoothly (video clock granularity) BEFORE building the preview side; report early.
- **Checkpoint after the export plays the new camera path:** stop, hand over a rendered export of the `harness/reference/zeigen.mp4` recording plus tracker numbers against the Cap table. Keith judges feel before the preview work starts.
- In the blur strength comparison, call out how the baked-in cursor looks when it smears.

## 2026-11-15 — Zoom polish kickoff: reference is Cap; motion blur reopened; cursor-follow stays closed; pan-between-zooms in scope; no typing signal

Owner decisions (Keith) at the start of the zoom-polish / window-capture assignment (`docs/ZOOM-POLISH-AND-CAPTURE-BRIEF.md`, plan in `docs/ZOOM-POLISH-PLAN.md`):

1. **Reference is Cap, not Screen Studio.** No Screen Studio license, so there is no clip to measure. Cap (github.com/CapSoftware/Cap) is the reference we can both measure and read. It is AGPLv3: study the approach, never copy code. Reference clips live in `harness/reference/` (gitignored): `cap.mp4` and `zeigen.mp4`, same kind of session, not identical actions.
2. **Motion blur is REOPENED.** Supersedes the "out of the value case" conclusion of 2026-07-15 / 2026-07-16. That blind test was a radial blur on the hard 0.6s ramp, so it does not settle whether blur helps on a gentler camera move.
3. **Continuous cursor-follow stays CLOSED** (2026-07-15 stands). But **panning between nearby consecutive zooms, instead of zooming fully out and back in, is in scope.** If Cap's approach makes a strong case for continuous follow, it gets argued in the plan and Keith decides.
4. **No typing signal for auto-zoom.** Not worth a keystroke-recording permission. Telemetry stays cursor position, clicks and scrolls.
5. **Cap-inspired backlog ideas** (export progress, cursor smoothing and style, scene changes on the timeline) are in `docs/BACKLOG.md` and are not planned now. The zoom plan must say whether cursor smoothing should share code with the camera path.

## 2026-08-01 — Curated wallpaper picker in the Background section (tabs + Rust-side thumbnails).

The Background Style grid was one flat set (None + solid + six gradients + an image slot); it can't absorb a folder of wallpapers in a 320px panel. Added a two-tab Style control — Gradients | Wallpapers — so the grid stays a fixed height regardless of wallpaper count (the Wallpapers grid scrolls inside a capped-height box). Each tab has its own None so the background clears from either view. Solid color stays on the Gradients tab (Wallpapers is purely image-based). Files live in `~/Pictures/Wallpapers`, auto-created on first run.

Decisions:
1. THUMBNAILS ARE GENERATED RUST-SIDE, not decoded in the webview. Two independent reasons, either decisive: (a) the asset-protocol scope (`tauri.conf.json`) only allows a few dirs — `~/Pictures` is deliberately not one, and adding it wholesale is a scope we don't want; (b) even in scope, that decodes a full 6K HEIC per swatch in the DOM. `sips` (macOS built-in, no new dependency) decodes HEIC/HEIF/JPEG/PNG/TIFF and writes a 640px PNG into the already-scoped cache (`~/Library/Caches/com.zeigen.app/wallpapers`). The webview loads those. New module `src-tauri/src/wallpapers.rs`; one asset-scope line added.
2. NO NEW BACKGROUND KIND. A wallpaper selection is `Background::Image { path }` with the source path — identical to a Slice 5 Browse pick. The thumbnail is picker chrome only; the compositor is untouched and reads the full-res source directly at export. The byte-identical no-op invariant is preserved by construction (None -> onPick(null) -> serializes absent; full suite green).
3. CACHE KEYED ON PATH, STALE-CHECKED ON MTIME. Thumb filename is a hash of the source path (so a replaced file reuses + overwrites, no leak); regenerate iff the cached thumb's mtime is older than the source's. Replace-in-place therefore regenerates (a swapped file's mtime is "now" > old thumb). Verified, not assumed: a unit test swaps a landscape file for a portrait one at the same path and asserts the thumb's aspect flips; a second test asserts the warm path doesn't re-shell to sips.
4. BROWSE = ONE-OFF FILE PICK ONLY. The folder is hardcoded; Browse never repoints it (folding file-vs-folder into one swatch forks every click). Reuses the existing Slice 5 `open()` dialog.
5. DIRECTORY SYMLINKS ARE SKIPPED. The owner's folder holds an `Apple Stock` symlink to `/System/Library/Desktop Pictures`; following it would re-import exactly the dynamic/solar `.heic` files that made the system wallpaper picker expensive to scope. The listing filter is `is_file() && is_image()` with no recursion — `is_file()` follows symlinks, so a symlink to an image is kept but a symlink to a directory is dropped and never descended. Locked by a test; confirmed against the real folder (10 images listed, Apple Stock excluded).
6. FIXED THE SLICE 5 PREVIEW GAP as part of this. An image background picked from outside the asset scope rendered blank in the WYSIWYG preview (and the old image swatch) — the export always worked because the compositor reads the file directly. Now `backgroundCss` and the swatches render the in-scope thumb (via a source->thumb map populated by the listing, one-off Browse picks, and sidecar-restored images alike).

Measured on the owner's real folder (11 entries, 10 images, mostly 6K HEIC) at the shipped 640px/8-wide-parallel: cold first-run 0.71s, ~2.9MB cache; warm re-open ~0 (mtime stat only). Under the 2s bar, so generation blocks rather than streaming progressively.

Deferred (unchanged from the background/padding backlog): output aspect ratio, rim on/off. The "user wallpaper picker" backlog item is now delivered.

## 2026-07-30 — A lane that owns the add-surface must render even when empty.

Bug: a recording with zero suggested zooms had no way to add the first zoom manually. The zoom `SegmentTrack` lane was gated on `segments.length > 0` in `Review.tsx`, so an empty list rendered no lane — and the lane's blank-track click IS the add gesture. Re-suggest was the only path in from zero, and it returns nothing on a clip with no cursor activity; the panel's empty-state copy even pointed at a lane that wasn't there.

Rule (the one that would have caught this, and recurs): **any lane that owns its own add-surface must stay rendered when empty** — an empty state that offers no way to leave it is a dead end. Adding the first item and adding the Nth must go through the same code path (here, `addZoomAt`), so the empty lane just has to exist and be clickable. The redaction lane is NOT subject to this: it has no `onAddAt` (regions are drawn on the video), so its `regions.length > 0` gate has a discoverable alternate path and is fine. The pattern applies specifically to lanes bearing the add-surface, not to every `SegmentTrack`.

Fix: gate the zoom lane on `duration != null` only, and render a visible "Click to add a zoom" affordance while empty (`pointerEvents:none`, so the click falls through to the SegmentTrack add-surface underneath). The strip disappears once a zoom exists — the bands then carry the lane's visibility.

## 2026-07-30 (part 5) — MEASURE the window corner from the capture (the point constant was fragile); and REMOVE the inset rim.

Settled the "is the raw dirty or are we adding it" question by sampling THIS recording's raw `screen.mp4` (owner's Notes window, 1832x1042), row by row from all four edges:
- STRAIGHT EDGES ARE CLEAN in the capture (all ~253 white, first 12 rows/cols). So the dark EDGE LINES the owner saw are NOT captured — they were the `FRAME_INSET` rim we composite (rgba 0,0,0,0.55, ~2px), confirmed by sampling the export's content edge (`103,104` there, `253` in the raw). Reconciles the earlier "edges bright" reports: straight edges have always been clean; the corners have always been black. `ignoreShadowsSingleWindow` is working — a shadow ring would darken the straight edges; it doesn't.
- CORNERS ARE BLACK in the capture (~607 px/corner, reach 38px) — the window's OWN rounded-corner gap (inherent to window capture; unremovable at the engine without alpha, which doesn't exist). So the corner fix is compositor-side, not engine-side.

Two decisions:
1. CORNER — measure, don't guess. The point-based `WINDOW_CLIP_PT=28` gave a ~30px clip here, SMALLER than the window's 38px black -> leaked even un-zoomed. The constant is fragile (varies by window/display/scale; the Podcasts capture measured ~18px, this one ~38px). Replaced it: the compositor now MEASURES the pure-black corner reach from frame 0 (`AVAssetImageGenerator` + a corner scan for the contiguous near-black run inward) and clips to reach + `WINDOW_CLIP_MARGIN` (default 10px). Self-calibrating, no constant, no scale/pointShort dependency. Kept the part-4 source-space masking so it also survives zoom. Verified on the real Notes capture: corners 239 black px -> 0 un-zoomed, and clean across the top edge under a top-left 2x zoom. The frontend's `windowPointShort` URL plumbing is now DORMANT (preview uses a generous fixed 0.055 fraction; the export measures).
2. RIM — removed entirely (owner call). The inset border read as unwanted dark edge lines over a window on a light background; the elevation shadow alone separates the card. `DEFAULT_FRAME.inset=0`, preview drops the inset box-shadow, compositor `borderLayer=nil`. The `inset` field stays in the schema (unset) to avoid a serialization churn. Supersedes the 2026-07-29 "rim now black / rim earns its place" notes.

Lesson reinforced: the macOS window corner radius is NOT a portable constant — measure it from the actual pixels. And sample the raw capture from the EXACT recording in question, not an older one.

---

## 2026-07-30 (part 4) — Window-corner black returns UNDER ZOOM: a fixed post-zoom clip can't cover a magnified corner. Mask in SOURCE space instead.

After part 3 (radius bumped to 28pt) the corners were clean un-zoomed but a dark "band" appeared along an edge under zoom — reported as a soft full-width top band. Diagnosed from the owner's real capture + sidecar (raw `screen.mp4` in the scratch dir, its `.annotations.json` sidecar, AND the saved export mp4 — all readable in-session).

What it actually was: the corner clip ran in the inset stage (POST-zoom) at a FIXED radius, but the window's own black corner is part of the content and is MAGNIFIED by zoom (2x zoom -> ~2x bigger black corner). The fixed clip is outgrown -> the enlarged black corner leaks. It shows at whichever corner the zoom CLAMPS to: this capture's zoom clamped top-left, so the leak was at the top-left corner — which is why the earlier bottom-right-zoom repro couldn't see it (a real lesson: reproduce at the zoom position the user is actually using).

The "full-width soft band" was a misread, settled by sampling pixels (min-luma + count-of-near-black per column across the top edge, on BOTH the owner's screenshot and the export): PURE BLACK only at the top-left corner (the leak); across the rest of the top, zero black — just the ~2-3px FRAME_INSET rim (rgba 0,0,0,0.55) reading as a soft thin line over the light wallpaper. The screenshot's pixels MATCHED the export (so it was the exported mp4 in Quick Look, not a preview-only artifact — the titlebar even showed the .mp4 name). So: one bug (corner leak) + one designed element (the rim), not a hidden band.

Fix: for window sources, round the corners to transparent in SOURCE space (before zoom) so the rounding — and thus the black masking — magnifies WITH the content at any zoom, instead of a fixed post-zoom clip. Source radius = same fraction of the SOURCE short side (= cornerPx/insetK), so after the inset insetK downscale it lands at cornerPx un-zoomed (matches shadow+rim silhouettes; no un-zoomed change). Inset-stage mask skipped for window sources; display/area keep the fixed inset mask (no black corners, and their card round shouldn't zoom). Plumbed `WINDOW_CORNER=1` from edit.rs when `source_kind=="window"` + corner set. Verified on the real top-left-zoom capture: 2x-zoom top-left corner went from pure black to a clean rounded corner (min luma 0 -> 39 = just rim/shadow).

Note: the FRAME_INSET rim is a designed element, not a leak; if it ever reads too heavy over a light background, tune RIM_ALPHA / FRAME_INSET separately.

---

## 2026-07-30 (part 3) — The ACTUAL root cause of the window-corner black: the clip radius was too small — macOS 26 windows are ~18pt and a CIRCULAR clip of a SQUIRCLE needs ~1.5x. Verified on the real capture.

Parts 1-2 were necessary groundwork but neither was the root cause. Found it by sampling the user's REAL raw capture (`~/Movies/Zeigen/.scratch/recording-<stamp>/sources/screen.mp4`, present while the Review window is open) plus its sidecar — NOT by eye or synthetic guess.

Ground truth from the real capture (a Podcasts window, 1x, 1472x790):
- The raw corners ARE pure black `rgb(0,0,0)` (confirms part-1 opaque-black; the shadow fix in part 2 left the window filling the frame, corners at frame corners — so part 2 works but was not the crescent's cause).
- The window's OWN corner radius measures ~18px on the left edges, ~15px on the right (asymmetric — THAT is why the crescent was worse top-left: the left corner is genuinely rounder, so an undersized clip misses it more).
- The sidecar's `corner_radius` was `0.016455… = 13/790` exactly → computed from the real `windowPointShort=790`, NOT the fallback. So the plumbing was fine; the CONSTANT was wrong.

Two compounding reasons the ~11pt assumption failed: (1) macOS 26 ("Liquid Glass") windows are ~18pt at the corner, far rounder than the ~10-11pt older-macOS figure; (2) our clip mask is a CIRCLE (`CGPath(roundedRect:cornerWidth:)`) but the window corner is a SQUIRCLE, and a circular mask must be ~1.5x the nominal radius to cover the squircle's shoulders. So the effective clip needs ~18*1.5 ~= 27pt, not 13.

A radius sweep on the real capture (13/18/21/24/27/28pt total): the black crescent shrank monotonically and was VISUALLY GONE at 28pt at all four corners (residual "black pixels" the checker flagged there were the app's own "..." UI dots, not a leak). Fix: `WINDOW_CLIP_PT = 28` (point-based, scale-independent) in Review.tsx, replacing the 11+2 split. Fallback fraction raised 0.02 -> 0.035 to match. Err large stands: over-clip is an invisible corner sliver; too small is the visible black.

Two lessons logged so the next person doesn't repeat the four-round chase:
- The macOS window corner radius is an EMPIRICAL, OS-version-dependent number — measure it on a real capture, do not trust the textbook ~10pt. If a future macOS changes it, re-measure. A squircle mask (superellipse) would match the shape with less over-clip and is the documented next-step if over-clipping ever bites or the circular look reads wrong.
- HARNESS TRAP (cost a whole round): a corner checker MUST sample the CONTENT corners (compositor inset origin), not the canvas corners (0,0) — the canvas corners are always background and read clean regardless. And judge over a NON-BLACK background (black-on-black export edge hides everything — the same trap that made two earlier checks falsely pass).

---

## 2026-07-30 (part 2) — The window-corner black had a SECOND root cause: SCK includes the window SHADOW, insetting the window inside the captured frame; exclude it

The corner clip (part 1 below) was necessary but NOT sufficient. After it shipped, a black crescent remained at the window's corners over a background — asymmetric (worse on some corners than others), which a too-small radius can't explain (that fails symmetrically). Diagnosed by reproduction, NOT by eye.

Root cause: `SCContentFilter(desktopIndependentWindow:)` was used with `SCStreamConfiguration.ignoreShadowsSingleWindow` UNSET, and its default is `false` = **shadow INCLUDED**. SCK frames the window together with its drop shadow inside the window-sized buffer, so the window (and its own rounded corners) ends up INSET, ringed by the shadow region that 4:2:0 flattens to opaque black. Our corner clip rounds the FRAME corners; the window's real corners are inset and off-center (macOS shadows are bottom-heavier and not left/right even), so the black is unreachable → asymmetric crescents. The inset also scaled the window DOWN, quietly costing resolution, and skewed the window cursor-mapping telemetry (mapped as if the window filled the buffer).

Fix: `config.ignoreShadowsSingleWindow = true` (RecordingSession.swift, macOS 14+; no effect on display/area filters). The window then fills the frame at native size, its corners sit at the frame corners, and the part-1 clip aligns. BOTH are required and complementary: shadow-exclusion fixes the ALIGNMENT, the clip removes the window's OWN corner black. Proven together on a synthetic window-fills-frame frame (circle AND squircle): zero black at all four content corners; the inset (shadow) model reproduces the crescents.

HARNESS LESSON (cost me a false "all clean" pass): when pixel-sampling a padded export, sample the CONTENT corners (at the inset origin `ox=round((W-insetW)/2)`, `oy=...`), NOT the canvas corners (0,0) — the canvas corners are always background, so a corner scan there reports clean no matter what. Any four-corner verify of the frame/clip must compute the inset offset first.

Reconfirmed from part 1: the black is opaque (4:2:0, no alpha), and the earlier "corners are clean" checks falsely passed because they had no background (black-on-black export edge). Same trap, twice — judge window-corner work OVER A NON-BLACK BACKGROUND, and sample the right pixels.

---

## 2026-07-30 — Window captures need a MANDATORY corner clip over a background (SUPERSEDES "Square is safe / corners are clean"); the black is opaque, alpha is unrecoverable

SUPERSEDES the 2026-07-29 "black-notch resolved, corners come out CLEAN, Square is final" claim below — that check FALSELY PASSED. It was run on a window capture WITHOUT a background, where the black corner gaps sit against the black export edge: black-on-black is invisible. Put a background behind the same recording and the gaps show as **black wedges** at the window's own rounded corners. The black was always there; the background just made it visible. Lesson: any corner/edge check for window captures MUST be done over a non-black background, where the failure actually shows.

**Why the corners are black — and why "just respect the alpha" is a dead end (do not re-propose).** The window's transparent corner pixels are NOT delivered to us as alpha. The capture is configured `SCStreamConfiguration.pixelFormat = kCVPixelFormatType_420YpCbCr8BiPlanarVideoRange` (4:2:0, no alpha plane; `RecordingSession.swift:297`), and no `backgroundColor` is set, so ScreenCaptureKit flattens the clear area outside the window's arc to **opaque black at capture time**, before the first frame is written. The intermediate is `AVVideoCodecType.h264` (`RecordingSession.swift:211`, no alpha), and the final export is `h264_videotoolbox` (opaque). **There is no alpha anywhere in the pipeline to recover.** Recovering it (the "perfect squircle showing the background through it" ideal) would require re-architecting capture end-to-end — BGRA capture → an alpha-carrying intermediate codec (HEVC-with-alpha or ProRes 4444; H.264 cannot) → Core Image compositing over the background — a large, risky change to the sensitive capture engine plus much heavier intermediate files, for a subtle shape difference. Rejected: not worth it. Owner call 2026-07-30.

**Fix: a mandatory point-based corner clip on window captures** (the provisional plan from 2026-07-29, now activated). Clip the content to a radius sized to sit just INSIDE the window's own ~11pt arc, so the window edge AND the black gap are both masked away, leaving ONE clean arc over the background. Proven in the compositor both ways: a radius `>=` the window's arc gives a single clean arc with the background showing through the corner (no black, NO doubling); a radius that's too SMALL is the visible failure — it leaves the black wedge as a dark crescent between our arc and the window's. So **err slightly LARGE**: a hair of clipped window content is invisible; too small leaves the black.

Sizing is point-based and **scale-independent**: macOS window corners are a near-constant ~11pt regardless of window size, and the clip expressed as a frame fraction is `~(11+margin)pt / windowShortSidePt` — the capture backing scale cancels through the compositor's `cornerFrac * insetShort`. So we do NOT need the backing scale, only the window's point short side, which the engine already has (`SCWindow.frame` is point-space, `WindowInfo.width/height`). Plumbed App.tsx (`windowPointShort`, resolved from the selected window) → openReview URL param → Review, which turns it into the frame's `corner_radius`. No compositor or edit.rs change — it rides the existing `FRAME_CORNER_RADIUS` path. Fallback fraction (0.02, errs large) when the point size is unknown. Constants live in Review (`WINDOW_CORNER_PT=11`, `WINDOW_CORNER_MARGIN_PT=2`); owner tunes by eye on a real window capture over a light background.

This does NOT reopen the rejected "match the OS radius" idea below — the squircle-vs-circle mismatch there was fatal because it tried to COINCIDE our arc with the window's. Here we deliberately clip INSIDE the window's arc and discard the window's corner entirely, so a circular arc is fine and the squircle is irrelevant. The real per-window radius is still unavailable (SCWindow exposes none), so 11pt is the constant, not a lookup.

UI consequence: the Corners control is now HIDDEN for window sources (the clip is mandatory — a control with one valid option isn't a control), replacing the earlier greyed-Rounded-with-note. Display + area keep BOTH Square/Rounded (no inherent corners — a genuine aesthetic choice, and rounding a rectangular area capture is a nice touch).

---

## 2026-07-29 — Window captures force Square corners; do NOT try to match the OS window radius

On a window capture, ScreenCaptureKit bakes the window's OWN rounded corners into the frame. Turning on our Rounded frame adds a SECOND arc at a different radius, so you get two nested arcs with a wedge of background between = a doubled edge (seen on a Music.app capture). Fix: window captures are locked to Square (Rounded greyed, note "Window already has rounded corners"); the window supplies its own corners cleanly, so ours is redundant there. Display + area captures keep Rounded (no inherent corners).

DO NOT re-propose "just derive our radius from the window's corner radius." It was considered and rejected for four compounding reasons, the last fatal:
1. No public macOS API exposes a window's corner radius — it's a private window-server constant; we'd hardcode a guess.
2. It changes between OS versions (Big Sur bumped it; Tahoe/26 Liquid Glass changed it again) — any constant drifts.
3. It's in points; matching pixels needs the capture's backing scale too.
4. **Squircle, fatally:** modern macOS window corners are CONTINUOUS (squircle) curves. Our `CGPath(roundedRect:)` is a CIRCULAR arc. A circular arc cannot lie on a continuous curve at ANY radius — so even a perfect radius match still doubles the edge. Matching is impossible by construction, not just fiddly.

Plumbing: `sourceKind` ("window"|"display"|"area", already tracked in App.tsx) is passed to Review via the openReview URL param AND persisted in the sidecar (`source_kind`, metadata-only, excluded from the dirty check, never read by the export) so a reopened window recording still knows.

## 2026-07-29 — Background/frame: watermark stays ON CONTENT; corners default SQUARE (final)

Two settled calls after the Slice-4 signed-build eye-check:

**Watermark stays on the content — no margin mode.** A brief experiment (d4cb5d7) moved the watermark into the canvas margin when a background was active. Reverted (3d092c6). The margin is negative space that makes the frame look designed; seating a small mark in it reads as a stray element crammed in a corner and clipped by the frame edge, and it fights the whole point of the margin. Watermark = always on the content, positioned by the corner picker, sized by the slider. Don't re-propose margin/Tight-Wide-gated watermark placement.

**Corners default to Square (Rounded opt-in at 0.018).** Rounding the outer frame clips real corner content — a full-display capture reaches the menu bar/edges, and our radius exceeds a window's own ~10px curve. Black-notch question resolved: ScreenCaptureKit WINDOW captures come out with CLEAN corners (not black) in this app's pipeline, so Square exposes no black notch and needs no small-always-on-round fallback. Square is the final default; Rounded stays available.

**Bubble stays inside the content, always** (never the margin) and is clipped to the content rect (rounded) in the preview so its element + shadow can't spill past the frame edge (7af288b). The export was already bounded by the inset crop/mask.

## 2026-07-29 — Gradient/backdrop palette must be judged at full size in the real thin-margin view, NOT on whole-frame thumbnails

The Slice 3 gradient palette was eye-checked on small whole-frame contact sheets (each gradient ~560px wide, the entire framed recording visible in one glance). It "passed." Installed at 1:1, the same gradients read as flat solid colors. Root cause of the bad methodology: the recording covers the center of the canvas, so the ONLY part of the background a viewer ever sees is a thin margin frame around the edges. A corner-to-corner linear gradient changes its full A→B range across the whole diagonal, so within any thin margin slice the LOCAL change is ~1–2 levels — imperceptible. On a shrunk whole-frame thumbnail the four corners sit adjacent and the eye catches the corner-to-corner delta; at full size through the margin it never sees a contiguous stretch of the transition. Proven by pixel-sampling the four canvas corners (gradient renders correctly — TL=stop A, BR=stop B) and by an A/B render: 2× contrast reads clearly at the same margin, while widening the margin at current contrast barely helps.

RULES, so no future eye-check is set up the same way:
- Judge any background/backdrop that is only seen through a margin at FULL SIZE, in the actual thin-frame view — never on a whole-frame thumbnail where corners sit adjacent.
- For a gradient seen through a margin, CONTRAST (stop spread) is the readability lever, not margin size — the content covers the middle, so you only ever see slivers.
- The muted-palette constraint ("backdrop must not compete with content") and "reads flat" are the same property from opposite sides. A retune has to prove BOTH per preset: reads as a gradient AND the lighter corner doesn't pull attention off dark content. If a hue can't do both, drop it rather than split the difference.

This supersedes the Slice 3 "palette locked" note for the STOP VALUES only (the six hue families stand); the stops are being re-tuned for contrast.

## 2026-07-28 — Window-picker priming-click ROOT CAUSE = key-window exclusivity (NOT app activation); global monitor refuted on macOS 26

Instrumented the picker (branch `activation-priming-click`, `focus_probe` + `try_activate_probe` in `macos.rs`, read-only, logs to `/tmp/zeigen-focus-probe.log`; removed before merge). Three findings, each of which someone will otherwise re-propose:

**1. App activation was NOT the cause. Do not re-investigate it.** The leading hypothesis was that `makeKeyAndOrderFront:` won't key a window while the app is inactive, and only a click activates it. Refuted directly: **`isActive=true` on all 45 probe lines**, every surface, every timestamp. The app is always active during picker use. (Also: tao's `setFocus` already calls `activateIgnoringOtherApps: YES` after `makeKeyAndOrderFront:` — see `tao-0.34.8/util/async.rs:231` — so "activate before focusing" is already in the code path and is not the fix.) `try_activate_probe` using the MODERN `NSApplication.activate` "succeeded" (flipped d1 to key) but that is a red herring — it only handed key back to d1, which necessarily un-keyed whatever had it.

**2. Root cause: key-window EXCLUSIVITY.** macOS allows exactly one key window per app, and macOS delivers `mouseMoved` (hover) only to the key window. The picker creates one borderless overlay per display, and each overlay calls `setFocus` on mount — so each steals key from the previous. At rest only the LAST overlay to mount is key; every other display is dead to hover until a physical click hands key to it (and takes it from the others). That is precisely the one-click-per-display symptom. Log evidence (run 1, `d1` mounts first):
- `d1:mount-before` / `d1:after-setFocus-0ms` -> `isKey=true`; `d2`,`d3` mount -> `isKey=false`.
- At +100ms (async `setFocus` settled): `d1 isKey=false`, `d2 isKey=false`, **`d3 isKey=true`** — last-mounted wins, d1 lost key.
- `try-activate d1`: `before isKey=false -> after isKey=true`, then `d3:late-700ms isKey=false` — keying d1 broke d3.
- `first-move` fires only on the key display; hovering a non-key display produced NO pointermove until a click made it key. (`level=5`, `collectionBehavior=0x1` identical on key and non-key lines — window level / all-spaces are NOT the discriminator; closes that door with data. Consistent with the 2026-07-25 finding that key-ability was never the problem.)
- **Consequence for the fix:** this is unfixable by trying to make all N overlays key — key is exclusive by design. The fix must stop depending on key-window for hover (poller reads the cursor directly; see below) and drop the per-overlay `setFocus` calls entirely, killing the steal at the root.

**3. `NSEvent.addGlobalMonitorForEvents` is REFUTED on macOS 26 — do not propose it.** It installs successfully but **silently delivers nothing** unless the process holds the **Input Monitoring** TCC permission (verified empirically during V3: a real click produced zero monitor callbacks while `IOHIDCheckAccess(kIOHIDRequestTypeListenEvent)` returned denied). This was ALREADY discovered and documented — see the `CursorTracker.swift` header comment ("Why polling and not an observer"). It was proposed again here as the picker's hover mechanism, citing CursorTracker as precedent for "global monitor, no permission" — **the precedent says the exact opposite.** The working, permission-free pattern CursorTracker ships instead: **poll** the cursor via `CGEvent(source: nil)?.location` on a timer, and detect clicks via `CGEventSource.counterForEventType(.combinedSessionState, ...)` deltas — same "session-state family," no Input Monitoring, no Accessibility, no key window. That polling approach (not a monitor) is the sanctioned mechanism for the picker rework. Cross-reference: this entry <-> `CursorTracker.swift` header, so the next person finds it from either direction.

**Not the cause / not a fix (also ruled out):** `object_setClass` to make an overlay key-able (crashes tao — see 2026-07-25); making the tao window an `NSPanel` "from the start" (tao hardcodes `TaoWindow : NSWindow`, `window.rs:409`, and always alloc's that class; any reclass re-enters tao's `send_event` `[this superclass]` assumption = same crash); the union-spanning single overlay (works in principle — one key window, hover everywhere — but reopens the cross-display coordinate translation across mixed 2x/1x displays that the per-display design exists to avoid; rejected).

The button double-clicks (bubble Stop, Start Recording) are a SEPARATE mechanism with the same-ish trigger: the WKWebView's `acceptsFirstMouse` defaults false (wry `lib.rs:846`), so the click that keys a non-key window is swallowed instead of delivered to the DOM. Fixed independently via Tauri `acceptFirstMouse: true` on those window builders — no relation to the picker key-steal. **Full window audit (source-verified):** `acceptFirstMouse: true` now on `main` (config-declared in tauri.conf.json — this is WHY it was missed in the first pass; nothing else is config-declared), `webcam-bubble`, `timer-chip`, and `review`. Deliberately NOT set on: the non-interactive overlays (countdown, identify, identify-window, area-indicator — no buttons, no-op); `marquee` (drag-driven, immune per the CLAUDE.md mouseMoved gotcha, launched while the app is active); `window-picker` (its select goes to the poller instead — see below).

**Picker fix = poller (approved 2026-07-28, plan in `docs/WINDOW-PICKER-POLLER-PLAN.md`).** Drive hover AND click from a permission-free ~60 Hz `CGEventGetLocation(CGEventCreate(nil))` + `CGEventSourceCounterForEventType` poller (CoreGraphics FFI, no new crate), map global CG point -> per-display local in each overlay, drive the existing `resolveAt`. `setFocus` removed entirely (kills the key-steal at the root — the ONLY thing that depended on the overlays being key was the Esc handler, `WindowPickerOverlay.tsx:95`). **Cancel tradeoff, SETTLED — do not re-litigate:** the guaranteed cancels are the two mouse paths (on-screen Cancel button + empty-space click), poller-driven, working on every display. Esc CANNOT be made to work on all displays — keyboard events reach only the key window and key is exclusive (one per app), and a global key monitor is refuted on macOS 26 (Input Monitoring, finding #3 above). So the mouse paths are THE cancel, the "click empty space to cancel" text stays visible on every overlay, and Esc is best-effort (fires only where a window is key).

**SHIPPED (all four slices, owner-verified on 3-display + single-display).** Poller in `macos.rs` (`picker_cursor_start`/`stop`, CoreGraphics FFI, on-change throttle, stops on every picker exit — select/cancel/Esc — via the `finish()` choke point). Overlays self-map global CG points to local and drive hover (Slice 2) and select/cancel (Slice 3); `setFocus` is gone from the picker path. The cancel-instruction hint is vertically centered (not bottom-anchored) so the Dock can't occlude it on any edge — important because Esc no longer cancels. Diagnostic probes (`focus_probe`/`try_activate_probe`) and all `/tmp` logging removed in Slice 4. Plan: `docs/WINDOW-PICKER-POLLER-PLAN.md`.

---

## 2026-07-27 — Redaction cell FLOOR reverted 10 -> 24; the floor is the guarantee, not the stroke-clamp; OCR is not a sufficient readability oracle

Owner eye-check caught an EXPORTED short small-values strip (a wide, ~30px-tall row) rendering LEGIBLE — digit shapes and decimal placement discernible — while the preview showed a solid panel. Diagnosis (reproduced, `docs`/scratch):

- The strip got cell **11.1** (`proxy = 0.3*min(w,h) = 0.3*37`), stroke measured **3.67** (accurate — the estimator was NOT fooled), clampUp **no**. Forcing cell 22 on the same strip destroys it; the old floor of 24 would have set cell 24 and caught it. Coverage was FULL (not partial) — the panel spanned the drawn rect; the mosaic at cell 11 simply preserved digit structure.
- **Root cause: the floor drop 24 -> 10 (2026-07-26 part 2) removed the real protection, and the stroke-clamp did NOT replace it.** The clamp is keyed to STROKE width, but stroke (~3.7) is ~1/4 of a character; `cell > 1.5*stroke = 5.5` is satisfied while a digit (~14px wide, 29px tall) still survives. The lowered floor bought marginally finer small-text mosaic and cost a legible export — a bad trade for a guarantee feature.

**Decisions:**
1. **FLOOR = 24 (known-safe), restored.** The floor is THE readability guarantee. The stroke-clamp stays as a SECONDARY check (catches small-box-over-thick-strokes) but is explicitly NOT the guarantee. Do not lower the floor again without eye-validated tuning across text sizes.
2. **A char-height ratio is NOT a valid replacement.** Own data: big text was safe at cell/charH 0.33 while the strip failed at 0.38 — the ratio isn't predictive (dense small values rows are more guessable from context). Don't swap one insufficient rule for another unvalidated one.
3. **Hardened contrast-recovery OCR is a NECESSARY trigger but demonstrably NOT SUFFICIENT as the readability oracle.** Evidence: it read NOTHING off this strip (false pass) that the owner's eye read clearly. The automated checks (OCR + geometric cell/stroke) NARROW the search; they do not CLEAR the build. The owner's eye is the final gate. The legibility gate must state this.
4. **Preview parity is safety-relevant, not cosmetic.** The blur preview showed solid coverage over content the pixelate export left legible — actively reassuring about safety it cannot verify. Preview must render the SAME pixelate + adaptive tint at the SAME cell size as the export (done 2026-07-27).

---

## 2026-07-26 (part 2) — Redaction coverage fixes: cell floor lowered, safety moves to a runtime stroke-clamp; adaptive tint; edge-aligned grid

Owner eye-check on the first pixelate build: UNREADABLE holds (pixelate works), but the panels rendered as a scatter of blocks with gaps, not solid frosted rectangles. Three mechanisms, all fixed (main.swift):

1. **Cell floor 24 -> 10.** The fixed floor of 24 was calibrated on big-bold stroke ~25px and OVER-BLOCKED small text (stroke ~5px) into 2-3 giant tiles. Lowering it makes small boxes a proper mosaic. **Safety no longer rides this floor** — see #2 — so the change doesn't erode the guarantee. K also 0.4 -> 0.3 (finer, aesthetic).

2. **Safety is now a RUNTIME stroke-clamp, not a fixed floor.** The compositor samples each region's text stroke width once (2*inkArea/inkPerimeter, same estimator as the gate harness) and clamps `cell = max(proxyCell, 1.5 * measured_stroke)`, logging when the clamp binds. So the cell is guaranteed >= 1.5x the ACTUAL stroke per region — a small box over thick strokes can't slip under, which a fixed floor couldn't guarantee. The 1.5x margin is the safety parameter now; it does not come down without a logged reason. Gate re-run on the corpus: every item clears stroke by 2.25-3.49x, hardened OCR reads nothing (incl. the smallest cells 12/18), teeth hold.

3. **Adaptive tint (default), replacing the light/dark default.** A light frost on a light card was invisible (0.6 white on 0.97 -> imperceptible), which was the real cause of the "gaps" — the tint covered the full rect but you couldn't see it. `RedactionTint::Auto` (now the default) samples the region's mean luminance ONCE (held for the region's duration — no per-frame re-sample, no flicker) and picks a dark frost over light content / light over dark. Manual Light/Dark remain as an escape hatch. Wired through compositor + edit.rs + redaction.ts + the Review 3-way toggle.

4. **Grid edge-aligned to the region.** CIPixellate `inputCenter` was set to the region corner, which centers a CELL on the corner so cells straddle the box edge by half a cell (tiles overhang the outline). Fixed by translating the region to origin, pixelating with a cell EDGE at 0 (`inputCenter = cell/2`), cropping, translating back.

KNOWN FOLLOW-UP (still open): the Review PREVIEW still renders a blur backdrop-filter, not the pixelate+adaptive-tint treatment — preview no longer matches export. Next task after this eye-check confirms the treatment.

---

## 2026-07-26 — Redaction base layer is PIXELATE, not gaussian blur (blur is out)

**Gaussian blur cannot redact large bold text. Do not re-propose it.** Proven empirically (redaction-gate): blur PRESERVES glyph shape at every radius — the shape lives in the low frequencies gaussian keeps — and the translucent overlay is a linear, INVERTIBLE composite. So contrast-recovery (min/max stretch + sharpen + upscale, i.e. undo the overlay) reads the secret straight back: hardened OCR read `$849` cleanly through the frost at radius 48, 90, AND 120 (a blur wider than half the digit height). To actually destroy large-text shape with blur you need a radius approaching the full glyph height — an opaque blob, not frosted glass. The earlier gradient gate reported a 14x safety margin on text that was trivially readable by eye; that gate measured spectral edge attenuation, which is blind to the low-frequency shape that carries legibility for large text.

**Pixelate (CIPixellate mosaic) replaces it.** Mosaic QUANTIZES within-cell information (each cell = one average) rather than spreading it, so it is not invertible the way blur is — contrast-recovery has nothing to amplify. Hardened OCR reads nothing at cell >= ~24px on the same `$849`. The translucent tint still composites on top for the frosted look. cicompositor `REDACT_MODE` selects blur|pixelate; **default = pixelate** (2026-07-26).

## 2026-07-26 — Redaction gate = readability (Bar A); distinguishability leak is a KNOWN, accepted limit

The gate enforces READABILITY, not distinguishability. **Hardened contrast-recovery OCR reading any secret token = hard fail.** The decoy-based DISCRIMINABILITY number `D` (redaction-gate discriminability.sh — render true + decoys, treat each, measure how much of the sharp true-vs-decoy difference survives; the shared layout/envelope cancels, which is why it's the only measure that isn't confounded) is reported as an ADVISORY, not a hard fail.

Why D is advisory: pixelate is unreadable (OCR/eye) but its block-average pattern still DISTINGUISHES values — D stays ~0.46 for pixelate vs 0.12 for the (legible) current blur. Exploiting that requires an attacker with the EXACT layout AND a candidate value list to match against. **That is not the threat.** The threat is someone watching a shared demo video reading an address/balance. Pixelate defeats that.

**KNOWN ACCEPTED LIMITATION (documented, not an oversight):** pixelate at readability-defeating cells leaves a coarse block pattern that a forensic attacker with a candidate list and the exact layout could partially match (D ~0.35–0.46 in the fixture). Collapsing D too would require cells approaching the whole region (near-solid, no frosted look). If you ever redact something where a small candidate list is plausible (a yes/no, a value from a known short enumeration), THIS treatment is NOT enough — use a solid fill for that case. For high-entropy secrets (addresses, arbitrary balances) it is sufficient.

## 2026-07-26 — CELL SIZE is the redaction safety parameter (replaces the blur-radius floor)

`cell = clamp(REDACT_CELL_K * min(region.w, region.h), REDACT_CELL_FLOOR, REDACT_CELL_CAP)`. The cell must EXCEED the text's stroke width or the mosaic preserves the glyph — measured: cell 16 leaked (`5849`) on the big bold `$849` (stroke ~20px), cell >= 24 held. Same discipline as the retired radius floor: the FLOOR is a safety parameter — it gets teeth in the gate (a cell below the floor must fail the readability check loudly), and **it does not come down without a reason recorded here.** K and CAP are aesthetic knobs (blockiness) and freely tunable by eye. `REDACT_CELL` forces an absolute cell for calibration sweeps.

---

## 2026-07-25 — VideoToolbox mp4 bytes are non-deterministic; gate on DECODED PIXELS, not md5

Trap worth flagging: an md5 over a cicompositor (or any `h264_videotoolbox`) OUTPUT MP4 is NOT a valid byte-identical gate. Running the SAME binary on the SAME input twice produces DIFFERENT container bytes run-to-run (mux/encoder metadata wobble) — `md5 base_a.mp4 != md5 base_b.mp4` even with zero code change. The DECODED PIXELS, however, are deterministic: `ffmpeg -i x.mp4 -f rawvideo -pix_fmt rgb24 - | md5` is stable and equal across runs.

So to prove "this change leaves the export byte-identical," hash the decoded rawvideo, not the file. This is STRONGER than a container md5 (exact pixel equality, immune to container noise). Proven during redaction commit 2: baseline, redaction-absent, and empty-list all decode to `41b6b556…` while their file md5s differ.

Why the V2-teardown md5 gate worked and this one can't: that gate was on a `-c:v copy` STREAM COPY (no re-encode → deterministic bytes by the copy contract). Anything that re-encodes through VideoToolbox forfeits byte determinism at the container level. Don't reach for file-md5 on a re-encoded output again — reach for the decoded-pixel hash.

---

## 2026-07-25 — Redaction: frosted glass at export, static rects, blur is the safety lever

Direction for the redaction feature (full plan: `docs/REDACTION-PLAN.md`). Recorded here because two decisions are load-bearing and must not be re-litigated silently.

**Where + shape (settled):** redaction runs at **export** in the `cicompositor` seam, after zoom + motion-blur and before bubble/watermark/downscale. Capture path stays byte-for-byte untouched (prewarm/heartbeat/first-frame timing is not negotiable). Regions are **static rects** over a `[start,end]` time range — no motion, no cursor-follow, no per-frame tweening. Stored in the sidecar in **source-space fractional** coords (top-left origin), skip-if-empty so no-op sidecars stay byte-identical, transformed through the frame's `zoomAt`/`centerAt` so the rect stays glued to its content under zoom. After-zoom (not before) because the box must never be stored in output/screen space where a zoom span would slide content out from under it.

**Style = frosted glass, NOT solid fill (settled):** heavy `CIGaussianBlur` + a translucent constant-color overlay (`a≈0.6`) + desaturation (`CIColorControls` sat≈0.5). Per-region light/dark tint, default light. No black censor boxes — the frosted look is the point.

**Security posture — do NOT overclaim.** The blur is the safety lever; the overlay is aesthetics plus residual attenuation. CI source-over `out = a*C + (1-a)*B` is **linear and invertible** in float — a translucent overlay does not destroy the underlying pixels (only `a=1` solid fill does). The real erasing is heavy blur pushing high-freq residual below the 8-bit quantization floor; the overlay scales the survivor by `(1-a)` so recovery amplifies quantization/codec noise by `1/(1-a)` and swamps it. Practically unrecoverable against a viewer or casual "enhance," but **not** the zero-recovery guarantee of an opaque fill. This tradeoff is accepted because opaque boxes are ruled out by design.

**Blur-radius floor is a SAFETY parameter.** `r = clamp(0.08*min(w,h), 16, 90)` output px. The floor (16) may rise during eye-tuning; it does not fall without a reason stated here. The `0.08` coefficient and cap are aesthetic and freely tunable.

---

## 2026-07-25 — Window rects past a display edge are NORMAL, not a 2× scale bug (COMMIT 4 = no-op)

Investigated a suspected 2× coordinate bug: on the Retina built-in (display bounds 408,1080 1512×982 pts, scale 2×), News's stack rect was global `937,1200 1390×823`, right edge x=2327 — 407 pts past the display's right edge, overflowing the 1512-wide overlay after the per-display translate. **No bug.** Closed without a code change.

The picker's global→display translation is pure point subtraction (`x = s.x - d.x`, `y = s.y - d.y`; size unchanged), and **every source is the same global point space** — `SCDisplay.width` is points (`RecordingSession.swift`), `SCWindow.frame` is points, and `CGWindowListCopyWindowInfo` bounds are points *even on the 2× display* (proof: Podcasts fills 97% of the built-in at width **1473** = 1512×0.97, a point value; pixels would read ~2933). So the math is **scale-independent and correct at every scale** — the primary does not "work only because scale=1."

The overflow is just a window extending past a display edge (drag a window partly off-screen, or move a wide window onto the narrower built-in). It is **not** a scale artifact — it appears at 1× too: on the 1× primary, Obsidian overflowed R=145/B=68, Chrome B=25, Music B=11; on the 1× left external, Excel R=2. Off-edge overhang is unreachable by the cursor (a display's cursor range is 0…displayWidth pts) and, here, News intersects no other display — so it can never cause a wrong pick. Don't re-investigate this as a scale bug.

---

## 2026-07-25 — NEVER isa-swizzle a tao/wry NSWindow (canBecomeKeyWindow crash)

Attempted to fix the picker's priming-click by making the borderless overlay key-able: a Rust command reparented the overlay's `NSWindow` to a runtime subclass (`ZeigenKeyableWindow`) overriding `canBecomeKeyWindow -> YES`, via `object_setClass`. It crashed the app **instantly** on picker open — `EXC_BAD_ACCESS` reading ~0x8 in `-[NSObject superclass]`, called from `tao::platform_impl::platform::window::send_event`, off `routeMouseMovedEvent`.

**Root cause (worth not rediscovering):** tao's `TaoWindow` overrides `sendEvent:` and calls super via `util::superclass(this)` = `[this superclass]` — it computes the super-target **dynamically from the live isa**, hard-assuming the window's class is *exactly* `TaoWindow` so that `[this superclass]` is `NSWindow`. `object_setClass` inserted `ZeigenKeyableWindow` between the instance and `TaoWindow`, so `[this superclass]` returned `TaoWindow`, and `[super sendEvent:]` re-entered tao's own `send_event` → unbounded recursion → stack overflow. It only fired once the window was key and received its first `mouseMoved`.

**Rules:** (1) Never `object_setClass` / isa-swizzle a tao/wry-owned window — tao reads the live class to dispatch. (2) It was also unnecessary: `TaoWindow` **already** overrides `canBecomeKeyWindow` to return its `focusable` ivar (default true), so tao windows are key-able without any native surgery. Reverted (`40e20cd`). NOTE: this did **not** fix the priming-click — key-ability was not the cause, so the activation/priming-click problem remains **open**.

---

## 2026-07-25 — Window picker hit-test: z-order-honest + re-enumerate on open

Two fixes to how the hover picker resolves a point to a window.

**Commit 1 — z-order honesty (`8cc1d85`).** The overlay hit-tested only our *enumerated* rects, so hovering a window we'd filtered out silently fell through to the enumerated window **behind** it — a miss rendered as a wrong hit. Fix: the engine emits `window_stack`, the full front-to-back stack of on-screen **layer-0** windows (pickable or not), built from the `CGWindowListCopyWindowInfo` z-order already fetched for ordering. The overlay resolves a point against that stack and highlights only when the frontmost window under the cursor is one we enumerated; otherwise **no highlight** (and a click there does nothing — no wrong selection, no accidental cancel).

**Commit 3 — re-enumerate on open (`9135203`).** `window_stack` (and the pickable list) were frozen at the last mount / hardware-change enumerate, so a maximized window that was frontmost *then* shadowed everything behind it in stack order — across three displays only VS Code and News ever won any hover, even though every app enumerated with valid rects. Fix: `openWindowPicker` triggers a fresh `engine_enumerate` on open and awaits *that* `enumerated` event (one-shot listener, 2s timeout, cached-state fallback), feeding its windows + stack to the overlay. Blocks on the fresh result with **no spinner** (the small enumerate latency is honest, not masked); round-trip ms logged to console. **Front-to-back first-match is deliberately kept** — a genuinely occluded window shouldn't be selectable; the defect was stale *ordering*, not the matching rule.

Still open, untouched: the 2× Retina **coordinate overflow** (window rects on the 2× built-in exceed that display's point bounds — `CGWindowList` bounds vs the display-origin translation), and the activation/priming-click problem.

---

## 2026-07-25 — Window enumeration: deleted the com.apple.* allowlist (predicate #7)

The window picker/dropdown filter (`Engine.swift filterShareableWindows`) had an opt-in allowlist of ~32 Apple bundle IDs: any `com.apple.*` window not on the list was rejected. It was backwards — every Apple app was invisible until someone hand-added it. Apple News surfaced the bug (typed a home address into a co-pilot demo; News wasn't listed, so it vanished from both surfaces and, pre-commit-1, the picker's rect hit-test silently selected the window behind it), but News was just the first case hit — Preview, Maps, Music, Safari-not-in-list, Pages, Keynote all had the same latent problem.

**Deleted predicate #7 and the `appleAllowlist` constant entirely** (no denylist, no empty placeholder). Verified directly that the allowlist was doing no work the structural predicates weren't: of **257** `com.apple.*` windows in a live raw enumeration, `layer != 0` (77), `< 100px` (132), and `!isOnScreen` (44) already removed **253** — only **4** reached predicate #7. The system chrome a denylist would target is all `layer != 0`: Dock enumerates at layer 20 / -2147483624 (never 0); Control Center, Spotlight, Notification Center, SystemUIServer, WindowManager have **no** on-screen ≥100px window at all. The only `com.apple.*` bundles with a layer-0 on-screen ≥100px window are real apps (Messages, Notes, …) plus `com.apple.ProblemReporter` (crash dialogs) — all legitimate capture targets. So `layer != 0 + <100px + offscreen` is the real chrome filter; the allowlist only ever rejected real apps by omission.

Paired with the same-day commit 1 (z-order-honest hit-test: the picker now emits the full front-to-back stack of on-screen layer-0 windows and shows no highlight when the frontmost window under the cursor isn't one we enumerated, instead of falling through to the window behind). Together: real apps appear and select correctly; the no-highlight path is reserved for genuinely unenumerable surfaces.

---

## 2026-07-19 — V2 teardown (commit 6, FINAL — the V2-elimination arc is done)

The V2 ffmpeg export machinery is deleted. Every zoom/webcam/watermark MP4 and GIF renders on cicompositor (V3); the plain-MP4 tail and plain-GIF tail go straight to ffmpeg. No V2 path, no `use_v3_compositor` flag, no fallback — a V3 runtime failure fails the export loudly. Diff-stat: **+352 / −3227** across edit.rs, composite.rs, settings.rs, lib.rs, Cargo.toml. Suite 44/0.

**The reroute (load-bearing).** `decide_v3`/`V3Decision` collapsed into a plain predicate in `run_edit_pipeline`: `has_zoom || has_webcam || effective_wm` → `run_v3_export`, else → the NEW `run_plain_mp4`. The `V2Silent` arm carried more than the literal copy — trim-only and downscale-only plain MP4s flowed through `single_input` too — so the whole plain-MP4 tail was re-homed, not just `-c:v copy`. `run_plain_mp4` = `single_input` reduced to MP4/no-webcam/no-zoom/no-annotations/no-watermark; its args come from a pure `build_plain_mp4_args` so a test can pin them.

**GATE 1 (owner) — plain path byte-exact after reroute.** Proven per case, before-captured on HEAD then reproduced after:
- **copy**: `md5(out 0:v) == md5(src 0:v) == 4e712f18…`, identical BEFORE and AFTER the reroute (the `-c:v copy` contract: source video bitstream preserved bit-for-bit).
- **trim-only** and **downscale-only** re-encode (h264_videotoolbox, not bit-deterministic), so the proof is "same ffmpeg command as V2": `build_plain_mp4_args` reproduces the pre-teardown `single_input` arg vector byte-for-byte. Both pinned in `empty_zoom_stays_on_video_copy_path` (which also runs the copy md5 guard live).

**GATE 2 (owner) — byte-pin coverage after the pins come out.** `legacy_args_pinned` watched two things: (a) the exact V2 `build_composite_args` ffmpeg string, and (b) `mask-240.png` bytes. (a) is MOOT — the arg-builder is deleted, so there is no V2 string that can regress; the overlay geometry it encoded now lives in cicompositor (Swift `BUBBLE_ZONE`), watched by V3's banked gates (trim step-function delta 0.0, owner-verified placement), not an ffmpeg-string pin. (b) is REDUNDANT with `legacy_mask_and_shadow_byte_identical_to_pre_e1`, which pins `render_alpha_mask`/`render_shadow_source` byte-exact vs the SAME `mask-240-circle.png`/`shadow-240-pad60-circle.png` fixtures (renderers are V3-shared, kept). Plus `rounded_square_mask_geometry`, `styled_mask_gets_distinct_filename`, `resolve_zone_migration_and_defaults` all survive. **Nothing visual goes dark; the only pin whose subject disappears is the V2 arg string, which cannot regress once its builder is gone.**

**What got deleted.** edit.rs: `run_edit_pipeline_v2`, `run_edit_pipeline_single_input`, the V2 zoom exprs (`zoom_*_expr`/`zoom_filter_fragment`/`ZOOM_OVERSAMPLE`/`ZOOM_OUTPUT_FPS`), annotation machinery (`rasterize_text`/`rasterize_arrow`/`blur_region_fragment`/`spotlight_region_fragment` + their consts/font/`region_crop_px`/`temp_dir_for`/`parse_annotation_color`/`is_dark_color`), `decide_v3`/`V3Decision`, `PipelineReport::fallback`. composite.rs: `composite`/`build_composite_args`/`run_composite_ffmpeg`, `webcam_overlay_filter[_trimmed]`/`WebcamOverlay`/`build_webcam_overlay`, `Watermark::filter_fragment`/`Corner::overlay_xy`/`BubbleZone` geometry methods + `HAlign`/`VAlign`, composite's own `probe_*`, dead shadow consts. Deps: `ab_glyph` (rasterizers gone), `libc` dev-dep (trim_perf gone). KEPT (V3-shared): `zoom_keyframes_to_segments`/`ZoomSeg`/`ZOOM_RENDER_RAMP_S`, `resolve_diameter_px`/`resolve_padding_px`/`render_alpha_mask`/`render_shadow_source`/`resolve_zone`/`build_v3_bubble_assets`/`Watermark::from_args`.

**Tests.** The V2-parity A/B tests (their V3-vs-V2 oracle is now gone; verdicts banked) were converted to V3-absolute or deleted: `trim_gate` asserts V3 flip == the webcam-flip+LEAD/trim math (not vs V2); the GIF byte tests pin `gif_palette_filter` + valid-GIF (not md5 vs V2); `trim_perf` deleted (no V2 baseline). Annotation-rasterizer tests + `c2_byte_stability`/`save_recording_baseline`/`watermark_export_smoke`/`v3_decision_table` deleted.

**Flag removal clean.** Field + serde default + getter + `set_use_v3_compositor` command + lib.rs registration + `default_true` all out. No frontend refs. `Settings` has no `deny_unknown_fields`, so a stale `settings.json` with the key deserializes clean. Scope: docs/V2-ELIMINATION-TEARDOWN-SCOPE.md.

---

## 2026-07-18 — GIF-with-edits ported to V3 (commit 5 of the V2-elimination arc)

A GIF of a zoomed/webcam/watermarked recording rendered on the V2 machinery (`zoom_filter_fragment` / `build_webcam_overlay` / `composite()`) then palettegen — the last live consumers besides trim (already ported). GIF now splits by whether it needs a render, before `decide_v3` (which is now MP4-only):

- **Edited GIF** (zoom/webcam/watermark) -> `run_v3_gif`: cicompositor renders at SOURCE res (via the shared `v3_render` factored out of `run_v3_export`), then a single ffmpeg palettegen pass. The GifResolution scale is done by the palette pass's own lanczos, not the compositor — byte-identical scale filter to V2's tail.
- **Plain GIF** (incl. trim-only, downscale-only) -> `run_plain_gif`: one-pass ffmpeg palettegen, BYTE-IDENTICAL to V2's single_input GIF (gated by md5). The GIF analog of the plain `-c:v copy` MP4 fast path — survives teardown independently.

Neither enters `run_edit_pipeline_v2`. The palettegen/paletteuse arg string is unchanged from V2 (`stats_mode=diff`, `dither=bayer:bayer_scale=5`); only the frames feeding it moved (through cicompositor + its ~0.18 bits/px H.264 intermediate).

**The palette-path risk and how it resolved.** The feared failure mode: for a zoomed GIF, V2 fed palettegen its frames in the same pass with no re-encode; V3 adds a full H.264 encode/decode hop (yuv420p 4:2:0 + DCT) before the 256-color quantize + bayer dither, which could band flat gradients. **Owner eye-check (2026-07-18) on the built-to-expose-it content — rebalance.mp4's dark-gray map fields + fine bar charts, zoomed 2x on the charts, V3 vs V2 GIFs + matched full-zoom still-PNGs: PASS.** No banding in either; V3's darks came out cleaner (less dither speckle) and visibly sharper (the backing-scale/Core-Image win carries into the GIF). Red-channel check on the hardest case (saturated reds against dark — deficit dots + pills): no posterization, 123 distinct red levels in V3 (137 V2), edges dither cleanly. **The added H.264 hop cost nothing visible.** Decision: ship the simplest-first intermediate (reuse the 0.18 bits/px render); the bitrate reserve lever is NOT needed and stays unused.

Gate (durable, in edit.rs): `gif_plain_path_byte_identical` (md5 vs V2 for plain/trim/480/720), `gif_v3_edited_valid_and_frame_parity` (valid + correct dims + frame-count parity), `gif_v3_multiseg_drift_caveat` (same Continuity-drop caveat an MP4 gets), `gif_dispatch_routing` (plain->run_plain_gif byte-identical, edited->run_v3_gif). The one-shot eye-check render harness was removed after the verdict — it A/B'd against V2, which teardown deletes; scope + this entry record the result. Scope: docs/V2-ELIMINATION-GIF-SCOPE.md.

Next and last: teardown (commit 6) — delete the V2 machinery + `use_v3_compositor` flag, reroute the plain `-c:v copy` MP4 path + `run_plain_gif` to survive byte-exact.

---

## 2026-07-17 — CLASS: values stored in one coordinate space, consumed in another (backing-scale exposed three)

The 1512->3024 backing-scale capture change surfaced a recurring bug class, logged once here rather than three times: **a value written in coordinate space A and read in space B, correct only because A == B while capture happened to equal the frontend's logical space (both 1512). The moment capture became the 2x backing store, every one broke.** All three shipped silently until backing-scale moved the two spaces apart. The pattern to watch: a spatial value that is NOT a fraction and NOT dimensionless. If a fourth appears, it is this.

The three found and fixed:
1. **Cursor telemetry scale** (RecordingSession.swift) — `video_size` doubled to backing px but the cursor mapping `scale` would have stayed 1.0, halving every zoom-focus fraction (focus drifts top-left). Fixed by `captureGeometry()` returning width/height/scale as one coupled triple + a test that fails if they diverge (commit 27d0e11).
2. **LinkedIn export resolution** (Review.tsx) — the direct-LinkedIn path forced `resolution: "source"`, harmless when Source was a 1512-logical capture, a 4K upload once capture went backing (LinkedIn downscales to 1080p anyway). Fixed to 1080p-supersample (commit f3a692c).
3. **Bubble diameter** (this commit) — logged in logical points, consumed as an absolute pixel diameter against the export screen; correct at 1512, half-size at 3024. Preview and export AGREED WITH EACH OTHER while both wrong — the worst failure mode. Fixed by storing a **fraction** of frame width (`diameter_frac`), like x/y already were, resolved to px against the capture width at export.

**Full sidecar audit (owner-requested), so nobody waits for a fourth to surface:** diameter was the ONLY remaining instance. Everything else is safe by being a fraction, a same-space value, or dimensionless — bubble x/y are fractions; **zoom center_x/y are stored AND consumed in capture-pixel space** (detection reads `video_size`, export/preview divide by the source width — same space, they move together, unlike diameter which crossed spaces); trim/thumbnail are seconds; scale/roundness/opacity/watermark scale_frac are ratios; annotations are dead. No fourth in the sidecar.

## 2026-07-17 — Zoom detection thresholds scaled to capture resolution (step 3 of backing-scale)

Backing-scale doubled telemetry pixels (built-in 1512->3024), but `zoom.rs`'s six trigger/merge thresholds (`DWELL_RADIUS_PX`=150, `DRAG_MIN_PX`=60, `CENTER_MERGE_PX`=300, `POST_CLICK_STILL_PX`=60, `PARKED_BBOX_PX`=8, `JITTER_STEP_PX`=5) are absolute pixels. Same physical motion now spans 2x the pixels, so every threshold effectively HALVED — dwells under-detected, drags over-detected, merges rarer. A behavior change wearing a capture change's clothes, which is why the owner insisted on eye-judgment, not blind rescale.

**Fix:** `detect()` scales the six px thresholds by `video_width / REF_VIDEO_WIDTH` (REF = 1512, the built-in's logical width where they were tuned). A 1512 capture is unchanged; a 3024 backing capture doubles them; detection is resolution-independent going forward. This is fraction-of-screen normalization ("cursor stayed within ~10% of the frame"), the correct basis for on-screen gestures. Centers are untouched (telemetry positions consumed as fractions). Everything else in the detector (fit_scale, gesture floors, all time windows) was already ratio/time-based — audited, not scaled.

**Gate (owner eye, on CFR-smooth renders of the real 3024 recording).** Rendered flat-thresholds vs scaled side by side; the ONLY difference on the real recording was a 19-29s stretch (flat = two punches with a pointless zoom-out/in reset; scaled = one continuous hold). Owner chose **scaled**. The 10s opener and everything else were byte-identical.

**Fixture re-pin (honest split):** the two built-in-class fixtures — 091633 (1470) and 220817 (1512) — are UNCHANGED by the scaling (res_scale ~1.0), proving no regression on built-in recordings. 105816 (1920, EXTERNAL display) shifts (res_scale 1.27, thresholds +27%) in its 122-161s tail + a ~70s center; re-pinned to the scaled output but judged by the MODEL (consistent fraction normalization), NOT by eye — its source video is gone, and the eye-judgeable built-in case checked out on real footage. Owner accepted the model-based re-pin (doesn't have an external 1080p display handy; built-in is the case that matters).

## 2026-07-17 — V3 zoom stutter: diagnosed as idle-skip (NOT load-drop), fixed with compositor CFR

Zoomed V3 exports stuttered after backing-scale. Initial read (WRONG, corrected here): backing-scale's 4x pixels made SCK drop frames under load (measured 29->24 fps). **Actual cause: idle-frame skipping.** The recording engine writes only SCK `.complete` frames (`RecordingSession.swift:675`); SCK sends `.idle` frames when the screen is unchanged, which we discard. On a static dashboard that's ~24 fps with gaps to 333ms. The compositor keys the zoom off each frame's PTS (`zoomAt(segs, t)`), so across an idle gap the zoom lurched ~10x a normal step — the stutter. The compositor preserved the VFR 1:1.

**It is NOT a bottleneck and NOT a backing-scale cost — proven:** median frame interval is 33.3 ms = full 30 fps DURING active content (4K30 keeps up); 44/52 gaps >100ms had <10px cursor movement (screen genuinely static); pixel format is already efficient YUV biplanar (not BGRA); the callback does no inline encode (append enqueues in microseconds). So backing-scale carries no hidden frame-rate cost, and the sparse-during-idle capture is correct (it faithfully sampled a static screen), not broken.

**Fix (compositor CFR, main.swift).** Render on a fixed-fps grid instead of 1:1 with the VFR source: for each output tick `tOut = i/fps`, composite the source frame current at `tOut` (held across idle gaps) with `zoom(tOut)`, stamp a regular PTS. So the zoom animates in even 1/fps steps over a held frame during a gap — smooth camera over a momentarily-static screen (a content freeze during a gap is inherent to the dropped capture and separate). `fps` floored at 30 because `nominalFrameRate` under-reports on an idle-skipped VFR file (reported 24 on a 30-target recording) and a grid below the active peak would subsample real motion frames. `alwaysCopiesSampleData = true` so a held frame survives the next read. Verified on the real 3024x1964/46.6s recording: 1399 frames = round(46.62x30), every interval 33.33ms, zero gaps, video dur == audio dur (46.633s). Owner-judged before/after: stutter gone. Cost ~1.2-1.3x export time (the idle-backfill frames; they encode near-free as duplicates).

**Heartbeat ceiling — DO NOT crank it (this is the note so nobody does).** The capture's idle heartbeat (`RecordingSession.swift:361`) fires every 200ms (~5 fps) and dups the last frame — it exists for A/V sync (keep video from falling behind audio during idle), NOT for motion smoothness. It CANNOT be raised toward 30 fps to make the capture itself CFR without first solving the late-frame-PTS race the code already flags at `:54-57`: a real SCK frame arriving with a PTS below a just-emitted heartbeat dup flips AVAssetWriter to `.failed`. At 200ms the race is rare; at 33ms it is constant. A 15fps middle ground was considered and **skipped entirely** — not needed, because the only consumer that plays the raw capture, the review window, applies zoom via a `requestAnimationFrame` CSS transform off `video.currentTime` (`Review.tsx:2337`), fully decoupled from capture fps, so review is already smooth. The CFR fix lives at export; the capture stays sparse-but-correct.

## 2026-07-17 — Backing-scale (2x Retina) capture: SHIPPED steps 1-2; 1080p-supersample is the likely default (owner deciding)

The "why does Screen Studio's zoom look sharper" answer was capture-side: we captured at LOGICAL resolution (SCDisplay.width returns points on macOS 26; the old scale collapsed to 1.0), so every zoom upscaled pixels that were never captured. Greenlit after a spike proved the thermal win survives 4x pixels (4K V3 = 0.092 CPU-s/s vs V2's 1.62 — media-engine-bound, not CPU-bound; cpu/wall drops 0.39->0.22 at 4K). Building gated, in owner's order: (1) capture change, (2) bitrate, (3) zoom thresholds, (4) bubble padding.

**Step 1 SHIPPED (27d0e11): capture at backing resolution.** `CGDisplayCopyDisplayMode(pixelWidth/width)` gives the real per-display 2x; `captureGeometry()` returns width/height/cursor-scale as ONE coupled triple so they can't diverge (the silent "focus drifts top-left" bug). All three branches (display/window/area) through it. GeometryTests (swift test, new target, 4/4). **SCK really delivers backing detail — confirmed, not assumed:** a real 1512x982-logical display captured 3024x1964; the cursor sidecar video_size matched (3024x1964, samples in doubled space = lockstep held in production); and a within-image control showed the native capture differs from its logical band-limit by **11.6 dB more** than an already-band-limited image does (PSNR 31.6 vs 43.2) — an upscale would show ~0 gap. Owner's eye on a dense dashboard: numerals cleaner, dock icons show specular/gradient detail the logical capture averaged flat ("what makes a recording feel cheap without being able to say why").

**Step 2 SHIPPED (this commit): resolution-proportional bitrate.** Flat 8 Mbps starved 4x the pixels (0.045 bpp). Replaced with a constant **0.18 bits/pixel** (the density 8 Mbps already encoded at 1512x982x30 logical) x actual pixels x fps, in BOTH the capture (RecordingSession.swift) and the V3 compositor output (main.swift, keyed off OUTPUT dims). Auto-derives ~32 Mbps at a 3024x1964 capture and ~13 Mbps at a 1920x1246 supersampled 1080p export. On REAL screen content VideoToolbox ABR undershoots hugely (32M target -> ~4.6M actual at 4K, ~3.2M at 1080p), so the higher ceiling costs little on dashboards — it only protects dense content. V2 export paths (edit.rs/composite.rs -b:v 8M) NOT yet updated — V2 is the rarely-hit fallback; a follow-up (composite.rs is in legacy_args_pinned, needs a deliberate re-pin).

**1080p-supersample is likely the new default export (OWNER DECIDING).** Measured on the real 3024x1964 / 25.9s capture (median of 3, identity): 4K export 7.1s wall / 15MB / 35MB-per-min; **1080p-supersample 3.1s wall / ~10MB / ~24MB-per-min — 2.3x cheaper wall than 4K** (encode is the cost; 1080p encode is cheap) and, crucially, **visibly sharper than the logical path** (supersampling real 3024 detail down to 1920 beats upscaling 1512 logical detail — owner-visible on numerals + icons). Rationale: LinkedIn (owner's main destination) caps at 1080p anyway, so capture-at-backing + export-at-1080p is sharper than the old native-logical-1080p AND cheaper than shipping 4K. This is the "capture high, deliver 1080p" supersampling default. Not yet wired as the UI default resolution — owner confirms first.

**Remaining:** owner picks the default export resolution (1080p-SS recommended); step 3 (zoom detection thresholds — absolute-px, halve at 2x telemetry; own gated phase, three pinned fixtures re-judged BY EYE, not just rescaled); step 4 (bubble PADDING_PX absolute -> relative); V2 bitrate follow-up.

## 2026-07-17 — Reclaimed fallbacks 3 (downscale) + 5 (webcam-no-zoom) from V2 into V3 (BUILT)

Two of the v1-switchover fallbacks are now first-class V3 paths. Owner priority: these are the two most likely to be hit while cutting real demos, both low-risk, no new timing gate. Trim (1) stays on V2 (its own phase when/if the toast fires often); GIF (2) stays on V2 (new Swift code, not urgent). Fallback 4 (annotations) stays dead-by-construction; 6 (V3-error safety net) and 7 (multi-segment webcam) stay as fallbacks.

**Fallback 3 — downscale. Was SCOPE, not a technical limit.** The V3 compositor already Lanczos-downscales internally (zoom, watermark, bubble); it just had no output-size knob — output W/H was taken from the source `naturalSize` and hardcoded into the writer/adaptor/render bounds. Fix: `run_v3_export` computes even, aspect-matched output dims (`v3_output_dims`, mirroring V2's `mp4_scale` `-2:480`/`-2:720`/`'min(iw,1920)':-2`) and passes `OUTPUT_WIDTH`/`OUTPUT_HEIGHT`; `main.swift` appends ONE terminal `CILanczosScaleTransform` to those dims AFTER every overlay (exactly where V2's `mp4_scale` sits), then renders to the smaller buffer. Absent env -> output == source, byte-for-byte the old Source path. This is the fix for "720p slower than 1080p": V2's 4x oversample is source-sized, so a smaller output only ADDED a scale stage; V3 renders once at source and downscales once, and full-res 720p→V3 skips the oversample entirely. Verified: 1280x720 → P480 yields 854x480 (== V2's `-2:480`), 709-tagged, audio present.

**Fallback 5 — webcam-no-zoom. Was SCOPE, not a gap (the audio question resolved).** The worry was that V2's no-zoom `composite()` audio `itsoffset` might be a real webcam-sync requirement that V3's no-shift mux would get wrong. It is not: that `itsoffset` only drops the generic SCK mic-init leading gap (`audio_shift` = the screen mp4's audio `start_time`, 0–70ms), which is unrelated to the webcam. Every zoom export already ships via the single-input path WITHOUT that correction and reads as in-sync, so V3's mux matches what's already accepted. The actual webcam A/V sync is on the VIDEO side (`WEBCAM_LEAD_MS`/`tpad` in V2, `BUBBLE_LEAD_FRAMES` in V3, already replicated). The V3 compositor renders empty zoom segments as a static full-frame + bubble (no-op, not a failure). Fix: drop the `has_webcam && !has_zoom` guard in `decide_v3`. Only observable delta vs the old V2 path is ≤70ms of retained mic-init lead — identical to every zoom export.

**Routing note vocabulary shrinks.** `decide_v3` no longer emits the `"<res> downscale"` or `"webcam without zoom"` V2-fallback toasts (both are V3 paths now). Remaining visible fallbacks: `trimmed export`, `sidecar has N annotation(s)`, `webcam has N segments`, `V3 error: <msg>`. `Mp4Resolution::label()` removed (its only caller was the downscale note).

**Verification:** lib suite 45/0. `v3_decision_table` updated (downscale + webcam-no-zoom now assert `run`, deliberate). New `v3_downscale_and_webcam_no_zoom_exports` spawns the real cicompositor for both paths (dims/tag/audio). `legacy_args_pinned` + all byte-pins intact. No new VFR-truncation risk: V3 pulls source frames 1:1 with source PTS (unlike V2's zoompan CFR model — defect #2 above), so downscaled V3 exports don't truncate.

## 2026-07-17 — V2 defect #2: VFR truncation freezes the last ~8s of downscaled/trimmed zoom exports (FIXED)

**V2 export truncation bug (found cutting real videos; second V2 defect after the color-tagging one at 2026-07-16).** A zoomed export routed to V2 — i.e. a downscale (720p/480p) or a trimmed export, since full-res zoom exports go to V3 — froze on the last ~8 seconds: the video stream ended early and the final frame held while audio kept playing. **Root cause:** `zoom_filter_fragment` (`edit.rs`) runs `zoompan`, which has no VFR passthrough and emits at its own `fps=30`, but the screen source is variable-frame-rate (~29fps, SCK caps at 30 via `minimumFrameInterval` and drops frames under load). zoompan's frame-count model assumed 30fps input against a shorter VFR reality, so the re-encoded zoom video came out shorter than the audio track and the tail froze. **Fix:** prepend `fps=30` to the zoom fragment so the VFR source is conformed to CFR30 *before* zoompan (one line at `edit.rs`; mirrors the identical `fps=,scale=` VFR-conform idiom already used by the GIF tail). Single shared call site (`edit.rs:1947`), so the fix covers every V2 zoom export — downscale, trim, and full-res-with-flag-off.

**No deliberate test re-baseline was needed (corrects the going-in assumption).** The fix was expected to trip `legacy_args_pinned`, but that test byte-pins the `composite()` webcam-overlay pipeline (`tpad`/`hflip`/`alphamerge`/`overlay` → `composite.mp4`), which contains no `zoompan` — nothing in the crate byte-pins the zoom fragment string. Full lib suite 44/0 after the fix, `legacy_args_pinned` still green. V3 path never had the bug (it does a 1:1 frame pull, not zoompan). V2 stays as the runtime safety net; this removes a truncation defect from that net.

## 2026-07-17 — Audio NR: macOS Voice Isolation ON + Zeigen RNNoise OFF (owner's setup)

Settled after owner A/B testing. Owner keeps a mechanical keyboard next to the laptop and runs **macOS Mic Mode = Voice Isolation** essentially always. That mode is applied at capture and reaches Zeigen's `AVCaptureSession` mic stream.

**Decision:** for owner's setup, **Voice Isolation ON (macOS) + Zeigen's own noise reduction OFF** (`NrLevel = "off"`, so `settings.rs::noise_reduction_mix` returns None and no `arnndn` pass runs). Do NOT rip out RNNoise — keep it as the off-by-default toggle it already is.

**Why (measured, not assumed):**
- **Don't double-process.** The old default `NrLevel = "med"` meant Voice Isolation ducked the audio in real time, then RNNoise ran again over the hollowed signal — worse artifacts (audible voice clipping on talk-and-type overlap). Turning Zeigen NR off removes the second pass; talk → pause+type → talk now records clean.
- **RNNoise is the wrong tool for keyboard/mouse.** A/B: at Med and High (macOS Standard) typing was clearly audible; High filtered marginally more than Med but nowhere near Voice Isolation, which removed typing AND mouse clicks entirely. Root cause: RNNoise is a **stationary/broadband** model (fan, hiss, hum); impulsive transients (clicks) pass through. Voice Isolation is transient-aware ML source separation. So "crank NR to High" is NOT a keyboard fix.
- **RNNoise's niche for owner is narrow** — quiet-room, no-typing recording with steady hiss. A nicer mic doesn't change this (may pick up MORE keyboard); Voice Isolation stays the transient tool regardless of mic.

**Rejected:** making Voice Isolation the app's suppressor (apps can only READ mic mode, not set it — non-deterministic, hostage to a Control Center toggle) and any "nudge to Standard" prompt (wrong-shaped — owner wants suppression, so it'd nag every time). A future "Auto" mode (read active mic mode, skip RNNoise when Voice Isolation is active) was considered and **parked** — the persistent NR toggle already covers the steady state plus the occasional wildcard flip.

**Residual edge:** exact talk-and-type overlap still ducks the voice slightly under Voice Isolation (real-time gate can't separate a keystroke landing on a syllable). Rare in practice; the one-off escape hatch is Mic Mode → Standard + Zeigen NR → Med for that session.

## 2026-07-16 — Auto-load suggested zooms at review-open: APPROVED + planned (not yet built)

Owner trusts the C.1 zoom detector now (tuned, judged, better than Screen Studio) — the "button-only until it earns it" gate (ZOOM-LAYER-PLAN) is lifted. Auto-populate suggestions on review-open. **Reasoning:** the copy-path concern is solved by making the escape hatch one click — a "Clear all zooms" button. Common case (owner always wants zooms) becomes free; rare case (plain `-c:v copy` export) is one click back. The friction was backwards — owner was clicking Suggest every time for the thing they always want. With V3 default, the zoomed re-encode is cheap, so defaulting to zooms costs little.

**Shape (approved, resume here — NOT built):**
- Auto-load effect: runs ONCE at review-open (ref-guarded mount effect) when `sourcePath` + `duration` ready, sidecar loaded, and `zoomSegments` empty → calls the existing `suggestZooms` (silent on no-telemetry) → folds the result into the loaded `snapshot` baseline + persists immediately.
- "Clear all zooms" button in the Zoom accordion → `setZoomSegments([])` + deselect.
- No Rust changes (`suggest_zooms` command exists; no new sidecar field).

**Q1 — three wrinkles (only one real):**
1. **dirty/"— edited" baseline (real).** Zooms load into `snapshot` (last-saved baseline), then auto-load mutates `zoomSegments` after → `currentState != snapshot` → header shows "— edited" on open before the user touches anything. Fix: fold auto-loaded zooms into `snapshot` so they read as the default; then a Clear correctly shows "— edited". Also persist the auto-zooms immediately (not just via debounce) since the export reads the sidecar.
2. **Async timing.** `suggest_zooms` needs sourcePath + duration + cursor telemetry; lane populates a beat after open; "no telemetry" must be SILENT (no notice spam per open).
3. **Default export re-encodes** (zooms present) instead of `-c:v copy`. Deliberate — Clear-all restores copy; cheap under V3.

**Q3 — once, and structurally can't re-run.** Each recording gets exactly ONE review window (`review-<stamp>`, created at finalize); the app never reopens recordings. So a mount-time auto-load runs once and a Clear stays cleared with NO persisted flag. Code comment added at `suggestZooms`: IF reopening is ever added, a persisted "already-suggested" flag becomes necessary (empty zoom track = absent field / deleted sidecar, so "never suggested" and "cleared" are indistinguishable without it).

**Q2 — accordion shape (RESOLVED).** Slims but stays (the per-zoom Scale slider is the one control not on the timeline lane — its reason to exist). KEEP Scale (when selected), ADD "Clear all zooms", RENAME "Suggest zooms" -> "Re-suggest" (regenerate), **RETIRE "Add zoom at playhead"** (owner, 2026-07-16 — the timeline click-to-add / 2b covers it). Final section = Re-suggest + Clear-all at top, Scale when a zoom is selected.

## 2026-07-16 — Bubble shadow LOCKED: offset-down-right drop shadow (model history + params)

The V3 bubble depth (flagged in the entry below) is shipped. Final model + the dead ends, so nobody re-derives them.

**Shipped model (main.swift `elevated`, now the V3 DEFAULT):** a same-size silhouette, offset DOWN-RIGHT, moderately blurred. Params (fractions of diameter d): **blur 0.04·d, offset 0.05·d down + 0.05·d right, alpha 0.48.** Composited under the opaque bubble so the top-left is fully occluded (no halo) and only the bottom-right escapes → reads as a lit object. Calibrated by pixel measurement to a PowerPoint "offset bottom-right" reference: escape ~0.105×D on right+down, ~0.39 darkening on white, ~0 on left+up. `PADDING_PX` bumped 24→30 (V2 composite.rs + V3 main.swift + preview BUBBLE_ZONE_PADDING_PX, in sync) so the ~25px escape has full room instead of clipping 1px at the corner. Preview box-shadow mirrors it (set imperatively in BubbleLayer's effect so it scales with cssDiameter). Rust `build_v3_bubble_assets` needed NO change — its silhouette is already same-size d.

**Model history — two dead ends (don't repeat):**
- **Enlarged silhouette (silhouette > bubble) = WRONG.** It fixed an earlier washout but rings the object on every side including the top — a halo, no offset read. A silhouette larger than the bubble is not offset-able into a drop shadow.
- **blur > bubble radius = WASHOUT.** A big Gaussian (blur 0.4–0.6·d, i.e. > the 0.5·d radius) spreads the silhouette's mass over a huge area and collapses the peak alpha from ~1.0 to ~0.3 before alpha applies. Result: faint, and levels indistinguishable (measured: "light" +24.7 vs "heavy" +29.8 darkening — same). Proven via a sanity render (alpha 0.9, blur 0.15·d) that darkened +50–72, confirming the pipeline was fine and the blur model was the bug.
- **Why blur 0.04·d is NOT too small (it will look wrong to a reviewer):** it's the CI Gaussian RADIUS on a SAME-SIZE silhouette, under the bubble radius so the peak survives; combined with the 0.05·d offset it produces the measured 0.105×D escape / 0.39 darkening that matches the reference. Bigger blur here re-introduces the washout. Do not "fix" it upward.

**Harness divergence is now REAL and BY DESIGN.** `harness/build_bubble_ab.py` compares V3 vs V2; V3 now ships the offset shadow, V2 keeps its flat gblur shadow, so the bubble + shadow_band region diffs diverge intentionally. This is NOT a regression and NOT a V2-parity gate anymore (re-baselined + noted in the harness header). Mask/placement (mechanical) and screen-anchoring under zoom still hold and stay checked.

## 2026-07-16 — Bubble depth: V3 will DELIBERATELY depart from V2 (harness divergence is BY DESIGN)

Owner, real use: the webcam bubble reads flat / "pasted on top" rather than floating above the screen. NOT a regression — V2 had the same flat treatment; V3 inherited it by faithful port (parity did its job). Current treatment (both preview `boxShadow: 0 8px 24px rgba(0,0,0,0.22)` and export composite.rs gblur σ=0.075·d, offset=d/30, α=0.22): a single tight soft drop shadow, hard circular edge, no rim.

**DECISION: fix it in V3 as a deliberate departure from V2.** Treatment TBD — owner judges by eye (candidate levers: larger/softer ambient shadow + a small tighter contact shadow, more vertical offset, and/or a subtle bright rim on the bubble edge). Not chosen yet.

**HARNESS IMPLICATION (flagged so it doesn't trip later as a mystery regression):** once this lands, `harness/build_bubble_ab.py` + `spatial_diff.py` will show INTENTIONAL divergence from V2 in the `bubble` and `shadow_band` regions. The V2-parity bubble A/B is NO LONGER the gate for the bubble — re-baseline that harness to the chosen V3 look (or retire the V2 comparison for the bubble region). Do not read the divergence as a regression. The bubble's other invariants (screen-anchored under zoom, A/V lead) still hold and stay gated.

## 2026-07-16 — Trim phase SCOPED + PARKED (not greenlit); switchover covers the typical export

**Usage correction (owner).** Earlier concern that trim dominates real exports was based on bad self-reporting — the heavy trimming was TESTING. Real-world trim is an occasional tail-end cut, not every export. So the untrimmed-only v1 switchover DOES cover the typical export (screen + webcam + a couple zooms, untrimmed), and the original default-on recommendation stands. Trim staying on V2 costs little in practice. Owner will rebuild and watch the "rendered via V2 fallback: trimmed export" toast; if it's rare (expected), the trim phase stays parked indefinitely. Greenlight only if that toast turns out to fire often.

**Trim phase scope (for when/if it's ever greenlit — don't re-derive).** V2's trim is entangled with exactly the three things V3 touches, so it is NOT "just an -ss/-to copy pass":
- **Right approach: teach the compositor a trim window (`TRIM_IN`/`TRIM_OUT`).** It reads all frames, emits only those in `[trim_in, trim_out]`, resets output PTS to 0. Keeps it to ONE encode and stays frame-accurate. Zoom can then stay keyed off original PTS (no per-segment shift needed), or shift segments by `-trim_in` if the compositor resets its clock.
- **The trap: a `-c copy` pre-trim pass.** Keyframe-accurate only — the cut can land up to a GOP (~1-2s) off. V2 is frame-accurate because it re-encodes with `-ss/-to` before `-i`. Matching that with a pre-pass would need a re-encode (eats the perf win); the compositor-window approach avoids it.
- **Risk concentrates in (b), the webcam lead × trim.** V2 does NOT trim the webcam at `trim_in`; it trims at `trim_in - 105ms` (`wc_skip = (trim_in - lead).max(0)`, `pad_lead = (lead - trim_in).max(0)` in build_webcam_overlay). So the webcam's trim offset differs from the screen's by the WEBCAM_LEAD_MS. A naive `-ss trim_in` on the webcam desyncs the bubble ~3 frames at the cut. The lead logic shipped in this switchover (`BUBBLE_LEAD_FRAMES`) assumes an UNtrimmed start and would need to fold in the trim offset.
- Other two interactions (lower risk): (a) zoom segments are in original time — V2 shifts by `off=trim_in`; V3 shifts or the compositor honors original PTS. A zoom straddling `trim_in` must render mid-ramp / fully-in at t=0, not restart. (c) audio mux must `-ss/-to` the SCREEN audio to the same window (sample-accurate) and stay locked to the trimmed video.
- Size estimate: comparable to the bubble+lead work in this switchover — compositor change + Rust plumbing + trimmed audio mux, most risk in (b).

**Gate (prove trimmed V3 == trimmed V2):** (1) frame accuracy — trimmed V3 frame 0/last match the source frames at trim_in/trim_out (SSIM/PSNR, and vs V2 frame 0); the thing a copy-trim silently gets wrong. (2) duration within one frame of the window and of V2. (3) bubble A/V sync across the cut — step-function method (as used for the lead) at t=0, for BOTH `trim_in > 105ms` and `trim_in < 105ms`. (4) zoom straddling trim_in renders correct partial scale at t=0 (scale-vs-time curve vs V2). (5) audio lipsync + length. (6) re-run the CPU/wall perf gate ON trimmed content (the trim handling is new cost) — confirm the <=60% win holds.

## 2026-07-16 — V3 switchover LANDED (wired + verified, default-on)

The wiring from the entry below is implemented and committed. V3 is now the default export path for eligible exports; V2 is the visible fallback.

**Shape as built (two corrections to the plan below):**
- Seam is NOT an in-body branch at `edit.rs:867`. `run_edit_pipeline` is a thin wrapper; the entire old body moved VERBATIM to `run_edit_pipeline_v2` (untouched). Wrapper: `decide_v3(use_v3_compositor(), ...)` -> on `Run` try `run_v3_export`, on its `Err` log + fall through to `_v2`; returns `PipelineReport { route_note }`.
- Debug cicompositor path is NOT `compositor-engine/cicompositor` "already committed" — that binary is **gitignored**. `build.rs` swiftc-compiles the compositor to the recording-engine scratch (`target/recording-engine-build/cicompositor`) and stages `binaries/cicompositor-<triple>`; the debug runtime resolves the scratch output (mirrors `engine_binary_path`). Verified V3 still runs with the local gitignored copy moved aside.

**Fallback note is specific (owner requirement).** `SaveResult.route_note` -> Review.tsx toast, "rendered via V2 fallback: <trigger>": `trimmed export` / `<res> downscale` / `sidecar has N annotation(s)` / `webcam has N segments` / `webcam without zoom` / `V3 error: <msg>`. GIF, flag-off, and the plain `-c:v copy` path are deliberately SILENT (self-evident, not fallbacks).

**Fallback #4 (legacy sidecar with annotations) is DEAD BY CONSTRUCTION, not merely rare.** The app does not open existing recordings — the export path only ever runs on a freshly-recorded session, and annotation-writing was removed when Phase 3 was scrapped, so a live sidecar never contains annotations. `sidecar.annotations` is therefore always empty in practice and this branch never fires today. The predicate + code stay as INSURANCE for a future "open existing recording" feature; if that ever lands, this is a live path again. Until then, nobody should treat it as one worth maintaining. (Code comment at the check in `decide_v3` says the same.)

**7th fallback added + owner-approved: multi-segment webcam -> V2.** A Continuity drop spawns `webcam-01.mp4`…; cicompositor takes a single `BUBBLE_WEBCAM`, concat is untested new code, and `segment[0]` would drop footage — so 2+ segments route to V2 (named note). Single-segment (built-in/USB, the Phase-4-gated common case) stays on V3. Conservative reading of "no untested code in the switchover commit."

**Verification (all pass):** unit `v3_decision_table` (flag-off + all 7 fallbacks + exact notes, pure — flag is a param so no settings.json needed); `v3_export_produces_tagged_mp4_with_audio` (real cicompositor + audio mux; asserts 709 transfer tag = the V2-tagging-bug discriminator, source dims, audio present); copy path byte-exact via existing `empty_zoom_stays_on_video_copy_path`; V2 regression tests repointed to `_v2` and green; full lib suite 44/0; `legacy_args_pinned` + mask/shadow byte-pins intact. Bubble lead parity (step-function A/B, webcam flips at frame 10): V2 `tpad=0.105` flips at output frame 13, V3 `BUBBLE_LEAD_FRAMES=3` flips at 13 (exact), V3 lead=0 at 10 (proves the lead is needed). Spatial bubble parity unchanged from Phase 4 (only the temporal pull was touched).

**Turn it off:** settings.json `use_v3_compositor: false` (or the `set_use_v3_compositor` command) — next export runs V2, no rebuild. `git revert` of this commit restores V2-default.

---

## 2026-07-16 — V3 switchover: v1 scope AGREED (option 1) + wiring plan (NOT yet implemented)

All Phase 6 gates passed (entries below) → switch V3 to default. This records the agreed v1 scope and the wiring plan. **The wiring is NOT yet implemented — no code written; investigation was in progress when context was cleared. Resume from here.**

**Escape hatch (owner-approved), three layers:**
1. Runtime flag `use_v3_compositor` in settings.json, default **true**. Flip to false -> next export runs V2, no rebuild.
2. **Automatic fallback, made VISIBLE (owner requirement — not silent):** if V3 fails, log a line AND surface a note in the export result/UI ("rendered via V2 fallback: <reason>"), then run the existing V2 path. A V3 failure costs a slower export, never a lost recording.
3. `git revert` of the single switchover commit restores V2-default.

**v1 routing — V3 engages ONLY for:** untrimmed, mp4, Source-resolution (no downscale), re-encode exports with zoom and/or webcam bubble and/or watermark, and an empty annotations track.
**Falls back to V2 (visibly) for:** trimmed exports; GIF; non-Source resolution downscale (`mp4_scale`); any legacy sidecar with annotations (V3 dropped annotation rendering, V2 still has it); webcam-WITHOUT-zoom (that path is the two-pass `composite()` which needs an audio itsoffset shift — out of v1 scope); and any V3 failure. The plain non-zoomed `-c:v copy` fast path is UNTOUCHED (V3 gated on `!mp4_video_can_copy`).

**Why option 1 (trim -> V2) over option 2 (add a pre-trim pass):** every Phase-6 number and blind judgment covered untrimmed re-encodes with zoom/bubble/watermark — that is exactly what V3 was gated on. A pre-trim pass is untested new code; the owner refused to land it in the same commit that flips the daily-driver default. Trimmed exports staying on V2 cost nothing (same speed as today). If real use shows trim dominates, option 2 becomes its own phase with its own gate.

**Wiring plan (resume here — all file:line from the export-path map):**
- Seam: branch at the top of `run_edit_pipeline` (`edit.rs:867`). Compute `v3_eligible` (predicate above), and if `use_v3_compositor() && v3_eligible`, `match run_v3_export(...) { Ok => return Ok, Err(e) => { log+surface; fall through to existing V2 code } }`. V2 code below stays literally untouched.
- Eligibility inputs: mp4 + Source-res (mirror `mp4_scale` calc, `edit.rs:1200-1220`, must be None), `sidecar.trim` normalized untrimmed (`edit.rs:1227-1234`), `sidecar.annotations.is_empty()`, `has_zoom = !zoom_keyframes_to_segments(&sidecar.zoom).is_empty()`, `has_webcam = !webcam_segments.is_empty()`, watermark present; and NOT(has_webcam && !has_zoom).
- `run_v3_export`: (a) locate `cicompositor` binary — mirror `engine_binary_path()` (`engine.rs:159-175`): release = next to app exe, debug = `compositor-engine/cicompositor` (already built, committed). (b) render bubble mask+shadow PNGs by reusing `composite::build_webcam_overlay` (`composite.rs:636`) or making `render_alpha_mask`/`render_shadow_source` (`composite.rs:437,463`) `pub(crate)`. (c) convert `sidecar.zoom` (ZoomKeyframe, center in source px) -> cicompositor `ZOOM_SEGMENTS` JSON `{start,end,scale,ramp,cxf,cyf}` where cxf=center_x/W, cyf=center_y/H (center fractions, top-origin), ramp=`ZOOM_RENDER_RAMP_S`=0.6. (d) spawn `cicompositor <screen> <video_only.mp4> identity` with env ZOOM_SEGMENTS, BUBBLE_WEBCAM/MASK_PNG/SHADOW_PNG/DIAMETER/ZONE/SHADOW_ALPHA, WATERMARK_PNG/CORNER/SCALE_FRAC/OPACITY, and **BUBBLE_LEAD_FRAMES** (see next). Check `status.success()` + output non-empty. (e) mux audio: `ffmpeg -i video_only.mp4 -i <screen> -map 0:v -map 1:a? -c:v copy <arnndn -af> -c:a aac -b:a 192k -movflags +faststart <output>` — audio is the SCREEN source's, arnndn via `audio_nr_filter()`, NO itsoffset (single-input path doesn't shift).
- **Webcam A/V lead (MUST add to `main.swift` + verify):** V2 freezes the first webcam frame for `WEBCAM_LEAD_MS = 105ms` (`composite.rs:76`, `tpad=start_duration=0.105:start_mode=clone`) so the bubble is in sync from t=0. cicompositor does a naive 1:1 pull — add `BUBBLE_LEAD_FRAMES` env = round(0.105*fps) (~3 at 30fps): for screen frames `i` where `i==0 || i>leadFrames` pull the next webcam frame, else reuse frame 0 (i.e. show webcam frame `max(0,i-lead)`). **Verify bubble sync parity vs V2 on the harness before committing.**
- Bundling: mirror `recording-engine` sidecar — `build.rs` compiles the compositor to `binaries/cicompositor-<triple>`, add `"binaries/cicompositor"` to `externalBin` in `tauri.conf.json`.
- Settings: add `use_v3_compositor: bool` (`#[serde(default=default_true)]`, Default true) to `Settings` (`settings.rs:11`), a free-fn `use_v3_compositor()` mirroring `noise_reduction_mix()` (`settings.rs:98`), and a `set_use_v3_compositor` command registered in `lib.rs:826`.
- **Verify all THREE directions before the single commit:** (1) real re-encode export runs V3 with flag on, (2) flag off routes V2, (3) plain non-zoomed `-c:v copy` untouched. Plus harness parity of the V3 export vs V2 (bubble sync + overlays within floors). No real scratch recording exists to test against (they're transient) — construct a synthetic recording (sources/ dir with screen.mp4 + webcam-00.mp4 + a sidecar JSON with zoom/bubble/watermark) and run the actual Rust pipeline functions on it.

## 2026-07-16 — Phase 6 ALL GATES PASS → switch V3 to default

Sustained thermal run (205s non-repeating clip, 36 varied zooms + bubble + watermark, 3 reps), owner-measured:
- **V2: ~90s wall, ~355s CPU, 366MB** (consistent across 3 reps).
- **V3: ~23s wall, ~18s CPU, 56MB** (consistent across 3 reps).
- V3 = **~5% of V2 CPU, 3.9x faster wall, 6.5x less memory.**

**Caveat (owner, important): the sustained thermal test ran on the MacBook Pro, NOT the fanless Air.** The Pro has fans (V2 barely audible, V3 quieter), so fan/throttle behavior on the *target* fanless machine is technically UNTESTED. The ~20x CPU delta makes the thermal claim near-certain, but if a fanless-Air throttle issue ever appears, this is the untested assumption to revisit.

**Gate verdict (owner): ALL PASS** — CPU (5% << 60%), wall-time (26% << 60%), tripwires green, quality (V3 visibly cleaner on edges), thermal (near-certain via CPU delta, Pro-not-Air caveat noted). → Wire V3 into the Rust export path behind a runtime flag and flip the default to V3. V2 path stays intact as the escape hatch.

## 2026-07-16 — Phase 6 standalone gate PASS; found a V2 export tagging bug

Standalone perf gate (21.4s 1080p dashboard, 3 zooms + bubble + watermark), median of 3:
- **CPU-time V3 = 4.3% of V2** (1.50s vs 34.73s) — clears the <=60% bar hugely (the thermal thesis on paper).
- **Wall-time V3 = 31.9% of V2** (2.55s vs 7.99s) — clears the <=60% bar (3.1x faster).
- Tripwires green: frame count matches; V3 atoms 709/tv/yuv420p complete; bubble box dE 0.60, watermark dE 0.41 (within floors); zoom-peak SSIM ~0.98.
- Quality (owner eye): V3 visibly cleaner on edges (KPI glyphs, chart diagonals, table text) — the ringing/lanczos win, real and tag-independent.

**V2 export tagging bug (found via the quality A/B — worth knowing even as we move off V2).** Owner saw V2 as washed-out / lifted-blacks vs V3. Measured: it is NOT a pixel difference — stored dark-region Y is identical (30.00 both; full-frame 39.5 both). It is **tagging**: V2's H.264 output drops `color_primaries` and `color_transfer` (writes only matrix=bt709), so a player that guesses the transfer displays it wrong. **All three real `~/Movies/Zeigen` exports checked have the same `transfer=unknown, primaries=unknown`** — so V2 has been shipping mis-tagged files, not just the harness. V3 tags all three correctly. Re-tagging V2 with `h264_metadata` bsf (VUI rewrite, no re-encode, pixels unchanged) restores correct interpretation. Fixing V2's tag-writing is a separate V2 concern; V3 does not have the bug.

**Remaining before switchover:** owner re-confirms quality on the re-tagged apples-to-apples pair (edge win is tag-independent so it should hold), then the Air thermal test (kit built: `~/Desktop/zeigen-thermal-kit/`). Only if both pass: wire V3 into the Rust export path behind the flag + flip. Nothing wired or flipped yet.

## 2026-07-16 — Phase 6 perf gate: AGREED BARS (locked with owner before running)

The gate V3 must clear to switch over. All hard unless noted. Scope: re-encode exports only (zoom/overlay recordings); plain non-zoomed saves keep V2's `-c:v copy` fast path and are out of scope.

1. **CPU / thermal proxy (hard):** V3 video-stage CPU-time (user+sys, `/usr/bin/time -l`) **≤ 60% of V2's**. This is the real reason to switch (V2's 4x lanczos oversample is CPU-heavy; V3 is GPU + VideoToolbox).
2. **Wall-time (hard, with a judgment band):** V3 video-stage wall-time **≤ 60% of V2 = pass**. **60–100% = report, owner judges** whether the CPU win carries it (NOT an automatic fail). **≥ 100% = fail.** 0.98x does NOT count as a pass — a rewrite that isn't materially faster on zoomed content is a CPU-only rewrite, which is not the claim.
3. **Air thermal test (hard, OWNER-RUN, not optional — it is the point):** owner exports a LONG recording on the fanless Air with V3 (and V2 for comparison) and reports fan spin-up / throttle. If V3 spins the fans the way V2 does today, the CPU-time number didn't buy what it claimed. **Sequenced AFTER the standalone numbers look good**, so it's only spent on something already promising on paper.
4. **Quality (hard, owner eye):** blind real-export A/B, **V3 ≥ V2**, no visible regression (cleaner zoom edges expected).
5. **Correctness tripwires (hard, mechanical — all must pass):** color atoms 709/tv/yuv420p; bubble+watermark bboxes within floors (dE ~1.1 / 0.55); zoom trajectory aligned; frame count matches; audio present + synced.

**Sequence:** standalone measurement (1, 2, 5) + quality A/B (4) FIRST → owner judges → Air thermal (3) → only if ALL pass, wire V3 into the Rust export path behind the flag and flip the default in one commit. **Do NOT wire or flip before the owner has seen the numbers and judged quality.**

**Test recording:** CONSTRUCTED fresh (not one of the owner's old recordings — owner wants to know exactly what's in it), shown to owner for approval BEFORE building: screen + webcam, a couple of zooms, bubble + watermark on.

## 2026-07-16 — Phase 4 DONE (webcam bubble + watermark). Next = Phase 6 (perf gate + switchover)

Both screen-anchored overlays ported to V3 and owner-judged **pass** (blind A/B, indistinguishable from V2). Watermark dE 0.55; bubble dE 1.09 after a color fix (below). Both hold screen-anchored under 2x zoom. V3 still standalone; V2 remains the default export path until the Phase 6 switchover.

**Bubble color root cause (fixed).** First bubble A/B showed a bad gap (box dE 3.67), green-dominant (interior green |d| 18.9 vs R/B ~3), spatial, not sharpness. Cause: decoding the webcam stream to **BGRA** made AVAssetReader guess the YUV->RGB matrix, landing hardest on green (green depends most on both chroma channels) — the same class as the Phase 1 BGRA luma shift. Fix: decode the webcam to native **709 YCbCr** like the screen path, so CI reads color from the buffer's attachments. Dropped to dE 1.09, green |d| 0.66. Residual ~1.1 is benign composite-math (mask edge CIBlendWithMask-vs-alphamerge, shadow CIGaussianBlur-vs-gblur, CI-vs-ffmpeg webcam scaler), sub-visible.

**Deferred, by owner decision (do NOT chase):**
- **Shadow blur radius: left UNTUNED.** CIGaussianBlur radius = 3x gblur sigma (default), shadow-band dE 0.97, owner saw no difference. Tuning buys nothing perceptible.
- **WEBCAM_LEAD_MS: known GAP, not handled.** The compositor pulls 1 webcam frame per screen frame, assuming equal fps (true for our captures). It does NOT apply composite.rs's A/V lead offset, and would drift if webcam fps ever differs from the screen. Logged in `main.swift` at the webcam reader so it surfaces the moment fps differs; irrelevant until then.
- **Trim keyboard asymmetry: intentional.** I/O set the trim points; the Trim accordion section opens by click only (no shortcut opens it, unlike M->Export). Owner: leave it — the real trim feedback is on the timeline, so a section-opening shortcut adds nothing. Do not wire I/O to openSection.

## 2026-07-16 — Phase 4 watermark: PASS

Screen-anchored watermark ported to V3 (`main.swift`, env-driven, mirrors composite.rs). A/B against V2 (same logo PNG, ffmpeg composite.rs fragment replicated): watermark-box dE 0.55 identity, 0.56 under 2x zoom (holds screen-anchored, does not zoom). Owner judged **pass**; A/B clips indistinguishable in motion, logo held still on both.

**Fill-noise note (not pursued — sub-visible).** Owner's eye flagged V3 (blind B) as marginally noisier in the blue *fill* (not edges) at 3x on a still. Measured: total variance identical between V2 and V3; the "solid" patch was actually the logo's gradient, which swamped a clean noise read. A quick check found VideoToolbox deterministic (identical input encoded twice = 0.00 delta), so the ~0.9/255 fill delta is a real render-path difference (CI vs ffmpeg lanczos + color conversion of a saturated-blue gradient), NOT encoder randomness — but it is sub-visible at real viewing conditions and A/B were identical in motion. Not worth chasing. That's the record.

## 2026-07-16 — Our motion blur vs Screen Studio's are NOT comparable (different effect, not a stronger one)

Clarifies the 2026-07-15 motion-blur finding — does not change it. **Do not read "Screen Studio's blur is subtler even at 100%" as evidence ours is too strong.** They are different effects and are not comparable at any strength setting:

- **Ours** is a **radial `CIZoomBlur`** centered on the zoom focus, driven by the scale-ramp velocity of a **hard 0.6s ramp to 2x** — content smears radially outward from the focus, spiking during the ramp and going to zero at the hold. Peak velocity on the demo punch was ~246 px/frame; the demo presets hit their caps (strong/medium/subtle = 95/48/22 px; the sub-subtle blind ladder = half/quarter/eighth ≈ 11/5.5/2.75 px).
- **Screen Studio's** slider is a **directional** motion blur on its **slow eased camera moves** — a linear smear along the movement direction, over longer/lower-velocity motion. A gentler blur type on gentler motion.

So SS looking subtler even maxed is a function of (a) directional vs radial and (b) slow-ease vs hard-0.6s-ramp, NOT of our intensity knob being turned up. Any future "match Screen Studio's blur feel" work must first change the *effect* (effect type + the motion it rides), not just lower our strength. The 2026-07-15 conclusion stands unchanged: our blur is imperceptible at eighth on a 0.6s/2x ramp, out of the value case, kept off-by-default as insurance for faster/bigger zooms only.

## 2026-07-16 — Annotations SCRAPPED entirely (code + UI) — scope cut, not a parity failure

Supersedes "Phase 3 (overlays) next" from the 2026-07-15 entry below. **Decision (owner): drop Text, Arrow, Blur, and Spotlight annotations completely — from the V3 compositor AND the review UI.** This is a deliberate scope cut, NOT a parity problem. In fact text/arrow reached clean parity before the cut (see the root cause below), and blur/spotlight were coded but never exercised.

**Reasoning (owner):** doesn't use Text or Arrow; won't use Blur-as-annotation given how much zooming there is; Screen Studio ships no annotations and doesn't need them. Not porting features to V3 that exist only because V2 had them, and not leaving half-kept features rotting behind a flag.

**What was removed.**
- V3 compositor (`src-tauri/compositor-engine/main.swift`): the overlay compositing path, the `OVERLAYS` JSON plumbing, `pngCache`, the overlay-blur/spotlight rendering, and the overlay-sigma constants. Reverted to zoom-on-`src`. It reads as if overlays were never ported. **Phase 5 radial motion blur (`CIZoomBlur`) stays** — untouched, still off-by-default insurance.
- Harness: `build_overlay_ab.py` deleted.
- Review UI (`src/Review.tsx`, `src/components/SegmentTrack.tsx`): the entire ANNOTATE section, the four tools, the annotation color swatches + helpers, the `Tool` state machine, stage placement handlers, live-preview rendering, and annotation pips — ~1650 lines. The sidecar stops writing `annotations`/`annotation_color` (Rust struct has `#[serde(default)]` on both, so omitting them deserializes cleanly — no Rust change). **Trim and Thumbnail survive** (they were never annotations): Trim is now its own top-level accordion section above Bubble; Thumbnail moved into Export (the poster is an output concern). M (thumbnail) and I/O (trim) shortcuts intact.

**V2 is untouched.** The `edit.rs` ffmpeg overlay path (`rasterize_text`, `rasterize_arrow`, `blur_region_fragment`, `spotlight_region_fragment`) is left in place per the "don't touch V2" scope — it is now dead (the UI never writes annotations) but not removed. V2 remains the default export path.

**Root cause worth keeping (it'll matter for anything composited later).** Text/arrow parity first tripped the harness: overlay-box dE 2.4, PSNR 25.9 dB despite feeding the *identical* PNG to both renderers. Not color/blend — the pill interior fill matched. It was **sub-pixel placement**: V3 composited the PNG at a fractional CI offset (e.g. 0.18·1080 = 194.4), and Core Image interpolated, softening every edge; ffmpeg's `overlay` snaps to integer pixels. **Rounding the CI placement to integer pixels fixed it** (box PSNR 25.9→38.3 dB, residual dE 1.6 sub-JND edge-blend only). Lesson for any future CI compositing of pixel-art/PNG/text layers: **snap placement to integer pixels unless you want sub-pixel interpolation.**

## 2026-07-15 — V3 thesis CORRECTED: perf/thermal rewrite, not a buttery-zoom upgrade

Built and owner-judged V3 Phases 0-2 + 5 (`docs/v3-ci-compositor/`, `src-tauri/compositor-engine/`). Two findings settle the zoom-quality question; do not re-litigate them.

**(1) Ringing win (real, modest).** Static-zoom sharpness is at PARITY with V2 (Laplacian equal across V3, V2, ideal single-lanczos). But Laplacian can't separate ringing from sharpness (ringing adds edge energy). Measuring over/undershoot at hard edges (`harness/ringing.py`): V2 rings **7% more at step>40, 13% at step>70, 14% at step>100**, with ~36% more ringing-spike "edges". V3 rings less than even the ideal ffmpeg single-lanczos — CI's lanczos kernel has **gentler negative lobes**. Same sharpness, cleaner edges. This is the win the Phase-2 parity metric hid; it flips Phase 2 from "pure parity" to "parity on sharpness, cleaner on ringing".

**(2) Motion blur does NOTHING perceptible at 0.6s/2x (blind test).** The "V3 zoom looks better" case had narrowed to motion blur. A blinded ladder below "subtle" (half/quarter/eighth + two no-blur, shuffled, key withheld) was owner-judged. Corrected reading (owner, post-reveal): **at "eighth" strength blur is IMPERCEPTIBLE — the eighth-blur clip and a no-blur clip felt identical.** The owner's earlier "one no-blur clip had a little more blur" was an attention artifact (looking at a different part of the screen), not perception. Only the *perceptible* strengths (quarter, half) registered, and those were rejected as visible blur. So the finding is "**blur does nothing at these speeds**," NOT "owner preferred no-blur over the lightest blur." At a 0.6s ramp to 2x there is no strobe worth fixing, and **there is no point tuning below eighth — that is below the owner's discrimination threshold.** Motion blur is OUT of the value case; code stays (`main.swift`, `BLUR=on`, radial CIZoomBlur, `radius = floor + k*|v|`) as **off-by-default insurance** for faster/bigger zooms only.

**Corrected thesis (inherit this).** V3 is a **performance/thermal rewrite** (encoder-bound, hardware-uniform, no fanless-Air throttle) that also gives cleaner hard edges and untouched non-zoomed frames (V2's whole-timeline oversample softens non-zoomed frames to ~43 dB; V3 leaves them identity at ~53 dB). It is **NOT** the "buttery/expensive zoom" upgrade it was framed as. Also settled this session: Phase 1 color round-trip needs CI color management OFF (`workingColorSpace = NSNull`) — CI's managed 709 round-trip lifts luma ~2.75 levels.

**DECIDED (owner): continue V3, Phase 3 (overlays) next.** The case as it stands justifies finishing: looks a bit better (the ringing win = the "less jaggy" the owner saw), zoom is slightly smoother though not worlds apart, and exports faster. Not a zoom-glamour upgrade, but a real win worth completing. V3 still not wired into the app; V2 remains the default until the eventual switchover.

## 2026-07-15 — Cursor-follow zoom: our travel-detection beats follow-the-cursor (positive reason, not null)

Owner watched Screen Studio: it keeps the mouse loosely in frame while zoomed. Ours instead zooms OUT when the cursor travels a distance and back IN on arrival. **Owner PREFERS ours** — following the cursor across a screen at 2x would be a nauseating pan. So the **follow-the-cursor / center-easing hybrid stays parked for a POSITIVE reason** (our travel-detection zoom-out/in is deliberate and better), superseding the earlier "parked as a null result / zero requests for center-tracking" framing (2026-07-13 entry below). Do not revisit follow-the-cursor as an improvement; it is a known-worse design for this use case.

## 2026-07-15 — V2 core COMPLETE (zoom reaches exports); per-zoomed-span oversample SKIPPED; V3 is next

Step 3 landed (commit `f728fa2`): zooms render into exported mp4s. Two increments — screen-only + preview parity fix, then the webcam seam. As-built notes worth keeping: (1) the zoom render uses **ffmpeg `zoompan` driven by `it` (input time), not `crop`** — ffmpeg 8.1 `crop` has no `eval` and can't vary crop *size* per frame; zoompan is PTS-accurate on the VFR screen source (crop math validated **PSNR 50 dB** vs a reference center-crop). (2) The **preview was the bug**, not the reference: content-anchored annotations now zoom WITH content (`AnnotationLayer` nested in the zoom transform; `BubbleLayer` stays a sibling). (3) The webcam seam **extracted composite's webcam-overlay filter into a shared helper** and refactored `composite()` onto it — `legacy_args_pinned` byte-identity holds, so webcam+zoom reuses the exact proven bubble prep; webcam+zoom routes to a single merged pass (annotations → zoom → bubble → watermark). Owner-verified end-to-end on a real 6-min / 30-zoom recording incl. front+end trims: zoom matches preview, A/V in sync, softening below perception. Now the owner's **daily driver**.

**Per-zoomed-span oversample: SKIPPED (owner).** The whole timeline is oversampled whenever any zoom is present, so non-zoomed spans are re-encoded (roundtrip softens ~40.7 dB PSNR / 0.995 SSIM — slight, below perception in motion, but real) and the recording pays the 4x cost end-to-end (~2.5 min for 6 min / 30 zooms). Per-span oversample would fix cost + softening and keep non-zoomed spans on `-c:v copy`, but **V2 is a temporary daily driver and the owner is spending the next cycles on V3, not on optimizing V2.** Accepted as-is. (`3x oversample` — a single `ZOOM_OVERSAMPLE` constant — remains a validated-later A/B if V2 ever needs it.) UNTESTED combo left as-is: watermark + webcam + zoom together.

**Next effort: V3** (Core Image / Metal compositor) — see the 2026-07-14 entry below and `docs/v3-ci-compositor/`. V3's bar stands: must NOT regress V2 on performance OR quality (full-pipeline, not isolated zoom; GPU output quality must be tuned — spike was ~8-11 Mbps bilinear vs V2's shipping 8M ABR + lanczos (the earlier "24 Mbps" was a no-`-b:v` scratch test, not the export path — `edit.rs:1654`)); the owner's real V2 exports are now the A/B reference.

## 2026-07-15 — V2 prerequisite: five stream-md5 guards restored (synthesize + un-ignore); a rotted assertion surfaced

Restored the five `#[ignore]`d guards whose May baseline recordings are gone. They're relational/structural (copy holds / arnndn ran / dims / audio<video / sprite grid), not golden-output pins, so they never needed the exact May files — just a conforming input. Rewrote each to **synthesize its own source** (a shared `synth_source` helper: lavfi testsrc2 video + sine AAC, audio optionally shorter than video) and **un-ignored four** (`probe_audio_track_baseline`, `render_preview_audio_baseline`, `mp4_save_baseline`, `sprite_smoke`) so they run in the default suite (35 → 39 passed). `save_recording_baseline` stays `#[ignore]` (runnable on demand) because `save_recording_impl` hardcodes `~/Movies/Zeigen` output — un-ignoring would write test artifacts into the real Movies folder each run; an output-dir refactor is a someday cleanup, not prerequisite scope.

Explicit: these pin **today's** behavior, not the original May safety net (unrecoverable). Their job is forward regression-catching — does adding zoom break plain (non-zoomed) exports — which the four un-ignored ones now do automatically.

**Proof that ignored guards rot silently.** Re-running `save_recording_baseline` after years dormant surfaced a stale assertion: it checked the noop `-c:v copy` via `stream_md5(out, "0:v")`, but `save_recording_impl` runs `try_embed_poster`, which appends a poster as an `attached_pic` **video** stream — so `"0:v"` hashed the poster too and the copy check failed. The assertion predated the poster feature and **would have failed on current code even with the real fixture**; it was just never re-run (ignored + fixture gone). Fixed to `"0:v:0"` (the h264 stream `-c:v copy` keeps bit-exact). Lesson banked: a guard that can't run isn't a guard, and un-ignoring is how you find that out.

## 2026-07-14 — Zoom export split into V2 (ffmpeg now) + V3 (CI compositor branch); supersedes "Swift ruled out"

After the ffmpeg gate was resolved (entry below), a hardware-variance question reopened it and a GPU spike changed the shape. **Decision: finish V2 on ffmpeg (owner's daily driver for weeks), then branch for a Swift/Core-Image V3.** This supersedes the "Swift compositor is OFF the table" line in the entry below — Swift/CI is not off the table, it is V3.

**Why the split (measured, owner's M5).** ffmpeg 4x oversample is **~100% CPU/bandwidth-bound** — filter-only 79.3s ≈ with-encode 78.7s, so the hardware encoder is NOT the bottleneck at 4x. That degrades worst on M1/older-Intel and could thermal-throttle a fanless Air on battery. A throwaway GPU spike (`gpuzoom.swift`, preserved in `docs/v3-ci-compositor/`) rendered the same zooms via Core Image (Metal, sub-pixel, no oversample) and measured decisively better: **~33s vs 79s** for a 5-min export; **encoder-bound at CPU/wall 0.6 vs ffmpeg's 3.6**; **zoom essentially free** (GPU identity re-encode 34s ≈ GPU zoom 33s); peak RSS 113 vs 223 MB. The media engine varies far less across Macs than CPU+bandwidth, so V3 is fast, smooth, AND hardware-uniform.

**V2 ships with the known CPU tax anyway** because the sole user is on an M5 and needs a working recorder now. V2 is a proper daily driver, not a throwaway stepping stone — bugs hit while cutting real demos get fixed in V2, not deferred to the rewrite.

**V2 scope (ffmpeg, ~2 sessions / 2-4 rounds):** (1) prerequisites — guard restoration + flip the non-empty-zoom tripwire to assert re-encode; (2) **zone-based bubble** — constant export position picked in Review, live bubble stays draggable during recording (ephemeral), `bubble_position_log` becomes preview/legacy data export ignores, old recordings default to nearest corner of the log centroid; (3) zoom export — reuse `single_input`'s annotation+trim graph, insert oversample+zoompan, append constant webcam overlay + watermark AFTER the zoom, shift zoom keyframe times by −trim.in, 4x default (3x = validated-later optimization).

**Guard-restoration caveat (owner-acknowledged):** the May baseline recordings are gone (not in git, no LFS, disk dirs absent). "Restoring" the five stream-md5 guards means re-pinning against TODAY's output/a current source — enough to catch whether zoom breaks plain exports, but **explicitly NOT the original May safety net**. (The guards are relational/structural — copy-path holds, arnndn ran, dims, audio<video — not golden-output pins, so re-pointing keeps most regression value; the lost piece is the exact May reference.)

**Zone-based bubble simplifies BOTH paths** and carries forward to V3 unchanged (constant CI layer, no position animation to port). It's a real product improvement independent of render path — solves "the bubble is covering something" by letting the owner pick the least-bad constant zone post-hoc.

**V3's bar — must NOT regress V2 on performance OR quality:** (a) beat V2 measured on the FULL pipeline (zoom + bubble + annotations + blur/spotlight + watermark), not isolated zoom — the 33-vs-79 win was zoom-only; (b) tune the GPU output quality (spike was ~8-11 Mbps bilinear vs V2's shipping 8M ABR + lanczos (the earlier "24 Mbps" was a no-`-b:v` scratch test, not the export path — `edit.rs:1654`) — tunable, must actually be tuned); (c) once V2 is daily-driven, the owner's real exports become the A/B reference and the gate. See `docs/v3-ci-compositor/README.md`.

## 2026-07-14 — Step 4 design gate resolved: ffmpeg zoompan + 4x oversample (Swift ruled out), measured

Spiked the deferred Swift-vs-ffmpeg export-rendering decision risky-measurement-first (like B0), on the real 2026-07-14-201245 recording (1080p). Throwaway spike — scratchpad only, nothing in the tree, prerequisites and real export path untouched. `docs/ZOOM-EXPORT-STEP4.md` updated to RESOLVED.

**Chain of evidence.** (1) Naive `zoompan` truncates crop x/y to integer pixels and **visibly stutters** on a slow pan (owner-judged on a deliberately-slow 2.5s ramp against dense right-edge fine text). Rejected — bar is buttery. (2) The fix is **oversampling** (pre-scale Nx lanczos → zoompan on the upscaled frame → downscale), which makes integer offsets 1/N source px. Mandatory, not optional. (3) Owner judged the oversample ladder on both the stress ramp and the real 600ms default (`ZOOM_RAMP_S`), isolated and as a 3-zoom sequence: naive ✗, 2x slightly stuttery ✗, 3x slightly stuttery on the stress ramp (looked good at 600ms but not committed on 15s of synthetic), **4x buttery everywhere ✓**.

**Decision: ffmpeg `zoompan` + 4x oversample is the committed default; Swift compositor is off the table for smoothness.** 3x is a **validated-later optimization** (single-constant change; A/B on real exports once they exist — halves the tax if it holds), not a blocker.

**Measured cost ladder** (300s / 1080p / `h264_videotoolbox`, whole-timeline oversampled = ceiling):

| Path | Wall (5 min) | vs baseline | Peak RSS |
|---|---|---|---|
| Baseline re-encode | 34.5s | 1.0x | 188 MB |
| 2x oversample | 33.9s | 1.0x (free) | 209 MB |
| 3x oversample | 44.3s | 1.3x | 188 MB |
| 4x oversample | 78.7s | 2.3x | 223 MB |

No memory/thermal blowup at the 7680x4320 intermediate (peak RSS flat; `pmset -g therm` clean). 2x is free (videotoolbox encode is the bottleneck, the 2x CPU scale hides under it); 4x is where CPU lanczos on 8K frames dominates. Baseline 34.5s validates the prior ~29s estimate. Only zoomed recordings pay this, and only zoomed spans need oversampling, so real exports run under the ceiling.

**Still open (not this spike):** overlay ordering — content-anchored (arrows/blur/spotlight) must zoom with content, screen-anchored (webcam/watermark) must not. A Step 4 build question, no longer bearing on Swift-vs-ffmpeg. **Next:** the two prerequisites (restore the five stream-md5 guards; flip the non-empty-zoom tripwire to assert re-encode) before real render work.

## 2026-07-14 — Thread B closed: Slices 2 + 3 dropped as unnecessary (supersedes the earlier same-day entry)

Owner call after judging Slice 1.5: **Thread B is done and closed at Slice 1 + Slice 1.5.** Slices 2 (box-resize handles) and 3 (edit-time zoom preview) are dropped, not deferred. The earlier 2026-07-14 entry below said Slice 2 "still stands on its own" — this supersedes that.

**Both remaining slices had one root cause, and Slice 1.5 solved it.** The real pain was never the Scale slider or the crop box — it was **editing blind** (adjusting size/framing without seeing the zoomed result). Once the loop preview lets you watch the effect while dragging the Scale slider, the slider is fine, so Slice 2's "leave the video to drag a slider" complaint (3a) evaporates. Slice 3 was already flagged redundant here for the same reason (the loop time-multiplexes its crop-box-vs-zoomed-result design question). Two complaints, one cause, one fix. `docs/ZOOM-MANUAL-EDITING-PLAN.md` updated to closed.

## 2026-07-14 — Zoom manual-editing WYSIWYG: Slices 1 + 1.5 shipped; Slice 1.5 collapses Slice 3 (Thread B, judged & committed)

Built and owner-judged the first two slices of Thread B (`docs/ZOOM-MANUAL-EDITING-PLAN.md`), the hand-editing complement to Thread A's conservative detector. Frontend only — no backend/pipeline/schema/export change, byte-identity invariant untouched. tsc clean, cargo 35/35 for both.

**Slice 1 — timeline frame-feedback + ramp shading (`9ff7aea`).** `SegmentTrack` gained two optional props (annotations pass neither, unchanged): `onDragHover`, which the zoom lane wires into the existing `ScrubPreview` so dragging the pip previews the start frame and dragging an edge previews that edge's frame, live above the timeline (reuses `extract_thumb_sprite`, no new extraction); and `ramp`, which paints a brighter held-at-full-scale core (`dur - 2*ramp`) against dimmer ramp shoulders and shows a live `dur . full` readout on the selected band. Kills "editing blind" — the blind START and guessy DURATION complaints — and makes the otherwise-invisible ramp reality (`full` collapses to 0 under 2*ramp) visible.

**Slice 1.5 — looped slow preview + in-loop speed toggle (`8854413`).** Select a zoom, press Space -> a looped half-speed preview of just that zoom (`start-0.5s` .. `end+1.0s`) plays until stopped, so the 600ms ramps read as judgeable motion. `</>` toggle 0.5x<->1x live during the loop (judge slow, confirm at real speed), constrained to `{0.5,1}` because the global `1/1.5/2` cycle omits 0.5x and can't return to it; mid-loop speed changes never leak into the stashed global rate, restored on stop. Every exit (Space, Escape, transport button, deselect) funnels through the video's own `pause` event -> one teardown. Loop window clamped inside the trim range so its wrap never fights the trim-out wrap.

**Slice 1.5 time-multiplexes Slice 3's hard problem — reassess before building Slice 3.** Slice 3 ("edit-time zoom preview") was scoped as a design call: how to show the crop box AND the zoomed result at once. Slice 1.5 answers it by time-multiplexing instead of splitting the view — paused/selected = identity + crop box (the edit view), playing the loop = un-suppressed zoom transform + crop box hidden (the watch view). You never need both simultaneously, so the split-view design question evaporates and the useful half of Slice 3 is already delivered. Mechanically: the live transform's suppression gate flipped from `zoomEditing` to `zoomEditing && !zoom.looping`, and `ZoomEditLayer` now hides while looping. **The remaining Slice 3 work may be unnecessary; reassess whether anything is still wanted before building it.** Slice 2 (box-resize handles) is untouched and still stands on its own.

## 2026-07-14 — Zoom detection reshaped: conservative triggers + post-click-stillness veto (Thread A, judged & committed)

Reworked the step-5 detector from the committed baseline (`943c239`, plain dwell/click heuristic) into a conservative, intent-aware detector. Judged on fresh playback, committed as `7e9e87c`. An uncommitted pre-restart gesture-framing refactor was reset back to the clean base and its proven parts ported forward verbatim; the one unstable knob (merge aggressiveness) was dropped and redesigned rather than tuned on an unstable base.

**Trigger policy — clicks never trigger, they corroborate.** Only the three self-intending signals start a zoom: right-click menus, drags, dwells. A bare click no longer spawns a candidate; it only shapes the dwell it sits in (center + window). A click stop where the user then reads still zooms via that dwell; a drive-by click with no dwell/gesture proposes nothing. This drops the cross-filter-ambiguous bare-click cases by design — added back by hand in the review lane (this is why good manual editing, Thread B, is the complement).

**Rule 1 — post-click-stillness veto (the intent inversion).** What the cursor does AFTER a click reveals intent the click alone can't. If the cursor goes STILL after a click (the whole post-click stretch stays inside `POST_CLICK_STILL_PX` for at least `POST_CLICK_WATCH_S`), the user is watching a consequence that rendered elsewhere (a popup, a new window, a map animating) — attention moved to the screen, not the cursor — so that dwell is vetoed to wide. This inverts the naive "settled = attention" read that was the root of the two real failure cases (an animating map; a window that opened). Local follow-through motion after a click (menu items, nudging in place) holds (rule 2). A CLICKLESS dwell (arrived and settled = reading in place) is untouched and still zooms. "Far travel after a click" (rule 3) needed no new code — the conservative structure already yields nothing there.

**Merge policy designed fresh (not ported).** Two confident candidates bridge only when genuinely co-located: centers within `CENTER_MERGE_PX` AND the union frames at `>= MERGE_MIN_SCALE` (not merely above the gesture floor) AND within `BRIDGE_GAP_S` in evidence time. Far-apart back-to-back gestures stay separate — the corner-to-corner over-merge canary (fixture #2, 153.68–161.81, drag+drag) is fixed **by construction**, not by tuning.

**Accepted tradeoff (Q2), owner decision.** Post-click stillness on a LOCAL consequence (a tooltip or inline expand at the click point) also goes wide — telemetry cannot tell "consequence here" from "consequence elsewhere" (both are click-then-still). This fails **safe** under the standing axiom "a wrong zoom that crops a screen-wide change is worse than a missed one": the miss is a zoom the owner adds by hand.

**Known intent ceiling — documented, not solved (future work).** Telemetry (cursor position + click/scroll events) fundamentally cannot see screen *content* change. The only true fix for "clicked, screen changed elsewhere" is a post-click **frame diff** — decode frames at suggest-time, detect a large region change after a click, release the zoom. That is a new capability beyond telemetry-only detection and is deferred. Everything in this entry is the honest best a telemetry-only detector can do.

**Two tuning dials.** `POST_CLICK_STILL_PX = 60` (post-click bounding-box diagonal counted as "still") and `POST_CLICK_WATCH_S = 0.6` (minimum still duration to read as "watching"). Judged good as-is — a couple of click-and-stay cases still keep the zoom at these values, left in **by choice**, since loosening risks over-veto (killing good zooms). These are the two dials if the balance ever needs revisiting.

**Gate.** 21 zoom + 8 edit-invariant tests green, no warnings; byte-identity/copy-path invariant untouched (exports still ignore zoom). Fixtures re-pinned once: #1 091633 4→2→1 (rule 1 vetoed its post-click-still stop), #2 105816 28→18 (fresh merge un-fuses the over-merges; rule 1 no effect — its clicked dwells have local motion), #3 220817 pinned at 12. The `193209` recording that motivated rule 1 was discarded before a durable fixture could be pinned; the pattern is covered by fixture #1's equivalent plus the synthetic `post_click_stillness_goes_wide` test.

## 2026-07-13 — Zoom step 3 done; step 5 detection pulled ahead of step 4 export rendering

Step 3 (`4de72c4`): annotation pip/band/handle machinery extracted into the shared `SegmentTrack` component and annotations migrated onto it (owner hand-verified identical behavior); manual zoom lane, Zoom panel section (add at playhead, 1.1–2.5x scale, delete), stage crosshair center picker with crop-box edit view, live preview via rAF-driven clamped crop-center CSS transform on the video element only. Segments serialize to the step-2 keyframe schema; empty track stays absent (invariant guards green: cargo 18 passed, tsc/vite clean, segment<->keyframe round-trip harness identity). The TS `zoomAt` interpolation + framing math in Review.tsx is the reference the step-4 export renderer must mirror. Known preview-only gaps, judged acceptable: annotation overlays don't transform during zoomed playback (overlay ordering is step 4's design), and zoomed video can bleed into letterbox bars on non-16:9 sources.

**Reorder (owner):** detection is the actual feature — auto-place zooms from clicks/movement; manual editing is cleanup, and its UX intentionally stays basic. Step 5 runs next, before step 4. This is safe: detection only writes the sidecar zoom track and exports ignore zoom until step 4, so the byte-identity invariant is untouched. Grounding: the C.1 heuristic is a stateless per-recording function — "tune against accumulated telemetry" calibrates thresholds and feeds the C.4 ten-recording gate, but a first pass runs on any post-step-1 recording (verified: today's `.cursor.json` files carry 120 Hz positions, click events with position, video_size, PTS anchor). Expected v1 quality: clicks/travel solid, dwell noisy (parked-cursor false positives — add an activity-recency guard), boundaries approximate; roughly a third to half of suggestions will need cleanup.

**v1 detection ships behind an explicit "Suggest zooms" button.** Auto-run at review-open is a deliberate later decision, made only once the detector is trusted — after step 4, an auto-written track would silently move every save off the `-c:v copy` path. Re-running replaces only `auto_generated` keyframes; any user edit clears the flag (step-2/3 semantics), so regeneration never stomps manual work.

## 2026-07-13 — Zoom step 2 done: sidecar zoom track, absent-when-empty enforced structurally

`SidecarState.zoom: Vec<ZoomKeyframe>` (`t` seconds on the original timeline like `annotation.start_time`; `scale` 1.0 = no zoom; `center_x/y` in video pixel space; `ease` in_out_cubic (default) | linear; `auto_generated`). Nothing reads the field yet — export rendering is step 4, UI is step 3.

**One deviation from the V3-PLAN C.2 sketch: `auto_generated` lives per keyframe, not on the track.** Track-level was specified, but it can't express a track holding both suggested and manual keyframes — the state step 5 + step 3 produce together. Per-keyframe, regeneration replaces only flagged keyframes and manual edits are never stomped, which is the property the flag exists for. It also keeps the track a plain `Vec`, which is what makes the governing invariant structural: `skip_serializing_if = "Vec::is_empty"` (the same convention `bubble_position_log` already uses) means an empty track *cannot* serialize — no normalization code to get wrong. A track-level flag would have forced a wrapper struct with two representations of "empty" and a custom skip.

**Gate results (all runnable, no out-of-repo fixtures):**
- `empty_zoom_serializes_absent_byte_identical_to_pre_zoom` — a no-zoom sidecar exercising every field serializes (in memory and through `write_sidecar_path`) byte-identical to a pin captured from the pre-change code at `e29d638`.
- `zoom_empty_array_input_normalizes_to_absent` — a hand-edited `"zoom": []` parses and re-serializes with the key gone.
- `zoom_track_round_trips_losslessly` — non-empty track survives serialize/parse/disk round-trip; omitted keyframe fields default sanely.
- `empty_zoom_stays_on_video_copy_path` — end-to-end against a synthesized source: no-zoom save keeps the video stream md5 bit-exact (`-c:v copy`) with audio re-encoded. Also pins that a NON-empty track still copies — correct until step 4, which must flip that half to a re-encode assertion.

The copy-path claim is also by construction: `zoom` is referenced nowhere outside the struct definition and tests (grep-verified), so `needs_filter`/`mp4_video_can_copy` inputs are unchanged.

**Fixture-restore urgency unchanged (before step 4, not sooner).** This step adds no video-path behavior for the missing May-fixture guards to catch. The new synth-source test partially covers the `save_recording_baseline` gap (copy-path stream-md5 now has a guard that actually runs), but real-recording baselines are still worth restoring before step 4 introduces genuine re-encoding.

## 2026-07-13 — Zoom step-5 v1 judged: 24/28 keep-worthy; tuning spec locked (owner pass)

First per-zoom eyeball pass on a real ~162s demo recording (28 suggestions; telemetry checked in as fixture `cursor-2026-07-13-105816.json`). Every miss was "too eager," never "wrong place"; long holds landed (a 9.5s and a 6.4s hold both praised); zero requests for center-tracking across all 28 — the fixed-hold model is confirmed and the center-easing hybrid idea stays parked. Verdicts: 20 clean good, 2 hard no (narration dwell on the URL bar; dwell while scrolling a list), 2 would-edit-out (transient "open"-style clicks that earned nothing), 3 too-tight (all mid-screen unclamped centers — edge-clamped zooms never drew one because clamping shows extra context for free), 1 hold-too-short. Structural: three same-spot drags read as click+bogus-mid-drag-dwell and produced out-in-out with the middle drag silently dropped (the merge trim cut a merged window back past click evidence it had absorbed); one "searching for something" episode pulsed in-out-in instead of holding.

**Tuning spec — the next zoom session implements exactly these six, validated against both pinned fixtures, judged by a fresh-recording eyeball pass:**

1. Scale: `SUGGESTED_SCALE` 2.0 -> ~1.7, or interior-aware (shallower for unclamped interior centers).
2. Scroll vetoes clickless dwells. C.1 already says scroll = hold current zoom (wide counts as current); today scroll only extends, never suppresses.
3. Transient-click filter: a click the cursor immediately travels away from, with no dwell or follow-up nearby, is fire-and-forget — stay wide.
4. Drags first-class: pair left_down/left_up; large displacement = one candidate spanning the gesture; drag motion spawns no dwell candidates; the merge trim must never cut past absorbed click evidence.
5. Patience on same-region re-zooms: a next candidate near in both time and space bridges into one hold instead of out-in (also the hold-too-short fix).
6. Narration dwells: accept residual misses rather than over-filter — clickless dwells went 4-for-6 and the two good ones are indistinguishable in telemetry from the bad ones.

Fixture #2 has drags and 46 scroll events that fixture #1 lacks; both pins gate the tuning session.

## 2026-07-13 — Known gap: no way to reopen a recording's review window after it closes

Review windows are created only by the recording `stopped` event handler (App.tsx `openReviewWindow`); once a recording's review closes — window closed, app quit, or crash — there is no UI path back to it. The scratch dir survives (the launch sweeper only collects dirs older than 24h) with sidecar, telemetry, and sources intact, so the data outlives its own edit UI: a user who closes review loses access to an unsaved recording's edits even though every byte is still on disk. Surfaced during zoom step-5 suggestion judging, when a dev-app stop closed the review for a recording with a full suggestion lane.

Dev-mode workaround: spawn the review `WebviewWindow` from the recorder window's devtools console with the same label and URL params the `stopped` handler builds (`review-<stamp>`, `path`/`screenPath`/`webcamPath`/`webcamLeadMs`) — the sidecar restores all edits. Real fix is a small product slice (a "recent recordings" or "reopen last recording" entry point on the recorder); not scheduled. Note the interaction: the 24h scratch sweep bounds how long a closed-review recording stays recoverable.

## 2026-07-13 — Known gap: five stream-md5 fixture guards are non-functional (baseline recordings missing)

Discovered while proving the zoom-layer step 1 gate. `save_recording_baseline`, `mp4_save_baseline`, `probe_audio_track_baseline`, `render_preview_audio_baseline` (edit.rs), and `sprite_smoke` (thumbs.rs) all fail at their first assert — the May 2026 baseline recordings they read from `~/Movies/Zeigen/.scratch-baseline-c1/` (and the sprite test's scratch source) no longer exist on this machine. No pipeline code runs before that assert; the failures are environmental, not regressions. But a byte-identity guard that can't run isn't protecting anything.

**Restore before zoom-layer step 4 (export rendering) — owner's ruling.** Step 4 is where real video re-encoding enters the pipeline, and the stream-md5 guard (`save_recording_baseline`: video stream bit-exact under `-c:v copy`, audio re-encode tolerated) is the thing that catches a copy path accidentally falling through to a re-encode. Restoration is its own small task: stash a fresh baseline recording at the expected path (or repoint the tests at an in-repo fixture like the phase15-baseline used by the tests that still pass) and confirm all five run green.

## 2026-07-13 — Zoom ships as an editable export-time layer; plan approved

Revives V3 Phase C in a shape that honors the 2026-07-11 pivot instead of superseding it — the encoder-floor measurements and the "no re-encode on the default save path" principle stand; this design is built on them. Full plan: `docs/ZOOM-LAYER-PLAN.md`.

**Model:** record normally (raw video untouched, saves stay on the video-copy path); the app suggests zoom moments from the Phase A cursor telemetry; the user edits them on a timeline track; zoom applies only at export. Governing invariant: an empty/wiped zoom track serializes to *absent* (E1 roundness `None` convention), so a no-zoom recording rides today's exact path and guards — the layer can only add. Only zoomed exports pay the measured encoder floor (~29s per 5 min at 1x full res, ~12s per 2-min demo, ~16s at 720p).

**Owner decisions:**

1. **Burned-in cursor scales with zoom at <=2.5x: accepted.** The synthetic cursor is deliberately traded away for the byte-identity/simplicity of the layer model. Eyeball a 2.5x zoom on a real recording during step 3/4; the trade stands regardless.
2. **Swift-vs-ffmpeg export rendering: deferred to step 4, gated like B.0** — pick an approach, measure a real slow-pan zoom for stutter, build only on a smooth result. The overlay-ordering constraint (content-anchored arrow/blur/spotlight zoom with the frame; screen-anchored bubble/watermark do not) is part of that step's design.
3. **GIF: MP4-only for v1.**

**Build order (each step its own session):** (1) decouple telemetry from cursor-hiding and flip it on — `.cursor.json` written with `showsCursor` untouched, saves provably inert, tracks accumulate for tuning; (2) sidecar zoom track + byte-identity guards; (3) generic overlay-timeline track extracted from the existing annotation pips + manual zoom editing + live CSS-transform preview — delivers the queued annotation-duration timeline as a side effect (build the overlay-timeline once, not twice); (4) export rendering behind the measured gate; (5) suggestion detection last (heuristic is V3-PLAN §3 C.1 unchanged, tuned against telemetry accumulated since step 1).

**Scoping facts this rests on (verified 2026-07-13):** Phase A telemetry has everything detection needs — 120 Hz positions in video pixel space, clicks with position on the output timeline, scroll presence, <=8 ms proven alignment — except the flag currently couples telemetry to hiding the cursor; step 1 decouples. The B.0 spike's code is gone (never committed) — rendering is a rebuild from its durable measurements, and its quality argument (ffmpeg `zoompan` integer-offset stutter) motivates the step-4 gate. `Review.tsx` annotation pips already implement drag/resize time-bounded segments, so step 3 is extraction, not new construction.

## 2026-07-13 — Known gap: exported watermark opacity renders lighter than preview (not fixing now)

Observed during watermark size/opacity UAT (feature commit 8d51699): at the same opacity setting, the exported watermark looks noticeably lighter than the stage preview. Likely cause: the two opacity paths differ — preview applies CSS `opacity` on an `<img>` in sRGB compositing; export multiplies the PNG's alpha via ffmpeg `format=rgba,colorchannelmixer=aa=` and then blends inside the yuv420 pipeline. The synthetic pixel check (opaque white logo at aa=0.5 over solid blue) matched preview math exactly, so the mismatch likely involves the real logo's own alpha channel and/or colorspace conversion, not the fraction itself.

Deliberately not fixed now — minor, and the sliders are otherwise correct. When picked up: the fix is making the two paths agree numerically — measure exported vs previewed pixels with the real logo at a few opacity stops, then either adjust the export's alpha curve to match CSS compositing or render the preview through the same math. Size has no such gap (pinned by test + pixel check).

The webcam bubble lagged the voice by ~270ms on every export — noticed 2026-07-11, the first voice+bubble recordings since June. Root-caused by elimination over two days; the constant was recalibrated from a four-clap protocol and verified sub-frame.

### What it was NOT (each disproven with evidence)

- **Not the E1 roundness work:** capture-path diff timing-inert; spawn gaps matched within 4ms; export arg vector pin-proven identical; symptom reproduced on the pre-E1 binary.
- **Not engine code at all:** a rebuilt June-era app (pre faceless-helper, pre permission-recovery) measured the same new offset (+93ms) as the current build — the decisive control test.
- **Not macOS:** machine up 75+ days, no reboot, no update in the window.
- **Not AirPods in the June calibration:** `~/Movies/Zeigen/.sync-measurements.jsonl` (June 9 instrumentation) records `BuiltInMicrophoneDevice` on every calibration take.
- **Not a mis-calibration:** the June log's raw timings (webcam first frame +733-860ms after spawn vs SCK +232-502ms) show 360 was genuinely right, and VizIQ Demo (June 24, warm, built-in mic, bubble) was in sync in production.

### What it WAS

**The environment's camera-open latency dropped ~270ms between June 24 and July 11** — same boot session, cause unrecoverable (camera daemon state / another process warming the camera stack). The constant encodes environment; the environment moved.

Confounder found en route: **macOS Mic Mode = Voice Isolation** had been silently inherited by the engine (faceless helper can't surface the selector; shows as "Unknown" in Control Center), zeroing inter-speech audio and deleting claps — fixed as a setting (Zeigen camera panel → Mic Mode → Standard) and prerequisite to all measurements below.

### Recalibration (2026-07-12)

Four sharp-clap runs, built-in mic + built-in camera, Standard mic mode, prewarm active: true offsets **+88 (cold) / +113 (warm) / +114 (cold) / +119ms (warm)** — 31ms total spread, inside one 30fps frame, cold == warm. New value **105** (midrange, max residual 17ms). End-to-end verification: re-compositing a protocol take with 105 measured **−19ms** export desync (sub-frame). Measurement method: audio clap peak vs webcam motion-energy peak on the raw scratch; for exports, `fps=30` resample first (composited exports are VFR — frame/30 indexing is wrong on them) and back out the tpad.

### Standing consequences

- The constant is **device- and environment-dependent** (bakes in per-mic audio latency and per-camera startup latency — AirPods ~+150-300ms, Continuity camera large/variable). Calibrated for built-in devices only; re-run the clap protocol on any device or engine-startup change. Full warning at the constant.
- The structural fix stays queued: per-recording measurement (engine timestamps each pipeline's first real sample — both clocks are mach-domain, feasibility proven) plus per-device audio-latency compensation. This episode — a validated constant silently rotting from environmental drift — is its justification.

## 2026-07-11 — E1 complete: visual gate passed

Exported bubble matches the recorder-panel live preview across the roundness range, confirmed by eye against real exports (owner's ruling). With the deterministic guards already green (pre-E1 fixture byte-identity, pinned ffmpeg arg vectors, mask geometry tests), E1 is done. Next in the queue, each for its own session: shadow depth strengthening (bubble should read as floating above the background — current shadow calibration is the baseline), E2 export presets (tiers still undecided), and the A/V sync timestamp fix (scoped 2026-07-11; replaces WEBCAM_LEAD_MS with a per-recording measured offset — see that session's plan; the perceived desync that night was primarily the macOS Voice Isolation mic mode gating the engine's audio, a settings fix, plus a real ~270ms bubble lag from the constant).

## 2026-07-11 — E1 placement: roundness is a before-record control, not a Review edit

Supersedes the placement half of the E1 entry below (the rendering mechanism, byte-identity guards, and preview-parity arithmetic all stand unchanged). The Roundness slider moved from the Review toolbar to the recorder panel, next to the camera picker, visible when a camera is selected and locked during countdown/recording. After recording there is no roundness control anywhere.

**Data path:** slider → `set_bubble_roundness` → `settings.json` (remembered default; full circle normalizes to absent, same convention as the sidecar) → captured into the active recording at start → **stamped into the sidecar at finalize**, in the same block that writes `bubble_position_log`. Export reads only the sidecar. Stamping at record-stop rather than reading the preference at export is deliberate: changing the default later never reshapes an existing un-exported recording.

- **Live preview:** the main window pushes `bubble-style` events to the floating bubble window, which binds the value to `border-radius` — the same radius fraction the export mask uses. The bubble window also reads `get_settings` on mount, so a missed event can't leave it stale.
- **Review is read-only for roundness:** the control is gone, but the sidecar field's read→write round trip is kept so Review's debounced auto-save preserves the record-time stamp, and `BubbleLayer` still previews the stamped shape during playback.
- **No recording-engine changes:** the Swift binary never sees the bubble — webcam capture is a separate ffmpeg process, the position log is app-side, compositing is export-time. UI + settings + one sidecar stamp only.
- Shadow deliberately untouched — a depth-look shadow strengthening is queued as the next step and current calibration is the baseline for it.

E1 shipped as roundness-only: one slider making the webcam bubble a rounded square instead of a circle. The size slider was cut from scope before build — size stays driven by the record-time position log exactly as before, which also deleted the need for any precedence rule between record-time and export-time values. Roundness has no record-time counterpart: one optional sidecar field, absent = circle = today.

- **Mechanism:** `composite.rs`'s mask/shadow renderers generalized from a hardcoded circle to a rounded square (four cubic arcs, corner radius = roundness × diameter/2). `SidecarState.bubble_roundness: Option<f64>` (0.0 square … 1.0 circle) threads into both composite call sites; styling bakes in composite pass 1, so MP4/GIF/Copy/R2/LinkedIn all inherit it.
- **Legacy byte-identity is structural, not asserted-after-the-fact:** `None` keeps the pre-E1 `from_circle` branch and the pre-E1 mask filename, and the Review slider writes `null` at the circle end, so an untouched (or returned-to-circle) recording has no field in its sidecar at all. Guards: mask/shadow PNGs captured from the pre-E1 code as fixtures (`tests/fixtures/`), plus the full ffmpeg arg vector pinned for both live filter branches via the new `build_composite_args` split. Full-mp4 byte-identity is not assertable for webcam exports (h264_videotoolbox is not bit-deterministic — see 2026-05-20); identical command + identical mask bytes is the honest equivalent.
- **Preview parity is arithmetic:** CSS `border-radius: roundness × 50%` on the square bubble element equals the mask's roundness × diameter/2, and CSS box-shadow follows border-radius, so the existing shadow calibration needed no retune.
- **Gate:** `e1_roundness_gate` (ignored test, phase15-baseline fixture) renders circle/squircle(0.35)/near-square(0.08) through the real composite path for eyeball comparison against the Review preview.

Synthetic cursor (Phase B) and auto-zoom (Phase C) are dropped. V3's remaining work is export-time polish on the existing ffmpeg pipeline: **E1 — webcam bubble styling** (roundness/size/position controls on the existing `composite.rs` overlay) and **E2 — export presets** (quality/resolution/format at export; tiers deliberately undecided as of this entry). Redaction (Phase D) is unscheduled.

### Why: the encoder is the wall, and the features sat on the wrong side of it

The B.0 compositor gate (V3-PLAN §2) was run before any cursor work, as planned, and failed at **106s against the 15s budget** for a 5-minute Retina-2x recording with one blur region. Root cause is hardware, isolated by measurement, not guessed:

- **VideoToolbox h264 encode runs at ~500 MP/s total on an M4, full stop.** Decode is ~4x faster than encode; the Core Image stages are free (±0.1s); `PrioritizeEncodingSpeedOverQuality` / `RealTime` / `MaximizePowerEfficiency` are accepted (status 0) and change nothing; two concurrent sessions each run exactly 2x slower (the media engine saturates); HEVC is the same rate; ProRes only 2x.
- **A Swift compositor cannot out-encode ffmpeg** — `h264_videotoolbox` is the same silicon; the two measured within 0.1s of each other. The §0.2 "compositor buys save speed" premise is void. (The 2026-05-20 entry's rejected full re-encode — 39.28s for 5 min at 1920x1080 — is the same ~490 MP/s floor, measured a year apart.)
- **Floor for a full re-encode of a 5-minute recording (~8,800 VFR frames): ~95s at Retina 2x, ~29s at 1x (all current recordings — see the `SCDisplay` points finding below), ~16s of encode at a 720p downscale.** Scales linearly with output pixels. Bitrate/quality does not move it. `-c:v copy` is the only instant path.

Cursor smoothing and auto-zoom force a full re-encode of every save that uses them (the cursor must be composited into every frame once it's not burned in), so they inescapably cost the numbers above — either on the default save path (unacceptable wait) or behind capture-time opt-in complexity (two recording families, unrecoverable record-time decisions). Not wanted either way. Export-time polish costs the re-encode only when the user explicitly asks for a differently-shaped export, which is the honest place for it.

These encoder-floor numbers are load-bearing for E2: resolution and format genuinely change export speed, quality does not, and the UI should present estimates accordingly.

### Disposition of the V3 work so far

- **Phase A telemetry: dormant, not reverted.** `capture_cursor` stays pinned `false` in `lib.rs`/`prewarm.rs`; no telemetry is written, the cursor stays burned in, and the byte-identical save guarantee holds by construction. The code (commit `ac4cfb5`) is isolated and its A.2/A.5 alignment work is the expensive part to rebuild if cursor polish ever returns. Do not flip the default without a renderer — a plain save of a cursor-hidden recording has no pointer.
- **B.0 compositor spike: discarded, never committed.** Its measurements (above) are the durable output.

Implements V3-PLAN Phase A. The engine samples cursor position at 120 Hz (`CGEvent(source: nil)?.location`). Details that weren't in the plan, plus one forced deviation:

- **Clicks/scrolls are detected by polling `CGEventSourceCounterForEventType` deltas on the 120 Hz tick — NOT the plan's `NSEvent.addGlobalMonitorForEvents`.** Measured on this machine (macOS 26): global mouse monitors install successfully but silently deliver *nothing* unless the process holds the Input Monitoring TCC permission (`IOHIDCheckAccess(kIOHIDRequestTypeListenEvent)` = denied here; a real click produced zero monitor callbacks across bare-CLI and `NSApplication.shared`-initialized variants, while `CGEventSource` counters and `buttonState` caught the same click with position). The plan's hard constraint was no new permission prompts — the monitor cannot honor it, so it's gone entirely. Counter polling is the same permission-free session-state family as `CGEvent(source: nil)`, catches clicks shorter than one tick, and quantizes event timestamps to ±8.3 ms (well inside the A.5 one-frame gate). Cost: **scroll events carry no `dy`** — direction/magnitude are unobtainable without Input Monitoring. Phase C's heuristic only needs "scrolling is happening → hold zoom," so this is acceptable; revisit only if a future feature genuinely needs scroll deltas, and price in the Input Monitoring prompt at that point. A `CGEventTap` stays off the table (Accessibility permission). main.swift is untouched — polling runs on the sampler's dispatch queue and needs no run loop.
- **Sidecar name is `.<stem>.cursor.json`** (hidden dotfile), mirroring the *actual* convention in `edit.rs:sidecar_path()` (`.<stem>.annotations.json`) rather than the plan's literal `<recording>.cursor.json`. Telemetry is capture-owned and immutable; it is deliberately a separate file from the user-edited annotations sidecar.
- **Anchor semantics:** `first_frame_pts` is the first written frame's position on the *output* timeline (`adjustedPTS - sessionStartPTS`, usually 0.0) so sample `t` values line up with mp4 playback time directly. The mach timestamp is taken at the moment the writer accepts the frame — same callback as receipt, microseconds apart. Pause is handled exactly like the writer handles PTS: samples during pause are dropped and the cumulative paused duration is subtracted, so telemetry stays on the gapless output timeline (verified: 3 s pause produced zero timeline gap > 20 ms). Pause cannot precede the anchor because D-06 rejects pause before writer-start.
- **Samples/events before the first video frame (negative t) are dropped at write time** — there is no video content for them to align with.
- **The app pins `capture_cursor: false`** (`lib.rs`, `prewarm.rs`) until the Phase B compositor exists. The engine default is `true` per the plan, but with no synthetic cursor renderer yet, defaulting the app to telemetry-on would ship cursor-less recordings. Flip to true when Phase B lands.
- **Fatal-error teardown does not write a telemetry sidecar** — it stops sampling and removes the monitor. Partial-save consistency for telemetry can be revisited when something consumes it.
- **Scale finding (matters for the "2x display" gate):** on this machine (macOS 26), `SCDisplay.width` returns **points**, not pixels — the built-in Retina panel (2940x1912 px framebuffer) enumerates as 1470x956, so `scale = SCDisplay.width / frame.width` is 1.0 on every display and all recordings are made at 1x. (The IPC-SPEC `enumerated` example showing 2560x1664 predates this.) The cursor mapping uses the *same* origin/scale formula the session uses for video dimensions, so telemetry coordinates and video pixels cannot diverge regardless of what that formula evaluates to — verified empirically: fullscreen, area (both 1x external and Retina built-in, including cross-display origin offsets), and window capture all produced telemetry coordinates exactly matching the predicted video-pixel positions.
- **Odd window heights:** a 987-pt-tall window encodes as a 986-px mp4 (h264 even-dimension rounding, pre-existing). `video_size` in the telemetry reports the configured 987. Phase B should read the mp4's real dimensions for rendering and treat `video_size` as the mapping space.
- **A.5 alignment gate: CLOSED (redefined 2026-07-11, plan owner's ruling). Phase A complete.** The literal 33 ms bar turned out to measure the Mac's input-to-glass-to-capture latency — mousedown → app render → display refresh → WindowServer composite → SCK frame — whose floor is ~45 ms even for a native AppKit target that flips its own draw path (measured +44…+81 ms per click at 60 fps capture; a Chrome target adds its own ~50 ms on top, +89…+119 ms). No telemetry implementation can clear that bar; an event tap would measure the same gap, since it is downstream of event generation. The gate is therefore redefined to what it protected:
  - **Telemetry-attributable offset ≤ 1 frame: PASSES, proven ≤ 8 ms** — during a live scroll (compositor fast path, minimal render latency), content motion appeared 7.7 ms after the telemetry event, bounding any anchor/clock offset; counter-poll detection lag is ≤ 8.3 ms by construction.
  - **No drift: PASSES** — video-PTS rate vs mach clock measured at +0.043 ms/s (2.6 ms/min) by regressing 47 once-per-second timer repaints across a 48 s window; early vs late click clusters ~60 s apart matched within one capture frame (+47.2 ms vs +56.3 ms mean, +9.1 ms shift).
  - The **~50 ms residual is downstream render + capture latency**, evidenced by (1) duration match: telemetry press-hold durations equal video white-flash durations click-for-click within one frame, i.e. both edges carry the same constant offset; and (2) target swap: replacing Chrome with the native flip window removed exactly the browser's input-to-paint share.

  Note for Phase B: a click ring rendered at telemetry t will lead the UI's visible reaction by 1–2 frames (30 fps) — faithful to what the live screen did, but B may want a +1 frame render bias on the ring if the lead reads badly. Verification artifacts (flip-target app, per-click analysis) live outside the repo; the method is reproducible from this entry.

## 2026-05-20 — Always-on arnndn on MP4 export; noop saves keep source video via `-c:v copy`

Phase 12 makes ffmpeg's `arnndn` noise reduction always-on for every MP4 save (`-af arnndn=m=<bundled-rnnoise>.rnnn`, applied between demuxer trim and AAC encode). The RNNoise model (`cb.rnnn` from GregorR/rnnoise-models, ~300 KB) ships under `Contents/Resources/resources/audio/` via `tauri.conf.json` bundle.resources.

The framing is narrower than the original c3 sketch: **audio always re-encodes (for arnndn). Video re-encodes only when there's actual video work** — trim, overlays, or scale. When the sidecar is a noop and the user picks MP4 Source resolution, the pipeline uses `-c:v copy` and runs only the audio side. The pre-Phase-12 `is_edit_pipeline_noop` hard-link short-circuit is removed (always-on NR requires a real audio pass), but the spirit — don't do work that doesn't need doing — is preserved on the video side.

### Trade-off

Background noise (HVAC, fan, room hum) was clearly audible in Phase 11 recordings. The "always-on, no UI" choice avoids a per-recording toggle whose state wouldn't persist anyway (settings reset on restart) and surfaces a configuration decision users shouldn't have to make for every recording. Capture-side NR would touch raw scratch and break the Phase 5.5/11 "scratch stays reversible" invariant, so NR lives on the export side.

### Save-speed regression (measured during c3 verification)

Three concat-loop fixtures (built from the 21.8s Phase 10 baseline-c1 recording at 1920x1080), three runs each, averaged. Apple M-series hardware (h264_videotoolbox HW-accelerated). MP4 Source, empty sidecar.

| Recording length | Pre-c3 (hard-link) | Full-re-encode variant (rejected) | Shipped: video-copy + audio-only re-encode | Delta vs pre-c3 |
|---|---|---|---|---|
| ~30s (43.7s) | 0.05s | 5.88s | 0.85s | +0.80s |
| ~2min (131s) | 0.05s | 16.94s | 2.48s | +2.43s |
| ~5min (305.6s) | 0.05s | 39.28s | 5.68s | +5.63s |

The initial implementation ran `-c:v h264_videotoolbox` on every MP4 save and hit 39s on a 5-min recording — well past the plan's "more than ~10s → flag" threshold. Component breakdown showed the video re-encode was the entire cost (arnndn alone is ~6s on a 5-min). The refined shape `-c:v copy + arnndn + AAC` brought 5-min down to 5.7s while keeping the source video stream byte-exact (verified by stream md5 in `save_recording_baseline`).

Side effect of the refinement: the noop save also preserves source file size. The full-re-encode variant inflated a 208 MB source to 231 MB (+11%) because `-b:v 8M` overshot the source's native bitrate; the video-copy path keeps it at 208 MB.

### Scope

- MP4 saves only — GIF is silent (`-af` not added on GIF mode).
- LinkedIn export chains `save_recording(mp4, source)` (Phase 11 c4), so LinkedIn output inherits the noise reduction automatically.
- Copy-to-Clipboard runs the same pipeline (Phase 11 c2) — also inherits.
- Recordings with no audio stream: `-af` is a clean no-op, no special handling needed.

### Implementation notes

- The model path resolves from `AppHandle::path().resource_dir().join("resources/audio/rnnoise.rnnn")` and is cached in a module-level `OnceLock<PathBuf>` in `edit.rs`. Missing model surfaces as a clear ffmpeg error at first save, not a silent skip.
- `mp4_video_can_copy` inside `run_edit_pipeline` is true iff `trim.is_none()` AND `!needs_filter` (no overlays, no scale). Same condition the deleted `is_edit_pipeline_noop` helper computed at the call site; now inlined where the rest of the pipeline state already lives.

### Known edge case: quiet-input speech suppression

RNNoise has an effective speech-detection floor around RMS -40 dB. At normal recording levels (-25 to -33 dB RMS) the model correctly identifies speech and only attenuates the non-speech regions (verified: peak/RMS shift under 1 dB). On unusually quiet captures (around -44 dB RMS in one observed case), the model can't reliably distinguish speech from noise and suppresses both — the saved file came out 24 dB quieter than source. All five GregorR models (cb, bd, mp, lq, sh) showed the same behavior on that recording; pre-gain into the filter chain didn't recover the speech either.

Surfaced once during c3 verification (2026-05-20). Not reproducible after a fresh dev/engine restart — same physical setup produced a normal-level recording. Suspected causes (none confirmed): stale engine subprocess state, transient macOS audio routing, mic positioning drift. If a future user reports "voice disappeared from a saved recording," check the source scratch's RMS first — if below -40 dB the input itself was the problem, not the pipeline.

---

## 2026-05-20 — Record another disables during active save (D-04 exception)

PHASE-11-CONTEXT D-04 said Record another stays active in all states (pre-commit, mid-save, post-commit). In practice "all states" assumed a normal flow, not an in-flight save. Clicking Record another mid-save fires `discard_recording` against the scratch directory while ffmpeg is still reading it — same shape as the bugs that produced the 119 GB orphan-cleanup incident.

The button now disables when `saving === true` (in addition to the existing `discarding` gate). Otherwise it remains active in every state — including post-save, which is what D-04 was really protecting.

## 2026-05-20 — Sidecar change invalidates the LinkedIn MP4 baseline cache

Phase 11 c4 added `committedMp4Path` so the LinkedIn export chain reuses the most recent MP4 save instead of producing a fresh `recording-<stamp>-N.mp4` every click. But that cache goes stale the moment the user edits the sidecar (trim, text, arrow) after a save: a subsequent LinkedIn click would otherwise ship the old bake.

The debounced sidecar-write effect now also calls `setCommittedMp4Path(null)`, so the next LinkedIn click chains a fresh `save_recording({mp4, source})` against the live sidecar. The cost is one extra ffmpeg pass per LinkedIn-after-edit; the alternative — silently shipping stale edits — is the worse failure mode.

## 2026-05-19 — Save unifies commit + export; scratch + sidecar stay live until close

Every Phase 11 save re-reads the raw scratch mp4 + current sidecar and produces a fresh file in `~/Movies/Zeigen/`. The scratch directory is **not** removed on first save anymore — it survives until the review window closes (red X, Record another, Discard, app close). Subsequent saves in the same session re-read raw + live sidecar and write a new collision slot (`recording-<stamp>.<ext>`, `-2.<ext>`, ...).

Supersedes the Phase 5.5 single-commit lifecycle, where the first save renamed scratch → final and locked the recording. The trade-off:

- **Benefit:** edits stay editable across saves. A user who saves MP4-720p, watches it, and notices a bad trim can fix the sidecar and re-save without re-recording.
- **Cost:** one ffmpeg pass per save, even when the user is only changing resolution. Acceptable — saves are user-initiated, not hot-path; and the "single ffmpeg invocation per save" rule from PHASE-11-CONTEXT line 18 is preserved (every save is exactly one pass; thumbnail extraction is a separate background spawn and doesn't count).

The noop MP4-Source path remains zero-ffmpeg: `std::fs::hard_link` with `std::fs::copy` fallback.

## 2026-05-19 — MP4 default resolution: 1080p

`save_recording` defaults MP4 to 1080p across the `[ 480p | 720p | 1080p | Source ]` preset set. Large-display captures (often >3840px wide on Studio Display / external 4K monitors) produce source mp4s that are unwieldy to share — recipients struggle to download, open, or paste them into other tools. 1080p is the widely-shareable sweet spot for screencast/demo material. `Source` remains available for max-quality archival.

GIF default stays at 720p (Phase 10 D-01). The defaults differ because MP4 is the primary share format and GIF is the lossy auxiliary.

## 2026-04-26 — DisplayLink-driven displays don't get overlay UI

DisplayLink (and other third-party USB-to-video extension drivers) register their virtual displays with `CGDisplay` and `ScreenCaptureKit`, so they enumerate in the Screen dropdown and record correctly. They are NOT first-class `NSScreen`s, and `NSWindow.setFrame:display:` placement on coordinates inside their bounds is silently dropped or clamped by macOS. This affects the countdown overlay (Phase 3.5) and the Identify-display button (Phase 7) — neither will render on a DisplayLink screen even though the math is correct for native displays.

No application-layer fix exists. Workarounds floating around (private APIs, kernel shims) aren't worth shipping for a personal demo tool. Documented as a known limitation in README and CLAUDE.md gotchas.

## 2026-04-26 — Phase 7 ships three of six deliverables

Capture window sizing, identify-display button, and the new app icon ship. Recording preset picker, settings persistence, error surface, and DMG installer are deferred to a future polish phase. Rationale: the three shipped items address concrete UX friction the user kept hitting; the deferred items are either YAGNI for the immediate use case (preset picker — the user's demos are always 16:9) or have natural homes in a separate ship-prep phase (DMG, settings persistence, error surface).

## 2026-04-26 — Phase 6 ships local + clipboard + LinkedIn destinations only

Hosted "Upload & Share Link" is deliberately out of scope. The path requires either user-supplied Cloudflare credentials (too much friction for a personal demo tool) or a hosted backend (significant infrastructure, costs, and ongoing liability). Zeigen is positioned as a local recording tool with smart export paths, not a hosted sharing service. The roadmap originally enumerated R2 + Pages + SigV4 + viewer site; none of that ships, and no follow-up phase is planned.

## 2026-04-26 — Phase 6 uses iPhone screenshot semantics for review-window lifecycle

Closing the review window discards the recording — no prompt. Save and Discard are explicit footer buttons; everything else (close, no choice) defaults to discard. Copy to Clipboard and LinkedIn export are independent destinations that produce temp/separate files without committing the source recording. The Phase 5.5 Save/Discard/Cancel close-prompt is removed entirely.

This reverses the close-prompt portion of the 2026-04-25 "Recordings go to scratch on finalize" entry. The scratch-on-finalize part stands; the modal does not. Rationale: independent destinations made the close-prompt confusing because users could have already used the recording (clipboard, LinkedIn) before deciding whether to keep the local copy.

Implementation:
- Footer "Save recording" — commits scratch → final. Optional. Window stays open after commit so the user can use the export rows. Reveal-in-Finder affordance appears next to the disabled "Saved" pseudo-button.
- Footer "Discard recording" — destructive, deletes scratch + per-recording temp dir. No confirm modal — the click is itself the explicit choice. Disabled after Save (scratch is gone).
- "Record another" — same cleanup as Discard, then emits `record-another`, then closes.
- Close window (title bar X) — when committed, silent cleanup + destroy. When uncommitted, shows a Save / Discard / Cancel modal (Discard default, matching the original Phase 5.5 modal). Rationale for keeping this one prompt: the red X is an ambiguous gesture (users habitually close windows), unlike the explicit footer Discard click. Without confirmation, accidental close → silent discard punishes the wrong instinct.
- Copy to Clipboard row — copies the source mp4 to `~/Library/Caches/com.zeigen.app/exports/recording-<stamp>/` and points NSPasteboard at the temp copy. Does not commit. Available regardless of save state.
- Export for LinkedIn row — produces a separate `recording-<stamp>-linkedin.mp4` in `~/Movies/Zeigen/`. Does not commit the original. The LinkedIn-preset file persists across all cleanup events. (Wired in a follow-up commit; row shows "Soon" in this commit.)
- The Saved Locally row is removed — Save lives only on the footer.
- Temp files cleaned on Discard, close, "Record another." App-launch sweep removes any per-recording temp dir older than 24h. No app-quit cleanup.

UX consequence the user accepted: copying to clipboard then closing the review window invalidates the paste — NSPasteboard's fileURL points at a now-deleted temp file. Documented behavior consistent with the iPhone-screenshot framing ("explicit Save = keep, anything else = throw away").

## 2026-04-25 — Webcam mirror handling

Composite applies `hflip` to match the preview's `scaleX(-1)`. Result is preview/recording always match each other; absolute orientation depends on whether the camera pre-mirrors (Continuity does, FaceTime HD does not).

## 2026-04-25 — Recordings go to scratch on finalize, not final path

Recording-finalize writes the composited mp4 to `~/Movies/Zeigen/.scratch/<id>/` and the review window operates on that scratch file. The final commit to `~/Movies/Zeigen/recording-….mp4` requires an explicit user **Save** action; **Discard** deletes the scratch dir in full. Closing review with unsaved state prompts Save/Discard/Cancel (Discard default). Matches the mental model of all comparable tools (Loom, CleanShot X, QuickTime, ScreenFlow). The previous auto-save behavior was a Phase 5 implementation choice that conflicted with this model — corrected in Phase 5.5.

## 2026-04-25 — `--warning` token added for length-cap 80% tint

`--warning: oklch(0.72 0.16 70)` and `--warning-tint: oklch(0.82 0.14 70)`. Family-consistent with the existing `--accent` / `--recording` / `--success` triplet (all chroma ~0.16, hue 70 between recording's 25 and success's 155), but lifted to lightness 0.72 — pure 0.62 read muddy on the dark bubble pill at 11px. The 100% length-cap state reuses `--recording`. `--warning` does not get a paired bg/surface token; `--recording` doesn't have one either.

## 2026-04-25 — Bubble position log: array-only schema from introduction

`bubble_position_log` lands as an array of `{t, x, y}` entries from day one. No scalar `bubble_position` form was ever shipped, so there is no backward-compat fallback to a "single-entry log at t=0" — that path was speculatively documented during planning and removed once the implementation surface was clear.

## 2026-04-25 — Bubble position log coordinates: fractions of the recorded display, clamped

`x` and `y` in the log are fractions [0..1] of the *recorded display's* physical pixel frame (origin and size sent into `engine_start` from React via `availableMonitors()`). If the user drags the bubble off the recorded display onto another, coordinates clamp to [0, 1] — the composite overlay sticks to the nearest edge rather than disappearing or rendering off-frame. Multi-display correctness for picking the right monitor falls back to size-match in the rare ambiguous case.

## 2026-04-25 — Webcam bubble draggable, free drag with corner snapping, pre-record and during-record

Matches Loom and CleanShot. Position adjustable mid-record so users can move the bubble out of the way of content they're demoing.

## 2026-04-25 — Countdown duration / skip semantics

5s / 3s / Off as the user-facing knob. No separate "skip hotkey toggle" setting — the right control is duration, not a parallel skip mechanism. Esc cancels (no recording starts), Spacebar/Enter skips (recording starts immediately). Countdown is not baked into the recording.

## 2026-04-25 — Timer primary surface on the webcam bubble, not the menu bar

Users look at the bubble constantly during recording (they're checking themselves on camera). Menu bar requires eyes-up movement that defeats the "am I close to my limit" use case. Standalone draggable chip is the fallback when no webcam. Menu bar is secondary backup, free to add since the tray icon already exists.

## 2026-04-25 — Length cap is a warning, not enforcement; 80% / 100% thresholds are not user-configurable

Recording never auto-stops at the cap. Warning tints (orange at 80%, red at 100%) live on the bubble/chip surface only — menu bar stays visually clean. Thresholds fixed for now; YAGNI on configurability until someone asks.

## 2026-04-25 — `makeCaptureInvisible()` shared utility

All floating windows visible during recording must call it (sets `NSWindow.sharingType = .none` so SCK doesn't capture them). Consumers: floating preview, countdown overlay, draggable bubble, standalone timer chip. Single utility, multiple consumers — prevents the Phase 5 two-bubble class of bug from recurring.

## 2026-04-25 — "Discard edits" is non-destructive

The Phase 5 footer's "Discard edits" button resets trim handles and clears annotation overlays — it does not delete the source recording. Destructive delete is deferred to a future phase with a confirmation dialog. The mockup's original "Discard recording" wording was too aggressive for review-screen UX.

## 2026-04-25 — Phase 5 scaffolds the Phase 6 export panel disabled

Review window ships with the full Phase 6 export panel rendered at visual fidelity but inert (opacity 0.4, `pointer-events: none`, "Coming in Phase 6" caption). Phase 6 only removes the disable. Avoids re-laying out the window when Phase 6 lands and gives the user a visible roadmap.

## 2026-04-25 — Review window is a separate Tauri window

Recording stop opens a new Tauri window labeled `review`; main window stays hidden through Phase 4 and into review. Keeps capture and review concerns isolated and future-proofs for multi-recording flows. Mockup sizing (940px) is the reference.

## 2026-04-25 — Phase 5 trim re-encodes via VideoToolbox

Trim always re-encodes through `h264_videotoolbox`. No stream-copy keyframe-snap fast path. Frame accuracy beats UX surprises where cuts silently land on the nearest keyframe. Hardware encoding makes the cost negligible on Apple Silicon.

## 2026-04-25 — Share link expiration: none

Links are permanent. Mockup proposed 30 days; rejected to keep behavior simple. No expiration UI, no cleanup job.

## 2026-04-25 — Custom domain: no

Use the default Cloudflare Pages subdomain (e.g., `zeigen-share.pages.dev`). Custom domain adds DNS, cert renewal, and an external dependency without proportional value for a personal tool.

## 2026-04-25 — Old `~/Movies/Dashcast/` recordings: leave in place

No auto-migration on first Zeigen launch. Folder is harmless. Move or delete manually if/when desired.

## 2026-04-25 — Public name: Zeigen (not a codename)

Treat as final. Titlebars, save paths, viewer UI, share URLs all use "Zeigen." Pronunciation: TSIGH-gen (German "to show").

## 2026-04-25 — Tauri bundle ID: com.zeigen.app

Renamed from `com.dashcast.app` while still in dev. No installed builds in the wild, so no migration needed.

# Installation

MeetMD is not on the Chrome Web Store. You install it as an unpacked extension,
which takes about two minutes.

## Before you start

You need Google Chrome, or another Chromium browser that supports Manifest V3
extensions. Edge, Brave, Arc, and Vivaldi all work. Safari and Firefox do not.

You do not need Node.js unless you plan to run the tests.

## Steps

1. **Get the code.**

   On the [repository page](https://github.com/wesngyvr-lab/MeetMD), select
   **Code** > **Download ZIP**, then unzip it somewhere you will not delete by
   accident. Chrome loads an unpacked extension by path, so if the folder moves
   or disappears, the extension stops working.

   If you use git:

   ```bash
   git clone https://github.com/wesngyvr-lab/MeetMD.git
   ```

2. **Open the extensions page.** Go to `chrome://extensions`.

3. **Turn on Developer mode**, using the toggle in the top-right corner. Unpacked
   extensions do not load without it.

4. **Select Load unpacked**, then choose the MeetMD folder. Pick the folder that
   contains `manifest.json`. If you select its parent, Chrome reports that it
   cannot find a manifest.

5. **Turn off the download prompt.** Go to `chrome://settings/downloads` and turn
   **off** "Ask where to save each file before downloading."

   This step is not optional. MeetMD saves through Chrome's download pipeline, so
   if Chrome asks where to put every file, you get a save dialog at the end of
   each call instead of a saved transcript. If you leave the dialog unanswered,
   you lose the transcript.

6. **Pin the icon.** Select the puzzle-piece icon in the toolbar, then pin MeetMD.
   The popup is how you check for pending drafts and change the save folder.

## Confirm it worked

The MeetMD card on `chrome://extensions` should show:

- The toggle on.
- A **service worker** link under "Inspect views". Select it to open the console
  where MeetMD logs.
- No red **Errors** button.

Select the toolbar icon. The popup should say where transcripts save and report
"No pending drafts."

## Your first transcript

Join any Google Meet call, confirm that captions appear on screen, say something,
and leave. A notification names the saved file and the number of captions
captured, and the file lands in `Downloads/MeetMD/`.

If the notification says "saved (empty)", see
[Troubleshooting](Troubleshooting#the-file-saves-but-says-no-captions-were-captured).

## Updating

Unpacked extensions do not auto-update. To take a newer version:

```bash
git pull
```

Then go to `chrome://extensions` and select the reload arrow on the MeetMD card.

If you installed from a ZIP, download the new ZIP, replace the folder contents,
and reload. Keeping the folder path the same means you do not have to load
unpacked again.

## Moving or renaming the folder

Chrome remembers the absolute path. If you move the folder, the extension breaks.
Remove it from `chrome://extensions` and load unpacked again from the new
location. Your settings and any pending drafts live in Chrome's extension
storage, not in the folder, but a reinstall gives the extension a new identity, so
treat pending drafts as lost.

## Removing it

Select **Remove** on the MeetMD card. Transcripts already saved to your Downloads
folder stay where they are.

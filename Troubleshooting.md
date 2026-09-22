# Troubleshooting

Start by reading the logs. Almost every question below is answered in one line of
console output.

## Read the logs

1. Go to `chrome://extensions`.
2. On the MeetMD card, select **service worker** under "Inspect views".
3. In the console that opens, filter for `[MeetMD]`.

Useful lines:

- `[MeetMD] message received: CALL_STARTED from tab 123` — the content script saw
  the call begin.
- `[MeetMD/cs tab=123] ...` — diagnostics forwarded from the content script.
- `[MeetMD] saveAndClear: tab=123 entries=0 recovered=false` — the count of
  captions at save time. `entries=0` is the empty-file case.
- `[MeetMD] downloadTranscript failed: ...` — Chrome refused the download, and the
  message says why.

If the service worker link is missing, the worker is idle. Select the reload arrow
on the card to start it.

## The file saves but says "No captions were captured"

This is the most common failure. Two causes, and you can tell them apart quickly.

**First, rule out the simple one.** Join a test call and look at the screen. If no
captions appear, MeetMD's attempt to turn them on did not work, or captions are
unavailable for that call. Turn them on by hand and try again.

**If captions were visible and the file is still empty**, the selectors have
drifted. Google restructured the caption DOM, and the vendored scraping code no
longer matches it. Confirm it in the service worker console: you will see
`CALL_STARTED` and `CALL_ENDED` but no `CAPTION` messages in between.

That is a code fix, not a settings fix. See
[Re-porting the capture module](Re-porting-the-capture-module).

## No file appears at all

Work through these in order.

1. **Check the download prompt setting.** Go to `chrome://settings/downloads` and
   confirm "Ask where to save each file before downloading" is off. If it is on,
   a dialog is waiting, or was dismissed and took the transcript with it.
2. **Check the console** for `downloadTranscript failed`. The reason is in the
   message. An invalid save folder is the usual culprit.
3. **Check your save folder.** Open the popup. It states the exact path it writes
   to. If you typed something Chrome rejects, MeetMD strips the illegal parts,
   which can produce a path you did not expect.
4. **Check whether the call end was detected.** If the console shows no
   `CALL_ENDED`, the transcript is still a draft. Open the popup and select **Save
   pending drafts now**.

## The popup does not open

Select the reload arrow on the MeetMD card in `chrome://extensions`. A service
worker that died leaves the action click inert, and a reload clears it.

If it still does not open, right-click the toolbar icon and select **Inspect
popup**. That forces the popup open with DevTools attached, and any error appears
in the console.

## It worked yesterday, and today it does nothing

Check whether the extension folder moved or was renamed. Chrome loads an unpacked
extension by absolute path, and a moved folder breaks it. Remove the extension and
load unpacked again from the new location.

Also check that Developer mode is still on. Turning it off disables every unpacked
extension.

## A save dialog appears at the end of every call

Turn off "Ask where to save each file before downloading" in
`chrome://settings/downloads`. See [Installation](Installation), step 5.

## Speaker names are wrong or missing

Speaker names come from Meet's caption UI, so they are the display names in the
call. If a name is blank, Meet rendered the caption without an attributed speaker,
which happens briefly when a new speaker starts.

## The transcript is missing the end of the call

MeetMD writes a checkpoint every 30 seconds and a final snapshot when the call
ends. If Chrome was force-quit, you lose at most the last 30 seconds, and the rest
arrives as a `(recovered)` file on next start.

## Duplicate or repeated lines

Meet re-renders caption blocks as it corrects them. The capture code targets the
third-from-last block to avoid counting a correction twice, and flushes the buffer
when a line shrinks by more than 250 characters. Repeats that get past both of
those are a bug worth
[filing](https://github.com/wesngyvr-lab/MeetMD/issues).

## Pending drafts that never clear

Open the popup and select **Save pending drafts now**. That runs a recovery pass
over every orphaned draft and writes each to a `(recovered)` file. Drafts whose
tab is still open are left alone, so the live call can finish normally.

## Still stuck

Open an [issue](https://github.com/wesngyvr-lab/MeetMD/issues) with:

- Your Chrome version, from `chrome://version`.
- The `[MeetMD]` console lines from the service worker.
- Whether captions were visible on screen.

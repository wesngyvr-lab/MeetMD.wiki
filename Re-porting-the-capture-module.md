# Re-porting the capture module

MeetMD scrapes Google Meet's caption DOM. Google changes that DOM without notice,
and when it does, capture stops and every transcript comes out empty. This page is
how you fix it.

## Confirm that this is the problem

Before you touch any code, rule out the ordinary explanation.

1. Join a test call and confirm captions are visible on screen. If they are not,
   the problem is the auto-enable click or captions being unavailable, not the
   selectors.
2. Open the service worker console from `chrome://extensions`, and filter for
   `[MeetMD]`.

If you see `CALL_STARTED` and `CALL_ENDED` with no `CAPTION` messages between
them, while captions were plainly on screen, the selectors have drifted.

If you see no `CALL_STARTED` at all, the call-start detection broke instead. Same
fix, different selector.

## Where the code came from

`src/capture/content.js` is vendored from
[vivek-nexus/transcriptonic](https://github.com/vivek-nexus/transcriptonic), file
`extension/content-google-meet.js`. The pinned commit and date are recorded in
[src/capture/CAPTURE.md](https://github.com/wesngyvr-lab/MeetMD/blob/main/src/capture/CAPTURE.md).

TranscripTonic is actively maintained and has many more users, so upstream
generally fixes Meet changes before you notice them. Porting their fix is almost
always faster than working out new selectors yourself.

## What was lifted

Only the scraping. If upstream changed one of these, it matters to you:

- The caption container selector, `div[role="region"][tabindex="0"]`, and the
  `MutationObserver` setup.
- Speaker-name extraction, via
  `mutation.target.parentElement.previousSibling.textContent`.
- Third-from-last block targeting, which avoids double-counting corrections.
- Long-speech truncation detection, a shrink of more than 250 characters flushes
  the buffer.
- Call-start detection, `waitForElement(".google-symbols", "call_end")`.
- Call-end detection, a click listener on the leave button's grandparent plus a
  `beforeunload` fallback.
- The auto-enable-captions click, `.google-symbols` with text
  `"closed_caption_off"`.
- The `waitForElement` and `selectElements` helpers.

## What was rewritten

Do not port these back. All of TranscripTonic's save, UI, and storage logic was
stripped, and the capture layer now only emits messages:

- `CALL_STARTED`, `CAPTION`, `CHECKPOINT` every 30 seconds, `CALL_ENDED`.
- The speaker buffer flushes to `appendEntry()` rather than upstream's
  `pushBufferToTranscript()`.
- Removed entirely: `checkExtensionStatus()`, `recoverLastMeeting()`,
  `overWriteChromeStorage()`, `showNotification()`, `pulseStatus()`,
  `updateMeetingTitle()`, `logError()`, the chat-messages observer, the userName
  capture interval, and every `chrome.storage` reference in the content script.

## Port the fix

1. Clone or update upstream:

   ```bash
   git clone https://github.com/vivek-nexus/transcriptonic /tmp/transcriptonic
   git -C /tmp/transcriptonic pull
   ```

2. List what changed since the pinned commit. Take the SHA from `CAPTURE.md`:

   ```bash
   git -C /tmp/transcriptonic log --oneline <PINNED_SHA>..HEAD -- extension/content-google-meet.js
   ```

3. Diff their file against yours:

   ```bash
   diff /tmp/transcriptonic/extension/content-google-meet.js src/capture/content.js
   ```

   The diff is large, because the save and UI layers were removed. Read past that
   and look only at the selectors and observer logic in the list above.

4. Port the selector or observer changes into `src/capture/content.js`. Keep the
   message contract as it is. The service worker and the popup depend on it.

5. Update the pinned SHA and the vendored date in `src/capture/CAPTURE.md`.

6. Reload the extension on `chrome://extensions`, then run a real call with
   captions on and confirm that `CAPTION` messages appear in the console.

7. Run `npm test`. It will not catch a capture regression, but it confirms that
   nothing downstream broke.

## If upstream has not fixed it yet

Find the selectors by hand:

1. In a live call with captions on, open DevTools and inspect a caption line.
2. Find the container that Meet mutates as new captions arrive. It has been
   `div[role="region"][tabindex="0"]` for a long time, so check the role and
   tabindex first.
3. Find where the speaker name sits relative to the caption text node. The current
   code walks `parentElement.previousSibling`.
4. Patch, reload, and watch the console during a call.

Consider sending the fix upstream as well. Everyone downstream of TranscripTonic
has the same break.

## After you fix it

Add a line to `TESTING.md` under the re-port scenario, and note the date. The next
break will be easier to diagnose if there is a record of the last one.

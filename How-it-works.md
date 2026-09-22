# How it works

MeetMD has three moving parts and a message contract between them.

```
meet.google.com tab                service worker                 disk
┌────────────────────┐            ┌──────────────────┐
│ content.js         │            │ service-worker.js│
│  MutationObserver  │ CALL_STARTED│                 │
│  on the caption    ├───────────►│  tabState Map    │
│  container         │ CAPTION     │        │        │
│                    ├───────────►│        ▼        │
│  speaker buffer    │ CHECKPOINT  │ chrome.storage  │  draft, per tab
│                    ├───────────►│     .local      │
│  leave-button      │ CALL_ENDED  │        │        │
│  listener          ├───────────►│        ▼        │
└────────────────────┘            │ chrome.downloads├──► Downloads/MeetMD/*.md
                                  └──────────────────┘
```

## 1. Capture

`src/capture/content.js` runs on `meet.google.com` at `document_idle`. It:

- Waits for the call-end icon to appear, which is how it knows a call started.
- Turns captions on if they are off.
- Watches the caption container with a `MutationObserver`.
- Extracts the speaker name from the caption block's sibling element.
- Buffers an utterance and flushes it when the speaker changes, or when a line
  shrinks by more than 250 characters, which is how Meet signals that it has
  truncated a long stretch of speech.
- Listens for a click on the leave button, with `beforeunload` as a fallback.

It targets the third-from-last caption block rather than the last. Meet re-renders
blocks as it corrects them, and reading the newest block counts corrections twice.

This layer is vendored from
[TranscripTonic](https://github.com/vivek-nexus/transcriptonic) at a pinned
commit. It is also the layer that breaks when Google changes the page. See
[Re-porting the capture module](Re-porting-the-capture-module).

## 2. State

`src/background/service-worker.js` keeps a `Map` of tab ID to
`{ startedAt, entries }`, and writes that draft to `chrome.storage.local` on every
caption and every checkpoint.

The persistence is not belt-and-braces. Manifest V3 stops a service worker
whenever it feels like it, taking every in-memory variable with it. The draft on
disk is the real transcript; the `Map` is a cache.

That design gives crash recovery for free. On startup the worker scans storage for
orphaned drafts, skips any whose tab is still open, and writes the rest to
`(recovered).md` files. No click needed.

Messages:

| Message | When | Carries |
|---|---|---|
| `CALL_STARTED` | call-end icon appears | start timestamp |
| `CAPTION` | an utterance completes | speaker, timestamp, text |
| `CHECKPOINT` | every 30 seconds | full transcript snapshot |
| `CALL_ENDED` | leave clicked, or `beforeunload` | full transcript snapshot |
| `FLUSH_DRAFTS` | popup button | nothing |
| `DIAG` | content-script diagnostics | log line |

`CHECKPOINT` and `CALL_ENDED` carry the whole transcript rather than a delta, so a
service worker that restarted mid-call resynchronizes without losing anything.

## 3. Write

`src/lib/markdown.js` builds the frontmatter and body. `src/lib/filename.js`
builds `YYYY-MM-DD HHMM Meeting.md`. `src/lib/download.js` turns the markdown into
a base64 `data:` URL, because service workers have no `URL.createObjectURL`.

The worker then calls `chrome.downloads.download()` with
`conflictAction: 'uniquify'`, which is why a second call in the same minute gets a
numeric suffix instead of overwriting.

## Why chrome.downloads

The obvious design writes straight into a folder you pick, using the File System
Access API. It cannot be done from an MV3 extension. Three constraints converge:

1. **Service workers have no user activation.** `requestPermission()` needs a user
   gesture and a service worker can never supply one. A permission granted in the
   popup does not transfer: the worker reading the same handle from IndexedDB sees
   `'prompt'`, not `'granted'`.
2. **Content scripts cannot reach the extension's IndexedDB.** They run in the
   page's origin, so the stored handle is invisible to them.
3. **`chrome.tabs.sendMessage` strips methods from `FileSystemHandle`.** Chrome's
   runtime messaging is JSON-like, not a true structured clone, so a handle that
   survives the trip arrives without `queryPermission`.

No context can both reach the handle and supply a gesture, except the popup, which
is closed when the meeting ends. That is why the project was shelved in May 2026,
and why it came back on `chrome.downloads` in June.

The full reasoning, including the architectures that were tried and rejected, is
in the repo:

- [Shelved postmortem, 2026-05-07](https://github.com/wesngyvr-lab/MeetMD/blob/main/docs/superpowers/dev-log/2026-05-07-shelved-postmortem.md)
- [Downloads re-architecture, 2026-06-11](https://github.com/wesngyvr-lab/MeetMD/blob/main/docs/superpowers/dev-log/2026-06-11-downloads-rearchitecture.md)

The trade-off: everything goes through Chrome's download pipeline, so transcripts
land in Downloads and nowhere else.

## What is tested

The pure functions in `src/lib/` have unit tests in `tests/`, run with `npm test`.
Markdown formatting, filename generation, collision handling, the data-URL
round-trip including transcripts over 1 MB, and save-folder sanitizing are all
covered.

The capture layer and the Chrome API calls are not unit-tested. They need a real
browser in a real call, which is what [TESTING.md](https://github.com/wesngyvr-lab/MeetMD/blob/main/TESTING.md)
is for. A green test suite tells you the formatting is right. It tells you nothing
about whether capture still works.

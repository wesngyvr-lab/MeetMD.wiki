# FAQ

## What it does

### Does MeetMD record audio or video?

No. It reads the caption text that Google Meet already draws on the page. There
is no recording, and no audio ever reaches the extension.

### Does it transcribe the call itself?

No. Google does the speech recognition; MeetMD copies the result. Caption
accuracy, punctuation, and speaker attribution are Google's, including the
mistakes.

### Do I have to turn captions on?

MeetMD turns them on for you when you join. If that click fails because Meet
moved the button, nothing is captured, so it is worth glancing at the screen to
confirm captions are visible. Captions you cannot see are captions MeetMD cannot
read.

### Does everyone on the call see the captions?

No. Captions are a per-viewer setting. Turning them on affects only your screen.

### Do other people know I am capturing?

Not from anything MeetMD does. It shows no banner and sends no notice, unlike
Meet's own recording and transcription features, which announce themselves.
Whether you tell the room is your call, and in some places it is a legal
requirement rather than a courtesy. Tell them.

### Does it work with Zoom or Teams?

No. MeetMD only runs on `meet.google.com`. The manifest restricts it to that one
host, so it cannot see any other site.

### Does it work on a phone or tablet?

No. Chrome on Android and iOS does not support extensions.

## Files and storage

### Where do transcripts go?

`Downloads/MeetMD/`, using whatever folder Chrome uses for downloads. You can
change the subfolder in the popup, or clear it to save straight to Downloads.

### Can I save directly into my Obsidian vault?

Not to an arbitrary folder. MeetMD writes through Chrome's download pipeline,
which cannot target a path outside your Downloads folder. See
[How it works](How-it-works#why-chromedownloads) for the reason.

Two workarounds:

- **Symlink.** Make `Downloads/MeetMD` a symlink to a folder in your vault.
  Chrome writes through it. This was tested and works, but files appearing to
  vanish from Downloads gets confusing, so it is not the default.
- **Move them yourself.** Keep the default and file transcripts when you file the
  rest of your notes.

On macOS, do not try to automate the move with a launchd agent. macOS blocks
launchd-spawned scripts from reading `~/Downloads`, and it fails silently. Folder
Actions works, because it has its own permission identity.

### What are the files named?

`YYYY-MM-DD HHMM Meeting.md`, using the time the call started, for example
`2026-09-22 0940 Meeting.md`. If that name is taken, Chrome adds a numeric
suffix.

### Can I change the filename or the frontmatter?

Not from the UI. Edit `src/lib/filename.js` for names and `src/lib/markdown.js`
for the markdown, then reload the extension. Both are small, pure functions with
unit tests next to them in `tests/`.

### What is a "(recovered)" file?

A transcript rescued from a call that never ended cleanly, usually because Chrome
quit or crashed mid-call. MeetMD saves a draft to extension storage on every
caption, so the next time it starts, it writes any orphaned draft to a file whose
name ends in `(recovered).md`. You do not have to do anything for this.

### Where are drafts kept before they are saved?

In `chrome.storage.local`, keyed by tab. Manifest V3 can stop a service worker at
any moment, so the copy on disk is the source of truth. The popup shows how many
drafts are in progress or pending.

### Does anything get sent to a server?

No. There is no server, no account, no telemetry, and no network permission. The
manifest requests `storage`, `tabs`, `notifications`, and `downloads`, plus access
to `meet.google.com`. Transcripts stay on your computer.

## Practical

### What does it cost?

Nothing. MIT licensed.

### Why is it not on the Chrome Web Store?

It is a personal tool published so other people can use it. Listing it would mean
a developer account, review, and a support commitment. If enough people use it,
that may change.

### Will it auto-update?

No. Unpacked extensions never do. Run `git pull` and reload the card on
`chrome://extensions`. See [Installation](Installation#updating).

### Chrome keeps warning me about developer-mode extensions.

That warning is Chrome's, and it appears for every unpacked extension. There is no
way to dismiss it permanently short of publishing to the Web Store.

### Two calls at once, in two tabs. Does that work?

Yes. State is tracked per tab, and each call writes its own file.

### Can I use it for a call I am not speaking in?

Yes. MeetMD captures every speaker's captions, not only yours.

### It captured nothing. Is it broken?

Maybe. Two common causes, in order of likelihood:

1. Captions were not actually on during the call.
2. Google changed the caption DOM, so the selectors no longer match.

[Troubleshooting](Troubleshooting#the-file-saves-but-says-no-captions-were-captured)
tells you how to distinguish them in about a minute.

# MeetMD wiki

MeetMD is a Chrome extension that captures Google Meet captions and saves each
meeting as a markdown file, formatted for Obsidian. It runs entirely on your
machine.

The [README](https://github.com/wesngyvr-lab/MeetMD) covers install and daily use.
These pages cover the questions that come up afterward.

## Pages

- **[Installation](Installation)** — the full install walkthrough, including the
  Chrome setting almost everyone misses.
- **[FAQ](FAQ)** — what it captures, what it costs, where files go, privacy.
- **[Troubleshooting](Troubleshooting)** — empty files, missing files, a popup
  that will not open, and how to read the logs.
- **[How it works](How-it-works)** — the three moving parts, and why the write
  path is built on `chrome.downloads`.
- **[Re-porting the capture module](Re-porting-the-capture-module)** — what to do
  when Google Meet changes its caption layout and capture stops.

## Start here

If you have not installed it yet, go to [Installation](Installation).

If transcripts come out empty, go straight to
[Troubleshooting](Troubleshooting#the-file-saves-but-says-no-captions-were-captured).
That is the most common failure, and it usually has one of two causes.

## Status

MeetMD is a personal tool published so other people can use it. It is not on the
Chrome Web Store, there is no support commitment, and it breaks whenever Google
restructures the Meet caption DOM. The fix when that happens is documented in
[Re-porting the capture module](Re-porting-the-capture-module).

Issues and pull requests are welcome at the
[repository](https://github.com/wesngyvr-lab/MeetMD/issues).

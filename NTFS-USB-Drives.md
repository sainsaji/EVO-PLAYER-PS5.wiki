# Play from an NTFS USB drive (beta)

> **Beta, in the next release after v0.13.0.** Tested on one setup so far (a PS5 Pro on
> firmware 13.60, one NTFS drive). If something does not work, see
> [Report a problem](#report-a-problem) at the bottom.

The PS5 itself only reads USB drives formatted as **exFAT** or **FAT32**. A drive
formatted as **NTFS**, the usual Windows format, does not show up in the PS5's own
menus. EVO reads NTFS drives itself, so you can play from a drive straight from your
Windows PC without reformatting it.

## What works

- Browsing folders and files.
- Playing videos and music, including seeking.
- Opening pictures (JPG, PNG and the other formats EVO shows).
- Subtitles: an `.srt` with the same name as the video loads by itself, and
  **Load from file** in the subtitle menu can open any `.srt` on the drive (see
  [Subtitles](Subtitles)).

## What does not work

- **Read-only.** EVO never writes to an NTFS drive. You cannot delete, rename or copy
  files on it from EVO. The Options menu on the drive says so.
- Files that Windows **compressed** or **encrypted** (NTFS compression or EFS) do not
  open. Turn compression off for that folder in Windows (Properties → Advanced).
- No cover art or posters from the drive yet.

## Use it

1. Plug the drive into the PS5. A USB 3 port on the back is best for large files.
2. Start EVO. The drive shows up in the file browser's USB list as
   **NTFS DRIVE (*name*)**, where *name* is the label you gave it in Windows. It can
   take a few seconds to appear the first time.
3. Open it and play as you would any USB drive.

If you plug the drive in while EVO is already running, it appears within a few
seconds.

## How it works (in short)

The PS5 hides the raw drive from apps. EVO therefore starts a small helper of its own
in the background (through the jailbreak's payload loader). The helper reads the drive
for EVO and only accepts connections from the PS5 itself. It stops on its own about
30 seconds after EVO closes. You do not need to send anything yourself.

## If the drive does not show up

- Wait a few seconds, then leave the USB list and open it again.
- Check that the drive is NTFS (in Windows: right-click the drive → Properties →
  File system).
- Your jailbreak's payload loader (elfldr) must be running, which it is after a normal
  jailbreak. EVO needs it to start its helper.
- Drives with several partitions work. Each NTFS partition shows up as its own drive.

---

## Report a problem

Open an issue at
[github.com/sainsaji/EVO-PLAYER-PS5/issues](https://github.com/sainsaji/EVO-PLAYER-PS5/issues)
and include:

- the drive's size and brand, and how it was formatted (Windows version);
- what you did and what happened.

Attach EVO's report: **Settings → System & Diagnostics → Report a problem** saves it to
the USB stick or opens a link on your phone. If EVO crashed, use **Report the last run**
right after you start EVO again.

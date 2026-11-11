# Diagnostics and reporting problems

The screenshots were taken on a real console and a PC. The address in them is an
example; yours will be different.

When something goes wrong (a video stutters, will not start, or EVO crashes), EVO can
show you what is happening and hand you a report to attach to a bug. You do not need a
USB stick or a PC for any of it; a phone on the same network is enough.

- [While a video plays: the info panel](#while-a-video-plays-the-info-panel)
- [The live log on your phone or PC](#the-live-log-on-your-phone-or-pc)
- [Send a report](#send-a-report)
- [After a crash or freeze: report the last run](#after-a-crash-or-freeze-report-the-last-run)
- [Open an issue](#open-an-issue)

## While a video plays: the info panel

Press **OPTIONS** during playback to show the **Playback diagnostics** panel. Press it
again to hide it. EVO remembers whether it was on.

![The playback diagnostics panel over a test video](images/diag-info-panel.jpg)

| Row | What it tells you |
|---|---|
| VIDEO | Codec, resolution, frame rate, SDR / HDR10 / HLG / Dolby Vision, and whether the PS5's hardware decoder is used |
| AUDIO | Codec, language, channels, and PCM (EVO decodes) or BITSTREAM (passthrough to your receiver) |
| SUBS | Whether subtitles are on, and where they come from |
| SOURCE | The container and where the video comes from (local file, a server, an addon) |
| RENDER | Screen and decode frame rate, and **DROPPED** frames. Dropped frames that keep going up mean stutter |
| QUEUES / CLOCKS | How much is buffered, and how far picture and sound are apart |

## The live log on your phone or PC

Open `http://<console address>:9780/log` in a browser on the same network. The address
is shown in **Settings → Interface & Storage → Phone & log port** (use your port if you
changed it there). The page updates live while EVO runs.

**Now** shows what is playing, the frame rate, how much is loaded ahead, the network, and
the latest problems in plain words:

![The live log, Now tab](images/diag-log-now.png)

The line under the cards shows memory: **App memory** is EVO's pool for its own small
allocations, **Video buffers** is what video frames and large buffers use right now, and
**UI GPU pool** is EVO's menus and text (not the video).

**What happened** tells the run as a story: each video you played, how long, and whether
it had problems.

![The live log, What happened tab](images/diag-log-story.png)

**Log** has every line. Search it, show only **Warnings** or **Errors**, and jump between
problems with **Prev** / **Next**. The tags above the list (cover, cast, playback...) filter
by area.

![The live log, Log tab with Warnings](images/diag-log-log.png)

**This run / Last run** at the top switches to the run before this one, which is what you
want after a crash.

## Send a report

**Settings → System & Diagnostics → Report a problem.**

![The Report a problem setting with its QR code](images/diag-report-settings.png)

- **Scan the QR code** with your phone. The page that opens can **Download** the report,
  **Share** it, **Copy** it, or open **a GitHub issue already filled in** for you.

  ![The report page on a phone](images/diag-report-phone.png)

- Or press **Cross** to save `evo_report.txt` to the USB stick (or to EVO's data folder
  when there is no stick).

The report holds EVO's log, version and settings. **Passwords, tokens and keys are taken
out.** Server addresses and file names stay in, because they help find the problem.

The live log page has the same **Report a problem** button at the top right.

## After a crash or freeze: report the last run

If EVO crashed or froze and you started it again, the report you want is the one from
**before** you restarted.

- **Settings → System & Diagnostics → Report the last run.** Its line says how the last
  run ended (crashed, ended without closing, or closed normally). Scan its QR code, or
  press **Cross** to save `evo_report_last_run.txt`.
- On the phone report page, tap **the last run**. In the live log, tap **Last run**.

EVO also shows a short notice on Home after a crash.

## Open an issue

Open an issue at
[github.com/sainsaji/EVO-PLAYER-PS5/issues](https://github.com/sainsaji/EVO-PLAYER-PS5/issues)
(or use **Report it on GitHub, filled in for you** on the phone page). Please include:

1. What you did just before the problem, step by step.
2. What you expected and what happened instead.
3. The video if you can share it, or at least its format (the VIDEO and AUDIO rows of the
   info panel).
4. The report file, from this run or the last run.

If you have a USB stick in the PS5, `evo.log` on it is the full log and can be attached
as well.

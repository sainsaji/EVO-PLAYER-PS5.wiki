# Cast YouTube from your phone (beta)

> **Beta.** Full-length casting is new and has been tested on one setup so far (a PS5 Pro
> on firmware 13.60). YouTube changes its site often, so it can stop working until EVO is
> updated. If something does not work, see [Report a problem](#report-a-problem) at the
> bottom.

The screenshots were taken on a real console.

EVO shows up in the YouTube app's **cast** list, like a TV. Pick it and the video plays
in EVO's own player, the **whole video**, up to **1080p at 60 fps**, starting where you
were watching on the phone.

## Turn it on

**Settings → Interface & Storage**, then switch on both:

- **Phone casting (DIAL)**: lets the YouTube app find EVO on your network.
- **Cast to EVO Player**: plays casts in EVO's own player. If this is off, a cast opens
  in the PS5's web browser instead (720p).

![The two casting settings](images/youtube-cast-settings.png)

## Cast a video

1. Make sure the phone and the PS5 are on the **same network**, and EVO is open.
2. In the YouTube app, tap the **cast** icon and pick **EVO Player**.
3. Pick a video. EVO shows *Resolving YouTube stream...* and starts it a few seconds
   later.

![A cast video playing in EVO Player](images/youtube-playing.jpg)

Use the controller to pause, seek and skip, as with any other video. When you stop
casting on the phone, EVO stops the video.

## What to expect

- **Start time.** The first video after YouTube updates its site takes about **7 seconds**
  to start; after that a second or two.
- **Quality.** Up to 1080p at 60 fps, chosen automatically. 4K is not available.
- **When EVO cannot get the full video,** it falls back to an older method that plays
  only about the **first minute**. If casts always stop after about a minute, please
  [report it](#report-a-problem).
- No phone app at hand? [Play a YouTube link](Play-a-YouTube-Link) does the same from a
  pasted link.

---

## Report a problem

Open an issue at
[github.com/sainsaji/EVO-PLAYER-PS5/issues](https://github.com/sainsaji/EVO-PLAYER-PS5/issues)
and include the video you cast, what happened (EVO not in the cast list, did not start,
stopped after a minute) and the time. If you can, attach `evo.log` from the USB stick;
the cast lines in it start with `cast:` and `yt-link:`.

You can also attach EVO's report: **Settings → System & Diagnostics → Report a
problem** saves it to the USB stick or opens a link on your phone.

# Play a YouTube link (beta)

> **Beta.** This feature is new and has been tested on one setup so far (a PS5 Pro on
> firmware 13.60). YouTube changes its site often, so it can stop working until EVO is
> updated. If something does not work, see [Report a problem](#report-a-problem) at the
> bottom.

The screenshots were taken on a real console. The address in them is an example; yours
will be different.

Give EVO a YouTube link and it plays the **whole video** in EVO's own player, up to
**1080p at 60 fps**. You can pause, seek and skip with the controller as with any other
video. There are two ways to hand EVO the link: on the console, or from your phone.

![A YouTube video playing in EVO Player](images/youtube-playing.jpg)

## On the console

1. Go to **Settings → Interface & Storage → Play a YouTube link** and press **Cross**.

   ![The Play a YouTube link setting](images/youtube-link-row.png)

2. A keyboard opens. Type the link, or scan the **QR code** with your phone and paste
   the link there (much easier than typing it). Then press **Done** (R2).

   ![The link keyboard with its QR code for the phone](images/youtube-link-prompt.png)

3. EVO shows *Resolving the link...* and the video starts a few seconds later.

These forms all work: `youtube.com/watch?v=...`, `youtu.be/...`, `youtube.com/shorts/...`,
`youtube.com/embed/...`, `youtube.com/live/...`, `music.youtube.com/watch?v=...`, or just
the 11-character video id. Extra parts such as `&t=30` or `?si=...` are fine.

## From your phone

EVO's phone page has a **Play a YouTube link** box that works at any time while EVO is
open; no keyboard has to be open on the console.

1. On your phone, open `http://<console address>:9780/input` in the browser. The
   phone must be on the same network as the PS5. The address is shown under the QR code
   on any EVO keyboard and in **Settings → Interface & Storage → Phone & log port**
   (if you changed the port there, use yours instead of 9780).
2. Paste the link into **Play a YouTube link** and tap **Play on PS5**.

   ![The phone page with the Play a YouTube link box](images/youtube-phone-page.png)

3. The page says *Sent* and the video starts on the PS5 a few seconds later.

Tip: bookmark the page or add it to your home screen, then share a link from the
YouTube app with *Copy link* and paste it in.

## What to expect

- **Start time.** The first link after YouTube updates its site takes about **7 seconds**
  to start, because EVO has to work out YouTube's new player once. After that a link
  starts in a second or two.
- **Quality.** Up to 1080p at 60 fps, chosen automatically for your connection. 4K is not
  available this way.
- **When it cannot get the full video,** EVO falls back to an older method that plays
  only about the **first minute**. If a video always stops after about a minute, please
  [report it](#report-a-problem).
- Private, members-only and age-restricted videos may not play.
- To cast from the YouTube app instead, see [Cast YouTube from your phone](Cast-YouTube-from-Your-Phone).

---

## Report a problem

Open an issue at
[github.com/sainsaji/EVO-PLAYER-PS5/issues](https://github.com/sainsaji/EVO-PLAYER-PS5/issues)
and include the link you tried, what happened (did not start, stopped after a minute,
error message) and the time. If you can, attach `evo.log` from the USB stick; the
YouTube lines in it start with `yt-link:`.

You can also attach EVO's report: **Settings → System & Diagnostics → Report a
problem** saves it to the USB stick or opens a link on your phone.

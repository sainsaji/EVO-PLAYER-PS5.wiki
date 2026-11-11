# Use your phone as a remote (beta)

> **Beta.** This feature is new and has been tested on one setup so far (a PS5 Pro on
> firmware 13.60). If something does not work, see [Report a problem](#report-a-problem)
> at the bottom.

The screenshots were taken on a real console and a phone-sized browser. The address in
them is an example; yours will be different.

Any phone (or tablet, or PC) on the same network can control EVO from a web page. There
is nothing to install.

## Open it

1. On your phone, open `http://<console address>:9780/remote` in the browser. The address
   is shown in EVO's **Did you know** line on Home, under the QR code on any EVO keyboard,
   and in **Settings → Interface & Storage → Phone & log port** (if you changed the port
   there, use yours instead of 9780).

   ![The Did you know line on Home with the remote's address](images/home-did-you-know.png)

2. Bookmark it, or add it to your home screen, so it is one tap next time.

The phone keyboard page (`/input`) also has a **Use this phone as a remote** link at the
bottom.

![The remote page on a phone](images/remote-page.png)

## What the buttons do

| Button | What it does |
|---|---|
| Scrub bar | Drag it and let go to jump to that point in the video |
| ↶ 10s / 10s ↷ | Back or forward 10 seconds |
| Big yellow button | Play / pause |
| Chapter ⏮ / ⏭ | Previous or next chapter (files with chapters) |
| Stop | Ends the video and goes back to where you opened it |
| CC | Subtitles on / off |
| Subs | Opens the subtitle track list |
| Audio | Opens **Quality & Audio** (audio tracks, and the stream quality for online video) |
| Skip | Skips an intro or credits when the Skip button shows; otherwise changes the aspect ratio |
| ▲ ▼ ◀ ▶ and OK | Move around EVO's menus and lists, like the D-pad and Cross |
| Back, Info, Options | The controller's Circle, Square and Options buttons |

The top card shows what is playing, where you are and how long the video is. It updates
every second. A green dot next to **EVO remote** means the page can reach the PS5.

![Quality & Audio, opened from the phone's Audio button](images/remote-audio-picker.png)

## Notes

- EVO has to be open; the PS5's own screens (the PS button menu, system keyboards) cannot
  be controlled from the page.
- The page only works on your own network. Other websites cannot send commands to EVO.
- The PS5 Media Remote accessory is a separate request (issue #238) and is not supported
  yet.

---

## Report a problem

Open an issue at
[github.com/sainsaji/EVO-PLAYER-PS5/issues](https://github.com/sainsaji/EVO-PLAYER-PS5/issues)
and say which button did not work and what was on screen. The
[Diagnostics and reporting problems](Diagnostics-and-Reporting-Problems) page shows how to
send EVO's log with it.

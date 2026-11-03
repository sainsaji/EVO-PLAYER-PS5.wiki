# Change the phone & log port (beta)

> **Beta.** This feature is new and has been tested on one setup so far (a PS5 Pro on
> firmware 12.70). It needs more testing on other servers and networks. If something does
> not work, see [Report a problem](#report-a-problem) at the bottom.

The screenshots were taken on a real console. The address in them is an example; yours
will be different.

EVO runs a tiny web server on the console for two things: the **phone keyboard**
(the QR code on every on-screen keyboard) and the **live log** you can open from a
PC. It uses port **9780** by default. If another app or payload on the console
already uses 9780, the QR code points at nothing. You can now pick a different
port, and EVO also copes by itself.

## Where it is

**Settings → Interface & Storage → Phone & log port.** The panel on the right shows
the address, a QR code and whether the port is working.

![The Phone & log port setting with its QR code](images/port-settings.png)

- **Cross** changes the port. **Triangle** resets it to 9780.
- The number can be **1024 to 65535**.

## Set a new port

1. Highlight **Phone & log port** and press **Cross**.
2. Type the digits on the number pad. EVO **checks the port while you type** and
   shows the result.

   ![A free port](images/port-pad.png)

3. A port that something else already uses is refused, and your old port is kept:

   ![A port that is taken](images/port-busy.png)

4. Press **OPTIONS** to save. The phone link, the QR code and the log address
   switch to the new port at once.

## What EVO does by itself

- If the saved port is busy when EVO starts, it tries the **next nine ports**
  (9781 to 9789) and shows the one it got in the panel. It keeps trying your saved
  port in the background and switches back when it becomes free.
- If **every** port is taken, the QR code is replaced by a red **no free port**
  notice, and the on-screen keyboard shows a **Set port (R3)** button that opens
  the number pad directly. Type a free port, save, and the QR code returns.

## Using the live log

Open `http://<console address>:<port>/log` in a browser on a PC on the same
network. The console address and the port are shown in the settings panel (for
example `http://192.168.0.12:9780/log`).

---

## Report a problem

Open an issue at
[github.com/sainsaji/EVO-PLAYER-PS5/issues](https://github.com/sainsaji/EVO-PLAYER-PS5/issues)
and include the port number you tried, what the settings panel said, and what you did.
If you can, attach `evo.log` from the USB stick.

You can also attach EVO's report: **Settings → System & Diagnostics → Report a
problem** saves it to the USB stick or opens a link on your phone. If EVO crashed,
use **Report the last run** right after you start EVO again.

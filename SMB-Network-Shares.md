# Watch from a Windows or Samba share, SMB (beta)

> **Beta.** This feature is new and has been tested on one setup so far (a PS5 Pro on
> firmware 12.70). It needs more testing on other servers and networks. If something does
> not work, see [Report a problem](#report-a-problem) at the bottom.

The screenshots were taken on a real console. The addresses in them are examples from the
test setup; yours will be different.

EVO plays files from a shared folder over your home network. Nothing is copied to
the console: the video is read as it plays, and seeking works over the network.
The same screens also add **FTP** servers.

## Before you start

- The PS5 and the server must be on the **same network** (the same router).
- On the PC or NAS, **share a folder** and note a **user name and password** that
  can read it. Windows 10 and 11 normally refuse guests, so use **Account**, not
  Guest. (Guest is for servers set up for it, such as some NAS devices.)
- EVO speaks SMB 2 and 3. Very old servers that only offer SMB 1 will not work.
- You need the server's **address**: its IP address (for example `192.168.0.20`)
  or its name. You can also type a full link such as `smb://192.168.0.20/Movies`.
  If your server does not use the standard port 445, add the port:
  `192.168.0.20:4450`.

## Add the server

1. In the left rail open the file browser, then choose **Network Storage** in its
   sidebar.
2. Open the **+ Add Server** card and choose **Samba / Windows share (SMB)**.

   ![Choose the server type](images/add-type.png)

3. Type the address (or paste a link). Typing with the controller is slow, so use
   your phone: the keyboard shows a **QR code** and a phone address. Scan it, type
   on your phone and the text appears in EVO. (Settings → Interface & Storage →
   **Keyboard input** must be **Virtual keyboard**.) If the phone link does not open, see [Change the phone & log port (beta)](Phone-and-Log-Port).

   ![The address keyboard with its phone link](images/add-address.png)

4. Choose **Guest** or **Account**. With **Account**, EVO asks for the user name,
   then the password.

   ![Sign in as guest or with an account](images/add-signin.png)

5. EVO now **tests the login** before it saves anything. If something is wrong it
   tells you which part, and brings you back to the right step with your text kept:

   | Message | What to check |
   |---|---|
   | No answer from *address* | The address, that the server is on, and that both are on the same network |
   | Login refused | The user name and password (on Windows, the account must have a password) |
   | Share not found | The share name in the address |

6. If your address did not name a share, EVO lists the server's shares. Each has a
   switch. **Only the shares you leave on are shown** in the browser. Choose
   **Done** to save.

   ![Choose which shares to show](images/add-shares-unticked.png)

7. The server appears as a card. Open it and browse like any other folder.

   ![The server's root shows only the ticked shares](images/browse-root.png)

## Manage a server

Each server card shows its state: **Online** (with the reply time in ms),
**Offline** or **Checking**. EVO checks one server at a time in the background, so
a switched-off server never freezes the screen.

Highlight a card and press **OPTIONS**:

- **Open** the server.
- **Edit Server**: change the address or login. On an SMB server this tests the
  login again and reopens the share list with your earlier choices.
- **Cover Art** (next release after v0.13.0): on or off for this server. When on,
  files show a poster from `poster.jpg`, `folder.jpg` or a picture with the
  video's name in the same folder.
- **Remove Server**: asks you to confirm. **TRIANGLE** opens the same question
  directly.

## Good to know

- **Saved passwords are stored in plain text** on the console
  (`/data/evoplayer/evo_network_shares.json`), so use a share account that only
  has read access to your media. EVO never writes passwords to its log or to the
  Recent list.
- A slow Wi-Fi link can stutter on high-bitrate files. A cable, or the
  **Network buffer** setting (it controls how far ahead streams load), helps.
- **Not in the beta yet:** finding servers automatically (you type the address).
  Cover art for files on a share comes in the next release after v0.13.0 (see
  **Cover Art** above); v0.13.0 shows plain icons.

---

## Report a problem

Open an issue at
[github.com/sainsaji/EVO-PLAYER-PS5/issues](https://github.com/sainsaji/EVO-PLAYER-PS5/issues)
and include:

- the **server type** (Windows 10 or 11, Samba on Linux, or your NAS brand and model);
- the **exact message** EVO showed, or what you did and what happened;

If you can, attach `evo.log` from the USB stick. EVO's log does not contain your
passwords.

You can also attach EVO's report: **Settings → System & Diagnostics → Report a
problem** saves it to the USB stick or opens a link on your phone. If EVO crashed,
use **Report the last run** right after you start EVO again.

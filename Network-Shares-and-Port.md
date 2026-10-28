# Network shares (SMB) and the phone & log port (beta)

> **Beta.** Both features are new and have been tested on one setup so far
> (a PS5 Pro on firmware 12.70 against a Samba server). They need more testing on
> other servers and networks. If something does not work, see
> [Report a problem](#report-a-problem) at the bottom.

This page covers two things that are often needed together:

1. **[Watch from a Windows or Samba share (SMB)](#watch-from-a-windows-or-samba-share-smb)**:
   play files straight from a PC, a NAS or any Samba server, with no copying.
2. **[Change the phone & log port](#change-the-phone--log-port)**: the number EVO
   uses for the phone keyboard link and the live log, in case something else on
   your network already uses it.

The screenshots were taken on a real console. The addresses in them are examples
from the test setup; yours will be different.

---

## Watch from a Windows or Samba share (SMB)

EVO plays files from a shared folder over your home network. Nothing is copied to
the console: the video is read as it plays, and seeking works over the network.
The same screens also add **FTP** servers.

### Before you start

- The PS5 and the server must be on the **same network** (the same router).
- On the PC or NAS, **share a folder** and note a **user name and password** that
  can read it. Windows 10 and 11 normally refuse guests, so use **Account**, not
  Guest. (Guest is for servers set up for it, such as some NAS devices.)
- EVO speaks SMB 2 and 3. Very old servers that only offer SMB 1 will not work.
- You need the server's **address**: its IP address (for example `192.168.0.20`)
  or its name. You can also type a full link such as `smb://192.168.0.20/Movies`.
  If your server does not use the standard port 445, add the port:
  `192.168.0.20:4450`.

### Add the server

1. In the left rail open the file browser, then choose **Network Storage** in its
   sidebar.
2. Open the **+ Add Server** card and choose **Samba / Windows share (SMB)**.

   ![Choose the server type](images/add-type.png)

3. Type the address (or paste a link). Typing with the controller is slow, so use
   your phone: the keyboard shows a **QR code** and a phone address. Scan it, type
   on your phone and the text appears in EVO. (Settings → Interface & Storage →
   **Keyboard input** must be **Virtual keyboard**.)

   ![The address keyboard with its phone link](images/add-address.png)

4. Choose **Guest** or **Account**. With **Account**, EVO asks for the user name,
   then the password.

   ![Sign in as guest or with an account](images/add-signin.png)

5. EVO now **tests the login** before it saves anything. If something is wrong it
   tells you which part, and brings you back to the right step with your text kept:

   | Message | What to check |
   |---|---|
   | No answer from the server | The address, that the server is on, and that both are on the same network |
   | Login refused | The user name and password (on Windows, the account must have a password) |
   | Share not found | The share name in the address |

6. If your address did not name a share, EVO lists the server's shares. Each has a
   switch. **Only the shares you leave on are shown** in the browser. Choose
   **Done** to save.

   ![Choose which shares to show](images/add-shares-unticked.png)

7. The server appears as a card. Open it and browse like any other folder.

   ![The server's root shows only the ticked shares](images/browse-root.png)

### Manage a server

Each server card shows its state: **Online** (with the reply time in ms),
**Offline** or **Checking**. EVO checks one server at a time in the background, so
a switched-off server never freezes the screen.

Highlight a card and press **OPTIONS**:

- **Open** the server.
- **Edit Server**: change the address or login. On an SMB server this tests the
  login again and reopens the share list with your earlier choices.
- **Remove Server**: asks you to confirm. **TRIANGLE** opens the same question
  directly.

### Good to know

- **Saved passwords are stored in plain text** on the console
  (`/data/evoplayer/evo_network_shares.json`), so use a share account that only
  has read access to your media. EVO never writes passwords to its log or to the
  Recent list.
- A slow Wi-Fi link can stutter on high-bitrate files. A cable, or the
  **Network buffer** setting (it controls how far ahead streams load), helps.
- **Not in the beta yet:** posters and cover art for files on a share (the plain
  folder icon is shown), and finding servers automatically (you type the address).

---

## Change the phone & log port

EVO runs a tiny web server on the console for two things: the **phone keyboard**
(the QR code on every on-screen keyboard) and the **live log** you can open from a
PC. It uses port **9780** by default. If another app or payload on the console
already uses 9780, the QR code points at nothing. You can now pick a different
port, and EVO also copes by itself.

### Where it is

**Settings → Interface & Storage → Phone & log port.** The panel on the right shows
the address, a QR code and whether the port is working.

![The Phone & log port setting with its QR code](images/port-settings.png)

- **Cross** changes the port. **Triangle** resets it to 9780.
- The number can be **1024 to 65535**.

### Set a new port

1. Highlight **Phone & log port** and press **Cross**.
2. Type the digits on the number pad. EVO **checks the port while you type** and
   shows the result.

   ![A free port](images/port-pad.png)

3. A port that something else already uses is refused, and your old port is kept:

   ![A port that is taken](images/port-busy.png)

4. Press **OPTIONS** to save. The phone link, the QR code and the log address
   switch to the new port at once.

### What EVO does by itself

- If the saved port is busy when EVO starts, it tries the **next nine ports**
  (9781 to 9789) and shows the one it got in the panel. It keeps trying your saved
  port in the background and switches back when it becomes free.
- If **every** port is taken, the QR code is replaced by a red **no free port**
  notice, and the on-screen keyboard shows a **Set port (R3)** button that opens
  the number pad directly. Type a free port, save, and the QR code returns.

### Using the live log

Open `http://<console address>:<port>/log` in a browser on a PC on the same
network. The console address and the port are shown in the settings panel (for
example `http://192.168.0.12:9780/log`).

---

## Report a problem

Open an issue at
[github.com/sainsaji/EVO-PLAYER-PS5/issues](https://github.com/sainsaji/EVO-PLAYER-PS5/issues)
and include:

- the **server type** (Windows 10 or 11, Samba on Linux, or your NAS brand and model);
- the **exact message** EVO showed, or what you did and what happened;
- for the port: the port number you tried and what the settings panel said.

If you can, attach `evo.log` from the USB stick. EVO's log does not contain your
passwords.
